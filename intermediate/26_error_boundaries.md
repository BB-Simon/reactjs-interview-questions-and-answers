# Question 26: How Do Error Boundaries Work in Depth?

**Level:** Intermediate

**Category:** Error Handling

**Difficulty:** Intermediate

## Question

How do error boundaries work internally? How do you design an error boundary strategy for an application, reset boundaries, report errors, and handle errors from async code and data libraries?

## Answer

An **error boundary** is a class component that implements `static getDerivedStateFromError(error)` (to render fallback UI) and/or `componentDidCatch(error, info)` (to log). When a descendant **throws during rendering, in a lifecycle method, or in a constructor**, React:

1. Stops rendering that subtree.
2. Walks **up** the tree to the **nearest** error boundary.
3. Calls `getDerivedStateFromError` to update its state, and re-renders the boundary with the **fallback UI**.
4. Calls `componentDidCatch` in the commit phase, with `info.componentStack` for logging.
5. If no boundary exists, React **unmounts the whole root** (a blank page) and reports the error through `onUncaughtError`.

A good **strategy** combines:
- **Granular boundaries** (app → route → feature/widget) so failures are isolated.
- **Recovery**: reset the boundary (`resetKeys`, a retry button, navigation changes).
- **Reporting**: `componentDidCatch` / `onError`, plus `createRoot` options `onCaughtError` and `onUncaughtError` (React 19).
- **Bridging async errors** into boundaries with `showBoundary`, `useSuspenseQuery` or `throwOnError` options, because boundaries don't catch errors in event handlers or promises by themselves.

### Detailed Explanation

#### What boundaries catch and don't catch

| Caught ✅ | Not caught ❌ |
|---|---|
| Errors thrown while rendering a descendant | Errors in event handlers |
| Errors in class lifecycle methods and constructors | Async code (`setTimeout`, promises) outside render |
| Errors thrown by Hooks during render (including `use()` of a rejected promise) | Errors in the boundary itself (handled by the next boundary up) |
| Errors in `useEffect`/`useLayoutEffect` (reported to the nearest boundary) | Server-side rendering errors (handled by the framework or the streaming API) |

React does route errors thrown in **effects** to the nearest boundary. Errors in **event handlers** must be handled manually.

#### Recovering from errors

A boundary stays in the error state until it is **reset**. Options:
- A "Try again" button that clears the error state.
- **`resetKeys`** (in `react-error-boundary`): reset automatically when values change, for example the route or a selected id.
- A **`key`** on the boundary: changing it remounts the boundary and its children.

```tsx
<ErrorBoundary FallbackComponent={Fallback} resetKeys={[location.pathname]}>
  <Outlet />
</ErrorBoundary>
```

Navigating to another route resets the boundary automatically.

#### Bridging async errors into boundaries

```tsx
import { useErrorBoundary } from "react-error-boundary";

function ExportButton() {
  const { showBoundary } = useErrorBoundary();

  async function handleExport() {
    try {
      await exportReport();
    } catch (error) {
      showBoundary(error); // sets state that throws during the next render
    }
  }

  return <button onClick={handleExport}>Export</button>;
}
```

Most errors in event handlers should be shown **inline** ("Export failed. Retry"). Use `showBoundary` when the whole section can't continue.

Data libraries:
- TanStack Query: `useSuspenseQuery` throws errors to boundaries. With `useQuery`, use `throwOnError: true` (or a function that decides per error).
- RTK Query: use the error result yourself, or throw it in render.

#### React 19 root error callbacks

```tsx
createRoot(container, {
  onCaughtError(error, errorInfo) {
    // caught by a boundary: log as handled
    monitoring.captureException(error, { extra: { componentStack: errorInfo.componentStack } });
  },
  onUncaughtError(error, errorInfo) {
    // not caught: the app root was unmounted
    monitoring.captureException(error, { level: "fatal" });
  },
  onRecoverableError(error) {
    // React recovered automatically (for example, from a hydration mismatch)
    monitoring.captureMessage(String(error));
  },
});
```

React 19 also stopped re-throwing caught errors to `window.onerror`, which removes duplicate logs.

#### Framework conventions

- **Next.js App Router:** `error.tsx` files create route-segment error boundaries, and `global-error.tsx` handles root errors.
- **React Router (data and framework modes):** the `errorElement` / `ErrorBoundary` route export, with `useRouteError()` to read the error, including loader and action errors.

### How It Works Behind the Scenes

1. When a component throws during render (or in a lifecycle or effect), React unwinds the work-in-progress tree to the nearest class implementing `getDerivedStateFromError`.
2. React re-renders that boundary with the error state to show the fallback, then calls `componentDidCatch` in the commit phase for logging.
3. If there's no boundary, the error is uncaught and React unmounts the whole root (reported via `onUncaughtError`).
4. Event handler and async errors aren't thrown during React's render, so boundaries can't catch them.

### Code Example

A complete boundary setup: a custom class boundary, an app-level fallback and route- and widget-level boundaries:

```tsx
// AppErrorBoundary.tsx: a reusable class boundary with reset support
import { Component, type ErrorInfo, type ReactNode } from "react";

type Props = {
  fallback: (props: { error: Error; reset: () => void }) => ReactNode;
  onError?: (error: Error, info: ErrorInfo) => void;
  resetKeys?: unknown[];
  children: ReactNode;
};

type State = { error: Error | null };

export class AppErrorBoundary extends Component<Props, State> {
  state: State = { error: null };

  static getDerivedStateFromError(error: Error): State {
    return { error };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    this.props.onError?.(error, info);
  }

  componentDidUpdate(previousProps: Props) {
    // Reset automatically when any reset key changes
    if (
      this.state.error &&
      previousProps.resetKeys?.some((key, i) => !Object.is(key, this.props.resetKeys?.[i]))
    ) {
      this.reset();
    }
  }

  reset = () => this.setState({ error: null });

  render() {
    if (this.state.error) {
      return this.props.fallback({ error: this.state.error, reset: this.reset });
    }
    return this.props.children;
  }
}
```

```tsx
// Usage
import { useLocation, Outlet } from "react-router";
import { AppErrorBoundary } from "./AppErrorBoundary";

function report(error: Error) {
  console.error("[monitoring]", error);
}

export function RootLayout() {
  const location = useLocation();

  return (
    <AppErrorBoundary
      onError={report}
      fallback={() => (
        <div role="alert">
          <h1>Something went wrong</h1>
          <a href="/">Go to the home page</a>
        </div>
      )}
    >
      <header>My App</header>
      <AppErrorBoundary
        resetKeys={[location.pathname]}
        onError={report}
        fallback={({ error, reset }) => (
          <section role="alert">
            <h2>This page failed to load</h2>
            <p>{error.message}</p>
            <button onClick={reset}>Try again</button>
          </section>
        )}
      >
        <Outlet />
      </AppErrorBoundary>
    </AppErrorBoundary>
  );
}
```

### Code Explanation

- **`getDerivedStateFromError`** runs during render and stores the error, so the fallback is rendered.
- **`componentDidCatch`** runs in the commit phase and calls `onError` for reporting.
- **`resetKeys` + `componentDidUpdate`**: when the route path changes, the boundary clears its error and tries rendering children again. This avoids a "stuck" error screen after navigation.
- **Two levels of boundaries:**
  - The **outer** one protects the whole app shell (last resort).
  - The **inner** one wraps the routed content, so a crashing page keeps the header and navigation usable.
- `fallback` is a render function that receives `error` and `reset`, so each placement can customize the UI.

### Visual Diagram

```mermaid
flowchart TD
    Root["createRoot<br/>onCaughtError / onUncaughtError"] --> EB0["App boundary (last resort)"]
    EB0 --> Shell["App shell: header, nav"]
    EB0 --> EB1["Route boundary<br/>resetKeys: pathname"]
    EB1 --> Page["Dashboard page"]
    Page --> EB2["Widget boundary"]
    Page --> EB3["Widget boundary"]
    EB2 --> W1["Chart (throws)"]
    EB3 --> W2["Table (OK)"]
    W1 -. "error bubbles to nearest boundary" .-> EB2
    EB2 -. "componentDidCatch reports" .-> Root
```

**Explanation:** errors go to the **nearest** boundary. A crashing chart is replaced by its widget fallback, while the table, the page and the shell keep working. Each boundary reports through `componentDidCatch`, and React 19's root callbacks provide a central place to log caught and uncaught errors. If the error escapes every boundary, the root unmounts and `onUncaughtError` fires.

### Real-World Example

An e-commerce site wraps its **recommendations carousel** (which depends on a flaky ML service) in its own boundary that renders nothing on failure. A bug in that service can no longer break the **checkout** page. Route-level boundaries show a friendly "This page failed. Try again" message, and all errors flow to Sentry with component stacks.

### Best Practices

- Use layered boundaries: app, route and independent widgets.
- Always report errors (`componentDidCatch`, `onError`, root callbacks).
- Provide recovery: retry, `resetKeys` and navigation.
- Handle event and async errors inline. Bridge them to boundaries only when the section can't continue.
- Use `react-error-boundary` or framework conventions instead of re-inventing boundaries.
- Make fallbacks accessible (`role="alert"`, focus management for full-page errors).

### Common Mistakes

- A single top-level boundary only, where any error replaces the entire UI.
- Boundaries that never reset, so the error screen persists after navigation.
- Expecting boundaries to catch event handler or promise errors.
- Swallowing errors without logging.
- Fallback components that can themselves throw (keep them simple).

### Interview Tip

Explain **how React propagates errors** to the nearest boundary, the two class methods and their phases, **what is and isn't caught**, and a **layered strategy** with **reset** and **reporting**. Mentioning React 19's `onCaughtError`/`onUncaughtError` and framework conventions (`error.tsx`, `errorElement`) shows modern, production-level knowledge.

## Key Takeaways

- Error boundaries catch render, lifecycle and effect errors in their subtree and show a fallback.
- Errors go to the nearest boundary. Uncaught errors unmount the root.
- Use layered boundaries with reset mechanisms and error reporting.
- Bridge async and event errors deliberately (`showBoundary`, Suspense queries).
- React 19 adds root-level error callbacks for centralized logging.

## References

- [React – Catching rendering errors with an error boundary](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)
- [React – createRoot: error handling options](https://react.dev/reference/react-dom/client/createRoot#parameters)
- [React Blog – React 19: Better error reporting](https://react.dev/blog/2024/12/05/react-19#error-handling)
- [react-error-boundary (GitHub)](https://github.com/bvaughn/react-error-boundary)
- [TanStack Query – throwOnError / Suspense](https://tanstack.com/query/latest/docs/framework/react/guides/suspense)
- [React Router – Error Boundaries](https://reactrouter.com/how-to/error-boundary)
