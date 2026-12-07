# Question 01: How Does React Rendering Work?

**Level:** Intermediate

**Category:** Rendering / React Internals

**Difficulty:** Intermediate

## Question

Walk through what happens from the moment a state update is triggered until the user sees the change on screen. What do "trigger," "render" and "commit" mean, and why is re-rendering not the same thing as updating the DOM?

## Answer

React updates the screen in **three steps**:

1. **Trigger:** something tells React a render is needed. That is either the **initial render** (`root.render(<App />)`) or a **state update** (`setState`, `dispatch`, a context change through a provider's state, or an external store update through `useSyncExternalStore`).
2. **Render:** React **calls your component functions** to find out what the UI should look like. It starts from the component whose state changed and **recursively renders its children** (unless they can be skipped). It compares the new output with the previous output (**reconciliation**) and calculates the minimal set of changes. This phase is **pure computation**: nothing touches the DOM.
3. **Commit:** React **applies the changes to the DOM** in one go, attaches refs and runs layout effects. Then the browser **paints**, and after that React runs passive effects (`useEffect`).

**Rendering means calling components. It does not mean changing the DOM.** A component can re-render and produce exactly the same output. In that case React makes **no DOM changes** at all. DOM updates only happen in the commit phase, for the parts that actually differ.

### Detailed Explanation

#### Step 1: Trigger

```tsx
// Initial trigger
const root = createRoot(document.getElementById("root")!);
root.render(<App />);

// Later triggers
setCount(count + 1);
dispatch({ type: "added" });
```

A setter call **does not render immediately**. It enqueues an update on the component's Fiber and asks the scheduler to process it. Updates that happen close together are **batched**.

#### Step 2: Render (the "render phase")

- On the initial render, React calls the **root component**.
- On re-renders, React calls the component **whose state changed**. Every component it returns is rendered too, **recursively**, by default. (A parent re-render re-renders its children, regardless of whether their props changed.)
- Exceptions: React can **bail out** and skip a subtree when:
  - The component is wrapped in `memo` and its props are shallowly equal.
  - The element objects are **identical** to last time (for example, `children` passed from above).
  - The new state equals the old state (`Object.is`). React may still call the component once before bailing out.
- The output of rendering is a new tree of React elements. React **diffs** it against the current Fiber tree and marks Fibers with **effects** (insert, update, delete).
- Rendering must be **pure**. In concurrent rendering, React may **pause, restart or throw away** render work, so side effects during render can run more than once or with no visible result.

#### Step 3: Commit (the "commit phase")

1. **Before mutation:** read DOM snapshots (`getSnapshotBeforeUpdate`).
2. **Mutation:** insert, update and remove DOM nodes, and update text and attributes.
3. React swaps the "current" tree pointer, so the work-in-progress tree becomes current.
4. **Layout:** attach refs, then run `useLayoutEffect` (synchronously, before paint), `componentDidMount` and `componentDidUpdate`.
5. The browser recalculates styles and layout, then **paints**.
6. **Passive effects:** `useEffect` callbacks run after paint (usually asynchronously).

The commit phase is **synchronous and cannot be interrupted**, so the user never sees a half-updated UI.

#### Re-render ≠ DOM update

```tsx
function Parent() {
  const [count, setCount] = useState(0);
  return (
    <>
      <button onClick={() => setCount(count + 1)}>{count}</button>
      <StaticLabel />
    </>
  );
}

function StaticLabel() {
  console.log("StaticLabel rendered");
  return <p>I never change</p>;
}
```

Every click re-renders `Parent` **and** `StaticLabel` (the log prints each time). But `StaticLabel`'s output is identical, so React makes **no DOM change** for the `<p>`. Only the button text node is updated.

### How It Works Behind the Scenes

1. **Trigger:** the initial `root.render()` or a state update schedules work on the root with a priority (lane).
2. **Render phase:** React walks the fiber tree from the root, skipping subtrees with no pending work, and calls components that need to update to get new elements.
3. **Reconcile:** for each component's output, React diffs children against existing fibers and marks effects (placement, update, deletion).
4. **Commit phase:** React applies all DOM mutations synchronously, swaps the current tree, runs layout effects, then schedules passive effects (`useEffect`).

### Code Example

Observe render vs commit with logs:

```tsx
import { useEffect, useLayoutEffect, useState } from "react";

function Child({ value }: { value: number }) {
  console.log("render: Child", value);
  useLayoutEffect(() => console.log("layout effect: Child"));
  useEffect(() => console.log("effect: Child"));
  return <span>{value % 2 === 0 ? "even" : "odd"}</span>;
}

export function Parent() {
  const [count, setCount] = useState(0);
  console.log("render: Parent", count);

  useLayoutEffect(() => console.log("layout effect: Parent"));
  useEffect(() => console.log("effect: Parent"));

  return (
    <div>
      <button onClick={() => setCount((c) => c + 2)}>Add 2</button>
      <Child value={count} />
    </div>
  );
}
```

### Code Explanation

After clicking "Add 2" (in production, without Strict Mode's double logging):

```text
render: Parent 2
render: Child 2
layout effect: Child
layout effect: Parent
effect: Child
effect: Parent
```

- **Render phase:** React calls `Parent`, then `Child`, parents before children.
- **Commit phase:** the button text changes from `0` to `2`. `Child` returns `<span>even</span>` again (`0` and `2` are both even), so **the span's DOM is not touched**, even though `Child` re-rendered.
- **Effects run children first**, then parents (bottom-up), because a parent's effect may depend on its children's DOM being ready.
- Layout effects run **before paint**. Passive effects run **after paint**.

### Visual Diagram

```mermaid
flowchart LR
    T["1. Trigger<br/>setState / root.render"] --> Q["Update queued<br/>scheduler picks priority"]
    Q --> R["2. Render phase<br/>call components, diff with current tree<br/>(pure, can be interrupted)"]
    R --> C["3. Commit phase<br/>apply DOM mutations, attach refs,<br/>run layout effects (synchronous)"]
    C --> P["Browser layout and paint"]
    P --> E["Passive effects<br/>useEffect callbacks"]
    E -. "may trigger new updates" .-> T
```

**Explanation:** a trigger queues an update. The render phase computes what changed without touching the DOM. The commit phase applies all changes at once. The browser then paints, and finally `useEffect` callbacks run. Effects may schedule new updates, which starts the cycle again. Only the commit phase touches the DOM.

### Real-World Example

When a user types into a search box in a product list:
- **Trigger:** `setQuery("sh")`.
- **Render:** `SearchPage` re-renders, then `ResultsList` re-renders with filtered products, and each `ProductCard` re-renders.
- **Commit:** only the input's value, the list items that appeared or disappeared, and the result count change in the DOM.

If rendering 500 product cards is slow, the *render* phase is the bottleneck, not the DOM. That is why tools like `memo`, `useDeferredValue` and the React Compiler focus on skipping or deprioritizing render work.

### Best Practices

- Keep rendering pure and cheap. Move side effects into handlers or effects.
- Understand that "my component rendered" doesn't mean "the DOM changed."
- Profile with React DevTools ("Highlight updates when components render" and the Profiler) before optimizing.
- Push state down, or pass `children`, so fewer components re-render when state changes.

### Common Mistakes

- Thinking `setState` immediately changes the variable or the DOM.
- Assuming a child only re-renders when its props change. By default, it re-renders whenever its parent does.
- Running side effects during render (API calls, subscriptions, mutating refs that the UI reads).
- Optimizing DOM operations when the real cost is the render work.

### Interview Tip

Use the official vocabulary: **trigger → render → commit**. Clearly state that **render = calling components** and **commit = touching the DOM**, that render may be **interrupted** in concurrent mode while commit is **synchronous**, and that re-rendering does not imply DOM updates. This is one of the most important mental models for intermediate and senior roles.

## Key Takeaways

- React updates the UI in three steps: trigger, render, commit.
- Render calls components and diffs the results. It is pure and can be interrupted.
- Commit applies DOM changes synchronously, then layout effects run, the browser paints and passive effects run.
- A parent re-render re-renders its children by default.
- Re-rendering does not mean DOM updates. Only differences are committed.

## References

- [React – Render and Commit](https://react.dev/learn/render-and-commit)
- [React – Keeping Components Pure](https://react.dev/learn/keeping-components-pure)
- [React – memo](https://react.dev/reference/react/memo)
- [React – useLayoutEffect](https://react.dev/reference/react/useLayoutEffect)
