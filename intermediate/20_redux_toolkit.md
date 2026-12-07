# Question 20: What Is Redux Toolkit, and How Do You Use It?

**Level:** Intermediate

**Category:** State Management / Redux

**Difficulty:** Intermediate

## Question

What is Redux Toolkit (RTK)? Explain `configureStore`, `createSlice`, `createAsyncThunk`, typed Hooks and RTK Query, and how RTK solves the problems of classic Redux.

## Answer

**Redux Toolkit** is the **official, recommended way to write Redux**. It packages the best practices into a few APIs and removes most of the boilerplate of classic Redux:

| API | What it does |
|---|---|
| **`configureStore`** | Creates the store with good defaults: combines slice reducers, adds the thunk middleware, enables Redux DevTools, and adds development checks for **accidental mutations** and **non-serializable values** |
| **`createSlice`** | Defines a slice of state: its initial state, reducers and **auto-generated action creators and action types**. Uses **Immer**, so you can write "mutating" code that produces immutable updates. |
| **`createAsyncThunk`** | Creates a thunk for async logic that dispatches `pending`, `fulfilled` and `rejected` actions automatically |
| **`createEntityAdapter`** | Helpers for **normalized** collections (`ids` + `entities`) with CRUD reducers and selectors |
| **`createSelector`** | Memoized selectors (re-exported from Reselect) |
| **`createListenerMiddleware`** | Runs side effects in response to actions (a lightweight alternative to sagas) |
| **RTK Query** (`createApi`) | A complete **data fetching and caching** layer: auto-generated Hooks, caching, invalidation through tags, polling and optimistic updates |

RTK solves classic Redux's main complaints: too much boilerplate, accidental mutations, complex store setup and having to hand-write async and data-fetching logic.

### Detailed Explanation

#### `createSlice` and Immer

```ts
import { createSlice, type PayloadAction } from "@reduxjs/toolkit";

type Todo = { id: string; text: string; done: boolean };

const todosSlice = createSlice({
  name: "todos",
  initialState: [] as Todo[],
  reducers: {
    todoAdded: {
      reducer(state, action: PayloadAction<Todo>) {
        state.push(action.payload); // looks like a mutation, but Immer creates a new array
      },
      prepare(text: string) {
        return { payload: { id: crypto.randomUUID(), text, done: false } }; // generate the id outside the reducer
      },
    },
    todoToggled(state, action: PayloadAction<string>) {
      const todo = state.find((t) => t.id === action.payload);
      if (todo) todo.done = !todo.done;
    },
  },
});

export const { todoAdded, todoToggled } = todosSlice.actions; // action creators
export default todosSlice.reducer;
```

- **Immer** wraps the state in a **draft proxy**, records your changes and produces a new immutable state with structural sharing (unchanged parts keep their references).
- Either **mutate the draft** or **return a new value**, but not both.
- Action types are generated: `"todos/todoAdded"`.
- `prepare` callbacks keep reducers pure (the random id is generated before the reducer runs).

#### `configureStore` and typed Hooks

```ts
// store.ts
import { configureStore } from "@reduxjs/toolkit";
import todosReducer from "./features/todos/todosSlice";

export const store = configureStore({
  reducer: { todos: todosReducer },
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

```ts
// hooks.ts
import { useDispatch, useSelector } from "react-redux";
import type { AppDispatch, RootState } from "./store";

export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();
```

#### `createAsyncThunk`

```ts
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";

export const fetchTodos = createAsyncThunk("todos/fetch", async (_, { signal }) => {
  const response = await fetch("/api/todos", { signal });
  if (!response.ok) throw new Error("Failed to load todos");
  return (await response.json()) as Todo[];
});

type TodosState = { items: Todo[]; status: "idle" | "loading" | "succeeded" | "failed"; error?: string };

const todosSlice = createSlice({
  name: "todos",
  initialState: { items: [], status: "idle" } as TodosState,
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchTodos.pending, (state) => {
        state.status = "loading";
      })
      .addCase(fetchTodos.fulfilled, (state, action) => {
        state.status = "succeeded";
        state.items = action.payload;
      })
      .addCase(fetchTodos.rejected, (state, action) => {
        state.status = "failed";
        state.error = action.error.message;
      });
  },
});
```

`extraReducers` uses the **builder callback** syntax. The older object syntax was removed in RTK 2.0.

#### RTK Query (preferred for server data)

```ts
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react";

export const api = createApi({
  reducerPath: "api",
  baseQuery: fetchBaseQuery({ baseUrl: "/api" }),
  tagTypes: ["Todo"],
  endpoints: (build) => ({
    getTodos: build.query<Todo[], void>({
      query: () => "todos",
      providesTags: ["Todo"],
    }),
    addTodo: build.mutation<Todo, { text: string }>({
      query: (body) => ({ url: "todos", method: "POST", body }),
      invalidatesTags: ["Todo"], // refetch getTodos after adding
    }),
  }),
});

export const { useGetTodosQuery, useAddTodoMutation } = api;
```

Add it to the store:

```ts
export const store = configureStore({
  reducer: { todos: todosReducer, [api.reducerPath]: api.reducer },
  middleware: (getDefault) => getDefault().concat(api.middleware),
});
```

RTK Query provides caching, request deduplication, loading and error state, automatic refetching on invalidation, polling and optimistic updates, without hand-written thunks or reducers for server data.

### How It Works Behind the Scenes

1. `createSlice` generates action creators and a reducer from your case reducers, wrapped in **Immer**.
2. Immer gives your reducer a draft proxy. "Mutations" are recorded and turned into a new immutable state with structural sharing.
3. `configureStore` combines reducers, adds thunk middleware and dev-only checks (immutability, serializability), and connects Redux DevTools.
4. RTK Query generates endpoints whose cache lives in a Redux slice, managed by its own middleware.

### Code Example

A complete feature: slice + store + component.

```tsx
// features/counter/counterSlice.ts
import { createSlice, type PayloadAction } from "@reduxjs/toolkit";

type CounterState = { value: number; history: number[] };
const initialState: CounterState = { value: 0, history: [] };

const counterSlice = createSlice({
  name: "counter",
  initialState,
  reducers: {
    incremented(state) {
      state.history.push(state.value);
      state.value += 1;
    },
    amountAdded(state, action: PayloadAction<number>) {
      state.history.push(state.value);
      state.value += action.payload;
    },
    undone(state) {
      const previous = state.history.pop();
      if (previous !== undefined) state.value = previous;
    },
  },
  selectors: {
    selectValue: (state) => state.value,
    selectCanUndo: (state) => state.history.length > 0,
  },
});

export const { incremented, amountAdded, undone } = counterSlice.actions;
export const { selectValue, selectCanUndo } = counterSlice.selectors;
export default counterSlice.reducer;
```

```tsx
// main.tsx
import { createRoot } from "react-dom/client";
import { Provider } from "react-redux";
import { configureStore } from "@reduxjs/toolkit";
import counterReducer from "./features/counter/counterSlice";
import { Counter } from "./features/counter/Counter";

export const store = configureStore({ reducer: { counter: counterReducer } });
export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;

createRoot(document.getElementById("root")!).render(
  <Provider store={store}>
    <Counter />
  </Provider>
);
```

```tsx
// features/counter/Counter.tsx
import { useDispatch, useSelector } from "react-redux";
import { amountAdded, incremented, selectCanUndo, selectValue, undone } from "./counterSlice";

export function Counter() {
  const value = useSelector(selectValue);
  const canUndo = useSelector(selectCanUndo);
  const dispatch = useDispatch();

  return (
    <div>
      <p>Value: {value}</p>
      <button onClick={() => dispatch(incremented())}>+1</button>
      <button onClick={() => dispatch(amountAdded(10))}>+10</button>
      <button onClick={() => dispatch(undone())} disabled={!canUndo}>Undo</button>
    </div>
  );
}
```

### Code Explanation

- **`createSlice`** generates the action creators (`incremented()` returns `{ type: "counter/incremented" }`) and the reducer.
- Inside the reducers, `state.history.push(...)` and `state.value += 1` modify an **Immer draft**. The real state stays immutable.
- **`selectors`** in the slice (RTK 2.0+) define selectors next to the state they read. `counterSlice.selectors` wraps them to receive the root state.
- **`configureStore`** combines the reducers, enables DevTools and adds the thunk middleware plus development checks.
- **`Provider`** makes the store available to React through Context. The store itself notifies components through subscriptions, not through context value changes.
- **`useSelector(selectValue)`**: the component re-renders only when `value` changes (`===`).
- In a real app, use typed `useAppSelector`/`useAppDispatch` Hooks.

### Visual Diagram

```mermaid
flowchart TD
    subgraph Slice["createSlice: counter"]
        IS["initialState"]
        RD["reducers (Immer drafts)"]
        AC["auto-generated action creators"]
        SL["selectors"]
    end
    subgraph Store["configureStore"]
        ROOT["root reducer: counter, todos, api"]
        MW["middleware: thunk, RTK Query, listener<br/>+ dev checks (immutability, serializability)"]
        DT["Redux DevTools"]
    end
    Comp["React component"] -->|"dispatch(incremented())"| MW
    MW --> ROOT
    RD --> ROOT
    ROOT -->|"new state"| SUB["subscriptions"]
    SUB -->|"useSelector(selectValue)"| Comp
    API["RTK Query createApi"] -->|"api.reducer + api.middleware"| Store
```

**Explanation:** each feature defines a slice (state, reducers, generated actions and selectors). `configureStore` combines the slices, sets up middleware (thunks, RTK Query, development checks) and connects DevTools. Components dispatch generated actions and read data with selectors. RTK Query plugs in as a reducer plus middleware to handle server data.

### Real-World Example

A logistics platform migrated from classic Redux (hundreds of action constants, hand-written switch reducers, custom fetch middleware) to RTK. Slices cut reducer code by around 60%. RTK Query replaced most fetch thunks and the "loading/error" boilerplate. Development mutation checks immediately caught two long-standing bugs where reducers mutated arrays.

### Best Practices

- Use `configureStore` and `createSlice` for all Redux code.
- Organize by feature: `features/todos/todosSlice.ts`.
- Use **typed Hooks** (`useAppSelector`, `useAppDispatch`).
- Use **RTK Query** (or TanStack Query) for server data instead of hand-written thunks.
- Use `createEntityAdapter` for collections, and memoized selectors for derived data.
- Keep non-serializable values (class instances, Promises, functions) out of state.

### Common Mistakes

- Both mutating the draft **and** returning a new value from an Immer reducer.
- Using the removed `extraReducers` object syntax (RTK 2.0 requires the builder callback).
- Putting server cache data in slices and hand-writing loading and error flags everywhere.
- Disabling the serializability check instead of fixing the non-serializable value.
- Selecting whole slices (`state => state.todos`) when only one field is needed.

### Interview Tip

Name the key APIs and **what problem each solves** (boilerplate, immutability with Immer, async with thunks, server data with RTK Query). Mention **RTK 2.0 changes** (builder-only `extraReducers`, slice `selectors`) and the **typed Hooks** pattern, which signals hands-on experience.

## Key Takeaways

- Redux Toolkit is the official, modern way to write Redux.
- `createSlice` generates actions and reducers, and Immer allows safe "mutating" syntax.
- `configureStore` adds DevTools, thunks and development safety checks.
- `createAsyncThunk` handles async lifecycles, and RTK Query handles server data caching.
- Use typed Hooks and feature-based organization.

## References

- [Redux Toolkit – Getting Started](https://redux-toolkit.js.org/introduction/getting-started)
- [Redux Toolkit – createSlice](https://redux-toolkit.js.org/api/createSlice)
- [Redux Toolkit – configureStore](https://redux-toolkit.js.org/api/configureStore)
- [Redux Toolkit – createAsyncThunk](https://redux-toolkit.js.org/api/createAsyncThunk)
- [Redux Toolkit – RTK Query Overview](https://redux-toolkit.js.org/rtk-query/overview)
- [Redux – TypeScript Quick Start](https://redux.js.org/tutorials/typescript-quick-start)
