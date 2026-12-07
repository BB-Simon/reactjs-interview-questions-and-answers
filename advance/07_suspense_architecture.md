# Question 07: Explain the Architecture of Suspense

**Level:** Advanced

**Category:** Suspense / React Internals

**Difficulty:** Senior

## Question

How does Suspense work internally: what happens when a component suspends, how React finds boundaries, retries and "pings," how fallbacks are throttled, how Suspense works on the server and during hydration, and how you design Suspense boundaries for a large application?

## Answer

Suspense is a **coordination mechanism for asynchronous dependencies during rendering**. Internally:

1. A component **suspends** by **throwing a thenable** (a promise-like object). Today this happens through `use(promise)`, `lazy()` or Suspense-enabled libraries. Application code never throws promises directly.
2. React catches it in the work loop (`throwException`), walks **up** the fiber tree to the **nearest `SuspenseComponent` fiber**, and marks it as needing to show its **fallback** (`DidCapture`).
3. React **attaches listeners** to the thenable:
   - A **ping** listener on the root: if the promise resolves while React is still working on the same render, React can restart that render.
   - A **retry** listener on the boundary: when it resolves after the fallback has committed, React schedules a **retry lane** render for that boundary.
4. React renders the boundary's **fallback** in place of its children. Children that already mounted inside the boundary are **hidden** (kept in the tree, so their state is preserved) rather than unmounted.
5. When the thenable resolves, the retry renders the children again. If they are ready, React swaps the fallback for content.

Additional behaviors:
- **Transitions** prevent fallbacks for **already-revealed** boundaries (React keeps the old UI).
- **Fallback throttling:** React briefly batches reveals (about 300 ms) so that nested boundaries don't "pop in" one by one too quickly.
- **React 19 sibling pre-warming:** when a component suspends, React **commits the fallback immediately**, then "pre-warms" (renders) the suspended siblings to start their requests, instead of rendering every sibling before showing the fallback.
- **On the server**, boundaries become **streaming chunks**: the shell is sent with fallbacks, and the content streams in later with inline scripts that swap it in.
- **During hydration**, boundaries are **independent hydration units**. React can hydrate them in any order and **prioritizes** the ones the user interacts with (**selective hydration**).

### Detailed Explanation

#### The thenable protocol and `use`

`use(promise)` checks the promise's status (React tracks `status` / `value` / `reason` on the thenable):
- `fulfilled` → returns the value synchronously.
- `rejected` → throws the reason (caught by error boundaries).
- `pending` → suspends (throws a special exception that React's work loop handles).

Because React may **replay** the component when the promise resolves, the promise must be **stable** across renders (cached), or the component suspends forever.

#### Boundary state machine (client)

```text
Primary (content)  ── child suspends ──▶  Fallback (showing fallback, children hidden or not yet mounted)
     ▲                                          │
     └──────────── retry render succeeds ◀──────┘
```

- **First mount suspends:** the children are discarded (never mounted). The fallback commits. The retry later mounts them fresh.
- **Update suspends without a transition:** the already-visible children are **hidden** (`display: none` via Offscreen), so their state survives, and the fallback shows.
- **Update suspends inside a transition:** React doesn't commit anything for that boundary. The old content stays, and the transition waits.

#### Nested boundaries and reveal order

- The **nearest** boundary catches the suspension, so nested boundaries give finer control.
- Siblings in **one** boundary reveal **together**.
- Use multiple boundaries for **progressive** reveal, and fewer for **coordinated** reveal.
- React throttles reveals of nested boundaries to reduce layout thrash and "popcorn" UIs.

#### Server: streaming with Suspense

With `renderToPipeableStream` (Node) or `renderToReadableStream` (Web Streams):
1. React renders the tree. When it hits a suspended boundary, it emits the **fallback HTML** with a placeholder marker.
2. The **shell** (everything outside suspended boundaries) is sent as soon as possible (`onShellReady`).
3. When a boundary's data resolves, React streams the **content HTML** in a hidden `<div>` plus a tiny inline `<script>` that moves it into place.
4. The client can start **hydrating** the shell before all content arrives.

#### Hydration with Suspense (selective hydration)

- Each boundary hydrates **independently**.
- If the user clicks inside a not-yet-hydrated boundary, React **raises its priority**, hydrates it first, and then replays the event (for supported discrete events).
- A boundary whose code (`lazy`) or data isn't ready stays as server HTML until it can hydrate.

#### Designing boundaries in a large app

| Boundary placement | Effect |
|---|---|
| Around the **route content**, below the shell (header and nav stay) | Navigation keeps the app frame stable |
| Around **independent widgets** (charts, feeds, recommendations) | Slow widgets don't block others |
| Around **below-the-fold** content | Faster first meaningful paint and earlier streaming of the shell |
| **Not** around tiny pieces | Avoid popcorn UI and excess spinners |
| Paired with **error boundaries** | Rejected promises show contextual errors |
| `key` on the boundary for **identity changes** | Show the fallback instead of stale content when the entity changes |

### How It Works Behind the Scenes

1. `use(thenable)` tracks the thenable's status. If it is pending, React throws a special `SuspenseException` to unwind the stack.
2. `throwException` finds the nearest `SuspenseComponent` fiber, marks it `ShouldCapture`, and attaches ping (root) and retry (boundary) listeners to the thenable.
3. The boundary re-renders in fallback mode. Its primary children are wrapped in an `Offscreen` fiber set to hidden, which preserves their state while hidden.
4. When the thenable resolves, the retry listener schedules a retry lane render of the boundary, which tries the primary children again.

### Code Example

An instrumented example showing suspend, hide and retry semantics, plus nested boundaries:

```tsx
import { Suspense, use, useEffect, useState, useTransition } from "react";

// Minimal stable promise cache keyed by id
const cache = new Map<string, Promise<string>>();
function loadDetails(id: string, delayMs: number) {
  const key = `${id}:${delayMs}`;
  if (!cache.has(key)) {
    cache.set(key, new Promise((resolve) => setTimeout(() => resolve(`Details for ${id}`), delayMs)));
  }
  return cache.get(key)!;
}

function Details({ id }: { id: string }) {
  const text = use(loadDetails(id, 1500)); // suspends while pending
  return <p>{text}</p>;
}

function Comments({ id }: { id: string }) {
  const text = use(loadDetails(`${id}-comments`, 3000));
  return <p>{text}</p>;
}

function MountLogger({ name }: { name: string }) {
  const [count, setCount] = useState(0);
  useEffect(() => {
    console.log(`${name} effect mounted`);
    return () => console.log(`${name} effect cleaned up (hidden or unmounted)`);
  }, [name]);
  return <button onClick={() => setCount((c) => c + 1)}>{name} clicks: {count}</button>;
}

export function SuspenseDemo() {
  const [id, setId] = useState("a");
  const [isPending, startTransition] = useTransition();

  return (
    <div>
      <button onClick={() => setId((v) => (v === "a" ? "b" : "a"))}>Switch (no transition)</button>
      <button onClick={() => startTransition(() => setId((v) => (v === "a" ? "b" : "a")))}>
        Switch (transition) {isPending && "…"}
      </button>

      <Suspense fallback={<p>Loading details…</p>}>
        <MountLogger name="Counter" />
        <Details id={id} />
        <Suspense fallback={<p>Loading comments…</p>}>
          <Comments id={id} />
        </Suspense>
      </Suspense>
    </div>
  );
}
```

### Code Explanation

- **Initial mount:** `Details` suspends, so the outer fallback "Loading details…" commits. `MountLogger` didn't mount yet (the first mount was discarded). After 1.5 s, the retry mounts `MountLogger` and `Details`, and the inner boundary shows "Loading comments…" until 3 s.
- **Click the counter a few times**, then **"Switch (no transition)"**: `Details` suspends for the new id. The outer boundary shows its fallback, and the already-mounted `MountLogger` is **hidden, not unmounted**. Its **effects are cleaned up** while hidden (the log appears), but its **state (click count) is preserved**. When the data arrives, the content reappears with the same count, and the effects run again.
- **"Switch (transition)"**: React **keeps the current content visible** and shows `isPending`. There is no fallback, because the boundary was already revealed.
- The **nested** comments boundary lets details appear without waiting for comments.

### Visual Diagram

```mermaid
flowchart TD
    Render["Render child component"] --> Use{"use(thenable) status?"}
    Use -->|"fulfilled"| Value["Return value, continue rendering"]
    Use -->|"rejected"| Err["Throw error: nearest ErrorBoundary"]
    Use -->|"pending"| Throw["Suspend: throw thenable"]
    Throw --> Find["Walk up to nearest Suspense fiber"]
    Find --> Trans{"Inside a transition and<br/>boundary already revealed?"}
    Trans -->|"Yes"| Keep["Do not commit fallback<br/>keep old UI, wait"]
    Trans -->|"No"| FB["Commit fallback<br/>hide existing children (state kept)<br/>or discard first-mount work"]
    FB --> Listen["Attach ping and retry listeners"]
    Keep --> Listen
    Listen --> Resolve["Thenable resolves"]
    Resolve --> Retry["Schedule retry lane render"]
    Retry --> Render
```

**Explanation:** suspending throws a thenable that React catches and routes to the nearest Suspense boundary. Depending on whether the update is a transition and whether content was already visible, React either keeps the old UI or commits the fallback (hiding existing children with their state preserved). Listeners on the thenable trigger a retry render when it resolves, and the cycle continues until the subtree renders without suspending.

### Real-World Example

An e-commerce product page streams from the server: the **shell** (header, product title, price) is sent immediately. **Reviews** and **recommendations** are in separate boundaries and stream in later. On the client, the "Add to cart" button's boundary is hydrated first when the user clicks it (selective hydration). Navigating to another product uses a transition, so the current product stays visible until the next one is ready. The boundary uses `key={productId}` for parts where stale content would be misleading.

### Best Practices

- Use Suspense **only with Suspense-enabled sources** (frameworks, data libraries, `lazy`, cached promises with `use`).
- Design boundaries around **user-meaningful sections**, and avoid both one giant boundary and hundreds of tiny ones.
- Always pair with **error boundaries**.
- Use **transitions** for navigations. Use **`key`** on boundaries when the content identity changes.
- On the server, put slow, non-critical content inside boundaries so the **shell streams early**.

### Common Mistakes

- Creating promises during render without caching, which suspends forever.
- Expecting Suspense to work with `useEffect` fetching.
- Relying on effects that keep running while content is hidden. Effects are cleaned up while a subtree is hidden by Suspense.
- Wrapping the entire app in one boundary, which causes full-page spinners on every navigation.
- Ignoring the difference between first-mount suspension (state discarded) and update suspension (state preserved).

### Interview Tip

Walk through the **throw-thenable → nearest boundary → fallback/hide → ping/retry** cycle, explain the **transition interaction**, and extend it to **streaming SSR** and **selective hydration**. Mentioning **React 19's sibling pre-warming** and **fallback throttling** shows deep, current knowledge.

## Key Takeaways

- Suspending means throwing a thenable that the nearest Suspense boundary handles.
- React shows fallbacks, hides already-mounted children (keeping their state) and retries on resolution.
- Transitions keep already-revealed content instead of showing fallbacks.
- On the server, boundaries define streaming chunks. On the client, they are independent hydration units.
- Design boundaries around meaningful UI sections, with error boundaries and stable promises.

## References

- [React – Suspense](https://react.dev/reference/react/Suspense)
- [React – use](https://react.dev/reference/react/use)
- [React – renderToPipeableStream](https://react.dev/reference/react-dom/server/renderToPipeableStream)
- [React – hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot)
- [React Working Group – New Suspense SSR Architecture in React 18](https://github.com/reactwg/react-18/discussions/37)
- [React Blog – React 19: Improvements to Suspense (pre-warming)](https://react.dev/blog/2024/04/25/react-19-upgrade-guide#improvements-to-suspense)
