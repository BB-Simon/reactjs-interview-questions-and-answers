# Question 24: Redux vs TanStack Query: Which Should You Use?

**Level:** Intermediate

**Category:** State Management / Data Fetching

**Difficulty:** Intermediate

## Question

Should you use Redux or TanStack Query? Do they compete, can they be used together, and where does RTK Query fit in?

## Answer

They solve **different problems**, so in most apps it isn't an either/or choice:

- **TanStack Query** manages **server state**: data fetched from APIs, with caching, deduplication, background refetching, invalidation, retries and pagination.
- **Redux (Toolkit)** manages **client state**: complex, shared, app-owned state with predictable updates, selectors, middleware and DevTools.

Many apps that used Redux mainly to store API responses can **replace that part entirely** with TanStack Query, and often **don't need Redux at all** afterwards. Apps with **substantial client state** (complex editors, workflows, offline-first logic, cross-cutting UI state) can use **both**: TanStack Query for server data, and Redux Toolkit (or Zustand) for client state.

**RTK Query** is Redux Toolkit's built-in data-fetching and caching solution. It covers the same problem space as TanStack Query, **inside the Redux store**. It is a natural choice if the app **already uses Redux**. TanStack Query is often chosen when there is no Redux, or when its specific features (fine-grained per-query options, infinite queries, broad framework support) are preferred.

### Detailed Explanation

#### Responsibilities

| Concern | Redux Toolkit (slices) | TanStack Query | RTK Query |
|---|---|---|---|
| Server data caching | ❌ Manual | ✅ | ✅ |
| Request deduplication | ❌ Manual | ✅ | ✅ |
| Background refetching (focus, reconnect) | ❌ | ✅ | ✅ (opt-in: `refetchOnFocus`, `refetchOnReconnect`) |
| Invalidation | ❌ Manual | Query keys + `invalidateQueries` | Tags (`providesTags` / `invalidatesTags`) |
| Optimistic updates | Manual | ✅ | ✅ |
| Pagination / infinite | Manual | ✅ (`useInfiniteQuery`) | ✅ (`infiniteQuery` endpoints since RTK 2.6) |
| Complex client state | ✅ | ❌ Not its purpose | ❌ (use slices) |
| Middleware / action log | ✅ | ❌ | ✅ (it is Redux) |
| Where data lives | Redux store | QueryClient cache | Redux store |
| Defining endpoints | — | Per call (`queryFn`) | Centralized `createApi` definition |

#### Why "Redux for API data" became an anti-pattern

A typical pre-2020 Redux feature for loading users:
- Action types: `FETCH_USERS_REQUEST`, `FETCH_USERS_SUCCESS`, `FETCH_USERS_FAILURE`.
- A thunk to call the API.
- Reducer cases for `loading`, `error` and `data`.
- Selectors.
- Manual cache invalidation after mutations.
- No deduplication, no refetch on focus, no garbage collection.

Most of that code is **re-implementing a cache**, badly. TanStack Query or RTK Query replace it with a few lines.

#### Choosing

```text
Does the app already use Redux heavily?
├─ Yes → RTK Query for server data (same store, same DevTools), slices for client state
└─ No
   ├─ Mostly server data + light client state → TanStack Query + useState/Context (+ Zustand if needed)
   └─ Heavy, complex client state too → TanStack Query + Redux Toolkit (or Zustand)
```

Both are excellent. Pick one server-state solution per app, not both.

#### Using them together

```tsx
function OrdersPage() {
  // Client state (Redux): UI filters persisted across pages, shared by many components
  const filters = useAppSelector(selectOrderFilters);

  // Server state (TanStack Query): data keyed by the client state
  const { data: orders } = useQuery({
    queryKey: ["orders", filters],
    queryFn: () => fetchOrders(filters),
  });

  return <OrdersTable orders={orders ?? []} />;
}
```

Don't **copy** query results into Redux. Let each tool own its kind of state.

### How It Works Behind the Scenes

1. Redux stores whatever you dispatch. Caching, deduplication and staleness for server data must be built manually (or with RTK Query).
2. TanStack Query has a built-in cache per query key, with request deduplication, background refetching and garbage collection.
3. Redux updates are synchronous reducer transitions. TanStack Query manages async lifecycles (`pending`, `success`, `error`, `fetchStatus`).
4. Both notify subscribed components selectively, through `useSyncExternalStore`-based subscriptions.

### Code Example

The same "load and add todos" feature in three styles:

```tsx
// 1) Classic Redux-style (createAsyncThunk): lots of manual cache logic
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";

type Todo = { id: number; title: string };

export const fetchTodos = createAsyncThunk("todos/fetch", async () => {
  const res = await fetch("/api/todos");
  if (!res.ok) throw new Error("Failed");
  return (await res.json()) as Todo[];
});

const todosSlice = createSlice({
  name: "todos",
  initialState: { items: [] as Todo[], status: "idle" as "idle" | "loading" | "failed" | "succeeded" },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchTodos.pending, (s) => { s.status = "loading"; })
      .addCase(fetchTodos.fulfilled, (s, a) => { s.status = "succeeded"; s.items = a.payload; })
      .addCase(fetchTodos.rejected, (s) => { s.status = "failed"; });
  },
});
// + a useEffect to dispatch fetchTodos on mount, + re-fetch after add, + no dedup...
```

```tsx
// 2) TanStack Query
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";

export function TodosWithTanStack() {
  const queryClient = useQueryClient();
  const { data = [], isPending } = useQuery({
    queryKey: ["todos"],
    queryFn: async () => {
      const res = await fetch("/api/todos");
      if (!res.ok) throw new Error("Failed");
      return (await res.json()) as Todo[];
    },
  });
  const add = useMutation({
    mutationFn: (title: string) =>
      fetch("/api/todos", { method: "POST", body: JSON.stringify({ title }) }),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ["todos"] }),
  });

  if (isPending) return <p>Loading…</p>;
  return (
    <>
      <button onClick={() => add.mutate("New todo")}>Add</button>
      <ul>{data.map((t) => <li key={t.id}>{t.title}</li>)}</ul>
    </>
  );
}
```

```tsx
// 3) RTK Query
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react";

export const todosApi = createApi({
  reducerPath: "todosApi",
  baseQuery: fetchBaseQuery({ baseUrl: "/api" }),
  tagTypes: ["Todos"],
  endpoints: (build) => ({
    getTodos: build.query<Todo[], void>({ query: () => "todos", providesTags: ["Todos"] }),
    addTodo: build.mutation<Todo, string>({
      query: (title) => ({ url: "todos", method: "POST", body: { title } }),
      invalidatesTags: ["Todos"],
    }),
  }),
});
export const { useGetTodosQuery, useAddTodoMutation } = todosApi;

export function TodosWithRtkQuery() {
  const { data = [], isLoading } = useGetTodosQuery();
  const [addTodo] = useAddTodoMutation();
  if (isLoading) return <p>Loading…</p>;
  return (
    <>
      <button onClick={() => addTodo("New todo")}>Add</button>
      <ul>{data.map((t) => <li key={t.id}>{t.title}</li>)}</ul>
    </>
  );
}
```

### Code Explanation

- **Classic thunk approach:** you write the loading state, reducers, the effect to trigger fetching and the re-fetch logic yourself, and you still don't get caching, deduplication or background refresh.
- **TanStack Query:** the query key identifies the data. Invalidation after the mutation refetches it. Caching, deduplication, retries and focus refetching are built in.
- **RTK Query:** endpoints are defined centrally in `createApi`. Tags link queries and mutations (`providesTags`/`invalidatesTags`), so adding a todo automatically refetches the list. The data lives in the Redux store and is visible in Redux DevTools. Note that RTK Query's flag is `isLoading` (first load), while TanStack Query v5 uses `isPending`.

### Visual Diagram

```mermaid
flowchart LR
    subgraph App["React application"]
        CS["Client state<br/>Redux Toolkit slices / Zustand"]
        SS["Server state<br/>TanStack Query OR RTK Query"]
        CMP["Components"]
    end
    API[("REST / GraphQL API")]
    CMP -->|"useSelector / dispatch"| CS
    CMP -->|"useQuery / useMutation"| SS
    CS -->|"filters, ids as query params"| SS
    SS <-->|"fetch, cache, invalidate"| API
```

**Explanation:** in a well-structured app, components use **two different layers**: a client-state store for app-owned state, and a server-state cache for remote data. Client state often provides **parameters** for server queries. The server-state layer alone talks to the API and keeps the cache in sync.

### Real-World Example

A company had an 8,000-line Redux store. An audit showed that about 70% of it was API data with hand-written loading and error flags. They moved those features to RTK Query (to stay within Redux and keep DevTools). The remaining slices handled true client state: a complex multi-step quote builder and user preferences. Bugs caused by stale data dropped significantly.

### Best Practices

- Use **one** server-state solution (TanStack Query **or** RTK Query) per app.
- Prefer RTK Query if the app already uses Redux. Prefer TanStack Query otherwise.
- Keep client state minimal, in local state, Context, Zustand or Redux slices.
- Don't mirror query data into Redux slices.
- Use query parameters or keys derived from client state.

### Common Mistakes

- Framing it as "Redux vs React Query" without separating server and client state.
- Using both TanStack Query and RTK Query in the same app.
- Storing fetched data in Redux "so other components can access it." The query cache is already shared.
- Keeping Redux just for API data after adopting a query library.

### Interview Tip

Lead with **server state vs client state**, then map tools to responsibilities. Mention **RTK Query** as Redux's answer to TanStack Query and when you'd choose each. Showing that you'd *remove* Redux from an app that only used it for API data signals strong judgment.

## Key Takeaways

- TanStack Query manages server state. Redux manages client state.
- Many apps don't need Redux once server state is handled by a query library.
- RTK Query is the Redux-native alternative to TanStack Query.
- Use one server-state library, and keep client state small.
- Don't copy query results into a client store.

## References

- [TanStack Query – Does TanStack Query replace Redux?](https://tanstack.com/query/latest/docs/framework/react/guides/does-this-replace-client-state)
- [TanStack Query – Comparison](https://tanstack.com/query/latest/docs/framework/react/comparison)
- [Redux Toolkit – RTK Query Overview](https://redux-toolkit.js.org/rtk-query/overview)
- [Redux Toolkit – RTK Query Comparison with Other Tools](https://redux-toolkit.js.org/rtk-query/comparison)
