# Question 13: What Is the Difference Between Props and State?

**Level:** Basic

**Category:** Props and State

**Difficulty:** Beginner

## Question

What are the differences between props and state? How do you decide whether a piece of data should be props or state, and what does "lifting state up" mean?

## Answer

- **Props** are data passed **into** a component by its parent. They are **read-only** from the component's point of view. Think of them as **function arguments**.
- **State** is data **owned and managed by** the component itself. It changes over time through its setter. Think of it as the component's **private memory**.

The same value is often **state in one component and props in another**: a parent stores `selectedId` in state and passes it to children as a prop.

| | Props | State |
|---|---|---|
| Who owns it | The parent | The component itself |
| Can the component change it? | ❌ No (read-only) | ✅ Yes, via its setter |
| Where it comes from | Passed as JSX attributes | Created with `useState` / `useReducer` |
| Triggers re-render when changed | ✅ (the parent re-rendered with new values) | ✅ |
| Persistence | A new snapshot every render | Kept by React between renders |
| Purpose | Configure and customize a component | Remember interactive data |
| Analogy | Function parameters | Variables declared inside the function (that survive calls) |

### Detailed Explanation

#### Deciding where data belongs

Use this decision process:

1. **Does the data come from a parent?** → props.
2. **Does it never change?** → a constant, not state.
3. **Can it be computed from other props or state?** → derive it during render.
4. **Does it change because of user actions or time, and only this component needs it?** → local state.
5. **Do several components need it?** → put it in state in their **closest common parent** and pass it down as props. This is **lifting state up**.

#### Lifting state up

When two sibling components must stay in sync, neither should keep its own copy. Move the state to the parent and pass it to both.

**Before (out of sync):** two panels each have their own `isActive` state, so both can be open at once.

**After (lifted):** the parent stores `activeIndex`. Each panel receives `isActive` and `onShow` as props.

### How It Works Behind the Scenes

1. **State** lives on the fiber of the component that declares it, and only that component can change it (through its setter).
2. **Props** are created by the parent during the parent's render and passed down in new element objects.
3. A state update re-renders the owning component, which produces new props for its children: data flows down.
4. Children change parent data only by calling callback props the parent provided.

### Code Example

```tsx
import { useState, type ReactNode } from "react";

type PanelProps = {
  title: string;
  children: ReactNode;
  isActive: boolean;     // prop: controlled by the parent
  onShow: () => void;    // prop: callback to ask the parent for a change
};

function Panel({ title, children, isActive, onShow }: PanelProps) {
  return (
    <section className="panel">
      <h3>{title}</h3>
      {isActive ? <p>{children}</p> : <button onClick={onShow}>Show</button>}
    </section>
  );
}

export function Accordion() {
  // state: owned by the closest common parent
  const [activeIndex, setActiveIndex] = useState(0);

  return (
    <>
      <h2>Almaty, Kazakhstan</h2>
      <Panel title="About" isActive={activeIndex === 0} onShow={() => setActiveIndex(0)}>
        With a population of about 2 million, Almaty is Kazakhstan's largest city.
      </Panel>
      <Panel title="Etymology" isActive={activeIndex === 1} onShow={() => setActiveIndex(1)}>
        The name comes from the Kazakh word for "apple".
      </Panel>
    </>
  );
}
```

### Code Explanation

- `Accordion` holds **state**: `activeIndex`. It is the single source of truth for which panel is open.
- Each `Panel` receives **props**: `isActive` (derived from the parent's state: `activeIndex === 0`) and `onShow`.
- `Panel` has **no state of its own**. It is a controlled component. Clicking "Show" calls `onShow`, which updates the parent's state.
- After the update, React re-renders `Accordion`. Both panels get new `isActive` props, so only one panel is open at a time.
- Notice that `activeIndex` is **state** in `Accordion` and becomes the **prop** `isActive` in `Panel`.

**Expected behavior:** the first panel starts open. Clicking "Show" on the second panel opens it and closes the first.

### Visual Diagram

```mermaid
flowchart TD
    subgraph Before["Before: each Panel has its own state (can get out of sync)"]
        A1["Accordion"] --> B1["Panel 1<br/>state: isActive"]
        A1 --> B2["Panel 2<br/>state: isActive"]
    end
    subgraph After["After: state lifted to the common parent"]
        A2["Accordion<br/>state: activeIndex"] -->|"props: isActive, onShow"| C1["Panel 1"]
        A2 -->|"props: isActive, onShow"| C2["Panel 2"]
        C1 -.->|"onShow()"| A2
        C2 -.->|"onShow()"| A2
    end
```

**Explanation:** in the "before" tree, each panel owns separate state, so React cannot coordinate them. In the "after" tree, the parent owns one piece of state (`activeIndex`) and passes the derived `isActive` value down as props. Children request changes through `onShow`, and the dotted arrows show that callback path. This is **state ownership** combined with **props data flow**.

### Real-World Example

- A **filter sidebar** and a **product grid** are siblings. The selected filters live in their common parent (or in the URL), which passes them to the sidebar (to show selections) and to the grid (to filter products).
- A **tab list** and **tab panels** share `activeTab` in a parent `Tabs` component.

### Best Practices

- Keep a **single source of truth** for each piece of data.
- Lift state only as high as necessary, to the **closest** common parent. Lifting too high causes unnecessary re-renders and prop drilling.
- Prefer passing derived values (`isActive`) instead of raw state when the child does not need the whole thing.
- Consider the URL as state for things users might bookmark or share (filters, pagination).

### Common Mistakes

- **Mirroring props in state:**

  ```tsx
  function Message({ color }: { color: string }) {
    const [textColor, setTextColor] = useState(color); // ❌ ignores later changes to `color`
  }
  ```

  Use `color` directly. If you really want "initial value only" behavior, name the prop `initialColor` to make that clear.

- Duplicating the same state in two siblings and trying to sync them with effects.
- Lifting all state to the top-level `App` component "just in case."

### Interview Tip

A precise answer: **"Props are passed in and read-only, while state is owned by the component and changes over time. The same data is often state in a parent and a prop in its children."** Then describe **lifting state up** with an example. Mentioning "single source of truth" and the "don't mirror props in state" pitfall shows real-world understanding.

## Key Takeaways

- Props: external, read-only inputs. State: internal, changeable memory.
- Both trigger re-renders when they change.
- Data that several components need belongs in their closest common parent.
- Avoid duplicating or mirroring data. Derive what you can.

## References

- [React – Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [React – State: A Component's Memory](https://react.dev/learn/state-a-components-memory)
- [React – Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
- [React – Thinking in React (identify where state should live)](https://react.dev/learn/thinking-in-react)
