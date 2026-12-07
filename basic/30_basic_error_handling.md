# Question 30: How Do You Handle Errors in a React Application?

**Level:** Basic

**Category:** Error Handling

**Difficulty:** Beginner

## Question

What kinds of errors can happen in a React app, and how do you handle each of them? What is an error boundary, and what can it *not* catch?

## Answer

React apps have different kinds of errors, and each one is handled differently:

| Error type | Example | How to handle |
|---|---|---|
| **Rendering errors** | Reading `user.name` when `user` is `undefined` | **Error boundaries** |
| **Event handler errors** | A click handler throws | `try/catch` in the handler, then set error state |
| **Async errors** | A failed `fetch`, a rejected promise | `try/catch` or `.catch()`, then error state (or a data library's `error`) |
| **Form or validation errors** | Invalid email | Validation logic and error messages |
| **Unexpected global errors** | Uncaught exceptions | Root error callbacks, monitoring tools (Sentry and similar) |

An **error boundary** is a component that **catches JavaScript errors during rendering, in lifecycle methods and in constructors of its child tree**, and shows a **fallback UI** instead of crashing the whole app. Without one, an uncaught rendering error unmounts the **entire** React tree, leaving a blank page.

Error boundaries **do not** catch errors in:
- Event handlers.
- Asynchronous code (`setTimeout`, promises, `fetch`) that runs outside rendering.
- Server-side rendering.
- The error boundary itself.

### Detailed Explanation

#### Error boundaries

Error boundaries are still written as **class components**, because there is no Hook equivalent yet. A class becomes an error boundary when it defines `static getDerivedStateFromError` (to render a fallback) and/or `componentDidCatch` (to log the error):

```tsx
import { Component, type ErrorInfo, type ReactNode } from "react";

type Props = { fallback: ReactNode; children: ReactNode };
type State = { hasError: boolean };

export class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(): State {
    return { hasError: true }; // switch to fallback UI on the next render
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    // Report to a monitoring service
    console.error("Caught by ErrorBoundary:", error, info.componentStack);
  }

  render() {
    if (this.state.hasError) return this.props.fallback;
    return this.props.children;
  }
}
```

Most teams use the **`react-error-boundary`** package, which provides a ready-made `<ErrorBoundary>` with `FallbackComponent`, `onError`, `resetKeys` and a `useErrorBoundary` Hook to forward async errors into the boundary.

#### Where to place boundaries

- **One at the top** of the app: a "Something went wrong" page instead of a blank screen.
- **Around independent widgets or sections:** a crashing chart shouldn't take down the whole dashboard.
- **Around each route:** routers like React Router (data mode) and frameworks like Next.js (`error.tsx`) provide route-level error boundaries.

#### Errors in event handlers and async code

These do not happen during rendering, so handle them yourself:

```tsx
async function handleSave() {
  try {
    setStatus("saving");
    await saveDocument(doc);
    setStatus("saved");
  } catch (error) {
    setStatus("error");
    setErrorMessage((error as Error).message);
  }
}
```

If you want such an error to show the nearest boundary's fallback, rethrow it **during render** by putting it in state:

```tsx
const [error, setError] = useState<Error | null>(null);
if (error) throw error; // now caught by the nearest error boundary
```

(`react-error-boundary`'s `showBoundary` does this for you.)

#### Root-level error reporting (React 19)

`createRoot` accepts callbacks for central logging:

```tsx
createRoot(container, {
  onUncaughtError: (error, errorInfo) => reportToMonitoring(error, errorInfo),
  onCaughtError: (error, errorInfo) => reportToMonitoring(error, errorInfo),
});
```

`onCaughtError` fires for errors caught by an error boundary. `onUncaughtError` fires for errors that no boundary caught.

#### Defensive rendering

Many rendering errors come from missing data. Use optional chaining and early returns:

```tsx
if (!user) return <p>Loading...</p>;
return <h1>{user.profile?.displayName ?? user.email}</h1>;
```

### How It Works Behind the Scenes

1. If a component throws during render, React looks up the tree for the nearest **error boundary** (a class with `getDerivedStateFromError`/`componentDidCatch`).
2. The boundary renders its fallback UI instead of the crashed subtree. Without a boundary, React unmounts the whole root.
3. Errors in event handlers and async code don't happen during render, so boundaries don't catch them. Handle those with `try/catch` and state.
4. React 19 reports errors through `createRoot` options (`onCaughtError`, `onUncaughtError`, `onRecoverableError`) for logging.

### Code Example

A dashboard where each widget is isolated by its own boundary, using `react-error-boundary`:

```tsx
import { ErrorBoundary, type FallbackProps } from "react-error-boundary";

function WidgetError({ error, resetErrorBoundary }: FallbackProps) {
  return (
    <div role="alert" className="widget-error">
      <p>This widget failed to load.</p>
      <pre>{(error as Error).message}</pre>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

function RevenueChart({ data }: { data: { month: string; value: number }[] | undefined }) {
  // Bug: crashes if data is undefined
  const max = Math.max(...data!.map((point) => point.value));
  return <div>Max revenue: {max}</div>;
}

export function Dashboard({ revenue }: { revenue?: { month: string; value: number }[] }) {
  return (
    <div className="dashboard">
      <ErrorBoundary
        FallbackComponent={WidgetError}
        onError={(error) => console.error("Report to monitoring:", error)}
      >
        <RevenueChart data={revenue} />
      </ErrorBoundary>

      <ErrorBoundary FallbackComponent={WidgetError}>
        <p>Other widgets keep working.</p>
      </ErrorBoundary>
    </div>
  );
}
```

### Code Explanation

- **`RevenueChart`** throws during render when `data` is `undefined` (`data!.map` on `undefined`).
- The **nearest `ErrorBoundary`** catches it and renders `WidgetError` instead of the chart. The second widget is unaffected because it has its own boundary.
- **`onError`** logs the error (in production, send it to Sentry, Datadog or a similar service).
- **`resetErrorBoundary`** clears the error state and tries rendering the children again. It is useful after the cause is fixed, for example after refetching data.
- Without any boundary, the entire dashboard, and the whole app, would unmount.

### Visual Diagram

```mermaid
flowchart TD
    App["App"] --> EB1["ErrorBoundary (app level)"]
    EB1 --> Dash["Dashboard"]
    Dash --> EB2["ErrorBoundary (widget)"]
    Dash --> EB3["ErrorBoundary (widget)"]
    EB2 --> Chart["RevenueChart<br/>throws during render"]
    EB3 --> Other["Other widget (OK)"]
    Chart -. "error propagates up to nearest boundary" .-> EB2
    EB2 --> FB["Fallback UI: widget failed, Try again"]
```

**Explanation:** when a component throws during rendering, React walks **up** the tree to the **nearest** error boundary. That boundary replaces its subtree with fallback UI. Everything outside it (other widgets, the layout) keeps working. Placing boundaries at several levels limits how much of the UI an error can affect.

### Real-World Example

- A **dashboard** where one third-party chart widget occasionally crashes on bad data. Its boundary shows "Widget unavailable" while the rest of the dashboard works.
- A **route-level boundary** in Next.js (`error.tsx`) or React Router (`errorElement` / `ErrorBoundary` export) shows a friendly error page for one route.
- **Async errors** from API calls are shown inline ("Could not save. Retry?"), not with boundaries.

### Best Practices

- Add a top-level error boundary plus boundaries around independent features and routes.
- Report errors to a monitoring service (`componentDidCatch`, `onError`, root callbacks).
- Handle event and async errors with `try/catch` and error state.
- Give users a way to recover (retry, go home).
- Validate and guard against missing data.

### Common Mistakes

- Expecting error boundaries to catch errors in event handlers or promises.
- Having no boundary at all, so one bug blanks the whole page.
- Wrapping every tiny component in its own boundary, which adds noise. Choose meaningful boundaries.
- Showing raw stack traces to users in production.
- Swallowing errors silently with an empty `catch {}`.

### Interview Tip

Clearly separate **rendering errors (error boundaries)** from **event and async errors (try/catch + state)**, and list what boundaries **cannot** catch. Mention that boundaries are still **class components** (or come from `react-error-boundary`), and mention React 19's `onCaughtError`/`onUncaughtError` root options for central reporting.

## Key Takeaways

- Error boundaries catch rendering errors in their subtree and show fallback UI.
- They don't catch event handler, async, SSR or self errors.
- Handle event and async errors with `try/catch` and error state.
- Place boundaries at the app, route and widget levels.
- Log errors to a monitoring service. React 19 adds root-level error callbacks.

## References

- [React – Catching rendering errors with an error boundary](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)
- [React – createRoot options (onCaughtError, onUncaughtError)](https://react.dev/reference/react-dom/client/createRoot#parameters)
- [react-error-boundary (GitHub)](https://github.com/bvaughn/react-error-boundary)
