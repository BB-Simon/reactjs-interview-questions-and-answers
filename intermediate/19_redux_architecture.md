# Question 19: What Is Redux, and How Does Its Architecture Work?

**Level:** Intermediate

**Category:** State Management / Redux

**Difficulty:** Intermediate

## Question

What is Redux, why does it exist, what are its core principles, and how does data flow through a Redux application (store, actions, reducers, dispatch, selectors, middleware)?

## Answer

**Redux** is a **predictable state container** for JavaScript apps. It keeps global application state in a **single store** and only allows changes through a strict, one-way flow:

1. The UI **dispatches** an **action**, a plain object that describes *what happened* (`{ type: "cart/itemAdded", payload: {...} }`).
2. The store runs the **reducer**, a pure function `(state, action) => newState`.
3. The store saves the new state and **notifies subscribers**.
4. Components that **select** changed data re-render.

**Three core principles:**
1. **Single source of truth:** global state lives in one store (a single object tree).
2. **State is read-only:** the only way to change it is to dispatch an action.
3. **Changes are made with pure functions:** reducers compute new state immutably, with no side effects.

**Why it exists:** as apps grow, it gets hard to understand **when, where, why and how** shared state changed. Redux makes every change **explicit, traceable and debuggable** (action logs, time-travel debugging), and it centralizes update logic.

Today, Redux should be written with **Redux Toolkit (RTK)**, the official recommended approach. Hand-written "classic Redux" (switch statements, action type constants, `createStore`) is considered legacy.

### Detailed Explanation

#### Core building blocks

| Concept | What it is | Example |
|---|---|---|
| **Store** | Holds the state tree and exposes `getState`, `dispatch` and `subscribe` | `configureStore({ reducer })` |
| **Action** | A plain object with a `type` (and usually a `payload`) | `{ type: "todos/added", payload: "Learn Redux" }` |
| **Action creator** | A function that returns an action | `todoAdded("Learn Redux")` |
| **Reducer** | A pure function `(state, action) => newState` | `todosReducer` |
| **Dispatch** | Sends an action to the store | `dispatch(todoAdded(...))` |
| **Selector** | A function that reads or derives data from state | `state => state.todos.filter(t => !t.done)` |
| **Middleware** | Intercepts dispatched actions, for side effects, logging and async | `redux-thunk`, listener middleware |

#### Data flow step by step

1. **Initial setup:** the store calls the root reducer once to build the initial state. The UI renders using selectors.
2. **Something happens:** the user clicks "Add to cart."
3. **Dispatch:** `dispatch({ type: "cart/itemAdded", payload: { id: "42" } })`.
4. **Middleware** (optional) sees the action first. It can log it, call APIs or dispatch other actions.
5. **Reducer** computes the new state from the old state and the action.
6. **Store** replaces its state and notifies subscribers.
7. **React-Redux** re-runs each component's `useSelector`. Components whose selected value changed (by reference, `===`) re-render.

#### Why reducers must be pure and immutable

- **Predictability:** the same state plus the same action always gives the same result, which makes tests trivial.
- **Change detection:** React-Redux compares **references**. If you mutate the existing object, the reference doesn't change and the UI doesn't update.
- **Time travel:** DevTools can replay actions because the reducers have no side effects.

#### Where async logic goes

Reducers can't make API calls. Async logic lives in **middleware**:
- **Thunks:** functions dispatched like actions, which receive `dispatch` and `getState`.
- **Listener middleware:** reacts to actions, for example "when X happens, do Y."
- **RTK Query:** a complete data-fetching and caching layer.

#### Classic Redux vs Redux Toolkit (preview)

```js
// Classic Redux (legacy style)
const ADD_TODO = "todos/add";
const addTodo = (text) => ({ type: ADD_TODO, payload: text });
function todosReducer(state = [], action) {
  switch (action.type) {
    case ADD_TODO:
      return [...state, { text: action.payload, done: false }];
    default:
      return state;
  }
}
```

```ts
// Redux Toolkit (modern)
const todosSlice = createSlice({
  name: "todos",
  initialState: [] as Todo[],
  reducers: {
    todoAdded(state, action: PayloadAction<string>) {
      state.push({ text: action.payload, done: false }); // Immer makes this safe
    },
  },
});
```

### How It Works Behind the Scenes

1. The store holds one state tree and a root reducer. `dispatch(action)` passes the action through middleware, then calls `reducer(state, action)` to compute the next state.
2. After each dispatch, the store notifies all subscribers.
3. `react-redux` subscribes components through `useSyncExternalStore`: each `useSelector` re-runs its selector and re-renders only if the selected value changed (`===` by default).
4. Immutability lets selectors and React compare references cheaply.

### Code Example

A minimal Redux store built by hand (no libraries), to show how it works internally:

```ts
type Action = { type: string; payload?: unknown };
type Reducer<S> = (state: S | undefined, action: Action) => S;
type Listener = () => void;

function createMiniStore<S>(reducer: Reducer<S>) {
  let state = reducer(undefined, { type: "@@INIT" });
  const listeners = new Set<Listener>();

  return {
    getState: () => state,
    dispatch(action: Action) {
      state = reducer(state, action);         // compute the next state
      listeners.forEach((listener) => listener()); // notify subscribers
    },
    subscribe(listener: Listener) {
      listeners.add(listener);
      return () => listeners.delete(listener); // unsubscribe
    },
  };
}

// Reducer
type CounterState = { value: number };
const counterReducer: Reducer<CounterState> = (state = { value: 0 }, action) => {
  switch (action.type) {
    case "counter/incremented":
      return { value: state.value + 1 };
    case "counter/added":
      return { value: state.value + (action.payload as number) };
    default:
      return state;
  }
};

const store = createMiniStore(counterReducer);
store.subscribe(() => console.log("State changed:", store.getState()));

store.dispatch({ type: "counter/incremented" }); // State changed: { value: 1 }
store.dispatch({ type: "counter/added", payload: 5 }); // State changed: { value: 6 }
```

Connecting to React (this is what `react-redux` does in a more optimized way):

```tsx
import { useSyncExternalStore } from "react";

function useMiniSelector<T>(selector: (state: CounterState) => T): T {
  return useSyncExternalStore(store.subscribe, () => selector(store.getState()));
}

function CounterDisplay() {
  const value = useMiniSelector((state) => state.value);
  return <p>Value: {value}</p>;
}
```

### Code Explanation

- **`createMiniStore`** keeps the state in a closure, applies the reducer on `dispatch` and notifies listeners. That is Redux's core in about 15 lines.
- The `@@INIT` action lets each reducer return its **initial state**.
- **`counterReducer`** returns **new objects** and never mutates. Unknown actions return the current state unchanged.
- **`useSyncExternalStore`** is React's official Hook for subscribing to external stores. It re-renders the component when the selected snapshot changes, and is safe with concurrent rendering. `react-redux`'s `useSelector` is built on it.

### Visual Diagram

```mermaid
flowchart LR
    UI["React UI<br/>(useSelector reads state)"] -->|"user event"| D["dispatch(action)"]
    D --> MW["Middleware<br/>(thunks, listeners, logging)"]
    MW -->|"async: API call,<br/>dispatch more actions"| API["Server API"]
    API --> MW
    MW --> R["Root reducer<br/>(state, action) => newState"]
    R --> S["Store<br/>(single state tree)"]
    S -->|"notify subscribers"| SEL["Selectors run<br/>compare by reference"]
    SEL -->|"changed? re-render"| UI
```

**Explanation:** data flows in **one direction**. The UI dispatches actions. Middleware can perform side effects and dispatch additional actions. Reducers compute the new state. The store notifies subscribers. Selectors decide which components need to re-render. Because every change is an action, you can log, replay and inspect the history of the app's state.

### Real-World Example

An enterprise trading dashboard uses Redux for complex client state: open orders, layout configuration, user preferences and WebSocket-driven market updates. Every change is an action, so support engineers can attach the **Redux DevTools action log** to bug reports and **replay** exactly what happened.

### Best Practices

- Use **Redux Toolkit** for all Redux code.
- Keep reducers pure, and put side effects in thunks, listeners or RTK Query.
- Model actions as **events** ("orderSubmitted"), not setters ("setOrderStatus").
- Keep the state **minimal and normalized**. Derive data with memoized selectors.
- Store **only global client state** in Redux. Use RTK Query or TanStack Query for server data.

### Common Mistakes

- Mutating state in classic reducers.
- Putting every piece of state (form inputs, modal flags) in Redux.
- API calls inside reducers.
- Selecting large objects (`useSelector(state => state)`), which causes re-renders on any change.
- Writing new code in legacy style (`createStore`, `connect`, switch statements).

### Interview Tip

Explain the **three principles**, draw the **one-way data flow**, and explain **why purity and immutability matter** (predictability, change detection, time travel). Then say: *"Today I'd use Redux Toolkit, and RTK Query or TanStack Query for server data."* This shows both the fundamentals and modern practice.

## Key Takeaways

- Redux is a predictable, centralized state container with one-way data flow.
- Actions describe events, reducers compute new state, and the store notifies subscribers.
- Reducers must be pure and immutable. Async logic lives in middleware.
- Selectors give fine-grained subscriptions in React.
- Use Redux Toolkit. Classic hand-written Redux is legacy.

## References

- [Redux – Core Concepts and Data Flow](https://redux.js.org/tutorials/fundamentals/part-2-concepts-data-flow)
- [Redux – Three Principles](https://redux.js.org/understanding/thinking-in-redux/three-principles)
- [Redux – Why Redux Toolkit is How To Use Redux Today](https://redux.js.org/introduction/why-rtk-is-redux-today)
- [Redux – Style Guide](https://redux.js.org/style-guide/)
- [React – useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore)
