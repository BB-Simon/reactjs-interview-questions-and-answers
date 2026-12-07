# Question 14: How Does `useState` Work?

**Level:** Basic

**Category:** Hooks

**Difficulty:** Beginner

## Question

How does the `useState` Hook work? What is the difference between passing a value and passing a function to the setter, and why do multiple `setCount(count + 1)` calls only increase the count by one?

## Answer

`useState` adds a state variable to a function component:

```tsx
const [state, setState] = useState(initialState);
```

- It returns an array with two items: the **current state value** for this render and a **setter function**.
- `initialState` is used **only on the first render**. On later renders, React ignores it and returns the stored value.
- Calling `setState(newValue)` **queues** an update and schedules a re-render. It does **not** change `state` in the current render.
- Calling `setState(previous => next)` (an **updater function**) computes the next state from the **latest queued state**, which is necessary when you update several times in a row or when the next value depends on the previous one.

Multiple `setCount(count + 1)` calls in one event handler all read the **same** `count` from the current render's snapshot. With `count = 0`, they all mean "set to 1." With updaters (`setCount(c => c + 1)`), React applies them in sequence: 0 → 1 → 2 → 3.

### Detailed Explanation

#### How React remembers state

React stores Hook state on the component's **Fiber** (its internal record) as an ordered list. On each render, React walks through your `useState` calls **in order** and hands back the matching stored value:

```text
Render: Profile()
  useState("Ada")  → hook #1 → "Ada"
  useState(36)     → hook #2 → 36
  useState(false)  → hook #3 → false
```

This is why Hooks must be called in the **same order every render** (the Rules of Hooks). React matches state by **call order**, not by variable name.

#### The setter and the update queue

When you call `setCount(...)`:

1. React adds an update to that Hook's **queue**.
2. React schedules a re-render. Updates inside the same event (and, since React 18, inside promises, timeouts and so on) are **batched** into one render.
3. During the next render, React processes the queue in order to compute the new state.
4. If the new state is **identical** (`Object.is`) to the current state, React may skip re-rendering the children.

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClickWrong() {
    setCount(count + 1); // queue: "replace with 1"
    setCount(count + 1); // queue: "replace with 1"
    setCount(count + 1); // queue: "replace with 1"
    // Result after re-render: 1
  }

  function handleClickRight() {
    setCount((c) => c + 1); // queue: c => c + 1
    setCount((c) => c + 1); // queue: c => c + 1
    setCount((c) => c + 1); // queue: c => c + 1
    // React runs them in order: 0 → 1 → 2 → 3. Result: 3
  }
  // ...
}
```

#### Lazy initialization

If the initial value is expensive to compute, pass a **function**:

```tsx
// ❌ Runs JSON.parse on every render (the result is ignored after the first one)
const [todos, setTodos] = useState(JSON.parse(localStorage.getItem("todos") ?? "[]"));

// ✅ The initializer function runs only on the first render
const [todos, setTodos] = useState(() => JSON.parse(localStorage.getItem("todos") ?? "[]"));
```

Note: pass the function itself (`useState(createInitial)`), not its result (`useState(createInitial())`).

#### Replacing, not merging

Unlike class `setState`, the `useState` setter **replaces** the value. For objects, spread the old values yourself:

```tsx
const [form, setForm] = useState({ email: "", password: "" });
setForm((previous) => ({ ...previous, email: "ada@example.com" }));
```

#### TypeScript tips

```tsx
const [name, setName] = useState("");                  // inferred: string
const [user, setUser] = useState<User | null>(null);   // explicit union when starting with null
const [ids, setIds] = useState<string[]>([]);          // explicit for empty arrays
```

#### Resetting state with a `key`

State is tied to the component's position. Changing a component's `key` makes React treat it as a **new** component and resets its state:

```tsx
<ProfileForm key={userId} userId={userId} />
```

### How It Works Behind the Scenes

1. Each component's fiber has a linked list of Hooks. `useState` reads its slot by **call order**, which is why Hooks must be called unconditionally.
2. Each state Hook has an update queue. `setX(value)` or `setX(fn)` pushes an update and schedules a render with a priority (lane).
3. During the next render, React applies queued updates in order: updater functions receive the latest pending state.
4. Updates from the same event are **batched** into one render. If the final value is unchanged, React may skip rendering the children.

### Code Example

```tsx
import { useState } from "react";

type Todo = { id: string; text: string; done: boolean };

export function TodoApp() {
  const [todos, setTodos] = useState<Todo[]>(() => [
    { id: crypto.randomUUID(), text: "Learn useState", done: false },
  ]);
  const [draft, setDraft] = useState("");

  function addTodo() {
    const text = draft.trim();
    if (!text) return;
    setTodos((previous) => [...previous, { id: crypto.randomUUID(), text, done: false }]);
    setDraft("");
  }

  function toggleTodo(id: string) {
    setTodos((previous) =>
      previous.map((todo) => (todo.id === id ? { ...todo, done: !todo.done } : todo))
    );
  }

  const remaining = todos.filter((todo) => !todo.done).length;

  return (
    <div>
      <input
        value={draft}
        onChange={(event) => setDraft(event.target.value)}
        placeholder="What needs to be done?"
        aria-label="New todo"
      />
      <button onClick={addTodo}>Add</button>

      <ul>
        {todos.map((todo) => (
          <li key={todo.id}>
            <label>
              <input type="checkbox" checked={todo.done} onChange={() => toggleTodo(todo.id)} />
              {todo.text}
            </label>
          </li>
        ))}
      </ul>

      <p>{remaining} item(s) left</p>
    </div>
  );
}
```

### Code Explanation

- **`useState<Todo[]>(() => [...])`**: a lazy initializer creates the first todo only once. The generic type documents the shape.
- **`draft`**: a separate piece of state for the input text. The input is **controlled**: its value comes from state, and `onChange` updates state.
- **`addTodo`**: uses the updater form (`previous => [...previous, newTodo]`) and creates a **new array**. It then clears the draft. Both updates are **batched** into one re-render.
- **`toggleTodo`**: `map` returns a new array, and the changed item is a new object. Unchanged items keep their identity.
- **`remaining`** is **derived** during render. It is not stored in state.

**Expected behavior:** typing updates the input. "Add" appends a todo and clears the field. Checking a box toggles it and updates the "items left" count.

### Visual Diagram

```mermaid
flowchart TD
    A["Render 1: useState(0) returns count = 0"] --> B["User clicks button"]
    B --> C["Event handler runs:<br/>setCount(c => c + 1) x3"]
    C --> D["Update queue on the Hook:<br/>c+1, c+1, c+1"]
    D --> E["React batches updates<br/>schedules ONE re-render"]
    E --> F["Render 2: process queue<br/>0 → 1 → 2 → 3"]
    F --> G["useState returns count = 3"]
    G --> H{"Output changed?"}
    H -->|"Yes"| I["Commit: update DOM text"]
    H -->|"No"| J["Skip DOM changes"]
```

**Explanation:** setters do not change state immediately. They push updates onto a **queue** attached to the Hook. React batches all updates from the same event and performs **one** re-render. During that render, it applies the queued updates **in order** to compute the new value. Then it compares the output and updates the DOM only if something changed.

### Real-World Example

`useState` is used for anything local and interactive: toggling a dropdown, tracking an input's value, the current step of a wizard, the selected row in a table. For complex state with many related transitions (like a shopping cart with add, remove and apply-coupon actions), teams often move to `useReducer`.

### Best Practices

- Use the **updater form** when the next state depends on the previous state.
- Use **lazy initialization** for expensive initial values.
- Keep separate `useState` calls for unrelated values. Use one object when values always change together.
- Never mutate state. Create new objects and arrays.
- Use `key` to reset a component's state intentionally.

### Common Mistakes

- Expecting `state` to change right after calling the setter (`setCount(5); console.log(count)` logs the old value).
- Calling the setter during render without a condition, which causes an infinite loop (React reports "Too many re-renders").
- Passing `useState(expensiveFunction())` instead of `useState(expensiveFunction)`.
- Storing functions in state: `setFn(myFunction)` treats `myFunction` as an updater. Use `setFn(() => myFunction)`.

### Interview Tip

Expect follow-ups like *"What does this log?"* or *"Why does the count only go up by one?"* Explain the **snapshot** model, the **update queue** and **batching**. Mentioning that React stores Hooks by **call order** on the Fiber connects `useState` to the Rules of Hooks and shows deeper understanding.

## Key Takeaways

- `useState` returns `[value, setter]`. The initial value is used only once.
- Setters queue updates and trigger a batched re-render. They do not mutate the current value.
- Use updater functions for sequential or dependent updates.
- Lazy initializers avoid repeated expensive work.
- React stores Hook state by call order, which is why Hook order must be stable.

## References

- [React – useState](https://react.dev/reference/react/useState)
- [React – State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)
- [React – Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)
- [React – Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
