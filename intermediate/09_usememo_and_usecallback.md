# Question 09: What Are `useMemo` and `useCallback`?

**Level:** Intermediate

**Category:** Hooks / Performance

**Difficulty:** Intermediate

## Question

What do `useMemo` and `useCallback` do, how are they different, and what problems do they solve?

## Answer

Both are **memoization Hooks**: they cache something between renders and only recompute it when their **dependencies** change (compared with `Object.is`).

- **`useMemo(calculate, deps)`** caches the **result of a calculation**:
  ```tsx
  const visibleTodos = useMemo(() => filterTodos(todos, tab), [todos, tab]);
  ```
- **`useCallback(fn, deps)`** caches a **function definition** (the function itself, not its result):
  ```tsx
  const handleSubmit = useCallback((order: Order) => post(order, productId), [productId]);
  ```

`useCallback(fn, deps)` is equivalent to `useMemo(() => fn, deps)`.

They solve two problems:

1. **Skipping expensive recalculations** (`useMemo`) when inputs haven't changed.
2. **Keeping references stable** between renders, so that:
   - Children wrapped in `memo` can skip re-rendering (their object or function props stay equal).
   - Values used as dependencies of other Hooks (`useEffect`, `useMemo`) don't cause those Hooks to re-run on every render.

They are **performance optimizations only**. Your code must work correctly without them. With the **React Compiler**, most manual `useMemo`/`useCallback` usage becomes unnecessary because the compiler memoizes automatically.

### Detailed Explanation

#### Why references matter

Every render creates **new** objects, arrays and functions:

```tsx
function Parent() {
  const options = { sort: "asc" };          // new object every render
  const handleClick = () => console.log(1); // new function every render
  return <Child options={options} onClick={handleClick} />;
}
```

`{ sort: "asc" } !== { sort: "asc" }` in JavaScript. A memoized `Child` sees different props on every render and re-renders anyway.

#### `useMemo` in detail

```tsx
const result = useMemo(() => expensiveCalculation(a, b), [a, b]);
```

- **First render:** React calls the function and stores the result together with `[a, b]`.
- **Next renders:** if `a` and `b` are the same (`Object.is`), React returns the stored result. Otherwise it recalculates.
- The calculation runs **during render**, so it must be pure.
- React **may discard the cache** in some cases (for example, during development edits, or when a component suspends during its first mount). Treat it as an optimization, not a guarantee.

**Is the calculation expensive?** Measure:

```tsx
console.time("filter");
const visible = filterTodos(todos, tab);
console.timeEnd("filter");
```

If it consistently takes more than about 1 ms, memoizing may be worth it. Test with CPU throttling, since your users' devices are slower than yours.

#### `useCallback` in detail

```tsx
const handleSelect = useCallback(
  (id: string) => {
    setSelectedId(id);
    analytics.track("select", { id, page });
  },
  [page] // re-create only when `page` changes
);
```

`useCallback` doesn't make the function faster. It returns **the same function object** until a dependency changes. That only helps when **something compares the reference**:
- A child wrapped in `memo`.
- A dependency array (`useEffect(() => {...}, [handleSelect])`).
- A custom Hook that returns functions consumers may depend on.

#### Reducing dependencies with updater functions

```tsx
// Depends on `todos`, so it changes whenever todos change
const addTodo = useCallback((text: string) => {
  setTodos([...todos, { id: nanoid(), text }]);
}, [todos]);

// No dependency on `todos`, so it is always stable
const addTodo = useCallback((text: string) => {
  setTodos((previous) => [...previous, { id: nanoid(), text }]);
}, []);
```

#### Memoizing a dependency of an effect

```tsx
function ChatRoom({ roomId }: { roomId: string }) {
  const [message, setMessage] = useState("");

  // ❌ A new object every render, so the effect reconnects every render
  const options = { serverUrl: "https://chat.example.com", roomId };
  useEffect(() => {
    const connection = createConnection(options);
    connection.connect();
    return () => connection.disconnect();
  }, [options]);
  // ...
}
```

Better than `useMemo` here: **move the object inside the effect** so the effect depends only on primitives:

```tsx
useEffect(() => {
  const options = { serverUrl: "https://chat.example.com", roomId };
  const connection = createConnection(options);
  connection.connect();
  return () => connection.disconnect();
}, [roomId]);
```

### How It Works Behind the Scenes

1. Both Hooks store `[value, deps]` in their Hook slot on the fiber.
2. On each render, React compares the new deps with the stored deps using `Object.is` for each item.
3. If all deps are equal, the stored value (or function) is returned. Otherwise `useMemo` calls the factory again, and `useCallback` stores the new function.
4. `useCallback(fn, deps)` is equivalent to `useMemo(() => fn, deps)`. The React Compiler inserts similar caching automatically.

### Code Example

Combining `memo`, `useMemo` and `useCallback` for a filterable, selectable list:

```tsx
import { memo, useCallback, useMemo, useState } from "react";

type Employee = { id: string; name: string; department: string; salary: number };

const EmployeeTable = memo(function EmployeeTable({
  rows,
  onSelect,
}: {
  rows: Employee[];
  onSelect: (id: string) => void;
}) {
  console.log("EmployeeTable render", rows.length);
  return (
    <table>
      <tbody>
        {rows.map((employee) => (
          <tr key={employee.id} onClick={() => onSelect(employee.id)}>
            <td>{employee.name}</td>
            <td>{employee.department}</td>
            <td>{employee.salary.toLocaleString()}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
});

export function EmployeeDirectory({ employees }: { employees: Employee[] }) {
  const [department, setDepartment] = useState("All");
  const [selectedId, setSelectedId] = useState<string | null>(null);
  const [note, setNote] = useState(""); // unrelated state

  const filteredRows = useMemo(() => {
    const rows = department === "All"
      ? employees
      : employees.filter((employee) => employee.department === department);
    return rows.toSorted((a, b) => b.salary - a.salary);
  }, [employees, department]);

  const handleSelect = useCallback((id: string) => setSelectedId(id), []);

  return (
    <div>
      <select value={department} onChange={(event) => setDepartment(event.target.value)}>
        <option>All</option>
        <option>Engineering</option>
        <option>Sales</option>
      </select>
      <input value={note} onChange={(event) => setNote(event.target.value)} placeholder="Notes" />
      <p>Selected: {selectedId ?? "none"}</p>
      <EmployeeTable rows={filteredRows} onSelect={handleSelect} />
    </div>
  );
}
```

### Code Explanation

- **`filteredRows`** is memoized with `[employees, department]`. Typing in the notes input re-renders `EmployeeDirectory`, but returns the **same array reference**, so `EmployeeTable`'s `rows` prop is unchanged.
- **`handleSelect`** is memoized with `[]`, because `setSelectedId` is stable. The `onSelect` prop never changes.
- **`EmployeeTable`** is wrapped in `memo`. Since both props are referentially stable, typing a note **does not** re-render the table (no log appears).
- Changing the department creates a new `filteredRows` array, so the table re-renders, as it should.
- Clicking a row updates `selectedId`. `EmployeeDirectory` re-renders, but the table still skips.
- Without `memo` on `EmployeeTable`, `useMemo` would still save the filtering work, but `useCallback` would be **pointless** because nothing compares the function.

### Visual Diagram

```mermaid
flowchart TD
    R["Component re-renders"] --> D{"Dependencies changed?<br/>(Object.is per item)"}
    D -->|"No"| Cached["Return cached value<br/>useMemo: previous result<br/>useCallback: previous function"]
    D -->|"Yes"| New["Recompute<br/>useMemo: call calculate()<br/>useCallback: store new fn"]
    Cached --> Stable["Same reference as last render"]
    New --> Changed["New reference"]
    Stable --> M{"Child wrapped in memo<br/>or used as dependency?"}
    M -->|"Yes"| Skip["memo child skips render<br/>effect does not re-run"]
    M -->|"No"| NoBenefit["No benefit from stable reference"]
```

**Explanation:** on each render, the Hook checks its dependencies. If none changed, it returns the cached value with the same reference. A stable reference only helps if **something compares it**: a `memo` component or a dependency array. Otherwise the memoization adds cost without benefit.

### Real-World Example

- A **data grid** that sorts and filters thousands of rows uses `useMemo` for the derived rows.
- A **custom Hook** like `useDebounce` or `useApi` returns functions wrapped in `useCallback`, so consumers can safely list them in effect dependencies.
- A **context provider** memoizes its value object so consumers don't re-render unnecessarily.

### Best Practices

- Write code that works without memoization first. Add it where profiling shows a need.
- Use `useMemo` for expensive calculations (around 1 ms or more) or for values passed to `memo` children or used as dependencies.
- Use `useCallback` only when the function is passed to a `memo` child or used as a dependency.
- Prefer moving objects and functions **inside effects**, or **outside the component**, over memoizing them.
- Use updater functions to reduce dependencies.
- Consider enabling the **React Compiler**, which applies memoization automatically and more precisely.

### Common Mistakes

- Wrapping everything in `useMemo`/`useCallback` "just in case." It makes the code harder to read for little or no benefit.
- Missing dependencies, which returns stale values or stale functions.
- Using `useCallback` without `memo` on the child, which does nothing.
- Expecting `useMemo` to be a semantic guarantee (for example, to keep an object identity forever). Use `useRef` or state for that.
- Memoizing cheap calculations, where the comparison costs about as much as the calculation.

### Interview Tip

Explain that `useMemo` caches **values**, `useCallback` caches **functions**, and both preserve **referential equality** between renders. Stress that stable references only matter when **compared** (`memo`, dependency arrays). Mention measuring before optimizing and the **React Compiler** as the modern direction.

## Key Takeaways

- `useMemo` caches a computed value. `useCallback` caches a function.
- Both recompute only when dependencies change.
- They help with expensive calculations and stable references for `memo` children and dependencies.
- They are optimizations. Code must work correctly without them.
- The React Compiler removes most of the need for manual memoization.

## References

- [React – useMemo](https://react.dev/reference/react/useMemo)
- [React – useCallback](https://react.dev/reference/react/useCallback)
- [React – memo](https://react.dev/reference/react/memo)
- [React – Removing Effect Dependencies](https://react.dev/learn/removing-effect-dependencies)
- [React – React Compiler](https://react.dev/learn/react-compiler)
