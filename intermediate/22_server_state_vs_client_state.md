# Question 22: What Is the Difference Between Server State and Client State?

**Level:** Intermediate

**Category:** State Management / Data Fetching

**Difficulty:** Intermediate

## Question

What is server state, how is it different from client state, and why should they be managed with different tools?

## Answer

- **Client state** is data **owned by the browser app**. It exists only on the client and the app has full control over it: UI state (is the modal open?), form inputs, selected tabs, theme, an unsaved draft. It is **synchronous**, always **up to date** and **no one else can change it**.
- **Server state** is data that **lives on a server** (a database, an API) and is only **borrowed** by the client: users, products, orders, comments. It is:
  - **Remote and asynchronous**: you must fetch it, and that takes time and can fail.
  - **Shared**: other users or processes can change it without your app knowing.
  - **Potentially stale**: your copy can become outdated at any moment.
  - In need of **caching, deduplication, background refetching, invalidation after mutations, pagination, retries** and **garbage collection**.

Treating server state like client state (fetching once into Redux or `useState` and keeping it forever) leads to stale data, duplicate requests, inconsistent caches and a lot of hand-written loading and error logic. **Server-state libraries** such as **TanStack Query**, **RTK Query** and **SWR**, or framework data APIs and Server Components, are built specifically for these problems.

### Detailed Explanation

#### Characteristics compared

| | Client state | Server state |
|---|---|---|
| Source of truth | The browser app | The server / database |
| Ownership | Fully owned | Borrowed (a cached snapshot) |
| Access | Synchronous | Asynchronous (loading, error) |
| Can change without your app knowing? | No | Yes (other users, background jobs) |
| Typical problems | Prop drilling, update logic | Caching, staleness, deduplication, invalidation, races, pagination |
| Tools | `useState`, `useReducer`, Context, Zustand, Redux slices | TanStack Query, RTK Query, SWR, framework loaders, Server Components |

#### The hidden complexity of server state

Displaying a list of projects "simply" requires:
1. A loading state while fetching.
2. An error state, plus a retry.
3. **Deduplication:** three components need the same list, so make one request, not three.
4. **Caching:** navigating away and back should show cached data instantly.
5. **Staleness:** refetch in the background when the data may be outdated (window focus, reconnect, interval).
6. **Invalidation:** after creating a project, the list must update.
7. **Race conditions:** ignore responses for outdated parameters.
8. **Pagination / infinite scroll.**
9. **Garbage collection:** remove unused cached data to save memory.
10. **Optimistic updates** for snappy UX.

Writing this by hand in Redux or `useEffect` means hundreds of lines per feature and many subtle bugs.

#### The modern split

```text
┌──────────────────────────────┐     ┌──────────────────────────────┐
│ Client state                 │     │ Server state                 │
│ useState / useReducer        │     │ TanStack Query / RTK Query   │
│ Context (theme, session)     │     │ framework loaders            │
│ Zustand / Redux (complex UI) │     │ Server Components            │
│ URL params (filters)         │     │                              │
└──────────────────────────────┘     └──────────────────────────────┘
```

A typical outcome: after moving server data into TanStack Query, a large part of the old Redux store disappears, because most of it was cached API responses.

#### Where the two meet

Client state often **parameterizes** server state:

```tsx
const [page, setPage] = useState(1);              // client state (or URL state)
const [search, setSearch] = useState("");         // client state
const { data } = useQuery({
  queryKey: ["products", { page, search }],       // server state keyed by client state
  queryFn: () => fetchProducts({ page, search }),
});
```

Don't **copy** server data into client state, except for **editing drafts**: copy it into local form state when the user starts editing, then send a mutation.

### How It Works Behind the Scenes

1. Client state is owned by the browser: React (or a store) is the source of truth, and updates are synchronous.
2. Server state is a **cached copy** of remote data: it can become stale, be changed by others, and needs fetching, retries and invalidation.
3. Server-state libraries keep a cache keyed by query keys, track freshness (`staleTime`) and refetch on focus, reconnect or invalidation.
4. Keeping the two separate avoids hand-written loading flags and stale copies in client stores.

### Code Example

The same feature, first with server data mismanaged as client state, then with a server-state library:

```tsx
// ❌ Server data stored as client state
import { useEffect, useState } from "react";

type Project = { id: string; name: string };

export function ProjectsManual() {
  const [projects, setProjects] = useState<Project[]>([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    let ignore = false;
    fetch("/api/projects")
      .then((r) => (r.ok ? r.json() : Promise.reject(new Error(`HTTP ${r.status}`))))
      .then((data) => !ignore && setProjects(data))
      .catch((e) => !ignore && setError(e.message))
      .finally(() => !ignore && setIsLoading(false));
    return () => {
      ignore = true;
    };
  }, []);
  // No caching between pages, no dedup, no refetch on focus, no invalidation after create...

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p role="alert">{error}</p>;
  return <ul>{projects.map((p) => <li key={p.id}>{p.name}</li>)}</ul>;
}
```

```tsx
// ✅ Server state managed by TanStack Query
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";

async function fetchProjects(): Promise<Project[]> {
  const response = await fetch("/api/projects");
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}

async function createProject(name: string): Promise<Project> {
  const response = await fetch("/api/projects", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ name }),
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}

export function Projects() {
  const queryClient = useQueryClient();
  const { data: projects, isPending, error } = useQuery({
    queryKey: ["projects"],
    queryFn: fetchProjects,
    staleTime: 30_000, // treat data as fresh for 30s
  });

  const create = useMutation({
    mutationFn: createProject,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ["projects"] }),
  });

  if (isPending) return <p>Loading...</p>;
  if (error) return <p role="alert">{error.message}</p>;

  return (
    <>
      <button onClick={() => create.mutate("New project")} disabled={create.isPending}>
        {create.isPending ? "Creating..." : "New project"}
      </button>
      <ul>{projects.map((p) => <li key={p.id}>{p.name}</li>)}</ul>
    </>
  );
}
```

### Code Explanation

- **Manual version:** about 20 lines just to load data once. It has no caching (every mount refetches), no sharing (each component instance fetches separately), no refresh when the data changes on the server and no way to update after a mutation without extra wiring.
- **TanStack Query version:**
  - `queryKey: ["projects"]` identifies the data in a **shared cache**. Every component using this key shares one request and one cached result.
  - `staleTime` controls when data is considered stale and eligible for background refetching (on mount, window focus or reconnect).
  - `useMutation` + `invalidateQueries` marks the projects list as stale after creating one, so it refetches automatically.
  - Loading and error state come for free, with **retries** by default.

### Visual Diagram

```mermaid
flowchart LR
    subgraph Client["Client state (owned, synchronous)"]
        UI["UI state<br/>modals, tabs, inputs"]
        PREF["Preferences<br/>theme, locale"]
        URLS["URL state<br/>page, filters"]
    end
    subgraph Cache["Server-state cache (borrowed, async)"]
        Q1["projects query"]
        Q2["project 42 query"]
        Q3["users query"]
    end
    Server[("Server / Database")]
    URLS -->|"parameterizes queryKey"| Q1
    Q1 <-->|"fetch, refetch, invalidate"| Server
    Q2 <--> Server
    Q3 <--> Server
    OtherUsers["Other users / jobs"] -->|"change data anytime"| Server
```

**Explanation:** client state is fully owned by the app and only changes when the app changes it. Server state is a **cached copy** of data that lives on the server and can be changed by others at any time. The cache must fetch, refetch and invalidate to stay in sync. Client state often provides the **parameters** (such as page and filters) for server-state queries.

### Real-World Example

A project management SaaS app:
- **Client state:** sidebar collapsed, the selected board view, a drag-in-progress state, the draft comment text.
- **Server state:** boards, tasks, comments and members, all fetched with TanStack Query, refreshed on window focus, updated with optimistic mutations and synchronized with WebSocket events that invalidate queries.

### Best Practices

- Classify each piece of state as client or server first.
- Use a server-state library (or framework data APIs) for all remote data.
- Use client state (or the URL) for the parameters of server queries.
- Copy server data into local state only for editing drafts.
- Configure `staleTime` based on how fresh the data needs to be.

### Common Mistakes

- Storing API responses in Redux, Zustand or Context and hand-writing loading flags.
- Fetching the same data in several components without deduplication.
- Never refetching, so users see outdated data.
- Syncing server data into local state with effects, which leads to stale copies and double sources of truth.

### Interview Tip

Define both kinds clearly, list **what makes server state hard** (async, shared, stale, caching, invalidation, races), and explain **why dedicated tools exist**. Saying that "most global state is actually server cache" is a strong, modern insight.

## Key Takeaways

- Client state is owned and synchronous. Server state is a borrowed, async, possibly stale copy.
- Server state needs caching, deduplication, refetching, invalidation and more.
- Use TanStack Query, RTK Query, SWR or framework data APIs for server state.
- Use local state, Context or stores for client state, and the URL for shareable view state.
- Don't duplicate server data into client stores.

## References

- [TanStack Query – Overview (server state)](https://tanstack.com/query/latest/docs/framework/react/overview)
- [TanStack Query – Does TanStack Query replace Redux, MobX or other global state managers?](https://tanstack.com/query/latest/docs/framework/react/guides/does-this-replace-client-state)
- [Redux Toolkit – RTK Query Overview](https://redux-toolkit.js.org/rtk-query/overview)
- [React – You Might Not Need an Effect: Fetching data](https://react.dev/learn/you-might-not-need-an-effect#fetching-data)
