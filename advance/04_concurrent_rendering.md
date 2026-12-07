# Question 04: What Is Concurrent Rendering in React?

**Level:** Advanced

**Category:** Concurrent React

**Difficulty:** Senior

## Question

What does "concurrent rendering" mean in React? How is it different from parallelism, what guarantees does React provide (and not provide), which features rely on it, and what problems can it expose in existing code?

## Answer

**Concurrent rendering** means React can **prepare multiple versions of the UI at the same time** and **interrupt, pause, resume or abandon** a render in progress. It is **not parallelism**: React still runs on the single JavaScript main thread. It **interleaves** work in small time slices and decides **which update to work on** based on priority.

Key properties:
- **Rendering is interruptible** for non-urgent updates (transitions, deferred values, Suspense retries).
- **Commits stay atomic and consistent:** the user never sees a half-rendered tree. React commits only complete trees.
- **Urgent updates** (typing, clicking) can **jump ahead** of non-urgent ones.
- **Old UI can stay on screen** while new UI is prepared in the background (transitions + Suspense).

It is **opt-in per update**, not a global mode. Since React 18, `createRoot` enables the concurrent renderer, but updates are only rendered concurrently when you use **concurrent features**:
- `startTransition` / `useTransition`
- `useDeferredValue`
- Suspense (with transitions and streaming SSR)
- Selective hydration
- `<Activity>` (React 19.2) for background rendering of hidden content

Concurrent rendering **exposes** code that assumes render runs once: **side effects in render**, **mutable external stores read during render** (which cause "tearing"), and **missing effect cleanups**. Strict Mode and `useSyncExternalStore` exist to catch and fix these.

### Detailed Explanation

#### Concurrency vs parallelism

```text
Parallel:    Thread 1: [render A████████]
             Thread 2: [render B████████]

Concurrent:  Main thread: [A██][input][A██][B (urgent)█][commit B][A██][commit A]
```

React (on the main thread) **switches** between tasks. When it pauses work, the browser can handle input and paint.

#### Before and after

**Legacy (synchronous) rendering:** once React starts rendering an update, it finishes. A 300 ms render blocks typing for 300 ms.

**Concurrent rendering:** a transition render can be split into slices. If the user types, React **pauses or discards** the transition, handles the keystroke, then continues the transition with the latest state.

#### Guarantees

- **Consistency:** each commit reflects one consistent state snapshot (no mixing old and new props within the same commit).
- **No intermediate visible states** for interrupted work.
- **Urgent updates are processed first.**

#### Non-guarantees (what can break)

- A component may **render multiple times** before committing, or render and **never commit**.
- Renders may happen **out of order** relative to when updates were scheduled (urgent ones first).
- **Effects run only for committed renders**, so effects are the safe place for side effects.

#### Tearing and `useSyncExternalStore`

**Tearing** happens when different components show **different versions** of the same external data within one commit. For example, a store changes in the middle of a concurrent render, so the components rendered earlier saw value 1 and later ones see value 2.

React solved this with **`useSyncExternalStore`**: subscriptions to external stores (Redux, Zustand, browser APIs) are read in a way that forces a **synchronous re-render** if the store changed during a concurrent render. All modern store libraries use it.

```tsx
const isOnline = useSyncExternalStore(subscribe, () => navigator.onLine, () => true);
```

#### What concurrent features give you

| Feature | Concurrent behavior |
|---|---|
| `startTransition` | Mark updates as interruptible and non-urgent. Keeps the old UI during Suspense instead of showing fallbacks. |
| `useDeferredValue` | Render urgent UI with the old value, then re-render in the background with the new value |
| Suspense + transitions | Prepare the new screen in the background, then swap in one commit |
| Streaming SSR | Send HTML in chunks as boundaries resolve |
| Selective hydration | Hydrate boundaries independently, prioritizing those the user interacts with |
| `<Activity>` | Pre-render or keep hidden subtrees at low priority |

#### Migration hazards

1. **Side effects in render** (logging, subscriptions, mutations) now run multiple times or for discarded renders.
2. **Reading mutable globals or refs during render** produces inconsistent results.
3. **Effects without cleanup** become visible in Strict Mode (double invocation in development).
4. **Legacy lifecycles** (`componentWillMount`, `componentWillReceiveProps`, `componentWillUpdate`) are unsafe because they run during render. They are prefixed with `UNSAFE_`.
5. **Third-party stores** not using `useSyncExternalStore` may tear.

### How It Works Behind the Scenes

1. Updates inside `startTransition` or from `useDeferredValue` get **transition lanes**. Discrete input gets `SyncLane`.
2. Non-sync lanes render in `workLoopConcurrent`, which checks `shouldYield()` between fibers and yields to the browser about every 5 ms.
3. If a higher-priority update arrives, React discards or pauses the work-in-progress tree and renders the urgent lane first.
4. `useSyncExternalStore` checks store snapshots before commit. If the store changed mid-render, React re-renders synchronously to avoid tearing.

### Code Example

A search page that stays responsive with concurrent rendering, and safely reads an external store:

```tsx
import { memo, Suspense, useDeferredValue, useState, useSyncExternalStore } from "react";

// --- External store (for example a connection status) read safely in concurrent mode ---
function subscribeOnline(callback: () => void) {
  window.addEventListener("online", callback);
  window.addEventListener("offline", callback);
  return () => {
    window.removeEventListener("online", callback);
    window.removeEventListener("offline", callback);
  };
}

function useOnline() {
  return useSyncExternalStore(subscribeOnline, () => navigator.onLine, () => true);
}

// --- Expensive results list ---
const Results = memo(function Results({ query }: { query: string }) {
  const rows: string[] = [];
  for (let i = 0; i < 2_000; i++) {
    const label = `Result ${i} for "${query}"`;
    // simulate costly per-row work
    let hash = 0;
    for (let c = 0; c < 200; c++) hash = (hash * 31 + label.charCodeAt(c % label.length)) | 0;
    rows.push(`${label} #${hash & 0xff}`);
  }
  return <ul>{rows.slice(0, 50).map((row) => <li key={row}>{row}</li>)}</ul>;
});

export function ConcurrentSearch() {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);
  const isOnline = useOnline();

  return (
    <div>
      <p>Status: {isOnline ? "online" : "offline"}</p>
      <input value={query} onChange={(event) => setQuery(event.target.value)} aria-label="Search" />
      <Suspense fallback={<p>Loading…</p>}>
        <div style={{ opacity: query !== deferredQuery ? 0.5 : 1 }}>
          <Results query={deferredQuery} />
        </div>
      </Suspense>
    </div>
  );
}
```

### Code Explanation

- **`useDeferredValue(query)`**: each keystroke triggers an **urgent** render where `deferredQuery` still has the **old** value, so `Results` (memoized) is skipped and the input updates instantly. React then schedules a **background** render with the new value. If another keystroke arrives, that background render is **abandoned** and restarted.
- **`memo(Results)`** is essential. Without it, the urgent render would re-render `Results` with the old query anyway, wasting the benefit.
- **The opacity hint** shows that results are stale while the background render runs.
- **`useSyncExternalStore`** reads `navigator.onLine` safely. If the connection status changes **during** a concurrent render, React detects the inconsistency and re-renders synchronously, so no component shows a different status within the same commit (no tearing).
- The third argument (`() => true`) is the **server snapshot**, used during SSR and hydration.

### Visual Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant R as React scheduler
    participant UR as Urgent render (SyncLane)
    participant BR as Background render (TransitionLane)
    participant D as DOM

    U->>R: types "a"
    R->>UR: render input with "a", deferred value still ""
    UR->>D: commit (input shows "a")
    R->>BR: start rendering Results("a") in slices
    U->>R: types "ab" before BR finishes
    R->>BR: abandon in-progress work
    R->>UR: render input with "ab"
    UR->>D: commit (input shows "ab")
    R->>BR: render Results("ab")
    BR->>D: commit results for "ab"
```

**Explanation:** urgent updates are rendered and committed immediately. The expensive background render runs in time slices and is **abandoned** when newer input arrives, so React never wastes time committing results for "a". Only the final, consistent background render is committed. All of this happens on one thread, through interleaving and prioritization.

### Real-World Example

A logistics dashboard with a map, a table of 5,000 shipments and live filters. Before concurrent features, typing in the filter froze the UI for 200–400 ms per keystroke. With `useDeferredValue` on the filter (and memoized heavy components), typing became instant, and the table updated as soon as the user paused. Switching between dashboard tabs used `startTransition`, so the old tab stayed visible until the new tab's data had loaded.

### Best Practices

- Use concurrent features for **expensive, non-urgent** UI updates.
- Combine `useDeferredValue` with `memo` (or the React Compiler) on the expensive subtree.
- Keep render **pure**. Put side effects in effects or event handlers.
- Use **`useSyncExternalStore`** (or libraries built on it) for external mutable sources.
- Keep **Strict Mode** on to surface concurrency-unsafe code.
- Use transitions for navigations to avoid replacing visible content with fallbacks.

### Common Mistakes

- Thinking concurrent rendering runs things in parallel or makes slow code faster.
- Using transitions for **controlled input values** (inputs must update urgently).
- Reading mutable singletons during render (tearing).
- Assuming render count equals commit count.
- Wrapping everything in transitions, which hides genuinely needed loading feedback.

### Interview Tip

Distinguish **concurrency vs parallelism**, state **what React guarantees** (consistent atomic commits, urgent first) and **what it doesn't** (renders may repeat or be discarded), list the **features** built on it, and explain **tearing** with `useSyncExternalStore`. This shows a deep, practical understanding of modern React.

## Key Takeaways

- Concurrent rendering lets React interrupt, pause, resume and abandon renders on one thread.
- It is opt-in through concurrent features (transitions, deferred values, Suspense, Activity).
- Commits remain atomic and consistent, but renders may repeat or never commit.
- `useSyncExternalStore` prevents tearing with external stores.
- Pure render logic and proper effect cleanup are prerequisites.

## References

- [React Blog – React v18.0: What is Concurrent React?](https://react.dev/blog/2022/03/29/react-v18#what-is-concurrent-react)
- [React – useTransition](https://react.dev/reference/react/useTransition)
- [React – useDeferredValue](https://react.dev/reference/react/useDeferredValue)
- [React – useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore)
- [React – Activity](https://react.dev/reference/react/Activity)
- [React Working Group – What is tearing?](https://github.com/reactwg/react-18/discussions/69)
