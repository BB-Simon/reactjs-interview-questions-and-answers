# Question 27: What Are Lazy Loading and Code Splitting in React?

**Level:** Intermediate

**Category:** Performance / Bundling

**Difficulty:** Intermediate

## Question

What is code splitting, how do `React.lazy` and dynamic `import()` work with `Suspense`, and what are good strategies for splitting a React application?

## Answer

**Code splitting** breaks your JavaScript bundle into **smaller chunks** that are loaded **on demand**, instead of sending the entire application in one large file. **Lazy loading** is loading a chunk only when it is needed, for example when a route is visited or a modal is opened.

In React:

```tsx
import { lazy, Suspense } from "react";

const SettingsPage = lazy(() => import("./SettingsPage")); // separate chunk

<Suspense fallback={<Spinner />}>
  <SettingsPage />
</Suspense>
```

- **Dynamic `import()`** tells the bundler (Vite/Rollup, webpack, Turbopack, esbuild) to put the module in a **separate chunk**.
- **`lazy()`** turns that promise into a component. The first time it renders, it **suspends** until the chunk has loaded.
- **`<Suspense>`** shows a **fallback** while the chunk loads.

Benefits: a **smaller initial bundle**, **faster first load** (better LCP and TTI) and users only download code they actually use. Trade-off: a delay when the chunk is first needed, which you reduce with **prefetching** and sensible split points.

### Detailed Explanation

#### How `lazy` works

1. `lazy(load)` returns a special component. `load` isn't called yet.
2. When React first renders it, it calls `load()`, which returns a promise of a module with a `default` export.
3. While the promise is pending, the component **suspends**. React shows the nearest `Suspense` fallback.
4. When it resolves, React renders the real component. The result is cached, so later renders are instant.
5. If it rejects (for example, a network error), the error goes to the nearest **error boundary**.

Requirements and rules:
- The module must have a **default export** that is a component. For named exports: `lazy(() => import("./Charts").then((m) => ({ default: m.LineChart })))`.
- Declare `lazy` components **at the module top level**, not inside components. Otherwise state resets on every render.

#### Where to split

| Split point | Why |
|---|---|
| **Routes / pages** | The highest impact. Users visit one page at a time. |
| **Heavy, rarely used components** | Rich text editors, chart libraries, maps, PDF viewers |
| **Modals / dialogs / drawers** | Hidden until opened |
| **Below-the-fold content** | Comments, recommendations |
| **Admin or role-specific features** | Most users never need them |
| **Large third-party libraries used in one place** | Date pickers, syntax highlighters |

Don't split tiny components. Each chunk adds an HTTP request and overhead.

#### Route-based splitting with React Router

```tsx
import { lazy, Suspense } from "react";
import { Routes, Route } from "react-router";

const Dashboard = lazy(() => import("./pages/Dashboard"));
const Reports = lazy(() => import("./pages/Reports"));

<Suspense fallback={<PageSkeleton />}>
  <Routes>
    <Route path="/" element={<Dashboard />} />
    <Route path="/reports" element={<Reports />} />
  </Routes>
</Suspense>
```

React Router's **data and framework modes** support a `lazy` route property, so route code (and its loader) can be loaded in parallel. **Framework mode and Next.js split by route automatically.**

#### Prefetching to hide latency

```tsx
const loadReports = () => import("./pages/Reports");
const Reports = lazy(loadReports);

<Link to="/reports" onMouseEnter={loadReports} onFocus={loadReports}>Reports</Link>
```

Calling the same `import()` early starts the download. The browser and bundler cache the module, so when `lazy` needs it, it is already loaded or in flight.

#### Transitions avoid fallback "flashes"

If a lazy component appears because of a navigation, wrapping the state update in `startTransition` tells React to **keep showing the current UI** while the new chunk loads, instead of replacing already-visible content with a fallback. React Router wraps navigations in transitions.

#### Measuring

- `vite build` or `next build` print chunk sizes.
- Bundle analyzers: `rollup-plugin-visualizer`, `@next/bundle-analyzer`, `source-map-explorer`.
- Lighthouse and Web Vitals for real impact.

### How It Works Behind the Scenes

1. `import("./Page")` tells the bundler to put that module (and its dependencies) in a **separate chunk**, loaded on demand.
2. `lazy(load)` creates a component that calls `load()` on first render and **suspends** until the module resolves.
3. The nearest `<Suspense>` shows its fallback. When the chunk arrives, React retries rendering with the real component.
4. The promise is cached, so later renders use the loaded component synchronously.

### Code Example

Lazy-loading a heavy chart modal with prefetching and error handling:

```tsx
import { lazy, Suspense, useState, startTransition } from "react";
import { ErrorBoundary } from "react-error-boundary";

// Defined once at module level: a separate chunk containing the chart library
const loadChartModal = () => import("./ChartModal");
const ChartModal = lazy(loadChartModal);

export function ReportsToolbar({ reportId }: { reportId: string }) {
  const [isOpen, setIsOpen] = useState(false);

  function openChart() {
    startTransition(() => setIsOpen(true));
  }

  return (
    <div>
      <button
        onClick={openChart}
        onMouseEnter={loadChartModal} // prefetch on hover
        onFocus={loadChartModal}      // prefetch on keyboard focus
      >
        Show chart
      </button>

      {isOpen && (
        <ErrorBoundary
          fallback={<p role="alert">Could not load the chart. Check your connection and try again.</p>}
        >
          <Suspense fallback={<p aria-busy="true">Loading chart…</p>}>
            <ChartModal reportId={reportId} onClose={() => setIsOpen(false)} />
          </Suspense>
        </ErrorBoundary>
      )}
    </div>
  );
}
```

```tsx
// ChartModal.tsx: default export, imports the heavy library
import { LineChart } from "some-heavy-chart-library";

export default function ChartModal({ reportId, onClose }: { reportId: string; onClose: () => void }) {
  return (
    <div role="dialog" aria-modal="true" aria-label={`Chart for report ${reportId}`}>
      <LineChart data={[]} />
      <button onClick={onClose}>Close</button>
    </div>
  );
}
```

### Code Explanation

- **`loadChartModal`** is a function that calls `import("./ChartModal")`. Bundlers create a separate chunk for `ChartModal.tsx` and its dependencies (including the heavy chart library).
- **`lazy(loadChartModal)`** creates the lazy component at module level.
- **Prefetch:** hovering or focusing the button calls `loadChartModal()` early, so the chunk is often ready before the click.
- **`startTransition`** marks opening as non-urgent. If the chunk is still loading, React can keep the current UI responsive.
- **`Suspense`** shows "Loading chart…" while the chunk downloads. **`ErrorBoundary`** handles network failures when loading the chunk.
- Users who never open the chart **never download** the chart library.

### Visual Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant App as Main bundle (already loaded)
    participant R as React
    participant N as Network

    U->>App: hover "Show chart"
    App->>N: import ChartModal chunk (prefetch)
    U->>App: click "Show chart"
    App->>R: render lazy ChartModal
    alt chunk not ready yet
        R->>R: component suspends
        R-->>U: show Suspense fallback
        N-->>R: chunk loaded
    end
    R-->>U: render ChartModal
```

**Explanation:** the main bundle doesn't include the chart code. Hovering starts downloading the chunk. If the user clicks before it finishes, the lazy component suspends and the fallback appears. Once the chunk arrives, React renders the real component. Later renders use the cached module instantly.

### Real-World Example

A SaaS app's initial bundle was 2.1 MB because it included the admin console, a rich text editor and a charting library. After route-based splitting plus lazy-loading the editor and charts, the initial bundle dropped to 450 KB and Largest Contentful Paint improved by about 40% on mid-range mobile devices.

### Best Practices

- Split by **route** first, then by heavy, rarely used features.
- Declare `lazy` components at **module level**.
- Wrap lazy components in **Suspense** with meaningful fallbacks, plus an **error boundary** for chunk load failures.
- **Prefetch** likely next chunks (hover, focus, idle time, viewport).
- Use **transitions** for navigations to avoid replacing visible content with fallbacks.
- Measure with bundle analyzers and Web Vitals.

### Common Mistakes

- Calling `lazy` inside a component.
- Splitting tiny components, which creates many small requests.
- No error boundary, so a failed chunk load (for example, after a deployment removed old chunks) crashes the app.
- A Suspense boundary too high in the tree, so the whole page flashes a spinner.
- Lazy-loading content needed for the first paint, which delays LCP.

### Interview Tip

Explain the **mechanics** (dynamic `import()` → separate chunk → `lazy` suspends → `Suspense` fallback), the **best split points** (routes, heavy and rare features), and the **UX techniques** (prefetching, transitions, error boundaries for chunk failures). Mention that **frameworks split routes automatically**.

## Key Takeaways

- Code splitting sends less JavaScript up front and loads chunks on demand.
- `lazy(() => import(...))` + `Suspense` is React's built-in lazy loading.
- Split by routes and heavy, rarely used components.
- Prefetch on intent, and use transitions to avoid fallback flashes.
- Add error boundaries for failed chunk loads, and measure the impact.

## References

- [React – lazy](https://react.dev/reference/react/lazy)
- [React – Suspense](https://react.dev/reference/react/Suspense)
- [React – startTransition](https://react.dev/reference/react/startTransition)
- [Vite – Features: Dynamic Import](https://vite.dev/guide/features#dynamic-import)
- [React Router – Route lazy (data mode)](https://reactrouter.com/start/data/route-object#lazy)
