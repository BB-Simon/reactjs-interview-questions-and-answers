# Question 10: How Do You Decide Between Server Components and Client Components?

**Level:** Advanced

**Category:** Server Components / Architecture

**Difficulty:** Senior

## Question

In an RSC application, how do you decide which components should be Server Components and which should be Client Components? How do you structure boundaries, share data, handle context providers and avoid common anti-patterns?

## Answer

Rule of thumb: **Server Components by default, Client Components where you need interactivity or the browser.**

| Need | Component type |
|---|---|
| Fetch data, access the DB, secrets, file system | **Server** |
| Heavy dependencies only needed to render (Markdown, syntax highlighting) | **Server** |
| Static or mostly static content, layouts, SEO content | **Server** |
| `useState`, `useReducer`, `useEffect`, refs | **Client** |
| Event handlers (`onClick`, `onChange`) | **Client** |
| Browser APIs (`window`, `localStorage`, `IntersectionObserver`) | **Client** |
| Context providers or consumers, Hook-based third-party UI libraries | **Client** |
| Real-time updates, state-driven animations | **Client** |

Architectural principles:
1. **Push client boundaries to the leaves.** Make the *button* a Client Component, not the whole page.
2. **Compose, don't import:** pass Server Components into Client Components as `children` or props.
3. **Pass minimal, serializable props** across the boundary (only the fields needed, never secrets).
4. **Providers live in a small Client Component** that wraps `children`. Server content can still be passed inside.
5. **Data flows down from the server.** Mutations go back through **Server Functions** or APIs, followed by revalidation.

### Detailed Explanation

#### The boundary is transitive

Everything imported by a `"use client"` module becomes client code. Importing a large, server-friendly component into a Client Component **turns it into** client code too, and its JavaScript is shipped. That's why composition through `children` matters.

#### Pattern 1: interactive leaf

```tsx
// Server
export default async function ProductPage({ id }: { id: string }) {
  const product = await getProduct(id);
  return (
    <>
      <ProductDetails product={product} />       {/* server */}
      <AddToCartButton productId={product.id} /> {/* client leaf */}
    </>
  );
}
```

#### Pattern 2: client wrapper, server children

```tsx
"use client";
export function Collapsible({ title, children }: { title: string; children: React.ReactNode }) {
  const [open, setOpen] = useState(false);
  return (
    <section>
      <button aria-expanded={open} onClick={() => setOpen((o) => !o)}>{title}</button>
      {open && children}
    </section>
  );
}

// Server
<Collapsible title="Specifications">
  <SpecsTable productId={id} />  {/* Server Component rendered on the server */}
</Collapsible>
```

#### Pattern 3: providers

```tsx
// providers.tsx
"use client";
export function Providers({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(() => new QueryClient());
  return (
    <QueryClientProvider client={queryClient}>
      <ThemeProvider>{children}</ThemeProvider>
    </QueryClientProvider>
  );
}

// app/layout.tsx (Server)
<html><body><Providers>{children}</Providers></body></html>
```

The providers are client code, but **`children` can still be Server Components**.

#### Pattern 4: passing promises to the client for streaming

```tsx
// Server: start the fetch, don't await it
const reviewsPromise = getReviews(id);
return <Suspense fallback={<Spinner />}><Reviews reviewsPromise={reviewsPromise} /></Suspense>;

// Client
"use client";
function Reviews({ reviewsPromise }: { reviewsPromise: Promise<Review[]> }) {
  const reviews = use(reviewsPromise); // suspends until resolved
  return <SortableReviewList reviews={reviews} />;
}
```

#### Sharing data between Server Components

There is no Context in Server Components. Instead, **call the data function again** and deduplicate it with **`cache()`** (React's per-request memoization for server code):

```tsx
import { cache } from "react";
export const getUser = cache(async (id: string) => db.user.findUnique({ where: { id } }));
```

The layout and the page can both call `getUser(id)`, and it runs once per request.

#### Avoiding data leaks

```tsx
// ❌ The whole user record (passwordHash, email, internal flags) is serialized to the client
<UserMenu user={user} />

// ✅ Only what the client needs
<UserMenu name={user.name} avatarUrl={user.avatarUrl} />
```

React also offers experimental **taint APIs** (`experimental_taintObjectReference`, `experimental_taintUniqueValue`) to block specific objects or values from reaching the client. A **data access layer** that returns DTOs is the robust approach.

#### Anti-patterns

- `"use client"` at the root layout "to make things work."
- Fetching in `useEffect` inside a Client Component when the parent Server Component could fetch.
- Importing Server Components into Client Components (they become client code, or the build fails if they use server-only APIs).
- Passing large objects to many Client Components (send IDs or minimal DTOs).

### How It Works Behind the Scenes

1. The bundler builds two module graphs: a server graph (Server Components and server code) and a client graph starting from each `"use client"` boundary.
2. Anything imported by a client module becomes part of the client graph and ships to the browser.
3. Server Components rendered as `children` of a Client Component are already rendered on the server, so the client receives finished output, not code.
4. Props crossing the boundary are serialized by Flight. Non-serializable values (plain functions, class instances) cause errors.

### Code Example

A dashboard with a clean server/client split:

```tsx
// app/dashboard/page.tsx — Server Component
import { cache, Suspense } from "react";
import { getSession } from "@/lib/auth";
import { db } from "@/lib/db";
import { DateRangePicker } from "./DateRangePicker";
import { RevenueChart } from "./RevenueChart";
import { Collapsible } from "./Collapsible";

const getStats = cache(async (orgId: string, range: string) =>
  db.stats.aggregate({ where: { orgId, range } })
);

export default async function DashboardPage({
  searchParams,
}: {
  searchParams: Promise<{ range?: string }>;
}) {
  const session = await getSession();
  if (!session) return <p>Please sign in.</p>;
  const { range = "30d" } = await searchParams;

  return (
    <main>
      <h1>Dashboard</h1>
      {/* Client leaf: updates the URL, which re-renders this Server Component */}
      <DateRangePicker value={range} />

      <Suspense fallback={<p>Loading revenue…</p>}>
        <Revenue orgId={session.orgId} range={range} />
      </Suspense>

      <Collapsible title="Top customers">
        <TopCustomers orgId={session.orgId} />
      </Collapsible>
    </main>
  );
}

async function Revenue({ orgId, range }: { orgId: string; range: string }) {
  const stats = await getStats(orgId, range);
  // Send only the series the chart needs (serializable, minimal)
  const points = stats.daily.map((d) => ({ date: d.date.toISOString(), value: d.revenue }));
  return <RevenueChart points={points} />;
}

async function TopCustomers({ orgId }: { orgId: string }) {
  const customers = await db.customer.findMany({ where: { orgId }, take: 5, orderBy: { revenue: "desc" } });
  return (
    <ol>
      {customers.map((c) => (
        <li key={c.id}>{c.name}</li>
      ))}
    </ol>
  );
}
```

```tsx
// app/dashboard/DateRangePicker.tsx — Client Component
"use client";
import { useRouter, useSearchParams } from "next/navigation";
import { useTransition } from "react";

export function DateRangePicker({ value }: { value: string }) {
  const router = useRouter();
  const searchParams = useSearchParams();
  const [isPending, startTransition] = useTransition();

  return (
    <label>
      Range{" "}
      <select
        value={value}
        onChange={(event) => {
          const params = new URLSearchParams(searchParams);
          params.set("range", event.target.value);
          startTransition(() => router.push(`?${params.toString()}`));
        }}
      >
        <option value="7d">Last 7 days</option>
        <option value="30d">Last 30 days</option>
        <option value="90d">Last 90 days</option>
      </select>
      {isPending && " Updating…"}
    </label>
  );
}
```

### Code Explanation

- **`DashboardPage`, `Revenue`, `TopCustomers`** are Server Components: they check the session, query the database and shape data.
- **`DateRangePicker`** is the only stateful client piece for filtering. It updates the URL in a **transition**. The framework fetches a new RSC payload for the new `range`, while the old dashboard stays visible.
- **`RevenueChart`** (a Client Component, not shown) receives **minimal serializable points**, not raw DB rows.
- **`Collapsible`** (client) receives `TopCustomers` (server) as `children`: server-rendered content inside client interactivity.
- **`cache(getStats)`** deduplicates calls within a request if several components need the same stats.

### Visual Diagram

```mermaid
flowchart TD
    Page["DashboardPage (Server)<br/>session, searchParams"] --> Picker["DateRangePicker (Client leaf)"]
    Page --> Rev["Revenue (Server, in Suspense)"]
    Rev --> Chart["RevenueChart (Client)<br/>props: minimal points"]
    Page --> Coll["Collapsible (Client wrapper)"]
    Coll --> TC["TopCustomers (Server, passed as children)"]
    Picker -->|"router.push ?range= (transition)"| Page
    DB[("Database")] --> Rev
    DB --> TC
```

**Explanation:** Server Components form the backbone: they read data and decide what to render. Client Components appear only as **leaves** (picker, chart) or **wrappers** whose server content arrives through `children`. Interactions in client leaves change the URL, which re-renders the server tree with new data.

### Real-World Example

An e-commerce team migrating to the Next.js App Router initially put `"use client"` in the root layout because a context provider failed to compile. The client bundle stayed as large as before. Refactoring to a `Providers` client wrapper, moving data fetching into Server Components, and keeping only filters, cart buttons and carousels as Client Components cut JavaScript per page by about 60%.

### Best Practices

- Default to Server Components. Opt into the client deliberately.
- Keep client boundaries small and at the leaves.
- Use composition (`children`) to nest server content inside client UI.
- Pass minimal DTOs. Never pass secrets or full DB records.
- Use `cache()` for per-request deduplication on the server.
- Use URL state (search params) to connect client controls with server data.

### Common Mistakes

- Making whole pages client-side for one interactive element.
- Fetching in client effects when the server could fetch.
- Over-serializing large objects into the payload.
- Using Context in Server Components (not supported).
- Forgetting that Hook-based third-party components need a `"use client"` wrapper.

### Interview Tip

Give the **decision table**, then the **four composition patterns** (interactive leaf, client wrapper with server children, providers, promises passed to `use`). Mention **`cache()`**, **minimal DTOs / taint APIs** and **URL state**. This shows architectural judgment beyond "server is faster."

## Key Takeaways

- Server Components by default. Client Components for interactivity and browser APIs.
- Push `"use client"` boundaries down to the leaves.
- Use `children` to place server-rendered content inside client components.
- Pass minimal, serializable, non-sensitive props.
- Share server data with `cache()`, not Context.

## References

- [React – Server Components](https://react.dev/reference/rsc/server-components)
- [React – 'use client'](https://react.dev/reference/rsc/use-client)
- [React – cache](https://react.dev/reference/react/cache)
- [React – experimental_taintObjectReference](https://react.dev/reference/react/experimental_taintObjectReference)
- [Next.js – Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
