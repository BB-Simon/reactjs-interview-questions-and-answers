# Question 23: What Is TanStack Query (React Query), and How Does It Work?

**Level:** Intermediate

**Category:** Data Fetching / TanStack Query

**Difficulty:** Intermediate

## Question

What is TanStack Query? Explain queries, mutations, query keys, caching, `staleTime` vs `gcTime`, background refetching, retries, invalidation and pagination.

## Answer

**TanStack Query** (formerly React Query) is a library for **fetching, caching, synchronizing and updating server state**. You tell it **how to fetch** data (`queryFn`) and **how to identify** it (`queryKey`). It handles **caching, request deduplication, background refetching, retries, invalidation, pagination, garbage collection and loading and error states** for you.

Core concepts:

| Concept | Meaning |
|---|---|
| **Query** (`useQuery`) | Reads data. Identified by a **query key**, fetched with a **query function** |
| **Query key** | A unique, serializable array (`["todos", { status: "done" }]`). It is the cache identity, so when it changes, a new query is created or fetched |
| **Mutation** (`useMutation`) | Creates, updates or deletes server data. Not cached |
| **`staleTime`** | How long data is considered **fresh**. Fresh data is never refetched automatically. **Default: 0** (immediately stale) |
| **`gcTime`** | How long **unused (inactive)** cached data is kept before garbage collection. **Default: 5 minutes**. Called `cacheTime` before v5. |
| **Invalidation** | Marks queries as stale and refetches active ones (`queryClient.invalidateQueries`) |
| **Background refetching** | Stale queries refetch on **mount**, **window focus** and **network reconnect** (all configurable) |
| **Retries** | Failed queries retry **3 times** with exponential backoff by default (on the client) |

### Detailed Explanation

#### Setup

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ReactQueryDevtools } from "@tanstack/react-query-devtools";

const queryClient = new QueryClient({
  defaultOptions: { queries: { staleTime: 60_000 } }, // a global default
});

export function AppProviders({ children }: { children: React.ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      {children}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

#### Queries

```tsx
const { data, error, isPending, isFetching, isError, refetch } = useQuery({
  queryKey: ["todo", todoId],
  queryFn: ({ signal }) => fetchTodo(todoId, signal),
  enabled: !!todoId,  // don't run until we have an id
});
```

- **`isPending`**: there is no data yet (first load). This was `isLoading` before v5.
- **`isFetching`**: a request is in flight, including **background** refetches while cached data is shown.
- **`signal`**: an `AbortSignal` so TanStack Query can cancel requests that are no longer needed.
- The `queryFn` must **throw** on errors (remember that `fetch` doesn't throw on HTTP 4xx/5xx).

#### Query keys

```ts
["todos"]                              // all todos
["todos", { status: "done", page: 2 }] // filtered list
["todo", 5]                            // a single todo
```

- Keys are hashed **deterministically**: object property order doesn't matter, but array order does.
- **Include every variable the `queryFn` uses** in the key, just like a dependency array. When the key changes, TanStack Query fetches the new data (and caches each variant separately).
- Organize keys hierarchically so that invalidation can target groups: `invalidateQueries({ queryKey: ["todos"] })` invalidates all keys that **start with** `["todos"]`.
- Many teams use **query key factories** or `queryOptions()` helpers to keep keys consistent.

#### The cache lifecycle: fresh → stale → inactive → garbage collected

1. **Fetch succeeds**: the data is **fresh** for `staleTime`.
2. After `staleTime`, it is **stale**. It is still shown, but it will refetch in the background on triggers (mount, focus, reconnect, invalidation).
3. When no component uses the query, it becomes **inactive**. The `gcTime` timer starts.
4. After `gcTime` with no observers, the data is **garbage collected** (removed).
5. If a component mounts the same key before then, the **cached data shows instantly** while a background refetch runs (if stale).

#### Mutations and invalidation

```tsx
const queryClient = useQueryClient();

const addTodo = useMutation({
  mutationFn: (text: string) => api.createTodo(text),
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ["todos"] });
  },
});

addTodo.mutate("Buy milk");
```

Alternatives: update the cache directly with `queryClient.setQueryData(["todo", id], updated)`, or use **optimistic updates** (covered in the advanced section).

#### Pagination and infinite queries

```tsx
import { keepPreviousData } from "@tanstack/react-query";

const { data, isPlaceholderData } = useQuery({
  queryKey: ["projects", page],
  queryFn: () => fetchProjects(page),
  placeholderData: keepPreviousData, // keep showing the previous page while the next loads
});
```

```tsx
const { data, fetchNextPage, hasNextPage, isFetchingNextPage } = useInfiniteQuery({
  queryKey: ["feed"],
  queryFn: ({ pageParam }) => fetchFeed(pageParam),
  initialPageParam: 0,
  getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
});
```

#### Other useful features

- `select`: transform or select part of the data. Components re-render only if the selected value changes.
- `prefetchQuery`: load data before navigation (for example on hover).
- `useSuspenseQuery`: integrates with React Suspense.
- `useQueries`: run a dynamic number of queries in parallel.
- Server rendering and hydration support for frameworks.

### How It Works Behind the Scenes

1. `QueryClient` holds a `QueryCache` of queries keyed by the hashed `queryKey`.
2. `useQuery` creates an observer that subscribes to one query. If data is missing or stale, the query fetches (one in-flight request shared by all observers).
3. Results are stored with timestamps. Data older than `staleTime` is refetched on triggers such as mount, window focus and reconnect.
4. When no observers remain, the query becomes inactive and is garbage collected after `gcTime`.

### Code Example

A paginated issues list with a create mutation:

```tsx
import { keepPreviousData, useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { useState } from "react";

type Issue = { id: number; title: string };
type IssuesPage = { items: Issue[]; hasMore: boolean };

const issueKeys = {
  all: ["issues"] as const,
  list: (page: number) => [...issueKeys.all, "list", page] as const,
};

async function fetchIssues(page: number, signal: AbortSignal): Promise<IssuesPage> {
  const response = await fetch(`/api/issues?page=${page}`, { signal });
  if (!response.ok) throw new Error(`Failed to load issues (${response.status})`);
  return response.json();
}

async function createIssue(title: string): Promise<Issue> {
  const response = await fetch("/api/issues", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title }),
  });
  if (!response.ok) throw new Error("Failed to create issue");
  return response.json();
}

export function IssuesList() {
  const [page, setPage] = useState(1);
  const queryClient = useQueryClient();

  const { data, isPending, isError, error, isFetching, isPlaceholderData } = useQuery({
    queryKey: issueKeys.list(page),
    queryFn: ({ signal }) => fetchIssues(page, signal),
    placeholderData: keepPreviousData,
    staleTime: 30_000,
  });

  const create = useMutation({
    mutationFn: createIssue,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: issueKeys.all }),
  });

  if (isPending) return <p>Loading issues...</p>;
  if (isError) return <p role="alert">{error.message}</p>;

  return (
    <section>
      <button onClick={() => create.mutate(`Issue ${Date.now()}`)} disabled={create.isPending}>
        {create.isPending ? "Creating..." : "New issue"}
      </button>
      {create.isError && <p role="alert">{create.error.message}</p>}

      <ul style={{ opacity: isPlaceholderData ? 0.5 : 1 }}>
        {data.items.map((issue) => (
          <li key={issue.id}>{issue.title}</li>
        ))}
      </ul>

      <button onClick={() => setPage((p) => Math.max(1, p - 1))} disabled={page === 1}>
        Previous
      </button>
      <span> Page {page} </span>
      <button onClick={() => setPage((p) => p + 1)} disabled={isPlaceholderData || !data.hasMore}>
        Next
      </button>
      {isFetching && <span aria-live="polite"> Updating…</span>}
    </section>
  );
}
```

### Code Explanation

- **`issueKeys`** is a small **query key factory** that keeps keys consistent. `issueKeys.all` is the prefix used for invalidation.
- **`queryKey: issueKeys.list(page)`**: each page is cached separately. Going back to page 1 shows the cached data instantly.
- **`placeholderData: keepPreviousData`**: while page 2 loads, page 1's data stays visible (dimmed through `isPlaceholderData`) instead of flashing a loading state.
- **`staleTime: 30_000`**: data is fresh for 30 seconds, so there is no refetch on remount or focus during that time.
- **`signal`**: if the user clicks "Next" quickly, outdated requests can be cancelled.
- **The mutation** invalidates every query whose key starts with `["issues"]`, so the active list refetches and the new issue appears.
- **`isPending`** shows only for the very first load. **`isFetching`** shows a subtle indicator during background updates.

### Visual Diagram

```mermaid
stateDiagram-v2
    [*] --> Fetching: component mounts with new queryKey
    Fetching --> Fresh: success (cache data)
    Fetching --> Error: failure after retries
    Fresh --> Stale: staleTime elapsed
    Stale --> Fetching: refetch trigger (mount, focus, reconnect, invalidate)
    Fresh --> Inactive: no components observing
    Stale --> Inactive: no components observing
    Inactive --> Fresh: observer returns (data still fresh)
    Inactive --> Stale: observer returns (shows cache, refetches if stale)
    Inactive --> [*]: gcTime elapsed (garbage collected)
```

**Explanation:** a query moves from **fetching** to **fresh** after success. When `staleTime` passes, it becomes **stale** but stays visible. Triggers such as focus, mount or invalidation refetch it in the background. When no component uses it, it becomes **inactive**. If nobody uses it again within `gcTime`, it is removed. If a component comes back before that, cached data appears instantly.

### Real-World Example

An admin dashboard with users, orders and analytics pages. With TanStack Query:
- Navigating between pages shows cached data immediately.
- Returning to the browser tab refreshes stale data automatically.
- Editing an order invalidates `["orders"]`, so lists and detail views update everywhere.
- Hovering over a row **prefetches** the detail page data.
- DevTools show every query, its key, its state and its data.

### Best Practices

- Put **all variables used by `queryFn`** into the `queryKey`.
- Use **query key factories** or `queryOptions` for consistency.
- Set **`staleTime`** based on how fresh the data needs to be (the default 0 refetches often).
- Throw errors in `queryFn` for non-OK HTTP responses.
- Invalidate (or `setQueryData`) after mutations.
- Use `select` to subscribe to derived data and reduce re-renders.
- Keep server data in TanStack Query. Don't copy it into `useState` or Redux.

### Common Mistakes

- Missing variables in the query key, so the app shows data for the wrong parameters.
- Confusing `staleTime` (freshness) with `gcTime` (cache lifetime).
- Using v4 names in v5 (`cacheTime` → `gcTime`, `isLoading` → `isPending`, `keepPreviousData: true` → `placeholderData: keepPreviousData`).
- Not throwing on HTTP errors, so errors are treated as success.
- Creating a new `QueryClient` on every render.
- Using `useEffect` to sync query data into local state.

### Interview Tip

Explain **what problems TanStack Query solves** (server-state concerns), then **query keys**, the **cache lifecycle** (fresh, stale, inactive, gc) with **`staleTime` vs `gcTime`**, **mutations + invalidation**, and the default behaviors (refetch on focus and mount, 3 retries). Mentioning **v5 naming changes** shows real experience.

## Key Takeaways

- TanStack Query manages server state: fetching, caching, syncing and updating.
- Query keys identify cached data and must include all query variables.
- `staleTime` controls freshness (default 0). `gcTime` controls how long unused data stays (default 5 minutes).
- Mutations change data. Invalidation or `setQueryData` keeps the cache consistent.
- It includes background refetching, retries, pagination, infinite queries and DevTools.

## References

- [TanStack Query – Overview](https://tanstack.com/query/latest/docs/framework/react/overview)
- [TanStack Query – Important Defaults](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults)
- [TanStack Query – Query Keys](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys)
- [TanStack Query – Caching Examples](https://tanstack.com/query/latest/docs/framework/react/guides/caching)
- [TanStack Query – Mutations](https://tanstack.com/query/latest/docs/framework/react/guides/mutations)
- [TanStack Query – Query Invalidation](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation)
- [TanStack Query – Paginated Queries](https://tanstack.com/query/latest/docs/framework/react/guides/paginated-queries)
- [TanStack Query – Infinite Queries](https://tanstack.com/query/latest/docs/framework/react/guides/infinite-queries)
