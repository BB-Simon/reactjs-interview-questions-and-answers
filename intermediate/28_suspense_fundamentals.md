# Question 28: What Is React Suspense, and How Does It Work?

**Level:** Intermediate

**Category:** Suspense / Concurrent React

**Difficulty:** Intermediate

## Question

What is `<Suspense>`? What does it mean for a component to "suspend," what can trigger suspension, and how do nested Suspense boundaries and transitions affect what the user sees?

## Answer

`<Suspense>` lets you **declare a loading UI (`fallback`) for a part of the tree** that isn't ready to render yet:

```tsx
<Suspense fallback={<Spinner />}>
  <Comments />
</Suspense>
```

A component **suspends** when it can't finish rendering because it is **waiting for something asynchronous**. React then shows the **nearest Suspense boundary's fallback**, and retries rendering when the data or code is ready.

Things that can trigger Suspense (**Suspense-enabled sources** only):
- **Lazy-loaded components** (`React.lazy`).
- **Reading a promise with `use(promise)`** (React 19).
- **Suspense-enabled data libraries** (`useSuspenseQuery` in TanStack Query, RTK Query's Suspense patterns, Relay, SWR with `suspense: true`).
- **Framework data fetching** (Next.js Server Components, async Server Components, React Router).

Suspense **does not** detect data fetched with `fetch` inside `useEffect`. That pattern doesn't suspend.

Key behaviors:
- **Nested boundaries** let you reveal content progressively (shell first, details later).
- All suspended siblings inside one boundary are **revealed together**.
- If an update that would show a fallback is a **transition** (`startTransition`, router navigations), React **keeps the old UI visible** instead of replacing already-visible content with a fallback.

### Detailed Explanation

#### How suspension works (simplified)

1. During render, a component needs data that isn't ready. For example, `use(promise)` sees a pending promise.
2. React **interrupts rendering of that subtree** (internally, the component signals "not ready" with the promise).
3. React finds the **nearest `<Suspense>` ancestor** and renders its `fallback` in place of the subtree.
4. React **attaches a listener** to the promise.
5. When the promise resolves, React **retries rendering** the subtree. If it is ready, the fallback is replaced with the content.
6. If the promise rejects, the error goes to the nearest **error boundary**.

State inside a subtree that **suspended before it ever mounted** is not preserved. React discards that partial work and starts over on retry.

#### `use(promise)` in React 19

```tsx
import { use, Suspense } from "react";

function Comments({ commentsPromise }: { commentsPromise: Promise<Comment[]> }) {
  const comments = use(commentsPromise); // suspends until resolved
  return <ul>{comments.map((c) => <li key={c.id}>{c.text}</li>)}</ul>;
}

function Post({ postId }: { postId: string }) {
  const commentsPromise = useMemo(() => fetchComments(postId), [postId]); // created by the parent
  return (
    <Suspense fallback={<p>Loading comments…</p>}>
      <Comments commentsPromise={commentsPromise} />
    </Suspense>
  );
}
```

Important: **don't create the promise inside the component that calls `use`** on every render. Each render would create a new promise and suspend forever. Promises should come from a **cache** (a data library or framework), from a **Server Component**, or from a parent that keeps them stable. In client components, React recommends using a Suspense-compatible library or framework rather than ad-hoc promise caching.

#### Nested boundaries: progressive reveal

```tsx
<Suspense fallback={<PageSkeleton />}>
  <Header />
  <Suspense fallback={<PostsSkeleton />}>
    <Posts />
    <Suspense fallback={<CommentsSkeleton />}>
      <Comments />
    </Suspense>
  </Suspense>
</Suspense>
```

- The header appears as soon as its data is ready.
- Posts appear when ready, while comments may still show their skeleton.
- Designers decide the **loading sequence** by placing boundaries.

#### Boundaries reveal their content together

Everything inside one boundary waits for **all** suspended children:

```tsx
<Suspense fallback={<Spinner />}>
  <Biography />  {/* ready after 1s */}
  <Albums />     {/* ready after 3s */}
</Suspense>
```

Both appear together after 3 seconds. Use separate boundaries if they should appear independently.

#### Avoiding unwanted fallbacks with transitions

If a navigation causes a component that is already visible to suspend, React would normally replace it with the fallback (a jarring flash). Wrapping the update in **`startTransition`** tells React the update is non-urgent: **keep showing the old content** until the new content is ready.

```tsx
function navigate(url: string) {
  startTransition(() => setPage(url)); // old page stays until the new one can render
}
```

Use `useTransition`'s `isPending` to show a subtle indicator meanwhile. Routers do this for you.

#### Resetting boundaries with `key`

When the same component shows different data (for example, a different profile), use a `key` so React treats it as new content and shows the fallback again, instead of showing stale content from the previous id:

```tsx
<Suspense key={userId} fallback={<ProfileSkeleton />}>
  <Profile userId={userId} />
</Suspense>
```

#### Suspense on the server

During server rendering, Suspense boundaries define **streaming chunks**. The server sends the shell with fallbacks first, then streams the content for each boundary as it becomes ready. Hydration can also happen per boundary (**selective hydration**). See the advanced section.

### How It Works Behind the Scenes

1. A component suspends when it needs something that isn't ready (a lazy component, or `use(promise)` with a pending promise): React stops rendering it.
2. React finds the nearest `<Suspense>` boundary above and renders its fallback instead of its children.
3. React subscribes to the promise. When it resolves, React retries rendering the boundary's children.
4. During transitions, React keeps already visible content instead of falling back to the spinner.

### Code Example

A dashboard using TanStack Query's Suspense Hooks with nested boundaries:

```tsx
import { Suspense } from "react";
import { useSuspenseQuery } from "@tanstack/react-query";
import { ErrorBoundary } from "react-error-boundary";

async function getJson<T>(url: string): Promise<T> {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`${url} failed: ${response.status}`);
  return response.json();
}

function UserSummary() {
  const { data: user } = useSuspenseQuery({
    queryKey: ["me"],
    queryFn: () => getJson<{ name: string }>("/api/me"),
  });
  return <h1>Welcome back, {user.name}</h1>;
}

function RevenueChart() {
  const { data } = useSuspenseQuery({
    queryKey: ["revenue"],
    queryFn: () => getJson<{ total: number }>("/api/revenue"),
  });
  return <p>Revenue this month: ${data.total.toLocaleString()}</p>;
}

function ActivityFeed() {
  const { data: events } = useSuspenseQuery({
    queryKey: ["activity"],
    queryFn: () => getJson<{ id: string; text: string }[]>("/api/activity"),
  });
  return (
    <ul>
      {events.map((event) => (
        <li key={event.id}>{event.text}</li>
      ))}
    </ul>
  );
}

export function Dashboard() {
  return (
    <ErrorBoundary fallback={<p role="alert">Dashboard failed to load.</p>}>
      <Suspense fallback={<div className="skeleton-title" aria-busy="true" />}>
        <UserSummary />
      </Suspense>

      <div className="grid">
        <ErrorBoundary fallback={<p role="alert">Revenue unavailable.</p>}>
          <Suspense fallback={<div className="skeleton-card" aria-busy="true" />}>
            <RevenueChart />
          </Suspense>
        </ErrorBoundary>

        <ErrorBoundary fallback={<p role="alert">Activity unavailable.</p>}>
          <Suspense fallback={<div className="skeleton-list" aria-busy="true" />}>
            <ActivityFeed />
          </Suspense>
        </ErrorBoundary>
      </div>
    </ErrorBoundary>
  );
}
```

### Code Explanation

- Each data component uses **`useSuspenseQuery`**, which **suspends** while its query is loading. `data` is always defined when the component renders, so there are no `isLoading` checks.
- **Three independent Suspense boundaries:** the title, the revenue card and the activity feed appear **as soon as each one is ready**, with no waiting for the slowest.
- **Error boundaries per widget:** a failing `/api/revenue` shows "Revenue unavailable" while the rest works.
- Because each component sits in **its own** Suspense boundary, a suspension in one doesn't stop React from rendering the others, so all three queries start **in parallel**, with no waterfall. (Inside a *single* boundary, React 19 commits the fallback as soon as one child suspends and only "pre-warms" the remaining siblings afterwards. To guarantee parallel fetching there, start or prefetch the queries higher up, for example in a route loader.)
- With TanStack Query caching, returning to the dashboard renders instantly from cache, with background refresh.

### Visual Diagram

```mermaid
flowchart TD
    R["React renders Dashboard"] --> A["UserSummary: data cached?"]
    R --> B["RevenueChart: data cached?"]
    R --> C["ActivityFeed: data cached?"]
    A -->|"no: suspend"| FA["Show title skeleton"]
    B -->|"no: suspend"| FB["Show card skeleton"]
    C -->|"no: suspend"| FC["Show list skeleton"]
    FA -->|"promise resolves: retry"| A2["Render UserSummary"]
    FB -->|"promise resolves: retry"| B2["Render RevenueChart"]
    FC -->|"promise rejects"| EB["Nearest ErrorBoundary fallback"]
```

**Explanation:** each component that isn't ready suspends, and its **nearest** Suspense boundary shows a fallback. React subscribes to the pending promise, and when it resolves, React retries rendering that subtree and swaps the fallback for real content. A rejected promise is handled by the nearest error boundary. Independent boundaries let each part of the UI appear on its own schedule.

### Real-World Example

A social media profile page: the profile header (fast, cached) appears immediately, the posts list streams in shortly after, and the "suggested friends" sidebar (a slow recommendation service) shows a skeleton the longest, without blocking anything else. Navigating to another profile uses a transition, so the old profile stays visible with a loading bar until the new one is ready.

### Best Practices

- Place boundaries around **meaningful UI sections**, matching how designers want content to load.
- Pair Suspense with **error boundaries**.
- Use **Suspense-enabled** data sources (libraries or frameworks). Don't build ad-hoc promise caches.
- Use **transitions** for navigations and tab switches to avoid hiding visible content.
- Use `key` on boundaries when the identity of the content changes.
- Size skeletons like the real content to avoid layout shift.

### Common Mistakes

- Expecting Suspense to work with `useEffect` + `fetch`.
- Creating a new promise during each render and passing it to `use`, which suspends forever.
- One boundary at the top of the app, so the whole page flashes a spinner on any loading.
- Wrapping every tiny component in its own boundary, which causes "popcorn" UI with many independent spinners.
- Forgetting error boundaries, so rejected promises crash the app.

### Interview Tip

Explain **what suspending means**, **which sources can suspend** (lazy, `use`, Suspense-enabled libraries and frameworks, but not effects), **nested boundaries**, **reveal-together semantics**, and how **transitions prevent fallbacks** for already-visible content. Mentioning **streaming SSR** and **selective hydration** connects it to the bigger architecture.

## Key Takeaways

- Suspense declares fallback UI for parts of the tree that are waiting for code or data.
- Components suspend through `lazy`, `use(promise)` and Suspense-enabled libraries or frameworks.
- Nested boundaries enable progressive loading. Siblings in one boundary appear together.
- Transitions keep visible content on screen instead of showing fallbacks.
- Combine Suspense with error boundaries, and use stable, cached promises.

## References

- [React – Suspense](https://react.dev/reference/react/Suspense)
- [React – use](https://react.dev/reference/react/use)
- [React – useTransition: preventing unwanted loading indicators](https://react.dev/reference/react/useTransition#preventing-unwanted-loading-indicators)
- [TanStack Query – Suspense](https://tanstack.com/query/latest/docs/framework/react/guides/suspense)
