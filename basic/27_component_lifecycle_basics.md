# Question 27: What Is the React Component Lifecycle?

**Level:** Basic

**Category:** Lifecycle

**Difficulty:** Beginner

## Question

What are the phases of a React component's lifecycle (mounting, updating, unmounting)? How do class lifecycle methods map to function components and Hooks?

## Answer

Every component instance goes through three main phases:

1. **Mounting:** the component is created and its DOM is inserted into the page for the first time.
2. **Updating:** the component re-renders because its **state**, **props** or a **context** it reads changed, or because its parent re-rendered.
3. **Unmounting:** the component is removed from the tree, and its state and DOM are destroyed.

In **class components**, you hook into these phases with lifecycle methods (`componentDidMount`, `componentDidUpdate`, `componentWillUnmount`). In **function components**, there are no lifecycle methods. You **render** on every update, and you use **effects** (`useEffect`, `useLayoutEffect`) to synchronize with external systems. React runs an effect's setup after commit and its cleanup before the next run or on unmount.

The modern mental model: **think about synchronization, not lifecycle moments.** An effect describes how to start and stop syncing with something, based on its dependencies.

### Detailed Explanation

#### Mounting

1. React calls the component function (render).
2. React creates DOM nodes and inserts them (commit).
3. Refs are attached.
4. `useLayoutEffect` runs (before the browser paints).
5. The browser paints.
6. `useEffect` runs.

#### Updating

Triggers:
- `setState` in this component.
- New props (the parent re-rendered).
- A context value it reads changed.

Steps:
1. React calls the component function again.
2. React compares the new output with the previous one and commits only the changes.
3. For each effect whose **dependencies changed**: the **cleanup** of the previous run, then the new **setup**.

#### Unmounting

Happens when a parent stops rendering the component (conditional rendering), when its key changes, or when its route changes.
1. React runs **all effect cleanups**.
2. React detaches refs and removes the DOM nodes.
3. State is discarded. If the component appears again, it starts fresh.

#### Class to Hooks mapping

| Class component | Function component |
|---|---|
| `constructor` | `useState` / `useReducer` initial values |
| `render` | The function body |
| `componentDidMount` | `useEffect(setup, [])` |
| `componentDidUpdate(prevProps)` | `useEffect(setup, [deps])` |
| `componentWillUnmount` | The cleanup returned from `useEffect` |
| `shouldComponentUpdate` | `memo()` |
| `getDerivedStateFromProps` | Calculate during render, or store previous props in state (rare) |
| `getSnapshotBeforeUpdate` | No direct Hook (use `useLayoutEffect` for most cases) |
| `componentDidCatch` / `getDerivedStateFromError` | No Hook. Use an error boundary class or `react-error-boundary`. |

**Important nuance:** `useEffect(fn, [])` is not *exactly* `componentDidMount`. Effects run **after paint**, and in development `<StrictMode>` they run **setup → cleanup → setup** to make sure your cleanup is correct. Thinking of effects as "sync with X while mounted" avoids most bugs.

#### Strict Mode in development

React intentionally:
- Calls component functions **twice** to detect impure rendering.
- Runs effects **setup → cleanup → setup** on mount to detect missing cleanup.

This only happens in development. If your app breaks because of it, your cleanup logic has a bug.

### How It Works Behind the Scenes

1. **Mount:** React calls the component, creates DOM nodes, commits them, then runs layout effects and (after paint) passive effects.
2. **Update:** a state or prop change triggers a re-render. React diffs the output, commits DOM changes, then runs cleanups and effects whose dependencies changed.
3. **Unmount:** React removes the DOM nodes and runs all effect cleanups.
4. In function components, effects express these phases as "synchronize with X" rather than as separate lifecycle methods.

### Code Example

A component that logs its lifecycle, so you can watch the order:

```tsx
import { useEffect, useLayoutEffect, useState } from "react";

function LifecycleDemo({ label }: { label: string }) {
  console.log(`render: ${label}`);

  useLayoutEffect(() => {
    console.log(`layout effect setup: ${label}`);
    return () => console.log(`layout effect cleanup: ${label}`);
  }, [label]);

  useEffect(() => {
    console.log(`effect setup: ${label}`);
    return () => console.log(`effect cleanup: ${label}`);
  }, [label]);

  return <p>Label: {label}</p>;
}

export function App() {
  const [show, setShow] = useState(true);
  const [label, setLabel] = useState("A");

  return (
    <div>
      <button onClick={() => setShow((s) => !s)}>{show ? "Unmount" : "Mount"}</button>
      <button onClick={() => setLabel((l) => (l === "A" ? "B" : "A"))}>Change label</button>
      {show && <LifecycleDemo label={label} />}
    </div>
  );
}
```

### Code Explanation

**On first mount (production):**

```text
render: A
layout effect setup: A
effect setup: A
```

**On first mount (development with StrictMode):** the render log may appear twice, and then you see setup → cleanup → setup for both effects. React simulates an unmount and remount to check your cleanups.

**After clicking "Change label" (A → B):**

```text
render: B
layout effect cleanup: A
layout effect setup: B
effect cleanup: A
effect setup: B
```

The cleanups run with the **old** values (A) before the setups with the **new** values (B).

**After clicking "Unmount":**

```text
layout effect cleanup: B
effect cleanup: B
```

### Visual Diagram

```mermaid
flowchart TD
    subgraph Mount["Mounting"]
        M1["Render (call function)"] --> M2["Commit: create and insert DOM"]
        M2 --> M3["useLayoutEffect setup"]
        M3 --> M4["Browser paints"]
        M4 --> M5["useEffect setup"]
    end
    subgraph Update["Updating (state / props / context changed)"]
        U1["Render again"] --> U2["Commit: apply DOM changes"]
        U2 --> U3["Layout effect cleanup then setup<br/>(only if deps changed)"]
        U3 --> U4["Browser paints"]
        U4 --> U5["Effect cleanup then setup<br/>(only if deps changed)"]
    end
    subgraph Unmount["Unmounting"]
        X1["Run all effect cleanups"] --> X2["Remove DOM nodes, discard state"]
    end
    Mount --> Update
    Update --> Update
    Update --> Unmount
    Mount --> Unmount
```

**Explanation:** a function component's lifecycle is a series of **renders and commits**. After each commit, React runs layout effects synchronously (before paint) and passive effects (`useEffect`) after paint, but only for effects whose dependencies changed, and always cleaning up the previous run first. On unmount, every cleanup runs and the component's state is gone.

### Real-World Example

- **Mount:** start a WebSocket subscription, focus an input, initialize a chart library.
- **Update:** re-fetch data when `userId` changes, update a map when the coordinates change.
- **Unmount:** close the WebSocket, destroy the chart instance, remove event listeners, abort pending requests.

### Best Practices

- Think "sync with external system X based on dependencies," not "run on mount."
- Always clean up subscriptions, timers and listeners.
- Keep render pure. Don't run side effects in the component body.
- Prefer `useEffect`. Use `useLayoutEffect` only to measure or change layout before paint.
- Keep `<StrictMode>` enabled to catch lifecycle bugs early.

### Common Mistakes

- Using `useEffect(fn, [])` and ignoring dependencies, which leads to stale data.
- Assuming effects run before the browser paints (only layout effects do).
- Removing Strict Mode to "fix" double effect runs instead of fixing cleanup.
- Forgetting that a component **unmounts** when its key changes or when conditional rendering hides it, which loses its state.

### Interview Tip

Describe the **three phases**, map class methods to Hooks, and then add the nuance: effects are about **synchronization**, cleanups run **before re-running and on unmount**, and **Strict Mode** double-runs effects in development. This shows modern understanding rather than memorized method names.

## Key Takeaways

- Components mount, update (re-render) and unmount.
- Function components use effects to sync with external systems after commit.
- Effect cleanup runs before the next setup and on unmount.
- Layout effects run before paint, regular effects after paint.
- Strict Mode intentionally double-invokes renders and effects in development.

## References

- [React – Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects)
- [React – Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [React – Component (class lifecycle methods)](https://react.dev/reference/react/Component)
- [React – StrictMode](https://react.dev/reference/react/StrictMode)
- [React – useLayoutEffect](https://react.dev/reference/react/useLayoutEffect)
