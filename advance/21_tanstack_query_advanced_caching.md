# Question 21: Explain TanStack Query's Caching Model in Depth

**Level:** Advanced

**Category:** Server State / TanStack Query

**Difficulty:** Senior

## Question

How does TanStack Query's cache work internally? Explain query keys, `staleTime` vs `gcTime`, the query lifecycle and observers, background refetch triggers, structural sharing, invalidation strategies, prefetching, dependent and parallel queries, infinite queries, and SSR hydration.

## Answer

TanStack Query keeps a **`QueryCache`** of **`Query`** objects, each identified by a **hashed query key**. Components subscribe through **`QueryObserver`s** (created by `useQuery`). The core concepts:

- **Query key:** an array that **uniquely identifies the data and its inputs** (`["todos", { status, page }]`). Keys are hashed deterministically (object key order doesn't matter). Everything the `queryFn` depends on must be in the key.
- **`staleTime`** (default **0**): how long data is considered **fresh**. Fresh data is served from cache **without refetching**. Stale data is shown immediately **and** refetched in the background when a trigger occurs.
- **`gcTime`** (default **5 minutes**; called `cacheTime` before v5): how long an **inactive** query (no observers) stays in memory before garbage collection.
- **Refetch triggers for stale queries:** a new observer mounts (`refetchOnMount`), the window regains focus (`refetchOnWindowFocus`), the network reconnects (`refetchOnReconnect`), `refetchInterval`, or **invalidation**.
- **Request deduplication:** multiple observers of the same key share **one** in-flight request.
- **Structural sharing:** new results are deeply compared with old ones; unchanged parts keep the **same object references**, so memoized components don't re-render.
- **Status vs fetchStatus:** `status` (`pending` / `error` / `success`) describes **data**; `fetchStatus` (`fetching` / `paused` / `idle`) describes the **request**. You can have `success` + `fetching` (background refetch).
- **Invalidation:** `queryClient.invalidateQueries({ queryKey })` marks matching queries stale and refetches **active** ones. Prefix matching enables invalidating whole families (`["todos"]`).
- **Prefetching and hydration:** `prefetchQuery` / `ensureQueryData` fill the cache ahead of time (on hover, in route loaders, or on the server), and `dehydrate` / `HydrationBoundary` transfer server-fetched cache to the client.

### Detailed Explanation

#### Query lifecycle

```text
mount useQuery(key)
 ├─ cache miss → status: pending, fetchStatus: fetching → fetch → success (fresh)
 ├─ cache hit, fresh (within staleTime) → return data, no fetch
 └─ cache hit, stale → return data immediately, refetch in background (success + fetching)

all observers unmount → query inactive → gcTime timer starts → removed if not used again
```

#### Choosing `staleTime`

| Data | Suggested `staleTime` |
|---|---|
| Real-time-ish (stock, chat presence) | 0 – few seconds, or use push (WebSocket) + `setQueryData` |
| Typical lists/details | 30 s – 5 min |
| Rarely changing (countries, feature config) | `Infinity` (refresh by invalidation) |

The default `staleTime: 0` is safe (always revalidates) but can cause many refetches, so most apps set a sensible global default.

#### Query key design: factories

```ts
export const todoKeys = {
  all: ["todos"] as const,
  lists: () => [...todoKeys.all, "list"] as const,
  list: (filters: TodoFilters) => [...todoKeys.lists(), filters] as const,
  details: () => [...todoKeys.all, "detail"] as const,
  detail: (id: number) => [...todoKeys.details(), id] as const,
};

queryClient.invalidateQueries({ queryKey: todoKeys.lists() }); // all lists, not details
```

Combine with **`queryOptions`** for type-safe reuse:

```ts
export const todoDetailOptions = (id: number) =>
  queryOptions({ queryKey: todoKeys.detail(id), queryFn: () => fetchTodo(id), staleTime: 60_000 });

useQuery(todoDetailOptions(5));
queryClient.prefetchQuery(todoDetailOptions(5));
queryClient.getQueryData(todoDetailOptions(5).queryKey); // typed!
```

#### Parallel, dependent and suspense queries

```ts
// Parallel (dynamic number)
const results = useQueries({ queries: ids.map((id) => todoDetailOptions(id)) });

// Dependent
const { data: user } = useQuery(userOptions(userId));
const { data: projects } = useQuery({ ...projectsOptions(user?.orgId!), enabled: !!user?.orgId });

// Suspense (data is always defined; loading handled by <Suspense>, errors by error boundaries)
const { data } = useSuspenseQuery(todoDetailOptions(5));
```

#### Keeping previous data while paginating

```ts
useQuery({ ...todoListOptions({ page }), placeholderData: keepPreviousData });
```

The previous page stays visible while the next one loads (`isPlaceholderData` is `true`).

#### Infinite queries

```ts
useInfiniteQuery({
  queryKey: ["feed"],
  queryFn: ({ pageParam, signal }) => fetchFeed(pageParam, signal),
  initialPageParam: null as string | null,
  getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
  maxPages: 10, // limit memory and refetch cost
});
```

On refetch, infinite queries **refetch pages sequentially** from the first to keep cursors consistent.

#### Updating the cache directly

- `setQueryData(key, updater)` after a mutation returns the updated entity (avoids a refetch).
- Push updates from WebSockets into the cache with `setQueryData`.
- Updaters must be **immutable** (return new objects).

#### Cancellation

The `queryFn` receives an `AbortSignal`. If you pass it to `fetch`, unmounted or outdated queries cancel their HTTP request automatically, and `queryClient.cancelQueries` can cancel on demand (useful before optimistic updates).

#### SSR / RSC hydration

```tsx
// Server (framework loader or Server Component)
const queryClient = new QueryClient();
await queryClient.prefetchQuery(todoListOptions({ page: 1 }));
return (
  <HydrationBoundary state={dehydrate(queryClient)}>
    <TodoList />  {/* client component using useQuery: data is already in the cache */}
  </HydrationBoundary>
);
```

Create a **new `QueryClient` per request** on the server (never share between users). On the client, create one per app (for example in `useState(() => new QueryClient())`). Set a non-zero `staleTime` so the client doesn't immediately refetch hydrated data.

### How It Works Behind the Scenes

1. `QueryCache` maps a deterministic hash of the query key to a `Query` holding state, a retryer and a list of observers.
2. Each `useQuery` creates a `QueryObserver` subscribed through `useSyncExternalStore`. It computes derived results (`isStale`, `isPlaceholderData`) and tracks which fields you read, so it only re-renders when those fields change.
3. `fetchQuery` reuses an existing in-flight promise for the same key (deduplication). New data passes through `replaceEqualDeep` (structural sharing).
4. When the last observer unsubscribes, the query schedules garbage collection after `gcTime`.

### Code Example

A product catalog with key factories, prefetch on hover, paginated lists with `keepPreviousData`, and targeted invalidation:

```tsx
import {
  keepPreviousData,
  QueryClient,
  queryOptions,
  useMutation,
  useQuery,
  useQueryClient,
} from "@tanstack/react-query";
import { useState } from "react";

type Product = { id: number; name: string; price: number };
type Page<T> = { items: T[]; totalPages: number };

export const queryClient = new QueryClient({
  defaultOptions: { queries: { staleTime: 30_000, retry: 2 } },
});

async function http<T>(url: string, init?: RequestInit): Promise<T> {
  const res = await fetch(url, init);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

// --- key factory + query options ---
const productKeys = {
  all: ["products"] as const,
  lists: () => [...productKeys.all, "list"] as const,
  list: (page: number, sort: string) => [...productKeys.lists(), { page, sort }] as const,
  detail: (id: number) => [...productKeys.all, "detail", id] as const,
};

const productListOptions = (page: number, sort: string) =>
  queryOptions({
    queryKey: productKeys.list(page, sort),
    queryFn: ({ signal }) => http<Page<Product>>(`/api/products?page=${page}&sort=${sort}`, { signal }),
  });

const productDetailOptions = (id: number) =>
  queryOptions({
    queryKey: productKeys.detail(id),
    queryFn: ({ signal }) => http<Product>(`/api/products/${id}`, { signal }),
    staleTime: 5 * 60_000,
  });

// --- components ---
export function ProductCatalog({ onOpen }: { onOpen: (id: number) => void }) {
  const [page, setPage] = useState(1);
  const [sort, setSort] = useState("name");
  const queryClient = useQueryClient();

  const { data, isPending, isError, isFetching, isPlaceholderData } = useQuery({
    ...productListOptions(page, sort),
    placeholderData: keepPreviousData,
  });

  if (isPending) return <p>Loading products…</p>;
  if (isError) return <p role="alert">Could not load products.</p>;

  return (
    <section>
      <select value={sort} onChange={(e) => { setSort(e.target.value); setPage(1); }} aria-label="Sort by">
        <option value="name">Name</option>
        <option value="price">Price</option>
      </select>
      {isFetching && <small> Updating…</small>}
      <ul style={{ opacity: isPlaceholderData ? 0.6 : 1 }}>
        {data.items.map((product) => (
          <li key={product.id}>
            <button
              onMouseEnter={() => queryClient.prefetchQuery(productDetailOptions(product.id))}
              onFocus={() => queryClient.prefetchQuery(productDetailOptions(product.id))}
              onClick={() => onOpen(product.id)}
            >
              {product.name} — ${product.price}
            </button>
          </li>
        ))}
      </ul>
      <button disabled={page === 1} onClick={() => setPage((p) => p - 1)}>Previous</button>
      <button
        disabled={isPlaceholderData || page >= data.totalPages}
        onClick={() => setPage((p) => p + 1)}
      >
        Next
      </button>
    </section>
  );
}

export function useUpdatePrice() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: ({ id, price }: { id: number; price: number }) =>
      http<Product>(`/api/products/${id}`, {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ price }),
      }),
    onSuccess: (updated) => {
      // 1) Write the returned entity straight into the detail cache (no refetch)
      queryClient.setQueryData(productDetailOptions(updated.id).queryKey, updated);
      // 2) Lists may be sorted by price: mark all lists stale, refetch active ones
      return queryClient.invalidateQueries({ queryKey: productKeys.lists() });
    },
  });
}
```

### Code Explanation

- **Global `staleTime: 30s`** avoids refetching on every mount; product details override it with 5 minutes.
- **Key factory + `queryOptions`** make keys consistent and typed across `useQuery`, `prefetchQuery` and `setQueryData`.
- **`placeholderData: keepPreviousData`** keeps the old page visible while the next page loads; `isPlaceholderData` dims it and disables "Next" to avoid skipping ahead.
- **Prefetch on hover/focus** loads details before the click, so opening a product feels instant (and respects `staleTime`, so it won't refetch fresh data).
- **`signal`** passed to `fetch` cancels requests for outdated pages.
- **Mutation `onSuccess`** writes the returned product into the detail cache directly and **invalidates only list queries** (prefix `["products", "list"]`). Returning the promise keeps the mutation pending until lists have refetched.

### Visual Diagram

```mermaid
stateDiagram-v2
    [*] --> Pending: first observer mounts (cache miss)
    Pending --> Fresh: fetch succeeds
    Pending --> Error: fetch fails after retries
    Fresh --> Stale: staleTime elapsed or invalidated
    Stale --> Refetching: trigger (mount, focus, reconnect, interval, invalidate)
    Refetching --> Fresh: success (structural sharing keeps unchanged refs)
    Refetching --> Stale: error (keeps last data)
    Fresh --> Inactive: last observer unmounts
    Stale --> Inactive: last observer unmounts
    Inactive --> Stale: observer mounts again
    Inactive --> [*]: gcTime elapsed (garbage collected)
```

**Explanation:** a query starts pending, becomes fresh on success, and turns stale after `staleTime` or invalidation. Stale queries refetch on triggers while still showing cached data. When no component observes a query, it becomes inactive; if nothing uses it again within `gcTime`, it is removed from memory.

### Real-World Example

An admin dashboard refetched every list on each tab switch because `staleTime` was 0, causing visible flicker and heavy API load. Setting sensible `staleTime` defaults, adding key factories with targeted invalidation after mutations, prefetching detail pages on hover, and server prefetching with `HydrationBoundary` cut API calls by about 60% and made navigation feel instant.

### Best Practices

- Put **every input** of the `queryFn` in the query key.
- Use **key factories** and **`queryOptions`**.
- Set a deliberate default **`staleTime`**.
- Pass **`signal`** to requests.
- Invalidate **narrowly**; use `setQueryData` when the server returns the updated entity.
- Prefetch on intent (hover, route loaders) and on the server with hydration.
- Use a new `QueryClient` per request on the server.

### Common Mistakes

- Missing variables in query keys (wrong cached data shown).
- Confusing `staleTime` (freshness) with `gcTime` (memory retention).
- Copying query data into local state or a global store.
- Invalidating everything after each mutation.
- Sharing a server-side `QueryClient` across users.

### Interview Tip

Explain **`staleTime` vs `gcTime`**, the **lifecycle** (fresh → stale → refetch; active → inactive → GC), **deduplication and structural sharing**, **key factories and `queryOptions`**, and **SSR hydration**. These details separate deep users from casual ones.

## Key Takeaways

- Query keys identify cached data and must include all inputs.
- `staleTime` controls freshness; `gcTime` controls memory retention of inactive queries.
- Stale data is shown immediately and revalidated in the background on triggers.
- Requests are deduplicated; structural sharing keeps references stable.
- Use key factories, `queryOptions`, targeted invalidation, prefetching and hydration.

## References

- [TanStack Query – Important Defaults](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults)
- [TanStack Query – Query Keys](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys)
- [TanStack Query – Caching Examples](https://tanstack.com/query/latest/docs/framework/react/guides/caching)
- [TanStack Query – Query Invalidation](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation)
- [TanStack Query – Prefetching](https://tanstack.com/query/latest/docs/framework/react/guides/prefetching)
- [TanStack Query – Advanced Server Rendering](https://tanstack.com/query/latest/docs/framework/react/guides/advanced-ssr)
- [TanStack Query – Infinite Queries](https://tanstack.com/query/latest/docs/framework/react/guides/infinite-queries)
