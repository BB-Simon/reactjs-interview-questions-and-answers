# Question 12: What Is State in React?

**Level:** Basic

**Category:** Props and State

**Difficulty:** Beginner

## Question

What is state in React? Why can't we just use regular variables, and what happens when state changes?

## Answer

**State** is a component's **memory**: data that belongs to a component, can **change over time** (usually because of user interaction or network responses), and affects what the component renders.

When you update state with its setter function, React:

1. **Stores the new value** (outside your component function, in React's internal structures).
2. **Schedules a re-render** of that component.
3. **Calls your component again**, which now reads the new value and returns new JSX.
4. **Updates the DOM** where the output changed.

Regular variables cannot do this. They are reset on every render (because the function runs again), and changing them does not tell React to re-render.

### Detailed Explanation

#### Why regular variables do not work

```tsx
function Counter() {
  let count = 0;

  function handleClick() {
    count = count + 1; // changes the local variable...
    console.log(count); // logs 1, 2, 3 ... (until the next render)
  }

  return <button onClick={handleClick}>Count: {count}</button>; // always shows 0
}
```

Two problems:

1. **Changing a local variable does not trigger a render.** React does not know anything changed.
2. **Local variables do not persist.** Even if something else re-renders the component, `let count = 0` runs again.

`useState` solves both: it keeps the value **between renders** and its setter **triggers a render**.

#### State as a snapshot

In each render, state is a **fixed value**, like a snapshot. Calling the setter does **not** change the variable in the current render. It asks React for a *new* render with the new value.

```tsx
function Example() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
    console.log(count); // still 0: this render's snapshot
  }
  // ...
}
```

#### What should (and should not) be state

Ask three questions (from "Thinking in React"):

1. **Does it stay the same over time?** Then it is not state (it is a constant).
2. **Is it passed in from a parent via props?** Then it is not state.
3. **Can you compute it from existing state or props?** Then it is **not** state. Derive it during render.

```tsx
// ❌ Redundant state
const [items, setItems] = useState<Item[]>([]);
const [itemCount, setItemCount] = useState(0); // must be kept in sync manually

// ✅ Derived value
const [items, setItems] = useState<Item[]>([]);
const itemCount = items.length; // always correct
```

#### State is local and isolated

Each **instance** of a component has its own state. Rendering `<Counter />` twice gives you two independent counters. State is tied to the component's **position in the tree**. If the component is removed (unmounted), its state is destroyed.

#### State must be treated as immutable

For objects and arrays, create **new** values instead of mutating:

```tsx
// ❌ Mutation: React may not detect a change (same reference)
user.name = "Grace";
setUser(user);

// ✅ New object
setUser({ ...user, name: "Grace" });

// ✅ New array
setTodos([...todos, newTodo]);                           // add
setTodos(todos.filter((t) => t.id !== id));              // remove
setTodos(todos.map((t) => (t.id === id ? { ...t, done: true } : t))); // update
```

React compares old and new state with `Object.is`. If you mutate and pass the same object, React sees no change and may skip the update.

#### Types of state you will meet

| Kind | Example | Where it usually lives |
|---|---|---|
| Local UI state | Is the dropdown open? Input text | `useState` in the component |
| Shared UI state | Selected theme, sidebar state | Lifted state, Context, Zustand |
| Server state | Users from an API | TanStack Query, RTK Query, framework loaders |
| URL state | Current page, filters, search query | The router (URL params) |
| Form state | Field values, validation errors | Component state, form libraries, Actions |

### How It Works Behind the Scenes

1. `useState` stores its value on the component's fiber, in the Hook slot matching its call order.
2. Calling the setter doesn't change the current variable. It enqueues an update and schedules a re-render.
3. On the next render, React processes the queued updates and returns the new value from `useState`.
4. If the new value is identical (`Object.is`) to the current one, React can bail out without re-rendering children.

### Code Example

A toggleable FAQ item with object state:

```tsx
import { useState } from "react";

type FaqItemProps = { question: string; answer: string };

export function FaqItem({ question, answer }: FaqItemProps) {
  const [isOpen, setIsOpen] = useState(false);
  const [feedback, setFeedback] = useState<{ helpful: boolean | null; count: number }>({
    helpful: null,
    count: 0,
  });

  function vote(helpful: boolean) {
    setFeedback((previous) => ({ helpful, count: previous.count + 1 }));
  }

  return (
    <div className="faq-item">
      <button aria-expanded={isOpen} onClick={() => setIsOpen((open) => !open)}>
        {question}
      </button>

      {isOpen && (
        <div>
          <p>{answer}</p>
          <p>Was this helpful?</p>
          <button onClick={() => vote(true)}>Yes</button>
          <button onClick={() => vote(false)}>No</button>
          {feedback.helpful !== null && (
            <p>Thanks for your feedback! ({feedback.count} votes from you)</p>
          )}
        </div>
      )}
    </div>
  );
}
```

### Code Explanation

- **`isOpen`** is boolean state. Clicking the question toggles it with an updater (`open => !open`), which always works from the latest value.
- **`aria-expanded`** reflects the state for assistive technology.
- **`feedback`** is object state. `vote` creates a **new object** with the spread pattern. It never mutates `previous`.
- When `isOpen` is `false`, the answer block is not rendered at all (conditional rendering).
- Each `FaqItem` on a page has **its own** `isOpen` and `feedback`. Opening one does not open the others.

### Visual Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant C as FaqItem (render 1, isOpen=false)
    participant R as React
    participant D as DOM

    U->>C: clicks question button
    C->>R: setIsOpen(open => !open)
    R->>R: queue update, schedule re-render
    R->>C: call FaqItem again (render 2, isOpen=true)
    C-->>R: returns new JSX with answer block
    R->>R: compare with previous output
    R->>D: insert answer paragraph and buttons
```

**Explanation:** a state setter does not change anything immediately. It **queues an update**. React then re-runs the component function, gets new JSX, compares it with the previous output and applies only the differences to the DOM. Render 1 always sees `isOpen=false`. Only render 2 sees `true`.

### Real-World Example

- A **modal** stores `isOpen` in state.
- A **search box** stores the current query text.
- A **multi-step form** stores the current step and the entered values.
- A **tab component** stores the active tab index.

Server data (like a list of products) can technically live in `useState` too. In real apps it is usually better handled by a data-fetching library that adds caching and refetching.

### Best Practices

- Keep state **minimal**. Derive everything you can.
- Keep state **as close as possible** to where it is used (colocation).
- Treat state as **immutable**. Always create new objects and arrays.
- Use the **updater function** form when the new value depends on the previous one.
- Group related values that always change together. Split unrelated values into separate `useState` calls.

### Common Mistakes

- Storing derived data in state and forgetting to keep it in sync.
- Mutating arrays or objects (`push`, `splice`, direct assignment) and expecting a re-render.
- Reading state right after setting it and expecting the new value.
- Putting everything in global state when it only matters to one component.

### Interview Tip

Make sure to say: **state is a component's memory, it persists between renders, updating it triggers a re-render, and it behaves like a snapshot within one render.** Interviewers like to hear the "can it be derived?" rule and the immutability requirement.

## Key Takeaways

- State is data that changes over time and affects rendering.
- `useState` preserves values between renders and its setter triggers re-renders.
- Within a render, state is a fixed snapshot.
- Do not store values that can be derived. Never mutate state.
- Each component instance has its own isolated state.

## References

- [React – State: A Component's Memory](https://react.dev/learn/state-a-components-memory)
- [React – State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)
- [React – Updating Objects in State](https://react.dev/learn/updating-objects-in-state)
- [React – Updating Arrays in State](https://react.dev/learn/updating-arrays-in-state)
- [React – Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
