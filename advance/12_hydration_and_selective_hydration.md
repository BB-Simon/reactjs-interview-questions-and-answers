# Question 12: What Is Hydration, and How Does Selective Hydration Work?

**Level:** Advanced

**Category:** Server Rendering / Hydration

**Difficulty:** Senior

## Question

Explain hydration in React: what `hydrateRoot` does, why hydration is expensive, how selective (progressive) hydration works with Suspense, how events are replayed, and what newer techniques reduce hydration cost.

## Answer

**Hydration** is the process of making server-rendered HTML **interactive**. React runs the component tree **on the client**, **matches** each rendered element to the **existing DOM nodes** (instead of creating new ones), **attaches event listeners**, sets up refs and effects, and from then on behaves like a normal client-rendered app.

```tsx
import { hydrateRoot } from "react-dom/client";
hydrateRoot(document.getElementById("root")!, <App />);
```

Why it's expensive:
- The client must **download, parse and execute** JavaScript for every hydrated component.
- React must **render the whole tree again** to rebuild the fiber tree and match the DOM.
- Until hydration finishes, the page **looks** ready but doesn't respond (the "uncanny valley").

**Selective hydration (React 18+)** uses **Suspense boundaries** to split hydration into independent units:
1. React can hydrate the **shell** before streamed boundaries arrive or their code loads (`lazy`).
2. Boundaries hydrate **independently**, in time slices, so the main thread stays responsive.
3. When the user **interacts** with a not-yet-hydrated boundary, React **prioritizes** that boundary, hydrates it synchronously, and **replays** the discrete event (like a click) so it isn't lost.

Additional ways to reduce hydration cost: **Server Components** (no hydration for server-only parts), smaller client bundles, **partial pre-rendering**, deferring non-critical widgets (`lazy`, render on visibility), and avoiding hydration mismatches.

### Detailed Explanation

#### What happens during hydration

1. `hydrateRoot` creates a root in hydration mode.
2. React renders components (on the client). Instead of creating DOM nodes, `completeWork` **claims** the next DOM node from the server HTML (`tryToClaimNextHydratableInstance`) and checks that it matches the expected type.
3. Text and attributes are compared (development warnings for mismatches). React 19 shows **one consolidated diff** when a mismatch is found.
4. Event listeners are attached at the root (React's event delegation), refs are set, and layout and passive effects run.
5. If a mismatch makes the DOM unusable, React **discards server HTML up to the nearest Suspense boundary** and renders that part on the client (a recoverable error, reported through `onRecoverableError`).

#### Before React 18

Hydration was **all-or-nothing**: the client needed all JavaScript loaded, then hydrated the whole tree in one blocking pass. A slow widget's code delayed interactivity for the entire page.

#### Selective hydration in detail

```tsx
<Layout>
  <NavBar />                       {/* shell */}
  <Suspense fallback={<Spinner />}>
    <Comments />                   {/* lazy code or streamed data */}
  </Suspense>
  <Suspense fallback={<Spinner />}>
    <Sidebar />
  </Suspense>
</Layout>
```

- The shell hydrates first.
- `Comments` and `Sidebar` hydrate when their code and HTML are available, at **default** priority, in time slices.
- **User clicks inside `Sidebar`** before it is hydrated → React raises the priority of the `Sidebar` boundary (and its parents), hydrates it synchronously, then **replays the click** on the now-hydrated component.
- Continuous events (mouse move) aren't replayed but still raise priority.

#### Event replay

React's root listener captures discrete events (click, keydown, input...) that target non-hydrated boundaries, queues them, triggers priority hydration, and then dispatches them through the hydrated tree. This avoids "dead clicks" during hydration.

#### Techniques to reduce hydration cost

| Technique | Effect |
|---|---|
| **Server Components** | Server-only components never hydrate |
| **Suspense boundaries around heavy, non-critical UI** | Independent, prioritized hydration |
| **`lazy()` for below-the-fold widgets** | Smaller initial bundle |
| **Render-on-visibility / interaction** (islands-style patterns) | Code loads only when needed |
| **Avoid mismatches** | Prevents client re-render of whole sections |
| **Partial pre-rendering** | Static shell from CDN, dynamic holes streamed |
| **Smaller dependencies** | Less JS to parse and execute |

#### Related React 19 improvements

- **Better mismatch errors** (one diff instead of many warnings).
- **Tolerance of third-party scripts and browser extensions:** unexpected tags in `<head>` and `<body>` inserted by extensions are skipped instead of causing mismatches.
- `hydrateRoot` options `onCaughtError`, `onUncaughtError` and `onRecoverableError` for monitoring.

### How It Works Behind the Scenes

1. `hydrateRoot` renders the tree in hydration mode. Host fibers try to **claim** the next existing DOM node instead of creating one.
2. Server-rendered Suspense boundaries are marked with comment nodes (`<!--$-->`, `<!--$?-->`). React creates dehydrated boundary fibers and hydrates them later, independently.
3. React's root event listeners detect discrete events targeting dehydrated boundaries, increase their hydration priority and queue the event.
4. Once a boundary hydrates, queued discrete events are replayed through the React event system.

### Code Example

Setting up streaming SSR with selective hydration and monitoring:

```tsx
// App.tsx (shared)
import { lazy, Suspense } from "react";

const Comments = lazy(() => import("./Comments"));        // separate chunk
const Recommendations = lazy(() => import("./Recommendations"));

export function App() {
  return (
    <html lang="en">
      <body>
        <header>
          <a href="/">Shop</a>
          <SearchBox />                                     {/* shell: hydrates first */}
        </header>
        <main>
          <ProductSummary />                                {/* shell */}
          <Suspense fallback={<p>Loading comments…</p>}>
            <Comments />                                    {/* independent hydration unit */}
          </Suspense>
          <Suspense fallback={<p>Loading recommendations…</p>}>
            <Recommendations />                             {/* independent hydration unit */}
          </Suspense>
        </main>
      </body>
    </html>
  );
}

function SearchBox() {
  return <input type="search" aria-label="Search products" onChange={(e) => console.log(e.target.value)} />;
}

function ProductSummary() {
  return <h1>Mechanical Keyboard</h1>;
}
```

```tsx
// client.tsx
import { hydrateRoot } from "react-dom/client";
import { App } from "./App";

hydrateRoot(document, <App />, {
  onRecoverableError(error, errorInfo) {
    // Hydration mismatches that React recovered from (client re-render of a boundary)
    reportToMonitoring("recoverable", error, errorInfo.componentStack);
  },
  onUncaughtError(error, errorInfo) {
    reportToMonitoring("uncaught", error, errorInfo.componentStack);
  },
});

function reportToMonitoring(kind: string, error: unknown, stack?: string) {
  console.error(`[${kind}]`, error, stack);
}
```

### Code Explanation

- The **shell** (`header`, `SearchBox`, `ProductSummary`) is outside Suspense, so it hydrates first and the search box becomes interactive quickly.
- **`Comments`** and **`Recommendations`** are `lazy` and wrapped in Suspense. Each is an **independent hydration unit**: their chunks can load in parallel, and each hydrates when ready without blocking the other.
- If the user clicks a "Reply" button inside `Comments` before it hydrates, React **prioritizes** hydrating `Comments` and **replays** the click.
- **`onRecoverableError`** reports hydration mismatches React recovered from. These indicate bugs that cost performance (client re-rendering), so they're worth tracking.
- On the server, this tree would be rendered with `renderToPipeableStream` (see Question 08).

### Visual Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant R as React (hydrateRoot)

    B->>B: paint server HTML (shell + boundaries)
    B->>R: main bundle loaded
    R->>R: hydrate shell (header, SearchBox)
    B->>R: Comments chunk loading...
    U->>B: click Reply inside Comments (not hydrated)
    B->>R: root listener queues click
    R->>R: raise priority of Comments boundary
    B->>R: Comments chunk loaded
    R->>R: hydrate Comments synchronously
    R->>R: replay queued click on Reply
    R->>R: hydrate Recommendations later (low priority)
```

**Explanation:** the shell hydrates first. Boundaries hydrate independently as their code arrives. A user interaction targeting a non-hydrated boundary is captured, increases that boundary's priority, and is replayed once the boundary hydrates, so the click isn't lost and the user's area of focus becomes interactive first.

### Real-World Example

A news site had a TTI of 9 seconds on mid-range phones because a heavy comments widget and an ad recommendation module were hydrated with the article. Wrapping each in Suspense with `lazy` code, and moving the article body to Server Components, made the header and article interactive in under 3 seconds. Clicks on "Show comments" while still hydrating were replayed correctly.

### Best Practices

- Wrap **non-critical, heavy** sections in Suspense to make them separate hydration units.
- Lazy-load below-the-fold or rarely used interactive widgets.
- Use **Server Components** to eliminate hydration for static content.
- Monitor **`onRecoverableError`** in production to catch mismatches.
- Measure **INP and TBT**, not just FCP: hydration cost shows up as long tasks.

### Common Mistakes

- One big Suspense boundary (or none), so hydration stays all-or-nothing.
- Calling `createRoot` instead of `hydrateRoot` on server HTML (throws away the server DOM).
- Assuming visible equals interactive.
- Ignoring hydration mismatch warnings.
- Shipping huge client bundles to hydrate mostly static pages.

### Interview Tip

Define hydration precisely (**render on the client + claim existing DOM + attach behavior**), explain **why it's costly**, then describe **selective hydration** (Suspense units, prioritization by interaction, **event replay**) and **RSC** as the ultimate reduction. Mentioning `onRecoverableError` monitoring shows production experience.

## Key Takeaways

- Hydration attaches React to server HTML by re-rendering and matching existing DOM.
- It costs JS download, parse and execution, and blocks interactivity until done.
- Suspense boundaries make hydration selective and independent.
- Interactions raise a boundary's hydration priority, and discrete events are replayed.
- Server Components and lazy loading reduce how much needs hydrating.

## References

- [React – hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot)
- [React – Suspense](https://react.dev/reference/react/Suspense)
- [React Working Group – New Suspense SSR Architecture in React 18](https://github.com/reactwg/react-18/discussions/37)
- [React Blog – React 19: Improvements to hydration error reporting](https://react.dev/blog/2024/12/05/react-19#improvements-to-hydration-error-reporting)
- [web.dev – Rendering on the Web](https://web.dev/articles/rendering-on-the-web)
