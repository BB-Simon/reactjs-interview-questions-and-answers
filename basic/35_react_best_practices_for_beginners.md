# Question 35: What Are the Most Important React Best Practices for Beginners?

**Level:** Basic

**Category:** Best Practices

**Difficulty:** Beginner

## Question

What best practices should a junior React developer follow to write clean, correct and maintainable code?

## Answer

The most important beginner best practices are:

1. **Keep components small, focused and pure.**
2. **Keep state minimal.** Derive values instead of duplicating them.
3. **Never mutate state or props.** Create new objects and arrays.
4. **Keep state close to where it is used.** Lift it only when needed.
5. **Use stable, unique keys** in lists.
6. **Avoid unnecessary `useEffect`.** Use it only to sync with external systems.
7. **Follow the Rules of Hooks** and use the ESLint plugin.
8. **Handle loading, error and empty states.**
9. **Write accessible markup**: semantic HTML, labels and keyboard support.
10. **Use TypeScript** and consistent naming.
11. **Don't optimize too early.** Measure first.
12. **Write tests** that check behavior, not implementation details.

### Detailed Explanation

#### 1. Small, focused, pure components

A component should do one thing. If it fetches data, manages a form and renders a table, split it. Rendering must be **pure**: no API calls, no DOM changes and no changes to outside variables during render.

```tsx
// ❌ Impure: changes an outside variable during render
let renderCount = 0;
function Counter() {
  renderCount++;
  return <p>{renderCount}</p>;
}
```

#### 2. Minimal state and derived values

```tsx
// ❌ Redundant state
const [items, setItems] = useState<Item[]>([]);
const [total, setTotal] = useState(0);
useEffect(() => setTotal(items.reduce((sum, item) => sum + item.price, 0)), [items]);

// ✅ Derive it
const [items, setItems] = useState<Item[]>([]);
const total = items.reduce((sum, item) => sum + item.price, 0);
```

#### 3. Immutability

```tsx
setUser({ ...user, address: { ...user.address, city: "Paris" } }); // ✅ new objects
setTodos(todos.filter((todo) => todo.id !== id));                 // ✅ new array
```

For deeply nested updates, consider **Immer** (built into Redux Toolkit) or flattening the state.

#### 4. State colocation

Put state in the **lowest** component that needs it. A search input's text belongs in the search component, not in `App`. Global state should be the exception.

#### 5. Keys

Use IDs from your data. Don't use random values, and avoid indexes for dynamic lists.

#### 6. Effects only for synchronization

| Need | Use |
|---|---|
| Derived value | Compute during render |
| Respond to a click or submit | Event handler |
| Reset state when a prop changes | `key` |
| Subscribe to a browser API or socket | `useEffect` with cleanup |
| Fetch data | Framework or data library (or an effect with cleanup) |

#### 7. Rules of Hooks and linting

Use `eslint-plugin-react-hooks`. Don't silence the `exhaustive-deps` warning without understanding it.

#### 8. Handle every UI state

Every data-driven view should show **loading**, **error**, **empty** and **success** states.

#### 9. Accessibility from the start

- Use `<button>` for actions and `<a>`/`Link` for navigation, not clickable `<div>`s.
- Give every input a `<label>`.
- Give images meaningful `alt` text (or `alt=""` if decorative).
- Keep everything keyboard accessible and focus visible.
- Use ARIA attributes only when native HTML is not enough.

#### 10. TypeScript and naming

- Type props explicitly.
- Name components in PascalCase, hooks `useX`, handlers `handleX` and callback props `onX`.
- Name booleans `isOpen`, `hasError`, `canSubmit`.

#### 11. Performance: measure first

React is fast by default. Don't wrap everything in `useMemo`, `useCallback` or `memo`. Use React DevTools Profiler to find real problems first. The **React Compiler** handles much of this memoization automatically.

#### 12. Test behavior

Use **React Testing Library** to test what users see and do (`getByRole("button", { name: /save/i })`), not internal state.

#### Bonus: security basics

- Never put secrets (API keys) in frontend code.
- Avoid `dangerouslySetInnerHTML`. If you must use it, sanitize the HTML (for example with DOMPurify).
- Validate on the server, not only on the client.

### How It Works Behind the Scenes

1. React assumes render is a **pure** function of props and state. Purity lets React re-run, pause or skip renders safely.
2. Strict Mode double-invokes render and effects in development to reveal impure code and missing cleanups.
3. Keys and stable element types let React preserve state and DOM nodes correctly between renders.
4. The React Compiler and React DevTools build on these rules: code that follows them gets optimized and is easier to debug.

### Code Example

Before and after refactoring a component that breaks several best practices:

```tsx
// ❌ Before
function Products() {
  const [products, setProducts] = useState([]);
  const [count, setCount] = useState(0);

  useEffect(() => {
    fetch("/api/products").then((r) => r.json()).then((data) => {
      setProducts(data);
    });
  });

  useEffect(() => {
    setCount(products.length);
  }, [products]);

  return (
    <div>
      <div onClick={() => alert("hi")}>Products ({count})</div>
      {products.map((p, i) => (
        <div key={i}>{p.name}</div>
      ))}
    </div>
  );
}
```

```tsx
// ✅ After
import { useEffect, useState } from "react";

type Product = { id: string; name: string };
type Status = "loading" | "error" | "success";

export function Products() {
  const [products, setProducts] = useState<Product[]>([]);
  const [status, setStatus] = useState<Status>("loading");

  useEffect(() => {
    const controller = new AbortController();
    fetch("/api/products", { signal: controller.signal })
      .then((response) => {
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        return response.json() as Promise<Product[]>;
      })
      .then((data) => {
        setProducts(data);
        setStatus("success");
      })
      .catch(() => {
        if (!controller.signal.aborted) setStatus("error");
      });
    return () => controller.abort();
  }, []);

  if (status === "loading") return <p aria-busy="true">Loading products...</p>;
  if (status === "error") return <p role="alert">Could not load products.</p>;
  if (products.length === 0) return <p>No products yet.</p>;

  return (
    <section>
      <h2>Products ({products.length})</h2>
      <ul>
        {products.map((product) => (
          <li key={product.id}>{product.name}</li>
        ))}
      </ul>
    </section>
  );
}
```

### Code Explanation

| Problem in "before" | Fix in "after" |
|---|---|
| Effect without a dependency array, so it fetches after **every** render (an infinite loop, because it sets state) | `[]` dependency array plus abort cleanup |
| `count` duplicated in state and synced with an effect | Derived: `products.length` |
| No loading or error handling, and `response.ok` not checked | A status state, with all four UI states |
| A clickable `<div>` (not accessible) | Removed. Real actions would use `<button>`. |
| Index keys | Stable `product.id` keys |
| Untyped data | `Product` type and a `Status` union |
| `<div>`s for everything | Semantic `<section>`, `<h2>`, `<ul>`/`<li>` |

In a production app, you would also replace the manual fetch with TanStack Query or a framework loader.

### Visual Diagram

```mermaid
flowchart TD
    Q1{"Does this value change over time?"} -->|"No"| Const["Constant or prop"]
    Q1 -->|"Yes"| Q2{"Can it be computed from<br/>other props or state?"}
    Q2 -->|"Yes"| Derived["Derive during render"]
    Q2 -->|"No"| Q3{"Is it server data?"}
    Q3 -->|"Yes"| Server["Data library or framework<br/>(TanStack Query, loaders)"]
    Q3 -->|"No"| Q4{"Used by many distant components?"}
    Q4 -->|"No"| Local["Local useState<br/>(colocate)"]
    Q4 -->|"Yes, rarely changes"| Ctx["Context"]
    Q4 -->|"Yes, complex or frequent"| Store["Store (Zustand / Redux Toolkit)"]
```

**Explanation:** this decision tree sums up several best practices about state. Don't store constants or derived values. Keep server data in a data layer. Keep UI state local by default, and only move it to Context or a store when many distant components need it.

### Real-World Example

Code reviews in professional teams regularly flag exactly these issues: an effect that should be a derived value, a missing error state, index keys, an inaccessible clickable `div`, or unnecessary global state. Following these practices from the beginning makes your pull requests easier to approve and your code easier to maintain.

### Best Practices (Checklist)

- [ ] Components are small, named clearly and pure.
- [ ] No duplicated or derivable state.
- [ ] No mutations of state or props.
- [ ] State lives as close as possible to where it is used.
- [ ] Lists use stable keys.
- [ ] Effects only sync with external systems and clean up.
- [ ] Loading, error and empty states are handled.
- [ ] Semantic, accessible HTML.
- [ ] TypeScript types for props and data.
- [ ] ESLint (with the Hooks plugin) and Prettier are enabled.
- [ ] Behavior is covered by tests.

### Common Mistakes

- Overusing `useEffect` for derived data and event logic.
- Putting everything in global state.
- Premature optimization with `memo`, `useMemo` and `useCallback` everywhere.
- Ignoring accessibility and error states.
- Copying outdated tutorials (class components, Create React App, `react-router-dom` v5 APIs).

### Interview Tip

When asked about best practices, give **concrete examples** with a reason for each ("I derive values instead of syncing state with effects because it avoids extra renders and out-of-sync bugs"). Mentioning modern guidance ("You Might Not Need an Effect," the React Compiler, Create React App's deprecation) shows that you keep your knowledge current.

## Key Takeaways

- Keep components pure and focused, and keep state minimal and local.
- Treat state as immutable and use stable keys.
- Use effects only for synchronization with external systems.
- Always handle loading, error and empty states, and build accessible UIs.
- Measure before optimizing, and test behavior.

## References

- [React – Thinking in React](https://react.dev/learn/thinking-in-react)
- [React – Keeping Components Pure](https://react.dev/learn/keeping-components-pure)
- [React – Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
- [React – You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [React – Rules of React](https://react.dev/reference/rules)
- [React – React Compiler](https://react.dev/learn/react-compiler)
