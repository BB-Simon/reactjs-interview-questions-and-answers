# Question 15: How Does `useEffect` Work?

**Level:** Basic

**Category:** Hooks / Lifecycle

**Difficulty:** Beginner

## Question

What is `useEffect`, when does it run, what does the dependency array do, and why is the cleanup function important?

## Answer

`useEffect` lets a component **synchronize with an external system**: something outside React, such as a network connection, a browser API, a timer, a third-party widget or a subscription.

```tsx
useEffect(() => {
  // setup: runs after React has updated the DOM and the browser has (usually) painted
  return () => {
    // cleanup: runs before the effect runs again, and when the component unmounts
  };
}, [dependencies]);
```

- The effect runs **after the commit**: after React updates the DOM, not during rendering.
- The **dependency array** controls *when* the effect re-runs:
  - **No array:** after every render.
  - **`[]`:** only after the first mount (cleanup on unmount).
  - **`[a, b]`:** after mount and whenever `a` or `b` changes (compared with `Object.is`).
- The **cleanup function** undoes the setup (unsubscribe, clear the timer, abort the request). React calls it **before re-running** the effect with new dependencies and **when the component unmounts**.

In development with `<StrictMode>`, React runs **setup → cleanup → setup** once on mount to check that your cleanup works correctly.

### Detailed Explanation

#### Why effects exist

Rendering must be **pure**: React may call your component many times, and rendering must not cause side effects. But real apps need side effects: connecting to a chat server, setting `document.title`, subscribing to window resize. `useEffect` gives these a safe place to run **after** rendering is complete.

#### The mental model: synchronization, not lifecycle

Don't think "run this on mount." Think: **"keep this external system in sync with these values."**

```tsx
useEffect(() => {
  const connection = createConnection(serverUrl, roomId);
  connection.connect();
  return () => connection.disconnect();
}, [serverUrl, roomId]);
```

This reads as: *"While this component is displayed, stay connected to `roomId` on `serverUrl`. If either changes, disconnect from the old room and connect to the new one."*

#### Timeline of an effect

1. **Mount:** render → commit DOM → browser paints → **setup runs**.
2. **Update with changed dependency:** render → commit → **cleanup (with old values)** → **setup (with new values)**.
3. **Update with unchanged dependencies:** render → commit → effect skipped.
4. **Unmount:** **cleanup runs**.

#### Dependencies must include every reactive value used inside

Reactive values are props, state and anything computed from them in the component body. The `eslint-plugin-react-hooks` lint rule checks this. Lying about dependencies (leaving some out) causes **stale values** and bugs.

#### You might not need an effect

Many beginners overuse `useEffect`. You **don't** need it for:

| Situation | Better approach |
|---|---|
| Computing a value from props or state | Calculate it during render |
| Expensive calculation | `useMemo` (or the React Compiler) |
| Responding to a user event (submit, click) | Do it in the **event handler** |
| Resetting state when a prop changes | Give the component a `key` |
| Fetching data in a framework | Framework loaders, Server Components or a data library |

```tsx
// ❌ Unnecessary effect plus extra state
const [fullName, setFullName] = useState("");
useEffect(() => {
  setFullName(firstName + " " + lastName);
}, [firstName, lastName]);

// ✅ Derive during render
const fullName = firstName + " " + lastName;
```

### How It Works Behind the Scenes

1. During render, `useEffect` only **records** the effect and its dependencies on the fiber. Nothing runs yet.
2. After React commits DOM changes (and usually after the browser paints), it runs the effects whose dependencies changed (compared with `Object.is`).
3. Before re-running an effect, React runs the previous cleanup. On unmount, it runs the final cleanup.
4. In development Strict Mode, React runs setup → cleanup → setup once on mount to verify cleanups are correct.

### Code Example

Track the window width and update the page title:

```tsx
import { useEffect, useState } from "react";

export function WindowInfo({ pageName }: { pageName: string }) {
  const [width, setWidth] = useState(() => window.innerWidth);

  // Effect 1: subscribe to a browser event
  useEffect(() => {
    function handleResize() {
      setWidth(window.innerWidth);
    }
    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []); // no reactive values used → subscribe once

  // Effect 2: sync the document title with a prop
  useEffect(() => {
    document.title = `${pageName} | My App`;
  }, [pageName]); // re-run when pageName changes

  return (
    <p>
      {pageName}: the window is {width}px wide.
    </p>
  );
}
```

### Code Explanation

- **Effect 1** adds a `resize` listener after the first render. The cleanup removes it. Without cleanup, every mount (including Strict Mode's extra development mount) would add **another** listener, leaking memory and calling `setWidth` on an unmounted component.
- **`[]`** is correct because the effect uses no props or state. `setWidth` is a stable function and does not need to be listed.
- **Effect 2** keeps `document.title` in sync with the `pageName` prop. It runs after mount and again only when `pageName` changes.
- **Rendering stays pure:** the component body only reads state and returns JSX. All side effects are inside effects.

**Expected behavior:** the text updates as you resize the window, and the browser tab title shows the page name.

### Visual Diagram

```mermaid
sequenceDiagram
    participant R as React
    participant C as Component
    participant D as DOM / Browser
    participant E as Effect

    Note over R,E: Mount
    R->>C: render (call function)
    R->>D: commit DOM changes
    D->>D: browser paints
    R->>E: run setup (subscribe)

    Note over R,E: Update (dependency changed)
    R->>C: render with new props/state
    R->>D: commit DOM changes
    R->>E: run cleanup (old values)
    R->>E: run setup (new values)

    Note over R,E: Unmount
    R->>D: remove DOM nodes
    R->>E: run cleanup
```

**Explanation:** effects never run during rendering. On mount, setup runs after the DOM is committed (and usually after paint). When dependencies change, React cleans up the **previous** effect (with its old values) and then runs the new setup. On unmount, React runs the final cleanup. This setup/cleanup pairing is what keeps external systems in sync without leaks.

### Real-World Example

- Connecting to a **WebSocket** for live notifications, and disconnecting on unmount.
- Integrating a **non-React library** (a map, a chart, a video player) with a DOM node from a ref.
- **Analytics:** logging a page view when a page component is shown.
- **Fetching data** in a client-only app (with cleanup to ignore stale responses). In production apps, prefer a data-fetching library or framework features.

### Best Practices

- Use effects only to sync with **external systems**.
- Always return a cleanup function when your setup creates something that must be undone.
- Include all reactive dependencies. Trust the ESLint rule.
- Split unrelated logic into **separate effects**.
- Prefer event handlers for logic caused by a specific user action.

### Common Mistakes

- **Infinite loops:** setting state in an effect that depends on that same state, or depending on an object or function that is recreated every render.
- **Missing dependencies**, which leads to stale data.
- **Missing cleanup**, which leads to duplicate listeners, memory leaks or race conditions.
- Making the effect callback `async` directly (`useEffect(async () => ...)`). An async function returns a promise, not a cleanup function. Define an async function inside and call it.
- Being surprised by the double run in development and "fixing" it by removing `<StrictMode>` instead of adding proper cleanup.

### Interview Tip

Use the phrase **"synchronizing with an external system."** Explain the **timing** (after commit), the **three dependency forms**, **cleanup semantics** and the **Strict Mode double invocation** in development. Mentioning "You Might Not Need an Effect" shows that you know modern React guidance.

## Key Takeaways

- `useEffect` runs side effects after React commits to the DOM.
- The dependency array decides when the effect re-runs.
- Cleanup runs before the next effect and on unmount.
- Strict Mode runs setup → cleanup → setup in development to reveal missing cleanup.
- Don't use effects for derived data or event-driven logic.

## References

- [React – useEffect](https://react.dev/reference/react/useEffect)
- [React – Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [React – You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [React – Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects)
