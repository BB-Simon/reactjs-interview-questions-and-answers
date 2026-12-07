# Question 15: What Is `useReducer`, and When Should You Use It Instead of `useState`?

**Level:** Intermediate

**Category:** Hooks / State Management

**Difficulty:** Intermediate

## Question

How does `useReducer` work? When is it a better choice than `useState`, and how does it relate to Redux?

## Answer

`useReducer` manages state with a **reducer function**: a pure function that takes the **current state** and an **action** (an object describing what happened) and returns the **next state**:

```tsx
const [state, dispatch] = useReducer(reducer, initialState);
dispatch({ type: "added", text: "Buy milk" });
```

Instead of calling setters with new values (`setItems(...)`), you **dispatch actions** that describe **what happened**, and the reducer decides **how the state changes**.

Use `useReducer` when:
- State has **several related values** that change together (for example `status`, `data` and `error`).
- The **next state depends on the previous state** in complex ways.
- There are **many different update types** (add, edit, delete, reorder, reset...).
- You want state logic that is **testable in isolation** (the reducer is a plain function) and **centralized** instead of scattered across event handlers.
- You want to pass a single stable `dispatch` down instead of many callbacks.

`useState` is still the better choice for simple, independent values. `useReducer` uses the **same idea as Redux reducers**, but the state is **local to the component**. Combined with Context, it can manage shared state for a subtree.

### Detailed Explanation

#### Anatomy

```tsx
type State = { count: number };
type Action = { type: "increment" } | { type: "decrement" } | { type: "reset"; value: number };

function counterReducer(state: State, action: Action): State {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    case "decrement":
      return { count: state.count - 1 };
    case "reset":
      return { count: action.value };
    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(counterReducer, { count: 0 });
  return (
    <>
      <p>{state.count}</p>
      <button onClick={() => dispatch({ type: "increment" })}>+</button>
      <button onClick={() => dispatch({ type: "reset", value: 0 })}>Reset</button>
    </>
  );
}
```

#### Reducer rules

1. **Pure:** no API calls, no timers, no mutation of arguments. The same inputs give the same output. (In Strict Mode, React calls reducers twice in development to catch impurity.)
2. **Immutable updates:** return **new** objects and arrays. Returning the same state object tells React "nothing changed," and React may bail out.
3. **Actions describe events:** prefer `"task_added"` / `"added"` over `"setTasks"`. One user interaction should ideally be one action.
4. **Handle unknown actions:** with TypeScript discriminated unions, the compiler ensures every case is handled.

#### Lazy initialization

```tsx
const [state, dispatch] = useReducer(reducer, userId, createInitialState);
// createInitialState(userId) runs only on the first render
```

#### `useState` vs `useReducer`

| | `useState` | `useReducer` |
|---|---|---|
| Best for | Simple, independent values | Complex, related state and many transitions |
| Update style | `setX(newValue)` | `dispatch({ type, ...payload })` |
| Where the logic lives | In event handlers | Centralized in the reducer |
| Testing | Through the component | The reducer can be unit-tested alone |
| Passing to children | One callback per action | A single stable `dispatch` |
| Debugging | Log in each handler | Log each action in one place |

Under the hood, `useState` is implemented as a special case of `useReducer` (with a built-in "set" reducer).

#### `useReducer` + Context (scalable local state)

```tsx
const TasksContext = createContext<Task[] | null>(null);
const TasksDispatchContext = createContext<React.Dispatch<TaskAction> | null>(null);

export function TasksProvider({ children }: { children: React.ReactNode }) {
  const [tasks, dispatch] = useReducer(tasksReducer, initialTasks);
  return (
    <TasksContext value={tasks}>
      <TasksDispatchContext value={dispatch}>{children}</TasksDispatchContext>
    </TasksContext>
  );
}
```

Splitting state and dispatch into two contexts means components that only dispatch (like an "Add" button) **don't re-render** when the tasks change, because `dispatch` is stable.

#### Relation to Redux

| | `useReducer` | Redux (Toolkit) |
|---|---|---|
| Scope | One component (or a subtree with Context) | App-wide store |
| Middleware | None | Thunks, listeners, logging |
| DevTools | React DevTools only | Redux DevTools (time travel) |
| Selectors with fine-grained subscriptions | No (Context re-renders all consumers) | Yes (`useSelector`) |
| Async logic | In handlers or effects | Thunks, RTK Query |

### How It Works Behind the Scenes

1. `useReducer` stores the state and a queue of dispatched **actions** in its Hook slot.
2. `dispatch(action)` enqueues the action and schedules a render. `dispatch` is stable for the component's lifetime.
3. During the next render, React runs `reducer(state, action)` for each queued action in order to compute the new state.
4. Reducers must be pure, because React may call them more than once (for example in Strict Mode or when rebasing updates).

### Code Example

A shopping cart managed with `useReducer`:

```tsx
import { useReducer } from "react";

type CartItem = { id: string; name: string; price: number; quantity: number };

type CartState = { items: CartItem[]; coupon: string | null };

type CartAction =
  | { type: "item_added"; item: Omit<CartItem, "quantity"> }
  | { type: "item_removed"; id: string }
  | { type: "quantity_changed"; id: string; quantity: number }
  | { type: "coupon_applied"; code: string }
  | { type: "cart_cleared" };

const initialCart: CartState = { items: [], coupon: null };

export function cartReducer(state: CartState, action: CartAction): CartState {
  switch (action.type) {
    case "item_added": {
      const existing = state.items.find((item) => item.id === action.item.id);
      if (existing) {
        return {
          ...state,
          items: state.items.map((item) =>
            item.id === action.item.id ? { ...item, quantity: item.quantity + 1 } : item
          ),
        };
      }
      return { ...state, items: [...state.items, { ...action.item, quantity: 1 }] };
    }
    case "item_removed":
      return { ...state, items: state.items.filter((item) => item.id !== action.id) };
    case "quantity_changed":
      if (action.quantity <= 0) {
        return { ...state, items: state.items.filter((item) => item.id !== action.id) };
      }
      return {
        ...state,
        items: state.items.map((item) =>
          item.id === action.id ? { ...item, quantity: action.quantity } : item
        ),
      };
    case "coupon_applied":
      return { ...state, coupon: action.code.toUpperCase() };
    case "cart_cleared":
      return initialCart;
  }
}

export function Cart() {
  const [cart, dispatch] = useReducer(cartReducer, initialCart);

  const subtotal = cart.items.reduce((sum, item) => sum + item.price * item.quantity, 0);
  const discount = cart.coupon === "SAVE10" ? subtotal * 0.1 : 0;

  return (
    <section>
      <button onClick={() => dispatch({ type: "item_added", item: { id: "mug", name: "Mug", price: 12 } })}>
        Add mug
      </button>
      <ul>
        {cart.items.map((item) => (
          <li key={item.id}>
            {item.name} × {item.quantity}{" "}
            <button onClick={() => dispatch({ type: "quantity_changed", id: item.id, quantity: item.quantity - 1 })}>
              −
            </button>
            <button onClick={() => dispatch({ type: "item_removed", id: item.id })}>Remove</button>
          </li>
        ))}
      </ul>
      <button onClick={() => dispatch({ type: "coupon_applied", code: "save10" })}>Apply SAVE10</button>
      <p>Subtotal: ${subtotal.toFixed(2)} · Discount: ${discount.toFixed(2)}</p>
      <p>Total: ${(subtotal - discount).toFixed(2)}</p>
      <button onClick={() => dispatch({ type: "cart_cleared" })}>Clear cart</button>
    </section>
  );
}
```

```ts
// cartReducer.test.ts – reducers are easy to unit test
import { describe, expect, it } from "vitest";
import { cartReducer } from "./Cart";

describe("cartReducer", () => {
  it("increments quantity when adding an existing item", () => {
    const state = { items: [{ id: "mug", name: "Mug", price: 12, quantity: 1 }], coupon: null };
    const next = cartReducer(state, { type: "item_added", item: { id: "mug", name: "Mug", price: 12 } });
    expect(next.items[0].quantity).toBe(2);
    expect(next).not.toBe(state); // immutability: a new object
  });
});
```

### Code Explanation

- **`CartAction`** is a **discriminated union**. TypeScript knows which fields exist for each `type`, and the `switch` is checked for completeness.
- **The reducer** contains all the cart rules (merging duplicates, removing at quantity 0, normalizing coupon codes) in one place. Event handlers only describe **what happened**.
- **Immutable updates** (`map`, `filter`, spread) create new arrays and objects for changed parts only.
- **Derived values** (`subtotal`, `discount`) are computed during render, not stored in state.
- **Testing:** the reducer is a pure function, so the test runs without rendering any component.

### Visual Diagram

```mermaid
flowchart LR
    UI["UI event<br/>(click Add)"] -->|"dispatch(action)"| D["dispatch"]
    D --> RQ["React queues the action"]
    RQ --> RED["reducer(state, action)<br/>pure function"]
    S["Current state"] --> RED
    RED --> NS["Next state (new object)"]
    NS --> RR["Component re-renders"]
    RR --> UI
```

**Explanation:** the UI never changes state directly. It **dispatches actions**. During the next render, React runs the reducer with the current state and each queued action to compute the next state, then re-renders. All state transitions go through one predictable function. This is the same one-way flow that Redux uses, on a local scale.

### Real-World Example

- **Multi-step forms or wizards** (`next`, `back`, `field_changed`, `submitted`, `failed`).
- **Data fetching state machines** (`fetch_started`, `fetch_succeeded`, `fetch_failed`).
- **Complex editors** (undo and redo stacks, selection, history).
- **Shopping carts, kanban boards and game state.**

### Best Practices

- Model actions as **events** ("item_added") rather than setters ("set_items").
- Keep reducers **pure**. Put side effects in event handlers or effects.
- Use **TypeScript discriminated unions** for actions.
- Unit-test reducers separately.
- Combine with Context (separate state and dispatch contexts) for subtree-wide state.
- Use **Immer** (`use-immer`) if nested immutable updates get verbose.

### Common Mistakes

- Mutating state in the reducer (`state.items.push(...)`, then `return state`).
- Doing side effects (API calls, `localStorage`) inside reducers.
- Using `useReducer` for a single boolean. That is overkill.
- Forgetting to return state for unhandled actions (in JavaScript without exhaustive types).
- Reading `state` right after `dispatch` and expecting the new value (it is still a snapshot).

### Interview Tip

Explain **actions → reducer → new state**, the **purity and immutability** requirements, and **when to choose it over `useState`** (related values, many transitions, testability). Comparing it with Redux, and showing the **reducer + Context** pattern with split contexts, demonstrates strong architectural understanding.

## Key Takeaways

- `useReducer` centralizes state transitions in a pure reducer function.
- Dispatch actions that describe events, and the reducer computes the next state.
- Best for complex, related state with many update types.
- Reducers are easy to unit test and debug.
- `useReducer` + Context gives Redux-like patterns for a subtree.

## References

- [React – useReducer](https://react.dev/reference/react/useReducer)
- [React – Extracting State Logic into a Reducer](https://react.dev/learn/extracting-state-logic-into-a-reducer)
- [React – Scaling Up with Reducer and Context](https://react.dev/learn/scaling-up-with-reducer-and-context)
- [Redux – Reducers](https://redux.js.org/tutorials/fundamentals/part-3-state-actions-reducers)
