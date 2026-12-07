# Question 03: What Is Reconciliation in React?

**Level:** Intermediate

**Category:** Reconciliation / React Internals

**Difficulty:** Intermediate

## Question

What is reconciliation? What assumptions does React's diffing algorithm make, and how do element type, position and keys determine whether component state is preserved or reset?

## Answer

**Reconciliation** is the process React uses to **compare the new element tree with the previous one** and decide what needs to change. A general tree-diff algorithm is O(n³), which is far too slow for UIs. React uses an **O(n) heuristic** based on two assumptions:

1. **Elements of different types produce different trees.** If the type at a position changes (`<div>` → `<span>`, or `<Counter>` → `<Profile>`), React **destroys** the old subtree (unmounting components and losing their state) and **builds a new one**.
2. **Keys identify children across renders.** In lists, the developer provides a `key` so React can match children even if they move.

The practical rule for **state preservation**:

> React keeps a component's state as long as **the same component type is rendered at the same position** in the tree (with the same key). If the type, position or key changes, the state is reset.

### Detailed Explanation

#### Rule 1: Different types → rebuild

```tsx
// Before
<div><Counter /></div>
// After
<section><Counter /></section>
```

The root type changed from `div` to `section`, so React unmounts the old `div` **and everything inside it**, including `Counter` and its state, then mounts a new `section` and a new `Counter` with fresh state.

#### Rule 2: Same DOM type → update attributes

```tsx
<div className="before" title="x" />
<div className="after" title="x" />
```

React keeps the same DOM node and updates only `className`. For `style`, it updates only the changed style properties.

#### Rule 3: Same component type → keep the instance, update props

```tsx
<Counter label="A" />  →  <Counter label="B" />
```

React keeps the **same component instance** (the same Fiber and state) and re-renders it with the new props.

#### Rule 4: Children are compared by position, unless they have keys

Without keys, React compares children **one by one by index**:

```tsx
// Before          // After (inserted at the start)
<ul>               <ul>
  <li>Duke</li>      <li>Connecticut</li>
  <li>Villanova</li> <li>Duke</li>
</ul>                <li>Villanova</li>
                   </ul>
```

Without keys, React thinks item 0 changed from Duke to Connecticut, item 1 changed from Villanova to Duke, and item 2 is new. It updates **every** item. With keys, React sees that `connecticut` is new and the others just moved, so it inserts one node.

#### Position means "position in the tree returned by render"

This is a very common interview trap:

```tsx
function App({ isFancy }: { isFancy: boolean }) {
  return (
    <div>
      {isFancy ? <Counter isFancy /> : <Counter />}
    </div>
  );
}
```

Both branches render `<Counter>` at the **same position** (first child of `div`). React sees the same type at the same place, so **the state is preserved** when `isFancy` toggles.

```tsx
function App({ isPaused }: { isPaused: boolean }) {
  return <div>{isPaused ? <p>See you later!</p> : <Counter />}</div>;
}
```

Different types at the same position, so `Counter` is unmounted and its state is lost when paused.

#### Forcing a reset with `key`

```tsx
{isPlayerA ? <Counter key="Taylor" person="Taylor" /> : <Counter key="Sarah" person="Sarah" />}
```

The same type at the same position, but **different keys**, so React treats them as different components and resets the state when switching.

#### Never define components inside components

```tsx
function Parent() {
  function Child() { /* ... */ }  // ❌ a new function (new type) on every render
  return <Child />;
}
```

On each render of `Parent`, `Child` is a **new function**, so a **different type**. React unmounts and remounts it every time. The DOM is recreated, focus is lost and state is reset.

### How It Works Behind the Scenes

1. React compares the new element with the existing fiber at the same position: same type → update props and recurse into children; different type → destroy and recreate the subtree.
2. For lists, children are matched by `key` (or index if no key).
3. Matched fibers are cloned into a work-in-progress tree with new props; unmatched ones are marked for deletion or placement.
4. These heuristics make the diff O(n) instead of the O(n³) cost of a general tree comparison.

### Code Example

```tsx
import { useState } from "react";

function Counter({ label }: { label: string }) {
  const [count, setCount] = useState(0);
  return (
    <div>
      <strong>{label}</strong>: {count}{" "}
      <button onClick={() => setCount((c) => c + 1)}>+1</button>
    </div>
  );
}

export function ReconciliationDemo() {
  const [showFirst, setShowFirst] = useState(true);
  const [wrapInSection, setWrapInSection] = useState(false);

  return (
    <div>
      <button onClick={() => setShowFirst((v) => !v)}>Switch player</button>
      <button onClick={() => setWrapInSection((v) => !v)}>Toggle wrapper</button>

      {/* Case A: same type, same position → state preserved */}
      {showFirst ? <Counter label="Player 1" /> : <Counter label="Player 2" />}

      {/* Case B: same type, different keys → state reset */}
      {showFirst ? (
        <Counter key="p1" label="Keyed Player 1" />
      ) : (
        <Counter key="p2" label="Keyed Player 2" />
      )}

      {/* Case C: parent type changes → whole subtree remounted */}
      {wrapInSection ? (
        <section><Counter label="Wrapped" /></section>
      ) : (
        <div><Counter label="Wrapped" /></div>
      )}
    </div>
  );
}
```

### Code Explanation

Click each counter a few times, then:

- **"Switch player"**
  - **Case A** keeps its count. Only the label changes from "Player 1" to "Player 2". React saw `Counter` at the same position and simply updated the `label` prop.
  - **Case B** resets to 0. The keys changed (`p1` → `p2`), so React unmounted one instance and mounted another.
- **"Toggle wrapper"**
  - **Case C** resets to 0. The parent element type changed (`div` ↔ `section`), so React destroyed the entire subtree, including `Counter`.

### Visual Diagram

```mermaid
flowchart TD
    Start["Compare old and new element at the same position"] --> T{"Same type?"}
    T -->|"No"| Replace["Unmount old subtree (state lost)<br/>mount new subtree"]
    T -->|"Yes"| K{"Same key?"}
    K -->|"No"| Replace
    K -->|"Yes"| Host{"DOM element or component?"}
    Host -->|"DOM element"| Attr["Keep DOM node<br/>update changed attributes"]
    Host -->|"Component"| Keep["Keep instance and state<br/>re-render with new props"]
    Attr --> Children["Reconcile children<br/>(by key, else by index)"]
    Keep --> Children
```

**Explanation:** for each position in the tree, React asks: is it the same type, and the same key? If not, it throws the old subtree away (state included) and builds a new one. If yes, it reuses the existing DOM node or component instance, updates props or attributes, and continues with the children. For lists, children are matched by key, or by index when no keys are given.

### Real-World Example

- **Chat app:** switching between contacts reuses the same `<Chat>` component at the same position, so the draft message stays in the input. That is a bug if each contact should have its own draft. Fix: `<Chat key={contact.id} />`.
- **Tabs:** if each tab panel renders the same component type, state can leak between tabs. Use keys or separate components.
- **Forms:** editing a different record should reset the form: `<EditForm key={record.id} />`.

### Best Practices

- Use stable keys for list items.
- Use `key` deliberately to reset state when the "identity" of what is shown changes.
- Keep component definitions at the module top level.
- Avoid changing wrapper element types conditionally if children have important state.

### Common Mistakes

- Defining components inside other components.
- Expecting state to reset when only props change (same type, same position means the state is kept).
- Using index keys in dynamic lists.
- Changing a parent `div` to a `section` conditionally and losing all child state.

### Interview Tip

State the **two heuristics** (different types mean different trees, and keys identify children) and the **O(n)** trade-off. Then show the practical consequence: **same type plus same position plus same key = state preserved.** Walking through the "same position in a ternary" example shows deep understanding.

## Key Takeaways

- Reconciliation compares the new and old trees to find the minimal changes.
- React's diff is O(n), based on type comparison and keys.
- A different type at a position means the subtree is destroyed and its state is lost.
- The same type, position and key mean the instance is reused and its state is kept.
- Keys can intentionally reset state. Components defined inside components break identity.

## References

- [React – Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [React – Rendering Lists: keys](https://react.dev/learn/rendering-lists#keeping-list-items-in-order-with-key)
- [Legacy React Docs – Reconciliation](https://legacy.reactjs.org/docs/reconciliation.html)
