# Question 05: How Do Transitions and `useTransition` Work?

**Level:** Advanced

**Category:** Concurrent React

**Difficulty:** Senior

## Question

What are transitions in React? How do `useTransition` and `startTransition` work internally, how do async transitions (Actions) work in React 19, and how do transitions interact with Suspense? When should you not use them?

## Answer

A **transition** marks a state update as **non-urgent**: "this update can wait and can be interrupted." React then:

1. Renders it at a **lower priority (a transition lane)**, in **interruptible** time slices.
2. **Abandons** the in-progress transition render if more urgent updates arrive, and restarts with the latest state.
3. **Keeps showing the current UI** instead of showing Suspense fallbacks for content that is **already visible**, if the transition causes something to suspend.
4. Exposes an **`isPending`** flag (with `useTransition`) so you can show subtle feedback.

```tsx
const [isPending, startTransition] = useTransition();
startTransition(() => setTab("reports"));
```

**React 19 async transitions ("Actions"):** `startTransition` accepts an **async function**. `isPending` stays `true` for the entire async operation, and updates after `await` must be wrapped in another `startTransition` (a current limitation). Actions power `<form action>`, `useActionState` and `useOptimistic`, with built-in pending state, error handling (errors go to error boundaries) and ordering.

**Don't use transitions** for **controlled text input values** (the input must update urgently), for updates that need an immediate response, or as a substitute for fixing genuinely slow code when the slowness affects urgent interactions.

### Detailed Explanation

#### `useTransition` vs `startTransition`

| | `useTransition()` | `startTransition()` (standalone import) |
|---|---|---|
| Returns | `[isPending, startTransition]` | Nothing |
| Pending state | ✅ `isPending` | ❌ |
| Where usable | Inside components and Hooks | Anywhere (stores, router code, outside components) |

#### Rules for the function you pass

- It runs **synchronously, immediately**. React calls it right away and records the state updates scheduled during it as transition updates.
- State updates must happen **inside** the function's synchronous part, or (React 19) inside async functions with the `await` caveat:

```tsx
startTransition(async () => {
  const data = await saveDraft(draft);     // isPending stays true during this
  startTransition(() => {                  // updates after await must be wrapped again
    setLastSaved(data.savedAt);
  });
});
```

- Transition updates **can't control text inputs**. Use `useDeferredValue` on the value instead, or keep the input state urgent and transition a derived state.

#### What happens internally

1. `startTransition` sets a global "current transition" context, runs your callback, and every `setState` inside receives a **TransitionLane**.
2. `useTransition`'s `isPending` is implemented by scheduling an **urgent** update that sets `isPending: true`, plus the transition updates, which also set `isPending: false` when they commit.
3. React renders urgent lanes first (`isPending: true` appears immediately), then works on the transition lanes concurrently.
4. If a component **suspends** during a transition render, React **doesn't commit a fallback for already-revealed content**. It waits (keeping the old UI) until the data is ready, or until a newly appearing Suspense boundary can show its own fallback.
5. If new urgent updates arrive, the work-in-progress transition is discarded and restarted later, with the merged state.
6. Multiple transitions may be **batched/entangled** together. A newer transition supersedes older pending ones for the same state.

#### Transitions and Suspense: "already revealed" content

```tsx
function App() {
  const [page, setPage] = useState("home");
  const [isPending, startTransition] = useTransition();
  return (
    <Suspense fallback={<FullPageSpinner />}>
      <Layout isPending={isPending}>
        {page === "home" ? <Home /> : <Reports />}  {/* Reports suspends while loading */}
      </Layout>
      <button onClick={() => startTransition(() => setPage("reports"))}>Reports</button>
    </Suspense>
  );
}
```

- **Without a transition:** clicking hides the whole layout behind `FullPageSpinner` (a jarring flash).
- **With a transition:** the home page stays visible (optionally dimmed using `isPending`) until `Reports` is ready, and then React swaps it in one commit.

Routers (React Router, Next.js) wrap navigations in transitions for exactly this reason.

#### Actions in React 19

An **Action** is an async function invoked in a transition. React provides:
- Pending state (`isPending`, `useFormStatus().pending`).
- Errors thrown inside Actions propagate to **error boundaries**.
- `useOptimistic` for instant feedback while the Action runs.
- Form integration: `<form action={fn}>` calls `fn(formData)` in a transition and resets uncontrolled fields after success.
- `useActionState(fn, initial)` queues calls **sequentially** and returns the latest result.

### How It Works Behind the Scenes

1. `startTransition` sets a module-level transition context (`ReactSharedInternals.T`) while running your callback, so every `setState` inside gets a transition lane.
2. `useTransition` updates its internal `isPending` state with high priority to `true`, and to `false` as part of the transition itself.
3. When a transition render suspends on already-revealed content, React doesn't commit the fallback. It keeps the current tree and waits for the promise to ping.
4. For async callbacks, React tracks the returned promise, keeping `isPending` true until it settles, and entangles updates belonging to the same action.

### Code Example

Tab switching with transitions, Suspense and an async save Action:

```tsx
import { Suspense, use, useState, useTransition } from "react";

// Simple promise cache (in real apps use a framework or data library)
const cache = new Map<string, Promise<string[]>>();
function fetchTab(tab: string) {
  if (!cache.has(tab)) {
    cache.set(tab, new Promise((resolve) => setTimeout(() => resolve([`${tab} item 1`, `${tab} item 2`]), 1200)));
  }
  return cache.get(tab)!;
}

function TabContent({ tab }: { tab: string }) {
  const items = use(fetchTab(tab)); // suspends until loaded
  return <ul>{items.map((item) => <li key={item}>{item}</li>)}</ul>;
}

async function saveTabPreference(tab: string) {
  await new Promise((r) => setTimeout(r, 500)); // fake network
  return { savedAt: new Date().toLocaleTimeString() };
}

export function TabbedDashboard() {
  const [tab, setTab] = useState("overview");
  const [savedAt, setSavedAt] = useState<string | null>(null);
  const [isPending, startTransition] = useTransition();

  function selectTab(next: string) {
    startTransition(async () => {
      setTab(next);                                // transition update: old tab stays visible while next loads
      const result = await saveTabPreference(next); // async Action: isPending stays true
      startTransition(() => setSavedAt(result.savedAt));
    });
  }

  return (
    <div>
      <nav aria-busy={isPending}>
        {["overview", "reports", "settings"].map((name) => (
          <button key={name} onClick={() => selectTab(name)} aria-pressed={tab === name}>
            {name}
          </button>
        ))}
        {isPending && <span role="status"> Loading…</span>}
      </nav>

      <Suspense fallback={<p>Loading tab…</p>}>
        <div style={{ opacity: isPending ? 0.6 : 1 }}>
          <TabContent tab={tab} />
        </div>
      </Suspense>

      {savedAt && <p>Preference saved at {savedAt}</p>}
    </div>
  );
}
```

### Code Explanation

- **First load:** `TabContent` suspends, so the Suspense fallback "Loading tab…" appears. Nothing was revealed yet, so a fallback is appropriate.
- **Clicking "reports":** `setTab("reports")` happens inside a transition. `TabContent` suspends for the new tab, but because the **overview content is already revealed**, React **keeps it on screen** (dimmed by `isPending`) instead of showing the fallback.
- **Async Action:** the same transition awaits `saveTabPreference`. `isPending` stays `true` until both the tab data and the save complete. The update after `await` is wrapped in `startTransition` again (a React 19 requirement for updates after `await`).
- **Rapid clicks:** if the user clicks "settings" while "reports" is still loading, the newer transition takes over, and React won't commit the intermediate "reports" state.
- The promise cache stands in for a framework or data library. Creating a new promise in every render would suspend forever.

### Visual Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant R as React
    participant UI as Screen
    participant N as Network

    U->>R: click Reports
    R->>R: urgent render: isPending = true
    R->>UI: commit (old tab dimmed, spinner)
    R->>R: transition render: tab = reports
    R->>N: TabContent suspends, fetch reports
    Note over R,UI: already revealed content stays visible, no fallback
    N-->>R: data ready
    R->>R: retry transition render
    R->>UI: commit reports tab, isPending = false
```

**Explanation:** the click immediately commits an urgent render that sets `isPending`. The transition render runs separately. When it suspends, React doesn't hide the existing UI. When the data arrives, React retries and commits the new tab atomically, clearing `isPending` in the same commit.

### Real-World Example

- **Navigation:** routers wrap navigations in transitions so the current page stays interactive while the next page's code and data load.
- **Filtering large tables:** keep the filter input urgent and update the filtered results in a transition.
- **Saving settings:** an async Action with `useOptimistic` gives instant feedback, while `isPending` disables duplicate submissions.

### Best Practices

- Use transitions for **navigations, tab switches and expensive non-urgent updates**.
- Keep **text inputs urgent**. Transition the expensive derived state, or use `useDeferredValue`.
- Show **subtle pending UI** (dimming, inline spinners) based on `isPending`.
- Combine with **Suspense** so already visible content isn't replaced by fallbacks.
- In React 19, use **Actions** (`useActionState`, `<form action>`) for mutations, and wrap post-`await` updates in `startTransition`.

### Common Mistakes

- Wrapping a controlled input's `setValue` in a transition, so typing feels laggy or skips characters.
- Expecting transitions to make slow rendering faster. They only keep the UI responsive.
- Calling `setState` after `await` without a new `startTransition` in an async transition (that update becomes urgent).
- Using `setTimeout` inside `startTransition` and expecting the timed-out updates to be transitions.
- Hiding all loading feedback, so users don't know anything is happening.

### Interview Tip

Explain the **priority model** (transition lanes, interruptible, restartable), the **`isPending` mechanism**, the **Suspense interaction** (no fallback for already-revealed content) and **React 19 async transitions/Actions** with the post-`await` caveat. Explaining when *not* to use transitions shows mature judgment.

## Key Takeaways

- Transitions mark updates as non-urgent, interruptible and restartable.
- `useTransition` provides `isPending`. `startTransition` works anywhere.
- During transitions, React keeps already-visible content instead of showing Suspense fallbacks.
- React 19 supports async transitions (Actions). Wrap post-`await` updates again.
- Don't use transitions for controlled input values.

## References

- [React – useTransition](https://react.dev/reference/react/useTransition)
- [React – startTransition](https://react.dev/reference/react/startTransition)
- [React – Suspense: Preventing already revealed content from hiding](https://react.dev/reference/react/Suspense#preventing-already-revealed-content-from-hiding)
- [React Blog – React 19: Actions](https://react.dev/blog/2024/12/05/react-19#actions)
- [React – useActionState](https://react.dev/reference/react/useActionState)
