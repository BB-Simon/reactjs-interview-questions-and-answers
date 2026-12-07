# Question 30: What Are Higher-Order Components (HOCs)?

**Level:** Intermediate

**Category:** Design Patterns

**Difficulty:** Intermediate

## Question

What is a Higher-Order Component? How do you write one correctly, what are its drawbacks, and when (if ever) should you use HOCs in modern React?

## Answer

A **Higher-Order Component (HOC)** is a **function that takes a component and returns a new, enhanced component**:

```tsx
const EnhancedComponent = withSomething(BaseComponent);
```

It is inspired by higher-order functions in JavaScript. HOCs were the main way to **reuse component logic** in class-based React. Examples include `connect()` from React-Redux, `withRouter()` from older React Router and `withStyles()` from older Material UI.

An HOC typically:
- **Injects props** (data, callbacks, theme).
- **Wraps rendering** with extra behavior (an auth check, a loading state, an error boundary, logging).
- **Is reused** across many components.

**Drawbacks:** wrapper nesting ("wrapper hell"), **unclear prop sources**, **prop name collisions**, harder TypeScript typing, static methods not being copied, and refs needing special handling.

**In modern React, custom Hooks replace most HOCs.** HOCs are still useful in a few cases: **wrapping components with boundaries or providers**, **cross-cutting concerns applied declaratively at export time** (for example `withErrorBoundary`, `withFeatureFlag`, `memo` — which is itself an HOC), and **libraries that must support class components**.

### Detailed Explanation

#### Basic structure

```tsx
import type { ComponentType } from "react";

function withLogger<P extends object>(WrappedComponent: ComponentType<P>) {
  function WithLogger(props: P) {
    console.log(`Rendering ${WrappedComponent.displayName ?? WrappedComponent.name}`, props);
    return <WrappedComponent {...props} />;
  }
  WithLogger.displayName = `withLogger(${WrappedComponent.displayName ?? WrappedComponent.name})`;
  return WithLogger;
}
```

Rules for writing HOCs correctly:
1. **Don't mutate the wrapped component.** Compose it.
2. **Pass through unrelated props** (`{...props}`).
3. **Set a `displayName`** for DevTools.
4. **Apply HOCs outside render** (at module level). Calling `withX(Component)` inside a render creates a new component type every time, which remounts it and loses its state.
5. **Forward refs** if consumers need them. In React 19, `ref` is a regular prop, so spreading props forwards it.
6. **Copy static methods** if needed (for example with `hoist-non-react-statics`).

#### Wrapper hell

```tsx
export default withRouter(withTheme(withAuth(withAnalytics(Dashboard))));
```

In React DevTools, this creates four wrapper layers. Inside `Dashboard`, it's unclear which HOC provides which prop, and two HOCs might inject the same prop name.

#### HOC vs Hook comparison

```tsx
// HOC
const ProfileWithUser = withUser(Profile);
function Profile({ user }: { user: User }) {
  return <h1>{user.name}</h1>;
}

// Hook
function Profile() {
  const user = useUser();
  return <h1>{user.name}</h1>;
}
```

| | HOC | Custom Hook |
|---|---|---|
| Extra components in the tree | Yes | No |
| Where data comes from | Implicit (props injected) | Explicit (variable assignment) |
| Name collisions | Possible | You choose the variable names |
| Composition | Nesting | Plain function calls |
| Can wrap rendering (boundaries, providers, early returns) | ✅ | ❌ (Hooks can't wrap JSX around a component) |
| Works with class components | ✅ | ❌ |
| TypeScript | Generics get complex | Simple |

The key remaining advantage of HOCs: they can **change what is rendered around a component** (wrapping it in a boundary or provider, or returning a different component), declaratively, at definition time.

### How It Works Behind the Scenes

1. A HOC is a function that takes a component and **returns a new component type** wrapping it.
2. Each wrapper adds an extra fiber (and an extra layer in DevTools), and passes extra props down.
3. Applying a HOC inside render creates a new type every time, so React remounts the subtree and loses state.
4. Static methods and refs aren't forwarded automatically. In React 19, `ref` passes through as a regular prop for function components.

### Code Example

Two practical HOCs: an auth guard and an error-boundary wrapper.

```tsx
// withAuth.tsx
import type { ComponentType } from "react";
import { Navigate, useLocation } from "react-router";
import { useAuth } from "@/features/auth/useAuth";

type Role = "admin" | "member";

export function withAuth<P extends object>(Component: ComponentType<P>, requiredRole?: Role) {
  function WithAuth(props: P) {
    const { user, isLoading } = useAuth();
    const location = useLocation();

    if (isLoading) return <p aria-busy="true">Checking session…</p>;
    if (!user) return <Navigate to="/login" replace state={{ from: location }} />;
    if (requiredRole && user.role !== requiredRole) return <p role="alert">You don't have access to this page.</p>;

    return <Component {...props} />;
  }

  WithAuth.displayName = `withAuth(${Component.displayName ?? Component.name ?? "Component"})`;
  return WithAuth;
}
```

```tsx
// withErrorBoundary.tsx
import type { ComponentType, ReactNode } from "react";
import { ErrorBoundary } from "react-error-boundary";

export function withErrorBoundary<P extends object>(Component: ComponentType<P>, fallback: ReactNode) {
  function WithErrorBoundary(props: P) {
    return (
      <ErrorBoundary fallback={fallback}>
        <Component {...props} />
      </ErrorBoundary>
    );
  }
  WithErrorBoundary.displayName = `withErrorBoundary(${Component.displayName ?? Component.name})`;
  return WithErrorBoundary;
}
```

```tsx
// AdminReports.tsx: HOCs applied once, at module level
import { withAuth } from "./withAuth";
import { withErrorBoundary } from "./withErrorBoundary";

function AdminReports({ year }: { year: number }) {
  return <h1>Reports for {year}</h1>;
}

export default withAuth(
  withErrorBoundary(AdminReports, <p role="alert">Reports failed to load.</p>),
  "admin"
);
```

### Code Explanation

- **`withAuth`**:
  - Is generic over props `P`, so the wrapped component keeps its prop types (`year: number`).
  - Uses Hooks **inside the returned component** (allowed, because `WithAuth` is a component).
  - Redirects unauthenticated users, and preserves where they came from in the router state.
  - Blocks users without the required role. (The server must still enforce permissions.)
  - Spreads `{...props}` so all original props pass through.
- **`withErrorBoundary`** wraps any component in a boundary. A Hook cannot do this, because Hooks can't add elements around their own component.
- **Module-level application:** `export default withAuth(withErrorBoundary(...))` is evaluated once, so component identity is stable.
- **`displayName`** makes DevTools show `withAuth(withErrorBoundary(AdminReports))`.

The Hook-based alternative for auth is often a `<RequireAuth>` **wrapper component** in the router, plus a `useAuth()` Hook inside components.

### Visual Diagram

```mermaid
flowchart LR
    Base["AdminReports<br/>(base component)"] --> H1["withErrorBoundary()"]
    H1 --> C1["WithErrorBoundary component<br/>renders ErrorBoundary + AdminReports"]
    C1 --> H2["withAuth(.., 'admin')"]
    H2 --> C2["WithAuth component<br/>checks session, then renders inner"]
    C2 --> Export["Exported component"]
    subgraph Tree["Resulting React tree"]
        T1["WithAuth"] --> T2["WithErrorBoundary"] --> T3["ErrorBoundary"] --> T4["AdminReports"]
    end
```

**Explanation:** each HOC call takes a component and returns a **new** component that wraps it. Applying HOCs in sequence produces nested wrappers in the React tree. The final exported component renders the auth check first, then the error boundary, then the original component. That nesting is powerful for cross-cutting concerns, but it is also why deep HOC chains become hard to debug.

### Real-World Example

- **Legacy codebases:** `connect(mapStateToProps)(Component)` from React-Redux (today replaced by `useSelector`/`useDispatch`).
- **`memo(Component)`** and **`lazy()`** are HOC-like APIs in React itself.
- **Analytics or feature-flag wrappers:** `withFeatureFlag("newCheckout", NewCheckout, OldCheckout)`.
- **Libraries:** `withErrorBoundary` from `react-error-boundary`.

### Best Practices

- Prefer **custom Hooks** for sharing logic.
- Use HOCs for **wrapping concerns** (boundaries, providers, guards) or for class component support.
- Apply HOCs at **module level**, never inside render.
- Pass through props, set `displayName`, and type them with generics.
- Avoid deep HOC chains. Compose them in one place if you must.

### Common Mistakes

- Creating HOCs inside render, which causes remounts and state loss.
- Mutating the original component's prototype or static properties.
- Prop name collisions between multiple HOCs.
- Losing refs (React 18 and earlier) or static methods.
- Using HOCs where a simple Hook would do.

### Interview Tip

Define HOCs, show a **correct implementation** (generics, props passthrough, `displayName`, module-level use), list the **drawbacks**, and explain **why Hooks replaced most use cases**. Then name the **remaining good uses** (wrapping with boundaries or providers, class compatibility). This balanced view is what interviewers want.

## Key Takeaways

- An HOC is a function that takes a component and returns an enhanced component.
- HOCs were the main logic-reuse pattern before Hooks.
- Drawbacks: wrapper hell, implicit props, collisions, typing complexity.
- Custom Hooks replace most HOCs. HOCs remain useful for wrapping concerns.
- Apply HOCs at module level, pass props through and set `displayName`.

## References

- [React – Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [React – memo (an HOC-style API)](https://react.dev/reference/react/memo)
- [Legacy React Docs – Higher-Order Components](https://legacy.reactjs.org/docs/higher-order-components.html)
- [React Redux – connect (legacy API)](https://react-redux.js.org/api/connect)
