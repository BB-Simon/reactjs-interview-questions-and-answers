# Question 26: How Do You Handle Race Conditions in Asynchronous Requests in React?

**Level:** Advanced

**Category:** Async / Data Fetching

**Difficulty:** Senior

## Question

What race conditions occur with async requests in React (search-as-you-type, fast navigation, concurrent mutations)? How do you prevent them using effect cleanup flags, `AbortController`, request IDs, data libraries, transitions and Actions?

## Answer

A **race condition** happens when **multiple async operations overlap** and their results are applied in an **order different from the order they were started**, so the UI shows **stale or wrong data**.

Classic example: a user types "re", then "react". The request for "re" is slower and finishes **last**, overwriting the "react" results with "re" results.

Solutions by context:

| Situation | Solution |
|---|---|
| Fetch in `useEffect` | **Ignore stale responses** with a cleanup flag (`let ignore = false; return () => { ignore = true }`) and/or **abort** with `AbortController` |
| Search / typeahead | Abort previous requests, debounce, or use a data library keyed by the query |
| Data fetching in general | **TanStack Query / RTK Query / SWR**: results are stored **per key**, so a late response for an old key can't overwrite the current key's data; outdated requests can be cancelled via `signal` |
| Fast navigation | Router loaders abort outdated navigations automatically (React Router passes `request.signal`); transitions keep only the latest |
| Event-driven async (imperative calls) | **Request IDs / sequence numbers**: only apply the response of the latest request |
| Concurrent mutations | Serialize them (queue), use `useActionState` (queues calls in order), versioning/ETags on the server (optimistic concurrency), or cancel queries before optimistic updates |
| Redux thunks | `createAsyncThunk` with `signal` + `abort()`, listener middleware `cancelActiveListeners()` ("take latest") |

Aborting **saves bandwidth and server work**; ignoring stale results guarantees **correctness**. Use both where possible.

### Detailed Explanation

#### The bug

```tsx
// ❌ Race: whichever response arrives LAST wins
useEffect(() => {
  fetch(`/api/search?q=${query}`).then((r) => r.json()).then(setResults);
}, [query]);
```

#### Fix 1: ignore flag (official React pattern)

```tsx
useEffect(() => {
  let ignore = false;
  fetch(`/api/search?q=${encodeURIComponent(query)}`)
    .then((r) => r.json())
    .then((data) => { if (!ignore) setResults(data); });
  return () => { ignore = true; }; // runs when query changes or component unmounts
}, [query]);
```

Each effect run has its own `ignore` variable (a closure). When `query` changes, the previous run's cleanup sets **its** `ignore` to `true`.

#### Fix 2: `AbortController`

```tsx
useEffect(() => {
  const controller = new AbortController();
  fetch(`/api/search?q=${encodeURIComponent(query)}`, { signal: controller.signal })
    .then((r) => r.json())
    .then(setResults)
    .catch((error) => {
      if (error.name !== "AbortError") setError(error);
    });
  return () => controller.abort();
}, [query]);
```

The browser cancels the HTTP request; the promise rejects with `AbortError`, which you must not treat as a user-facing error.

#### Fix 3: request IDs for imperative flows

```tsx
const latestRequestId = useRef(0);
async function handleSearch(q: string) {
  const requestId = ++latestRequestId.current;
  const data = await searchApi(q);
  if (requestId === latestRequestId.current) setResults(data); // only the latest wins
}
```

#### Fix 4: data libraries

```tsx
const { data } = useQuery({
  queryKey: ["search", query],
  queryFn: ({ signal }) => fetch(`/api/search?q=${encodeURIComponent(query)}`, { signal }).then((r) => r.json()),
});
```

The component reads the data for the **current key**. Late responses for older keys go into **their own** cache entries and never replace the current one. With `signal`, outdated requests are cancelled when no longer observed.

#### Fix 5: Suspense + transitions

With `use()` and transitions (or `useDeferredValue`), React renders only the **latest** state; if a newer transition starts, the older render is abandoned and never committed. The promise cache must be keyed by input.

#### Mutation races

- **Double submit:** disable the button while pending (`useFormStatus`, `isPending`) or make the server endpoint **idempotent** (idempotency keys).
- **Out-of-order saves** (autosave): queue saves, or send a **version number**; the server rejects outdated versions (HTTP 409/412 with ETags).
- **Optimistic updates vs refetch:** `cancelQueries` before writing optimistic data (Question 22).
- **`useActionState`** queues actions so each receives the result of the previous one.

#### Server-side races

Client fixes can't prevent two users editing the same record. Use **optimistic concurrency control** (version columns, `If-Match` ETags) and surface conflicts in the UI.

### How It Works Behind the Scenes

1. Each effect run creates its own closure (including its own `ignore` flag or `AbortController`).
2. When dependencies change, React runs the **previous** effect's cleanup before starting the new one, so the old request is marked stale or aborted.
3. `AbortController.abort()` makes `fetch` reject with an `AbortError` and lets the browser cancel the network request.
4. Data libraries store results under the request's key, so a late response updates the cache entry for its own key, not the one currently displayed.

### Code Example

A custom Hook that combines abort + ignore for effect-based fetching, a typeahead using it, and an autosave with version checks:

```tsx
import { useEffect, useRef, useState } from "react";

type AsyncState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: Error };

export function useLatestFetch<T>(url: string | null): AsyncState<T> {
  const [state, setState] = useState<AsyncState<T>>({ status: "idle" });

  useEffect(() => {
    if (!url) {
      setState({ status: "idle" });
      return;
    }
    const controller = new AbortController();
    let ignore = false;
    setState({ status: "loading" });

    fetch(url, { signal: controller.signal })
      .then((response) => {
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        return response.json() as Promise<T>;
      })
      .then((data) => {
        if (!ignore) setState({ status: "success", data });
      })
      .catch((error: unknown) => {
        if (ignore || (error instanceof DOMException && error.name === "AbortError")) return;
        setState({ status: "error", error: error instanceof Error ? error : new Error(String(error)) });
      });

    return () => {
      ignore = true;       // correctness: never apply an outdated result
      controller.abort();  // efficiency: cancel the network request
    };
  }, [url]);

  return state;
}

// Typeahead using the hook
export function CitySearch() {
  const [query, setQuery] = useState("");
  const url = query.trim().length >= 2 ? `/api/cities?q=${encodeURIComponent(query.trim())}` : null;
  const result = useLatestFetch<string[]>(url);

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} aria-label="Search cities" />
      {result.status === "loading" && <p>Searching…</p>}
      {result.status === "error" && <p role="alert">{result.error.message}</p>}
      {result.status === "success" && (
        <ul>{result.data.map((city) => <li key={city}>{city}</li>)}</ul>
      )}
    </div>
  );
}

// Autosave: serialized saves + server-side version check
export function useAutosave(docId: string) {
  const version = useRef(0);
  const queue = useRef<Promise<void>>(Promise.resolve());

  return function save(content: string) {
    // Chain saves so they reach the server in order, each with the latest known version
    queue.current = queue.current.then(async () => {
      const response = await fetch(`/api/docs/${docId}`, {
        method: "PUT",
        headers: { "Content-Type": "application/json", "If-Match": String(version.current) },
        body: JSON.stringify({ content }),
      });
      if (response.status === 412) {
        throw new Error("This document was changed elsewhere. Reload to see the latest version.");
      }
      if (!response.ok) throw new Error("Save failed");
      const saved = (await response.json()) as { version: number };
      version.current = saved.version;
    });
    return queue.current;
  };
}
```

### Code Explanation

- **`useLatestFetch`** combines both protections: `ignore` guarantees that only the **current** effect run updates state, and `abort()` cancels the network request. Abort errors are filtered out so they don't show as failures.
- **`CitySearch`** gets race-free typeahead for free: typing "ber" → "berl" → "berlin" cancels the earlier requests, and a slow "ber" response can never overwrite "berlin" results.
- **`useAutosave`** solves a **mutation race**: saves are **chained** so they arrive in order, and each sends the last known **version** via `If-Match`. If another tab or user saved in between, the server responds **412 Precondition Failed**, and the UI tells the user instead of silently overwriting their changes.
- In production code, `useQuery` would replace `useLatestFetch`, but understanding the underlying mechanism is what interviewers test.

### Visual Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant E as Effect runs
    participant S as Server

    U->>E: query = "re"
    E->>S: request 1 (q=re)
    U->>E: query = "react"
    E->>E: cleanup run 1: ignore = true, abort()
    E->>S: request 2 (q=react)
    S-->>E: response 2 (react)
    E->>U: show react results
    S--xE: response 1 aborted or ignored
    Note over E,U: stale "re" results can never overwrite "react"
```

**Explanation:** when the query changes, the previous effect's cleanup marks its result as stale and aborts its request before the new request starts. Even if the old response arrives later, it is either cancelled or ignored, so the UI always reflects the latest input.

### Real-World Example

A flight search page occasionally showed results for the previous date after users quickly changed dates, causing wrong bookings to be selected. Investigation showed the effect-based fetch applied whichever response came last. Moving to TanStack Query (results keyed by search parameters, with `signal`) fixed the display race, and adding idempotency keys to the booking endpoint fixed a separate double-booking race caused by double clicks.

### Best Practices

- Always handle staleness in effect-based fetching (ignore flag + abort).
- Prefer **data libraries** or **framework loaders** that key results by input.
- Pass **`signal`** to `fetch` everywhere.
- Treat `AbortError` as non-errors.
- Serialize or version **mutations**; make endpoints idempotent.
- Disable submit while pending.

### Common Mistakes

- Fetching in effects without cleanup.
- Showing "Request aborted" errors to users.
- Using a single shared "latest result" variable for different keys.
- Relying on debouncing alone (it reduces but doesn't eliminate races).
- Ignoring server-side concurrency (lost updates between users or tabs).

### Interview Tip

Show the **bug**, then the **ignore-flag fix** (and why each effect run has its own flag), **`AbortController`**, **request IDs**, and how **data libraries key by input**. Extend to **mutation races** (queues, versions/ETags, idempotency). Covering both reads and writes is what makes the answer senior.

## Key Takeaways

- Race conditions occur when overlapping async results are applied out of order.
- In effects, use a cleanup ignore flag for correctness and `AbortController` for efficiency.
- Data libraries store results per key, preventing stale overwrites.
- Request IDs handle imperative flows; transitions commit only the latest render.
- Mutations need ordering, versioning or idempotency, not just client-side guards.

## References

- [React – Synchronizing with Effects: Fetching data](https://react.dev/learn/synchronizing-with-effects#fetching-data)
- [React – You Might Not Need an Effect: Fetching data](https://react.dev/learn/you-might-not-need-an-effect#fetching-data)
- [MDN – AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [TanStack Query – Query Cancellation](https://tanstack.com/query/latest/docs/framework/react/guides/query-cancellation)
- [React Router – Data Loading (request signal)](https://reactrouter.com/start/data/data-loading)
- [MDN – HTTP conditional requests (ETag, If-Match)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Conditional_requests)
