# Question 20: How Do Redux Middleware, Async Logic and Normalized State Work in Redux Toolkit?

**Level:** Advanced

**Category:** State Management / Redux

**Difficulty:** Senior

## Question

Explain Redux middleware: how it works internally, how thunks (`createAsyncThunk`) and the listener middleware handle async logic, how `createEntityAdapter` normalizes state, and how memoized selectors (Reselect) keep performance high. When would you use RTK Query instead?

## Answer

**Middleware** sits between `dispatch` and the reducer. It's a curried function `store => next => action => ...` that can **inspect, modify, delay, block or dispatch** actions, and run side effects. Redux Toolkit's `configureStore` includes default middleware: **thunk**, plus development-only **immutability** and **serializability** checks.

Async logic options in RTK:

| Tool | Use for |
|---|---|
| **`createAsyncThunk`** | Request-style async flows; dispatches `pending` / `fulfilled` / `rejected` actions automatically; supports cancellation (`signal`) and conditions |
| **Listener middleware** (`createListenerMiddleware`) | Reacting to actions or state changes with side effects: debouncing, cancelling previous runs, workflows, analytics, syncing to storage (a lightweight alternative to sagas/observables) |
| **RTK Query** | **Data fetching and caching** (endpoints, cache entries, deduplication, invalidation, polling, optimistic updates, infinite queries since 2.6) |

**Normalized state** with **`createEntityAdapter`** stores collections as `{ ids: [], entities: { [id]: item } }`, giving O(1) lookups, no duplicates, simpler updates and prebuilt CRUD reducers and selectors.

**Memoized selectors** with `createSelector` (Reselect, re-exported by RTK) recompute derived data only when inputs change and return stable references, preventing unnecessary re-renders with `useSelector`.

Use **RTK Query** whenever the async logic is "fetch and cache server data." Use thunks and listeners for **client-side workflows** and side effects that aren't simple data fetching.

### Detailed Explanation

#### How middleware works

```ts
const logger: Middleware = (store) => (next) => (action) => {
  console.log("dispatching", action);
  const result = next(action);           // pass to next middleware / reducer
  console.log("next state", store.getState());
  return result;
};
```

`applyMiddleware` composes the chain: `dispatch` → mw1 → mw2 → ... → reducer. The thunk middleware checks if the action is a **function** and calls it with `(dispatch, getState, extra)` instead of passing it on.

#### `createAsyncThunk`

```ts
export const fetchProjects = createAsyncThunk(
  "projects/fetch",
  async (orgId: string, { signal, rejectWithValue }) => {
    const res = await fetch(`/api/orgs/${orgId}/projects`, { signal });
    if (!res.ok) return rejectWithValue(await res.json());
    return (await res.json()) as Project[];
  },
  { condition: (orgId, { getState }) => !isLoaded(getState() as RootState, orgId) } // skip duplicates
);
```

Handle results with the **builder callback** in `extraReducers` (the object syntax was removed in RTK 2.0):

```ts
extraReducers: (builder) => {
  builder
    .addCase(fetchProjects.pending, (state) => { state.status = "loading"; })
    .addCase(fetchProjects.fulfilled, (state, action) => { state.status = "idle"; adapter.setAll(state, action.payload); })
    .addCase(fetchProjects.rejected, (state, action) => { state.status = "failed"; state.error = action.error.message ?? null; });
}
```

The thunk returns a promise with `.abort()` and `.unwrap()` (throws on rejection).

#### Listener middleware

```ts
listener.startListening({
  actionCreator: searchChanged,
  effect: async (action, api) => {
    api.cancelActiveListeners();     // "takeLatest": cancel previous runs
    await api.delay(300);            // debounce
    await api.dispatch(fetchResults(action.payload));
  },
});
```

Other uses: `predicate` on state changes, `api.condition(...)` to wait for a state, `api.fork` for child tasks, persisting state slices, cross-slice workflows.

#### Normalization with `createEntityAdapter`

```ts
const projectsAdapter = createEntityAdapter<Project>({ sortComparer: (a, b) => a.name.localeCompare(b.name) });
// state: { ids: ["p1", "p2"], entities: { p1: {...}, p2: {...} }, ...extra }
```

CRUD reducers: `addOne`, `addMany`, `setAll`, `upsertOne`, `updateOne`, `removeOne`... Selectors: `selectAll`, `selectById`, `selectIds`, `selectTotal`.

Why normalize: duplicated nested data gets out of sync; updating one item in a nested array is complex; lookups by id are O(n) in arrays.

#### Memoized selectors

```ts
const selectVisibleProjects = createSelector(
  [projectsSelectors.selectAll, (state: RootState) => state.projects.filter],
  (projects, filter) => projects.filter((p) => p.status === filter)  // recomputed only when inputs change
);
```

Without memoization, `filter` returns a **new array every time**, so `useSelector` sees a "changed" value after every action and re-renders the component.

### How It Works Behind the Scenes

1. `configureStore` composes middleware with `applyMiddleware`, so `store.dispatch` becomes a chain: `mw1(mw2(...(baseDispatch)))`.
2. The thunk middleware intercepts function actions and calls them with `(dispatch, getState, extra)` instead of passing them on.
3. `createAsyncThunk` creates a thunk that dispatches `pending`, then `fulfilled`/`rejected` with `meta.requestId`, and wires an `AbortController` to `signal`.
4. The listener middleware runs after reducers. It checks each action and state change against registered predicates and starts async effects with cancellation support.

### Code Example

A projects feature with entity adapter, thunk, listener middleware and memoized selectors:

```ts
// features/projects/projectsSlice.ts
import {
  createAsyncThunk,
  createEntityAdapter,
  createListenerMiddleware,
  createSelector,
  createSlice,
  configureStore,
  type PayloadAction,
} from "@reduxjs/toolkit";

export type Project = { id: string; name: string; status: "active" | "archived" };

const projectsAdapter = createEntityAdapter<Project>({
  sortComparer: (a, b) => a.name.localeCompare(b.name),
});

export const fetchProjects = createAsyncThunk<Project[], string, { rejectValue: string }>(
  "projects/fetch",
  async (query, { signal, rejectWithValue }) => {
    const res = await fetch(`/api/projects?q=${encodeURIComponent(query)}`, { signal });
    if (!res.ok) return rejectWithValue(`Request failed: ${res.status}`);
    return res.json();
  }
);

const projectsSlice = createSlice({
  name: "projects",
  initialState: projectsAdapter.getInitialState({
    query: "",
    statusFilter: "active" as Project["status"],
    loading: "idle" as "idle" | "pending" | "failed",
    error: null as string | null,
  }),
  reducers: {
    queryChanged(state, action: PayloadAction<string>) {
      state.query = action.payload;
    },
    statusFilterChanged(state, action: PayloadAction<Project["status"]>) {
      state.statusFilter = action.payload;
    },
    projectRenamed: (state, action: PayloadAction<{ id: string; name: string }>) => {
      projectsAdapter.updateOne(state, { id: action.payload.id, changes: { name: action.payload.name } });
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchProjects.pending, (state) => {
        state.loading = "pending";
        state.error = null;
      })
      .addCase(fetchProjects.fulfilled, (state, action) => {
        state.loading = "idle";
        projectsAdapter.setAll(state, action.payload);
      })
      .addCase(fetchProjects.rejected, (state, action) => {
        if (action.meta.aborted) return; // cancelled by a newer search: not an error
        state.loading = "failed";
        state.error = action.payload ?? action.error.message ?? "Unknown error";
      });
  },
});

export const { queryChanged, statusFilterChanged, projectRenamed } = projectsSlice.actions;

// Listener middleware: debounce + cancel previous searches ("takeLatest")
const listener = createListenerMiddleware();
listener.startListening({
  actionCreator: queryChanged,
  effect: async (action, api) => {
    api.cancelActiveListeners();
    await api.delay(300);
    const request = api.dispatch(fetchProjects(action.payload));
    try {
      await api.pause(request);          // throws if this listener is cancelled while waiting
    } catch {
      request.abort();                   // abort the HTTP request of the cancelled run
    }
  },
});

export const store = configureStore({
  reducer: { projects: projectsSlice.reducer },
  middleware: (getDefault) => getDefault().prepend(listener.middleware),
});

export type RootState = ReturnType<typeof store.getState>;

// Selectors
const adapterSelectors = projectsAdapter.getSelectors<RootState>((state) => state.projects);
export const selectProjectById = adapterSelectors.selectById;

export const selectVisibleProjects = createSelector(
  [adapterSelectors.selectAll, (state: RootState) => state.projects.statusFilter],
  (projects, status) => projects.filter((p) => p.status === status)
);
```

```tsx
// features/projects/ProjectList.tsx
import { useDispatch, useSelector } from "react-redux";
import { queryChanged, selectVisibleProjects, type RootState } from "./projectsSlice";

export function ProjectList() {
  const dispatch = useDispatch();
  const projects = useSelector(selectVisibleProjects);       // stable reference when unchanged
  const { loading, error, query } = useSelector((s: RootState) => ({
    loading: s.projects.loading,
    error: s.projects.error,
    query: s.projects.query,
  }), (a, b) => a.loading === b.loading && a.error === b.error && a.query === b.query);

  return (
    <div>
      <input value={query} onChange={(e) => dispatch(queryChanged(e.target.value))} aria-label="Search projects" />
      {loading === "pending" && <p>Loading…</p>}
      {error && <p role="alert">{error}</p>}
      <ul>{projects.map((p) => <li key={p.id}>{p.name}</li>)}</ul>
    </div>
  );
}
```

### Code Explanation

- **`createEntityAdapter`** stores projects normalized and sorted by name; `setAll` and `updateOne` are prebuilt reducers.
- **`fetchProjects`** is a typed thunk. It passes `signal` to `fetch`, so aborting the thunk cancels the HTTP request. `rejectWithValue` provides a typed error payload.
- The **builder callback** handles lifecycle actions. Aborted requests (`action.meta.aborted`) aren't treated as errors.
- The **listener** reacts to `queryChanged`: it cancels previous runs, waits 300 ms (debounce), dispatches the thunk, and aborts the HTTP request if a newer query cancels this run. This is "takeLatest + debounce" without sagas.
- **`selectVisibleProjects`** is memoized: it returns the same array reference until projects or the filter change, so `ProjectList` doesn't re-render on unrelated actions.
- The second `useSelector` returns an object, so it passes a custom equality function (or use `shallowEqual` from `react-redux`) to avoid re-rendering every time.
- If this were plain "fetch and cache" logic, **RTK Query** would replace the thunk, loading flags and listener with a single endpoint definition.

### Visual Diagram

```mermaid
flowchart LR
    UI["Component dispatches<br/>queryChanged"] --> D["store.dispatch"]
    D --> LM["Listener middleware<br/>cancel previous, debounce 300ms"]
    LM --> TM["Thunk middleware<br/>runs fetchProjects"]
    TM --> R["Reducers<br/>pending / fulfilled / rejected"]
    TM -->|"fetch with signal"| API[("API")]
    API -->|"data"| TM
    R --> S["Normalized state<br/>ids + entities"]
    S --> Sel["createSelector<br/>memoized derived data"]
    Sel --> UI
```

**Explanation:** dispatched actions flow through the middleware chain before reaching reducers. The listener middleware adds debouncing and cancellation, the thunk middleware runs async logic and dispatches lifecycle actions, reducers update normalized state, and memoized selectors deliver stable derived data back to components.

### Real-World Example

A logistics app's Redux store kept shipments nested inside routes inside drivers. Updating a shipment's status required deep cloning and often missed copies, causing inconsistent UI. Normalizing with entity adapters (drivers, routes, shipments by id) made updates one-liners. A listener middleware handled a "dispatch → wait for driver confirmation → update route" workflow with cancellation. Later, the plain REST data loading moved to RTK Query, cutting the remaining thunk code in half.

### Best Practices

- Use **RTK Query** for data fetching and caching; thunks/listeners for workflows.
- Use the **builder callback** for `extraReducers` (required since RTK 2.0).
- Pass `signal` to `fetch` in thunks; handle aborts separately from errors.
- **Normalize** collections with entity adapters.
- **Memoize** selectors that derive arrays or objects.
- Keep middleware focused and testable.

### Common Mistakes

- Writing custom middleware for things listeners or RTK Query already handle.
- Using the removed `extraReducers` object syntax.
- Selectors returning new arrays/objects every time, causing re-renders.
- Storing nested, duplicated server data.
- Treating aborted thunks as user-visible errors.

### Interview Tip

Explain the **middleware signature and chain**, then **thunks vs listener middleware vs RTK Query**, **normalization** and **memoized selectors**. Mentioning RTK 2.0 changes (builder callback only, slice selectors) and cancellation with `signal` shows current, hands-on experience.

## Key Takeaways

- Middleware intercepts actions between dispatch and reducers.
- `createAsyncThunk` handles request lifecycles; the listener middleware handles reactive workflows.
- RTK Query is the right tool for fetching and caching server data.
- `createEntityAdapter` normalizes collections with prebuilt reducers and selectors.
- `createSelector` keeps derived data stable and avoids re-renders.

## References

- [Redux – Middleware](https://redux.js.org/understanding/history-and-design/middleware)
- [Redux Toolkit – createAsyncThunk](https://redux-toolkit.js.org/api/createAsyncThunk)
- [Redux Toolkit – createListenerMiddleware](https://redux-toolkit.js.org/api/createListenerMiddleware)
- [Redux Toolkit – createEntityAdapter](https://redux-toolkit.js.org/api/createEntityAdapter)
- [Redux – Deriving Data with Selectors](https://redux.js.org/usage/deriving-data-selectors)
- [Redux Toolkit – Migrating to RTK 2.0](https://redux-toolkit.js.org/usage/migrating-rtk-2)
- [Redux Toolkit – RTK Query Overview](https://redux-toolkit.js.org/rtk-query/overview)
