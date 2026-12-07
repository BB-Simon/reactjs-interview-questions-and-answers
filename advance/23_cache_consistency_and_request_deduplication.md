# Question 23: How Do You Keep Client-Side Caches Consistent and Avoid Duplicate Requests?

**Level:** Advanced

**Category:** Server State / Data Architecture

**Difficulty:** Senior

## Question

In a large app, the same server data appears in many places (lists, details, counters, search results). How do you keep cached data consistent after mutations and real-time updates, and how do you deduplicate requests across components, routes and the server?

## Answer

**Consistency** problems arise because the same entity lives in **multiple cache entries** (a product in `["products","list",{page:1}]`, `["products","detail",42]` and `["search","keyboard"]`). Strategies, from simplest to most involved:

1. **Invalidate and refetch** the affected key families after a mutation (`invalidateQueries({ queryKey: ["products"] })`). Simple and always correct; costs extra requests.
2. **Write-through updates:** use the mutation response to update affected entries directly (`setQueryData` / RTK Query `updateQueryData`), then optionally invalidate lists whose membership or order may change.
3. **Tag-based invalidation** (RTK Query `providesTags` / `invalidatesTags`): declare which entities each endpoint provides; mutations invalidate tags, and the library refetches everything related.
4. **Normalized caches** (Apollo Client, Relay, urql Graphcache): entities stored once by `__typename:id`; every query referencing them updates automatically.
5. **Real-time push** (WebSockets, SSE): server events update or invalidate cache entries.
6. **Server-side revalidation** (RSC frameworks): `revalidatePath` / `revalidateTag` refresh server-rendered data after Server Functions.

**Deduplication** happens at several layers:
- **Client cache libraries** share one in-flight request per key across all components (TanStack Query, RTK Query, SWR, Apollo).
- **React's `cache()`** deduplicates server-side data calls within a single request (RSC).
- **Framework fetch caches** (for example Next.js) and **HTTP caching** (`Cache-Control`, ETags) at the network layer.
- **Prefetching** in route loaders + reuse in components avoids double fetching.

### Detailed Explanation

#### The stale-entity problem

```text
User renames product 42 on the detail page.
✔ ["products","detail",42] updated
✘ ["products","list",{page:1}] still shows the old name
✘ ["search","keyb"] still shows the old name
```

#### Strategy comparison

| Strategy | Correctness | Requests | Complexity | Fits |
|---|---|---|---|---|
| Broad invalidation | High | More | Low | Most REST apps |
| Write-through + targeted invalidation | High | Fewer | Medium | Frequent edits, known affected keys |
| Tag-based (RTK Query) | High | Moderate | Low–medium | Redux apps, entity-centric APIs |
| Normalized cache (GraphQL) | High | Fewest | Higher (schema, ids, cache policies) | GraphQL apps with heavily shared entities |
| Push-based | Near real-time | Push traffic | Medium–high | Collaborative / live apps |

#### Updating many entries at once

```ts
queryClient.setQueriesData<Product[]>({ queryKey: ["products", "list"] }, (old) =>
  old?.map((p) => (p.id === updated.id ? updated : p))
);
```

`setQueriesData` updates **all** cached lists matching the prefix. Lists whose **membership** depends on the changed field (sorting, filtering) should still be invalidated.

#### RTK Query tags

```ts
getProducts: build.query<Product[], void>({
  query: () => "products",
  providesTags: (result) =>
    result ? [...result.map(({ id }) => ({ type: "Product" as const, id })), { type: "Product", id: "LIST" }]
           : [{ type: "Product", id: "LIST" }],
}),
updateProduct: build.mutation<Product, Partial<Product> & { id: number }>({
  query: ({ id, ...patch }) => ({ url: `products/${id}`, method: "PATCH", body: patch }),
  invalidatesTags: (result, error, { id }) => [{ type: "Product", id }],
}),
```

Every query that provided `Product:42` refetches automatically.

#### Real-time updates

```ts
socket.on("product.updated", (product: Product) => {
  queryClient.setQueryData(["products", "detail", product.id], product);
  queryClient.invalidateQueries({ queryKey: ["products", "list"], refetchType: "active" });
});
```

Use **event payloads** to update details and **invalidate** lists; reconnect logic should **invalidate everything** that could have changed while disconnected.

#### Deduplication details

- **Same key, same time → one request** in client cache libraries.
- **Different keys for the same data** (`["user", 1]` vs `["users", "1"]`) are **not** deduplicated, which is why key factories matter.
- **Server (RSC):** wrap data functions in `cache()` so a layout and a page requesting the same user share one call per request.
- **Loaders + components:** fetch in the loader with `ensureQueryData`, then read the same key in components: one request, no waterfall.

#### Multi-tab consistency

Use `BroadcastChannel` (TanStack Query has an experimental broadcast plugin) or `storage` events to invalidate caches across tabs, plus refetch-on-focus.

### How It Works Behind the Scenes

1. `invalidateQueries` matches cache entries by key prefix, marks them stale, and refetches the active ones (those with observers).
2. `setQueriesData` iterates over all matching entries and applies your updater to each, notifying their observers.
3. Deduplication works because concurrent fetches for the same hashed key share one in-flight promise.
4. On the server, React's `cache()` memoizes function results in a per-request cache scope, so repeated calls in one render reuse the same promise.

### Code Example

Consistent updates across detail, list and search caches, real-time sync and server deduplication:

```ts
// productCache.ts
import { QueryClient, queryOptions } from "@tanstack/react-query";

export type Product = { id: number; name: string; price: number };

export const productKeys = {
  all: ["products"] as const,
  lists: () => [...productKeys.all, "list"] as const,
  detail: (id: number) => [...productKeys.all, "detail", id] as const,
  searches: () => [...productKeys.all, "search"] as const,
};

export const productDetail = (id: number) =>
  queryOptions({
    queryKey: productKeys.detail(id),
    queryFn: ({ signal }) => fetch(`/api/products/${id}`, { signal }).then((r) => r.json() as Promise<Product>),
    staleTime: 60_000,
  });

/** Apply a server-confirmed product to every cache entry that might contain it. */
export function syncProductEverywhere(queryClient: QueryClient, product: Product) {
  // 1) Detail: exact write
  queryClient.setQueryData(productKeys.detail(product.id), product);

  // 2) Lists and searches: patch the entity in place (keeps scroll position, no flicker)
  const patch = (old: Product[] | undefined) =>
    old?.map((p) => (p.id === product.id ? product : p));
  queryClient.setQueriesData<Product[]>({ queryKey: productKeys.lists() }, patch);
  queryClient.setQueriesData<Product[]>({ queryKey: productKeys.searches() }, patch);

  // 3) Membership/order may have changed (sorted by price, filtered by name): mark stale.
  //    Active queries refetch in the background; inactive ones refetch on next use.
  void queryClient.invalidateQueries({ queryKey: productKeys.lists(), refetchType: "active" });
  void queryClient.invalidateQueries({ queryKey: productKeys.searches(), refetchType: "none" });
}

/** Real-time: apply pushed events, and resync after reconnecting. */
export function connectProductEvents(queryClient: QueryClient) {
  const source = new EventSource("/api/events/products");
  source.addEventListener("product.updated", (event) => {
    syncProductEverywhere(queryClient, JSON.parse((event as MessageEvent).data));
  });
  source.addEventListener("open", () => {
    // We may have missed events while disconnected
    void queryClient.invalidateQueries({ queryKey: productKeys.all });
  });
  return () => source.close();
}
```

```tsx
// Mutation using the sync helper
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { syncProductEverywhere, type Product } from "./productCache";

export function useRenameProduct() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: ({ id, name }: { id: number; name: string }) =>
      fetch(`/api/products/${id}`, {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ name }),
      }).then((r) => {
        if (!r.ok) throw new Error("Rename failed");
        return r.json() as Promise<Product>;
      }),
    onSuccess: (product) => syncProductEverywhere(queryClient, product),
  });
}
```

```ts
// Server side (RSC): per-request deduplication
import { cache } from "react";
import { db } from "@/lib/db";

export const getProduct = cache(async (id: number) => db.product.findUnique({ where: { id } }));
// Layout, page and metadata can all call getProduct(42): one DB query per request.
```

### Code Explanation

- **`syncProductEverywhere`** is a single place encoding "which caches can contain a product." It writes the **server-confirmed** entity into the detail cache, **patches** it in all lists and search results with `setQueriesData`, and **invalidates** lists (active ones refetch now) because sorting and filtering may change membership. Searches are only marked stale (`refetchType: "none"`) to avoid unnecessary traffic.
- **Real-time events** reuse the same helper, so local mutations and remote changes follow identical rules.
- **On reconnect**, everything product-related is invalidated, because events may have been missed.
- **`cache(getProduct)`** on the server deduplicates database calls within one request across components.
- Centralizing these rules prevents the most common source of inconsistency: each component author inventing their own invalidation.

### Visual Diagram

```mermaid
flowchart TD
    M["Mutation success<br/>(server-confirmed product)"] --> Sync["syncProductEverywhere"]
    WS["Real-time event product.updated"] --> Sync
    Sync --> D["setQueryData detail(id)"]
    Sync --> L["setQueriesData lists: patch entity"]
    Sync --> S["setQueriesData searches: patch entity"]
    Sync --> I["invalidate lists (active refetch)<br/>searches (stale only)"]
    I --> Refetch["Background refetch fixes order and membership"]
    subgraph Dedup["Deduplication layers"]
        C1["Same query key: one in-flight request"]
        C2["React cache(): one server call per request"]
        C3["HTTP cache / ETags"]
    end
```

**Explanation:** every confirmed change (local mutation or pushed event) flows through one sync function that updates the exact detail entry, patches the entity in lists and searches, and invalidates collections whose membership might change. Separately, deduplication at the client cache, server `cache()` and HTTP layers prevents redundant requests.

### Real-World Example

A CRM showed outdated contact names in sidebars and search results after edits, causing support tickets. Each screen had its own invalidation logic. The team introduced key factories and a `syncContactEverywhere` helper used by mutations and WebSocket events, plus reconnection invalidation. Inconsistency reports disappeared, and request volume dropped because many refetches were replaced by direct cache patches.

### Best Practices

- Use **key factories** so related entries share prefixes.
- **Centralize** per-entity sync logic.
- Write **server-confirmed** data into caches; invalidate collections whose membership may change.
- Choose tags (RTK Query) or normalized caches (GraphQL) where they fit.
- Resync after reconnecting real-time channels.
- Deduplicate on the server with `cache()` and on the network with HTTP caching.

### Common Mistakes

- Updating only the entry that was edited.
- Inconsistent keys for the same data (no deduplication, no invalidation match).
- Invalidating the whole cache after every mutation.
- Writing unconfirmed client data into caches without rollback (see Question 22).
- Ignoring missed events after WebSocket reconnects.

### Interview Tip

Name the **entity duplication problem**, compare **invalidation, write-through, tags and normalized caches**, and describe **deduplication layers** (client cache, React `cache()`, HTTP). Centralized sync helpers and reconnect handling show production experience.

## Key Takeaways

- The same entity appears in many cache entries; mutations must update or invalidate all of them.
- Invalidation is simplest; write-through updates reduce requests; tags and normalized caches automate it.
- Real-time events should reuse the same sync rules, with a resync after reconnecting.
- Client cache libraries deduplicate by key; React `cache()` deduplicates per server request.
- Consistent key design is the foundation of both consistency and deduplication.

## References

- [TanStack Query – Updates from Mutation Responses](https://tanstack.com/query/latest/docs/framework/react/guides/updates-from-mutation-responses)
- [TanStack Query – Query Invalidation](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation)
- [Redux Toolkit – RTK Query Automated Re-fetching (tags)](https://redux-toolkit.js.org/rtk-query/usage/automated-refetching)
- [Apollo Client – Caching overview (normalization)](https://www.apollographql.com/docs/react/caching/overview)
- [React – cache](https://react.dev/reference/react/cache)
- [MDN – HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
