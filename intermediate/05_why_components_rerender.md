# Question 05: How Does React Decide When a Component Re-renders?

**Level:** Intermediate

**Category:** Rendering / Performance

**Difficulty:** Intermediate

## Question

What causes a React component to re-render? Why does my component render multiple times, and how can I prevent unnecessary re-renders?

## Answer

A component re-renders for one of **four reasons**:

1. **Its own state changed** (`useState` / `useReducer` setter called with a different value).
2. **Its parent re-rendered.** By default, **all children re-render** when a parent renders, **whether or not their props changed**.
3. **A context it consumes changed** (the nearest provider got a new `value`).
4. **An external store it subscribes to changed** (through `useSyncExternalStore`, which libraries like Redux and Zustand use internally).

**Props changing is not a cause by itself.** Props only change because the parent re-rendered (reason 2). A child wrapped in `memo` can **skip** a parent-caused re-render if all its props are shallowly equal (`Object.is` for each prop).

Common reasons a component renders "multiple times":
- **Strict Mode** double-invokes rendering in development, on purpose.
- The **parent re-renders often** (for example, state stored too high in the tree).
- **New object, array or function props** are created on each render and break `memo`.
- A **context value** is a new object on every provider render.
- Effects that **set state** cause an extra render after mount.

### Detailed Explanation

#### Reason 1: State changes

```tsx
const [count, setCount] = useState(0);
setCount(0); // same value: React bails out (it may still render this component once, but not its children)
setCount(1); // different value: re-render
```

React compares with `Object.is`. For objects, a **new reference** is always "different," even if the contents are the same:

```tsx
setUser({ ...user }); // new object: re-render even though nothing changed
```

#### Reason 2: Parent re-renders (the most common cause)

```tsx
function Parent() {
  const [text, setText] = useState("");
  return (
    <>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <ExpensiveChart />  {/* re-renders on every keystroke! */}
    </>
  );
}
```

`ExpensiveChart` receives no props, but it still re-renders because `Parent` re-rendered. React doesn't automatically compare props. That is a deliberate design choice: comparing would cost time on every component, and most re-renders are cheap.

#### Reason 3: Context changes

```tsx
const value = { user, logout }; // a new object on every render of the provider
<AuthContext value={value}>...</AuthContext>
```

Every component that calls `useContext(AuthContext)` re-renders whenever the provider renders, even if `user` didn't change. `memo` does **not** stop a context-triggered re-render.

#### Reason 4: External stores

```tsx
const items = useCartStore((state) => state.items);
```

Store libraries re-render only the components whose **selected** value changed. That is why selectors should return stable values (avoid `state => ({ a: state.a, b: state.b })` without shallow comparison).

#### How to prevent unnecessary re-renders (in order of preference)

1. **Move state down** (colocate it) so that fewer components are under the state owner:

   ```tsx
   function SearchBox() {
     const [text, setText] = useState("");
     return <input value={text} onChange={(e) => setText(e.target.value)} />;
   }

   function Parent() {
     return (
       <>
         <SearchBox />
         <ExpensiveChart /> {/* no longer re-renders on typing */}
       </>
     );
   }
   ```

2. **Lift content up / pass `children`**: elements created by a higher component don't re-render when a wrapper's state changes.

   ```tsx
   function ScrollTracker({ children }: { children: React.ReactNode }) {
     const [y, setY] = useState(0);
     // ...
     return <div>{children}</div>; // children are unaffected by y changes
   }
   ```

3. **`memo`** for components that are expensive and often receive the same props. Combine it with `useMemo`/`useCallback` for object and function props, or let the **React Compiler** handle it automatically.

4. **Split context** or **memoize the provider value**, and use selector-based stores for high-frequency state.

5. **Avoid effects that set state** for derived values. Compute during render instead.

#### Debugging tools

- **React DevTools → Profiler:** record an interaction and see which components rendered, how long they took and **"Why did this render?"** (enable "Record why each component rendered while profiling" in the settings).
- **"Highlight updates when components render"** in DevTools settings flashes components as they render.
- Temporary `console.log` in the component body (remember that Strict Mode logs twice in development).

### How It Works Behind the Scenes

1. A component re-renders when **its own state** changes, when its **parent re-renders**, or when a **context** it reads changes.
2. During the render phase, React checks each fiber: if props are the same object, there is no pending update in its lane and no context changed, it **bails out** and reuses the previous result.
3. Parent re-renders create new props objects, so children re-render by default unless wrapped in `memo` (shallow prop comparison) or compiled by the React Compiler.
4. Re-rendering doesn't mean DOM changes: the diff decides whether the DOM is touched.

### Code Example

Diagnosing and fixing extra renders:

```tsx
import { memo, useCallback, useState } from "react";

type Product = { id: number; name: string };

const ProductList = memo(function ProductList({
  products,
  onSelect,
}: {
  products: Product[];
  onSelect: (id: number) => void;
}) {
  console.log("ProductList rendered");
  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          <button onClick={() => onSelect(product.id)}>{product.name}</button>
        </li>
      ))}
    </ul>
  );
});

const PRODUCTS: Product[] = [
  { id: 1, name: "Laptop" },
  { id: 2, name: "Phone" },
];

export function Shop() {
  const [theme, setTheme] = useState<"light" | "dark">("light");
  const [selectedId, setSelectedId] = useState<number | null>(null);

  // ❌ Version A: a new function each render breaks memo
  // const handleSelect = (id: number) => setSelectedId(id);

  // ✅ Version B: a stable function identity
  const handleSelect = useCallback((id: number) => setSelectedId(id), []);

  return (
    <div className={theme}>
      <button onClick={() => setTheme((t) => (t === "light" ? "dark" : "light"))}>
        Toggle theme
      </button>
      <p>Selected: {selectedId ?? "none"}</p>
      <ProductList products={PRODUCTS} onSelect={handleSelect} />
    </div>
  );
}
```

### Code Explanation

- `ProductList` is wrapped in **`memo`**, so it skips re-rendering when its props are shallowly equal.
- `PRODUCTS` is defined **outside** the component, so its reference never changes.
- **Version A:** every `Shop` render creates a new `handleSelect` function. `memo` sees a different `onSelect` prop and re-renders `ProductList` every time the theme is toggled. The log prints on each toggle.
- **Version B:** `useCallback(..., [])` returns the **same function** on every render, so toggling the theme no longer re-renders `ProductList`.
- With the **React Compiler** enabled, you can write Version A and the compiler memoizes it for you.
- Note: selecting a product still re-renders `Shop` and the `<p>`. `ProductList`'s props didn't change, so it is still skipped.

### Visual Diagram

```mermaid
flowchart TD
    Start["Should component X render?"] --> S{"Own state changed?"}
    S -->|"Yes"| Render["Render X"]
    S -->|"No"| C{"Consumed context changed?"}
    C -->|"Yes"| Render
    C -->|"No"| E{"Subscribed external store<br/>selection changed?"}
    E -->|"Yes"| Render
    E -->|"No"| P{"Parent rendered?"}
    P -->|"No"| Skip["Skip X"]
    P -->|"Yes"| M{"X wrapped in memo?"}
    M -->|"No"| Render
    M -->|"Yes"| Eq{"All props equal<br/>by Object.is?"}
    Eq -->|"Yes"| Skip
    Eq -->|"No"| Render
```

**Explanation:** own state, context and external store changes always cause a render. A parent render causes a render **unless** the component is memoized **and** all its props are shallowly equal. This is why stable references (`useCallback`, `useMemo`, constants outside components, or the React Compiler) matter only when combined with `memo`.

### Real-World Example

A dashboard stores the current mouse position in `App` state for a tooltip. Every mouse move re-renders the entire dashboard: charts, tables and sidebars. The fix is to move the tooltip state into a small `<TooltipLayer>` component. Mouse moves then re-render only that component. No `memo` is required.

### Best Practices

- Colocate state. It is the cheapest and most effective optimization.
- Use the `children` pattern for wrappers with frequently changing state.
- Measure with the Profiler before adding `memo`.
- Keep context values stable, and split contexts by update frequency.
- Consider enabling the **React Compiler** to remove most manual memoization.

### Common Mistakes

- Believing "a component re-renders only when its props change."
- Wrapping everything in `memo` but passing new inline objects or functions, so it never skips.
- Treating Strict Mode's double render as a production problem.
- Putting fast-changing state (input text, mouse position) at the top of the app.
- Thinking re-renders are always bad. Most are cheap and don't touch the DOM.

### Interview Tip

List the **four triggers**, emphasize that **parent re-renders cascade by default**, and explain that `memo` plus **stable references** are needed to skip renders. Then show the **cheapest fixes first**: moving state down and lifting content up. Mentioning the Profiler and the React Compiler shows a practical, modern approach.

## Key Takeaways

- Re-render triggers: own state, a parent render, context change, external store change.
- Children re-render with their parent by default, even if props are unchanged.
- `memo` skips renders only when all props are shallowly equal.
- Prefer state colocation and composition before memoization.
- Measure with React DevTools Profiler. Strict Mode double renders are dev-only.

## References

- [React – Render and Commit](https://react.dev/learn/render-and-commit)
- [React – memo](https://react.dev/reference/react/memo)
- [React – useCallback](https://react.dev/reference/react/useCallback)
- [React – React Compiler](https://react.dev/learn/react-compiler)
- [React – React Developer Tools](https://react.dev/learn/react-developer-tools)
