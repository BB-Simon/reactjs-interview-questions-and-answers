# Question 29: How Do You Fetch API Data in React?

**Level:** Basic

**Category:** Data Fetching

**Difficulty:** Beginner

## Question

How do you fetch data from an API in a React component? How do you handle loading, error and empty states, and what are the problems with fetching in `useEffect`?

## Answer

In a client-side React app, the basic approach is:

1. Store the **data**, **loading** and **error** state.
2. Start the request in **`useEffect`** (because fetching is a side effect that synchronizes with the network).
3. **Ignore or abort** outdated responses in the effect's **cleanup** to avoid race conditions.
4. Render **loading**, **error**, **empty** and **success** states.

```tsx
useEffect(() => {
  const controller = new AbortController();
  fetch(`/api/users/${id}`, { signal: controller.signal })
    .then((res) => res.json())
    .then(setUser)
    .catch(...);
  return () => controller.abort();
}, [id]);
```

This works, but it has limitations: no **caching**, **duplicate requests**, **network waterfalls** (child waits for parent) and lots of boilerplate. The React docs recommend that real applications use a **framework's data fetching** (Next.js, React Router loaders), **Server Components**, or a **client-side cache library** like **TanStack Query**, SWR or RTK Query.

### Detailed Explanation

#### Why not fetch during render?

Rendering must be pure. A `fetch()` in the component body would run on **every render**, and if it sets state, it causes an **infinite loop** (render → fetch → setState → render → ...). Effects run after the commit and only when dependencies change.

#### Race conditions

Suppose a user quickly clicks profile 1, then profile 2. Two requests start. If the response for profile 1 arrives **after** profile 2's, the screen shows the wrong user. The fix is cleanup:

- **`AbortController`**: actually cancels the network request.
- **An `ignore` flag**: lets the request finish but ignores its result.

```tsx
useEffect(() => {
  let ignore = false;
  fetchUser(id).then((user) => {
    if (!ignore) setUser(user);
  });
  return () => {
    ignore = true;
  };
}, [id]);
```

#### Async functions in effects

The effect callback must return either nothing or a cleanup function, **not a Promise**. So don't make the effect itself `async`:

```tsx
// ❌
useEffect(async () => { ... }, []);

// ✅
useEffect(() => {
  async function load() { ... }
  load();
}, []);
```

#### `fetch` does not reject on HTTP errors

`fetch` only rejects on **network failures**. A 404 or 500 response **resolves** normally, so always check `response.ok`.

#### Modern alternatives (preview)

```tsx
// TanStack Query: caching, deduplication, retries and refetching built in
const { data, isPending, error } = useQuery({
  queryKey: ["user", id],
  queryFn: () => fetchUser(id),
});
```

You will learn TanStack Query, Suspense and Server Components in the intermediate and advanced sections.

### How It Works Behind the Scenes

1. `fetch` returns a Promise. The request runs outside React, and the component only updates when you set state with the result.
2. Effects run after commit, so the first render always shows the initial (loading) state before data arrives.
3. When dependencies change or the component unmounts, the effect cleanup can ignore or abort stale requests.
4. Libraries like TanStack Query store results in a cache keyed by query key, deduplicate requests and refetch in the background.

### Code Example

A complete, reusable custom Hook plus a component that uses it:

```tsx
// useFetch.ts
import { useEffect, useState } from "react";

type FetchState<T> =
  | { status: "loading"; data: null; error: null }
  | { status: "error"; data: null; error: Error }
  | { status: "success"; data: T; error: null };

export function useFetch<T>(url: string): FetchState<T> {
  const [state, setState] = useState<FetchState<T>>({ status: "loading", data: null, error: null });

  useEffect(() => {
    const controller = new AbortController();
    setState({ status: "loading", data: null, error: null });

    async function load() {
      try {
        const response = await fetch(url, { signal: controller.signal });
        if (!response.ok) {
          throw new Error(`Request failed with status ${response.status}`);
        }
        const json = (await response.json()) as T;
        setState({ status: "success", data: json, error: null });
      } catch (error) {
        if (controller.signal.aborted) return; // outdated request: ignore
        setState({ status: "error", data: null, error: error as Error });
      }
    }

    load();
    return () => controller.abort();
  }, [url]);

  return state;
}
```

```tsx
// UserList.tsx
import { useFetch } from "./useFetch";

type User = { id: number; name: string; email: string };

export function UserList() {
  const result = useFetch<User[]>("https://jsonplaceholder.typicode.com/users");

  if (result.status === "loading") return <p aria-busy="true">Loading users...</p>;
  if (result.status === "error") return <p role="alert">Error: {result.error.message}</p>;
  if (result.data.length === 0) return <p>No users found.</p>;

  return (
    <ul>
      {result.data.map((user) => (
        <li key={user.id}>
          {user.name} – {user.email}
        </li>
      ))}
    </ul>
  );
}
```

### Code Explanation

- **`FetchState<T>`** is a **discriminated union**. Checking `status` lets TypeScript know exactly which fields are available, and it makes impossible combinations (loading and error at once) impossible to represent.
- **`useEffect(..., [url])`** starts a new request when the component mounts and whenever `url` changes.
- **`AbortController`** cancels the previous request in the cleanup. That runs when `url` changes, on unmount, and in Strict Mode's development double-run. Aborted requests reject with an `AbortError`, which we ignore.
- **`response.ok`** is checked because `fetch` does not throw on 4xx/5xx responses.
- **`UserList`** renders four states: loading, error, empty and success. Every real data-driven UI should handle all four.

**Expected behavior:** "Loading users..." briefly appears, then a list of 10 users from the JSONPlaceholder demo API. If the network fails, an error message appears.

### Visual Diagram

```mermaid
sequenceDiagram
    participant C as Component
    participant R as React
    participant E as Effect
    participant API as Server API

    C->>R: first render (status loading)
    R->>R: commit DOM (Loading...)
    R->>E: run effect setup
    E->>API: fetch(url, signal)
    API-->>E: JSON response
    E->>R: setState(success, data)
    R->>C: re-render with data
    R->>R: commit DOM (user list)
    Note over E,API: If url changes or the component unmounts first,<br/>cleanup calls controller.abort() and the stale result is ignored
```

**Explanation:** the component first renders a loading state. After commit, the effect starts the request. When the response arrives, the effect sets state, React re-renders and the list is committed. If the dependency changes or the component unmounts before the response arrives, the cleanup aborts the old request, so a stale response can never overwrite newer data.

### Real-World Example

Fetching the current user's profile on a settings page, loading a list of products, or showing search results. In production, teams typically use TanStack Query (or the framework's loaders) for caching between pages, background refetching, retries, pagination and request deduplication. Writing all of that by hand with `useEffect` is error-prone.

### Best Practices

- Always handle loading, error, empty and success states.
- Clean up with `AbortController` or an `ignore` flag to avoid race conditions.
- Check `response.ok`.
- Extract fetching logic into a custom Hook, or better, use a data-fetching library.
- Fetch data as early as possible (in route loaders or on the server) to avoid waterfalls.
- Never put secret API keys in client-side code.

### Common Mistakes

- Fetching in the component body, which causes infinite loops.
- An `async` effect callback.
- Missing dependencies (for example `url`), so the data does not update.
- No cleanup, so responses arrive out of order and the UI shows wrong data.
- Using many separate booleans (`isLoading`, `isError`, `isSuccess`) that can contradict each other.

### Interview Tip

Show the full `useEffect` pattern **with cleanup**, explain **race conditions**, and then say that production apps should use **TanStack Query, framework loaders or Server Components** for caching and deduplication. Knowing both the manual pattern and why libraries exist is exactly what interviewers look for.

## Key Takeaways

- Fetch in effects (or better, in frameworks and libraries), never during render.
- Handle loading, error, empty and success states.
- Use cleanup (abort or ignore) to prevent race conditions.
- `fetch` resolves on HTTP errors, so check `response.ok`.
- Libraries like TanStack Query add caching, deduplication and retries.

## References

- [React – Synchronizing with Effects: Fetching data](https://react.dev/learn/synchronizing-with-effects#fetching-data)
- [React – You Might Not Need an Effect: Fetching data](https://react.dev/learn/you-might-not-need-an-effect#fetching-data)
- [React – useEffect: Fetching data with Effects](https://react.dev/reference/react/useEffect#fetching-data-with-effects)
- [TanStack Query – Overview](https://tanstack.com/query/latest/docs/framework/react/overview)
- [MDN – Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
