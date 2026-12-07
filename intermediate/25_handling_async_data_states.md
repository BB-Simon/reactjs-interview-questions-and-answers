# Question 25: How Do You Handle Loading, Success, Empty and Error States for Async Data?

**Level:** Intermediate

**Category:** Data Fetching / UX Architecture

**Difficulty:** Intermediate

## Question

How should a React application handle the different states of asynchronous data (idle, loading, success, empty, error, refetching)? How do you avoid impossible states, request waterfalls and layout shifts?

## Answer

Every piece of async data can be in several states, and a good UI handles **all** of them deliberately:

| State | What to show |
|---|---|
| **Idle** | Nothing requested yet (for example, a search box before typing) |
| **Loading (first load)** | Skeleton or spinner, ideally the same size as the content to avoid layout shift |
| **Success with data** | The content |
| **Success but empty** | A helpful empty state ("No invoices yet. Create one") |
| **Error** | A clear message, plus a **retry** action. Log the details. |
| **Refetching / stale** | Keep showing the old data, with a subtle "updating" indicator |
| **Partial** | Some sections loaded, others still loading or failed. Isolate them. |

Key techniques:
1. **Model state as a discriminated union** (`status: "loading" | "error" | "success"`) instead of independent booleans, so impossible combinations can't happen.
2. **Use a data library** (TanStack Query, RTK Query) or framework loaders, which provide `isPending`, `isError` and `isFetching` and handle retries and caching.
3. **Use Suspense and error boundaries** for **declarative** loading and error UI at chosen boundaries.
4. **Avoid waterfalls:** start independent requests in parallel and as early as possible (route loaders, prefetching).
5. **Avoid layout shifts:** use skeletons with fixed dimensions, and keep previous data visible during refetches.

### Detailed Explanation

#### Booleans vs a status union

```tsx
// ❌ 2^3 = 8 combinations, many of them impossible (isLoading && isError?)
const [isLoading, setIsLoading] = useState(false);
const [isError, setIsError] = useState(false);
const [data, setData] = useState<User[] | null>(null);

// ✅ only valid combinations exist
type State =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "error"; error: Error }
  | { status: "success"; data: User[] };
```

TypeScript narrows the type for each branch, so you can't read `data` while loading.

#### Imperative branching vs declarative boundaries

**Imperative** (each component checks its own status):

```tsx
const { data, isPending, isError, error, refetch } = useQuery(...);
if (isPending) return <Skeleton />;
if (isError) return <ErrorState error={error} onRetry={refetch} />;
if (data.length === 0) return <EmptyState />;
return <List items={data} />;
```

**Declarative** (Suspense + error boundary):

```tsx
<ErrorBoundary FallbackComponent={ErrorState}>
  <Suspense fallback={<Skeleton />}>
    <UsersList /> {/* uses useSuspenseQuery: data is always defined here */}
  </Suspense>
</ErrorBoundary>
```

With Suspense, the component **only renders when data is ready**. Loading and error UI live at boundaries you choose, which coordinates several components with one fallback.

#### Waterfalls

A **waterfall** happens when requests run **one after another** even though they could run in parallel:

```tsx
function ProfilePage() {
  const user = useQuery({ queryKey: ["user"], queryFn: fetchUser });
  if (user.isPending) return <Spinner />;
  return <Posts userId={user.data.id} />; // Posts only starts fetching after the user loads
}
```

Sometimes this dependency is real (you need the id). Often it isn't. Fixes:
- **Fetch in parallel** with `useQueries` or several `useQuery` calls at the same level.
- **Hoist fetching** to route loaders (React Router data mode, Next.js) so it starts **before** rendering.
- **Prefetch** on hover or intent (`queryClient.prefetchQuery`).
- **Server Components** fetch on the server, close to the data source.

#### Refetching and stale data

Don't replace content with a spinner on every refetch. Show the cached data, and indicate background activity:

```tsx
const { data, isFetching } = useQuery(...);
<div aria-busy={isFetching}>{/* content */}{isFetching && <small>Refreshing…</small>}</div>
```

#### Error UX

- Separate **expected** errors (404 Not Found, validation errors) from **unexpected** ones (500, network failure).
- Show a human-readable message and a **retry** action. Log technical details to monitoring.
- Isolate failures so one failed widget doesn't break the page.

#### Accessibility

- `aria-busy="true"` on regions that are loading.
- `role="alert"` for errors, and `role="status"` or `aria-live="polite"` for non-urgent updates.
- Keep focus stable. Don't remove the focused element during refetches.

### How It Works Behind the Scenes

1. An async request moves through states: idle → pending → success or error (with optional background refetching).
2. Each state is represented in React state (or a library's cache entry), and every change triggers a render showing the matching UI.
3. With Suspense, "pending" is expressed by the component suspending, and the nearest boundary shows the fallback.
4. Errors thrown during render go to error boundaries. Errors stored in state are rendered as normal UI.

### Code Example

A reusable `AsyncBoundary` and a data component using Suspense-enabled TanStack Query:

```tsx
// AsyncBoundary.tsx
import { Suspense, type ReactNode } from "react";
import { ErrorBoundary, type FallbackProps } from "react-error-boundary";
import { QueryErrorResetBoundary } from "@tanstack/react-query";

function ErrorState({ error, resetErrorBoundary }: FallbackProps) {
  return (
    <div role="alert" className="error-state">
      <p>Something went wrong while loading this section.</p>
      <details>
        <summary>Details</summary>
        <code>{(error as Error).message}</code>
      </details>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

export function AsyncBoundary({ fallback, children }: { fallback: ReactNode; children: ReactNode }) {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary onReset={reset} FallbackComponent={ErrorState}>
          <Suspense fallback={fallback}>{children}</Suspense>
        </ErrorBoundary>
      )}
    </QueryErrorResetBoundary>
  );
}
```

```tsx
// Invoices.tsx
import { useSuspenseQuery } from "@tanstack/react-query";
import { AsyncBoundary } from "./AsyncBoundary";

type Invoice = { id: string; customer: string; total: number };

async function fetchInvoices(): Promise<Invoice[]> {
  const response = await fetch("/api/invoices");
  if (!response.ok) throw new Error(`Failed to load invoices (${response.status})`);
  return response.json();
}

function InvoiceList() {
  const { data: invoices, isFetching } = useSuspenseQuery({
    queryKey: ["invoices"],
    queryFn: fetchInvoices,
  });

  if (invoices.length === 0) {
    return (
      <div className="empty-state">
        <p>No invoices yet.</p>
        <button>Create your first invoice</button>
      </div>
    );
  }

  return (
    <div aria-busy={isFetching}>
      {isFetching && <p role="status">Refreshing…</p>}
      <ul>
        {invoices.map((invoice) => (
          <li key={invoice.id}>
            {invoice.customer}: ${invoice.total.toFixed(2)}
          </li>
        ))}
      </ul>
    </div>
  );
}

function InvoiceSkeleton() {
  return (
    <ul aria-busy="true" aria-label="Loading invoices">
      {Array.from({ length: 5 }, (_, i) => (
        <li key={i} className="skeleton-row" style={{ height: 24 }} />
      ))}
    </ul>
  );
}

export function InvoicesPage() {
  return (
    <main>
      <h1>Invoices</h1>
      <AsyncBoundary fallback={<InvoiceSkeleton />}>
        <InvoiceList />
      </AsyncBoundary>
    </main>
  );
}
```

### Code Explanation

- **`AsyncBoundary`** combines three things:
  - `Suspense` shows the `fallback` while any child is waiting for data.
  - `ErrorBoundary` shows `ErrorState` if a child throws, including query errors thrown by `useSuspenseQuery`.
  - `QueryErrorResetBoundary` + `onReset={reset}` makes "Try again" reset the failed queries, so they refetch instead of immediately throwing the cached error again.
- **`InvoiceList`** uses `useSuspenseQuery`, so `data` is **always defined**. The component handles only **empty** and **success** states.
- **Background refetches** don't suspend again. `isFetching` drives a subtle "Refreshing…" status.
- **The skeleton** has fixed row heights to reduce layout shift, and is labeled for screen readers.
- The page heading renders immediately. Only the list area shows a fallback.

### Visual Diagram

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Loading: request starts
    Loading --> Success: data received
    Loading --> Error: request failed (after retries)
    Success --> Empty: data is an empty list
    Success --> Refetching: background refetch
    Empty --> Refetching: background refetch
    Refetching --> Success: new data
    Refetching --> Success: refetch failed (keep old data, show warning)
    Error --> Loading: user clicks Retry
```

**Explanation:** async data follows a small state machine. The first load shows a loading UI. Success may contain data or be empty. Background refetches keep the current content visible instead of returning to "loading." Errors offer a retry that goes back to loading. Designing the UI around this machine avoids missing states and confusing flickers.

### Real-World Example

An analytics dashboard has six widgets with independent API calls. Each widget is wrapped in its own `AsyncBoundary` with a correctly sized skeleton. A slow or failed widget doesn't block or break the rest. Navigating back to the dashboard shows cached data instantly, and widgets refresh quietly in the background.

### Best Practices

- Design every async view for loading, error, empty and success states.
- Use discriminated unions or library-provided status fields instead of ad-hoc booleans.
- Place Suspense and error boundaries at meaningful UI sections.
- Start requests early and in parallel to avoid waterfalls.
- Keep stale data visible during refetches. Use skeletons sized like the real content.
- Offer retry actions and log errors.

### Common Mistakes

- Only coding the happy path.
- Showing a full-page spinner for every small refetch.
- Sequential fetching in nested components when the data isn't dependent.
- One giant boundary for the whole page, so everything waits for the slowest request.
- Not handling empty states ("Showing 0 results" with no guidance).

### Interview Tip

Describe async data as a **state machine**, show **discriminated unions** for safety, and contrast **imperative branching** with **Suspense + error boundaries**. Bonus points for **waterfalls**, **stale-while-revalidate UX** (`isFetching` vs `isPending`) and **accessibility** of loading states.

## Key Takeaways

- Handle idle, loading, success, empty, error and refetching states.
- Model status with discriminated unions to avoid impossible states.
- Suspense and error boundaries make loading and error UI declarative.
- Avoid waterfalls by fetching early and in parallel.
- Show stale data during refetches, and use skeletons to prevent layout shift.

## References

- [React – Suspense](https://react.dev/reference/react/Suspense)
- [React – Choosing the State Structure: avoid contradictions](https://react.dev/learn/choosing-the-state-structure#avoid-contradictions-in-state)
- [TanStack Query – Suspense](https://tanstack.com/query/latest/docs/framework/react/guides/suspense)
- [TanStack Query – Query Retries](https://tanstack.com/query/latest/docs/framework/react/guides/query-retries)
- [TanStack Query – Prefetching & Router Integration](https://tanstack.com/query/latest/docs/framework/react/guides/prefetching)
