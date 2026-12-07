# Question 31: What Is the Render Props Pattern?

**Level:** Intermediate

**Category:** Design Patterns

**Difficulty:** Intermediate

## Question

What is the render props pattern? How does it work, how does it compare to HOCs and custom Hooks, and where is it still useful today?

## Answer

A **render prop** is a prop whose value is a **function that returns React elements**. A component uses it to **share its internal state or behavior** while letting the **caller decide what to render**:

```tsx
<MouseTracker render={({ x, y }) => <p>The mouse is at {x}, {y}</p>} />

// or with children as a function
<MouseTracker>{({ x, y }) => <Cursor x={x} y={y} />}</MouseTracker>
```

The component with the logic (`MouseTracker`) **calls the function** with its data, and renders whatever the function returns. This is **inversion of control** over rendering.

Render props were popular for sharing logic before Hooks (React Motion, Downshift, Formik, React Router v4 `Route render`). Today, **custom Hooks** handle most logic sharing more simply. Render props are still useful when:
- A component needs to **render something in a specific place inside its own markup** using its internal state (virtualized lists, `Downshift`-style headless widgets, table cell renderers).
- You want to **customize rendering per item** (`renderItem`, `renderOption`, `renderCell`).
- You need **logic in class components** or in contexts where Hooks aren't available.

### Detailed Explanation

#### How it works

```tsx
type Position = { x: number; y: number };

function MouseTracker({ children }: { children: (position: Position) => React.ReactNode }) {
  const [position, setPosition] = useState<Position>({ x: 0, y: 0 });

  return (
    <div
      style={{ height: 200 }}
      onPointerMove={(event) => setPosition({ x: event.clientX, y: event.clientY })}
    >
      {children(position)}
    </div>
  );
}
```

`MouseTracker` owns the state and the event handling. The caller provides **how** to display it.

#### Render props vs HOCs vs Hooks

| | Render props | HOCs | Custom Hooks |
|---|---|---|---|
| Logic sharing | ✅ | ✅ | ✅ |
| Extra components in the tree | Yes (one per usage) | Yes | No |
| Data source clarity | Explicit (function arguments) | Implicit (injected props) | Explicit |
| Nesting problem | "Callback hell" when composing many | "Wrapper hell" | None |
| Controls *where* the output is placed in the provider's DOM | ✅ Yes | Partially | ❌ No |
| Works in class components | ✅ | ✅ | ❌ |

Composing several render props leads to deep nesting:

```tsx
<Auth>
  {(user) => (
    <Theme>
      {(theme) => (
        <Data url="/api">
          {(data) => <Dashboard user={user} theme={theme} data={data} />}
        </Data>
      )}
    </Theme>
  )}
</Auth>
```

With Hooks, the same thing becomes three lines:

```tsx
const user = useAuth();
const theme = useTheme();
const data = useData("/api");
```

#### Where render props still shine: "render slots" for list items

```tsx
type ListProps<T> = {
  items: T[];
  renderItem: (item: T, index: number) => React.ReactNode;
  getKey: (item: T) => string;
};

function List<T>({ items, renderItem, getKey }: ListProps<T>) {
  return <ul>{items.map((item, i) => <li key={getKey(item)}>{renderItem(item, i)}</li>)}</ul>;
}
```

Virtualization libraries (TanStack Virtual returns items you render, `react-window` uses child render components), autocomplete libraries (`renderOption`) and data grids (`renderCell`) all use this idea.

#### Performance note

An inline render function is a new function on every render, which defeats `memo` on the receiving component. This rarely matters. If it does, memoize the function with `useCallback`, or rely on the React Compiler.

### How It Works Behind the Scenes

1. The parent passes a **function** as a prop (or as `children`).
2. The component with the shared logic calls that function during its render, passing its internal state, and returns the result.
3. The returned elements become children of that component's fiber, so they re-render whenever the component's state changes.
4. Inline render functions are new each render, which defeats `memo` on the component unless stabilized.

### Code Example

A generic, accessible `Toggle` with render props, followed by its Hook equivalent:

```tsx
import { useCallback, useId, useState, type ReactNode } from "react";

type ToggleRenderProps = {
  on: boolean;
  toggle: () => void;
  getButtonProps: () => {
    "aria-pressed": boolean;
    "aria-controls": string;
    onClick: () => void;
  };
  panelId: string;
};

export function Toggle({
  initialOn = false,
  children,
}: {
  initialOn?: boolean;
  children: (props: ToggleRenderProps) => ReactNode;
}) {
  const [on, setOn] = useState(initialOn);
  const panelId = useId();
  const toggle = useCallback(() => setOn((value) => !value), []);

  return children({
    on,
    toggle,
    panelId,
    getButtonProps: () => ({ "aria-pressed": on, "aria-controls": panelId, onClick: toggle }),
  });
}

// Usage: the caller has full control over the markup
export function ShippingOptions() {
  return (
    <Toggle>
      {({ on, getButtonProps, panelId }) => (
        <section>
          <button {...getButtonProps()}>
            {on ? "Hide" : "Show"} express shipping options
          </button>
          {on && (
            <div id={panelId}>
              <label><input type="radio" name="speed" /> Next day</label>
              <label><input type="radio" name="speed" /> Same day</label>
            </div>
          )}
        </section>
      )}
    </Toggle>
  );
}
```

```tsx
// Equivalent custom Hook: simpler for most use cases
export function useToggle(initialOn = false) {
  const [on, setOn] = useState(initialOn);
  const panelId = useId();
  const toggle = useCallback(() => setOn((value) => !value), []);
  const getButtonProps = () => ({ "aria-pressed": on, "aria-controls": panelId, onClick: toggle });
  return { on, toggle, panelId, getButtonProps };
}
```

### Code Explanation

- **`Toggle`** owns the state (`on`), generates a unique `panelId` with `useId` and exposes a **prop getter** (`getButtonProps`) that bundles the accessibility attributes and the click handler.
- **The `children` function** receives everything the caller needs. The caller decides the markup: a section, a button, radio options.
- **The prop getter pattern** keeps accessibility correct (`aria-pressed`, `aria-controls`) without the caller having to remember those attributes. Libraries like Downshift popularized this.
- **The Hook version** provides the same logic without an extra component or nesting. For most new code, prefer the Hook. Keep the render prop when the logic component must control **placement inside its own rendered structure**.

### Visual Diagram

```mermaid
sequenceDiagram
    participant Caller as ShippingOptions
    participant T as Toggle (logic owner)
    participant Fn as children function

    Caller->>T: render Toggle with children function
    T->>T: holds state on=false, panelId
    T->>Fn: call children with on, toggle, getButtonProps
    Fn-->>T: returns JSX chosen by the caller
    T-->>Caller: renders that JSX
    Note over T: user clicks the button, toggle() sets on=true
    T->>Fn: call children again with on=true
```

**Explanation:** the component with the logic keeps the state and **calls the caller's function** on every render, passing the current state and helpers. The caller's function returns the markup. When the state changes, the logic owner re-renders and calls the function again with new values. Behavior and presentation are separated, with rendering control inverted to the caller.

### Real-World Example

- **Autocomplete / select libraries:** `renderOption`, `renderInput`.
- **Virtualized lists:** row renderers receive an index and style.
- **Data tables:** column definitions with `cell: (info) => ...` (TanStack Table).
- **Forms:** Formik's `<Field>{({ field, meta }) => ...}</Field>` and React Hook Form's `<Controller render={({ field }) => ...} />`.
- **Animation libraries:** passing interpolated values to a function.

### Best Practices

- Prefer **custom Hooks** for logic reuse.
- Use render props for **render slots** inside a component's own structure (list items, cells, options).
- Type render functions precisely, using generics for item types.
- Use **prop getters** to bundle accessibility props and handlers.
- Avoid deeply nested render prop chains.

### Common Mistakes

- Using render props where a Hook would be simpler.
- Forgetting that the function is called on **every render**. Keep it cheap.
- Passing `children` as a function but rendering it as `{children}` instead of `{children(data)}`.
- Expecting `memo` to work on a component that receives inline render functions.

### Interview Tip

Define the pattern (**a function prop that returns UI**), show how it **inverts rendering control**, compare it with **HOCs** and **Hooks**, and give **modern use cases** (render slots in tables, lists and form libraries). Mentioning **prop getters** shows familiarity with advanced headless component design.

## Key Takeaways

- A render prop is a function prop that returns React elements.
- It shares state and behavior while the caller controls rendering.
- Hooks have replaced most render-prop logic sharing.
- Render props remain useful for render slots (`renderItem`, `renderCell`) in libraries.
- Avoid deep nesting, and keep render functions cheap.

## References

- [React – Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [React – Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [Legacy React Docs – Render Props](https://legacy.reactjs.org/docs/render-props.html)
- [React Hook Form – Controller (render prop API)](https://react-hook-form.com/docs/usecontroller/controller)
