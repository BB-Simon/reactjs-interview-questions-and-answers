# Question 17: How Do You Use the Context API Effectively in Complex Applications?

**Level:** Intermediate

**Category:** State Management / Context

**Difficulty:** Intermediate

## Question

Context is simple in small examples, but it can cause performance and maintainability problems in large apps. How do you structure Context in a complex application, avoid unnecessary re-renders, and decide when Context is not the right tool?

## Answer

In complex apps, use Context as a **dependency-injection mechanism for values that are widely needed and change rarely**, and structure it carefully:

1. **Split contexts by concern and by update frequency** (`AuthContext`, `ThemeContext`, `FeatureFlagsContext`), instead of one global "AppContext."
2. **Separate state from actions**: one context for values, another for stable dispatch or action functions. Components that only trigger updates then don't re-render when the data changes.
3. **Memoize provider values** (with `useMemo`, or let the React Compiler do it) so consumers don't re-render on unrelated provider renders.
4. **Place providers as low as possible** in the tree.
5. **Wrap each context in a custom Hook** (`useAuth()`) that throws if the provider is missing.
6. **Use `useReducer` + Context** for complex shared state within a feature.
7. **Don't use Context for high-frequency or very large state** (every consumer re-renders on every change, and there are no selectors). Use an external store (Zustand, Redux Toolkit, Jotai) or a server-state library (TanStack Query) instead.

### Detailed Explanation

#### The core performance characteristic

When a provider's `value` changes (by `Object.is`), **every component that reads that context re-renders**, even if it only uses a part of the value that didn't change. `memo` on the consumer **doesn't** prevent this. Context has **no built-in selector** mechanism.

```tsx
const AppContext = createContext({ user, theme, cart, notifications });
// A component reading only `theme` re-renders when `notifications` change
```

#### Strategy 1: Split by concern

```tsx
<AuthProvider>          {/* changes on login/logout: rare */}
  <ThemeProvider>       {/* changes on toggle: rare */}
    <CartProvider>      {/* changes often: consider a store */}
      <App />
    </CartProvider>
  </ThemeProvider>
</AuthProvider>
```

#### Strategy 2: Separate state and dispatch

```tsx
const TodosStateContext = createContext<Todo[] | null>(null);
const TodosDispatchContext = createContext<React.Dispatch<TodoAction> | null>(null);

function TodosProvider({ children }: { children: React.ReactNode }) {
  const [todos, dispatch] = useReducer(todosReducer, []);
  return (
    <TodosStateContext value={todos}>
      <TodosDispatchContext value={dispatch}>{children}</TodosDispatchContext>
    </TodosStateContext>
  );
}
```

`dispatch` never changes, so components that only call `useTodosDispatch()` (forms, buttons) never re-render because of todo list changes.

#### Strategy 3: Memoize the value

```tsx
const value = useMemo(() => ({ user, login, logout }), [user, login, logout]);
return <AuthContext value={value}>{children}</AuthContext>;
```

Without memoization, every render of the provider (for example, caused by its parent) creates a new object and re-renders all consumers.

#### Strategy 4: Keep providers low and children stable

```tsx
function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  // `children` is created by the parent, so when `user` changes,
  // only components that READ AuthContext re-render, not the entire subtree
  return <AuthContext value={...}>{children}</AuthContext>;
}
```

The `children` pattern makes sure that a provider's state change re-renders **consumers only**, not every component in between.

#### Strategy 5: When to choose something else

| Situation | Better tool |
|---|---|
| Server data (lists, details, caching, refetching) | TanStack Query, RTK Query, framework loaders |
| Frequently updated global client state (editor, cart, real-time) | Zustand, Redux Toolkit, Jotai (selectors and fine-grained subscriptions) |
| URL-driven state (filters, pagination) | Router search params |
| Form state | Local state, React Hook Form, Actions |
| Theme, locale, auth session, feature flags, service clients | ✅ Context |

#### Context for dependency injection

Context is great for injecting **services** that rarely change, which makes components testable:

```tsx
const ApiClientContext = createContext<ApiClient>(defaultApiClient);

// In tests:
render(
  <ApiClientContext value={mockApiClient}>
    <UserProfile />
  </ApiClientContext>
);
```

### How It Works Behind the Scenes

1. Each provider pushes its value onto an internal stack while React renders its subtree, so consumers read the nearest value.
2. Components that read a context record it as a dependency on their fiber.
3. When a provider's value changes (`Object.is`), React scans the subtree for fibers depending on that context and schedules them to re-render, even past `memo` boundaries.
4. Splitting contexts and memoizing values limits how many consumers are woken up.

### Code Example

A feature-level notifications system with split contexts, a reducer and safe Hooks:

```tsx
// notifications.tsx
import { createContext, useContext, useMemo, useReducer, type ReactNode } from "react";

type Notification = { id: string; message: string; kind: "info" | "error" };

type Action =
  | { type: "added"; notification: Notification }
  | { type: "dismissed"; id: string };

function reducer(state: Notification[], action: Action): Notification[] {
  switch (action.type) {
    case "added":
      return [...state, action.notification];
    case "dismissed":
      return state.filter((n) => n.id !== action.id);
  }
}

type NotificationActions = {
  notify: (message: string, kind?: Notification["kind"]) => void;
  dismiss: (id: string) => void;
};

const NotificationsStateContext = createContext<Notification[] | null>(null);
const NotificationsActionsContext = createContext<NotificationActions | null>(null);

export function NotificationsProvider({ children }: { children: ReactNode }) {
  const [notifications, dispatch] = useReducer(reducer, []);

  // Stable actions: they depend only on `dispatch`, which never changes
  const actions = useMemo<NotificationActions>(
    () => ({
      notify: (message, kind = "info") =>
        dispatch({ type: "added", notification: { id: crypto.randomUUID(), message, kind } }),
      dismiss: (id) => dispatch({ type: "dismissed", id }),
    }),
    []
  );

  return (
    <NotificationsActionsContext value={actions}>
      <NotificationsStateContext value={notifications}>{children}</NotificationsStateContext>
    </NotificationsActionsContext>
  );
}

export function useNotifications() {
  const value = useContext(NotificationsStateContext);
  if (value === null) throw new Error("useNotifications must be used within NotificationsProvider");
  return value;
}

export function useNotify() {
  const value = useContext(NotificationsActionsContext);
  if (value === null) throw new Error("useNotify must be used within NotificationsProvider");
  return value;
}
```

```tsx
// Usage
function SaveButton() {
  const { notify } = useNotify(); // does NOT re-render when notifications change
  console.log("SaveButton render");
  return <button onClick={() => notify("Saved!")}>Save</button>;
}

function NotificationList() {
  const notifications = useNotifications(); // re-renders on changes (expected)
  const { dismiss } = useNotify();
  return (
    <ul aria-live="polite">
      {notifications.map((n) => (
        <li key={n.id} className={n.kind}>
          {n.message} <button onClick={() => dismiss(n.id)} aria-label="Dismiss">×</button>
        </li>
      ))}
    </ul>
  );
}
```

### Code Explanation

- **Two contexts:** the state context (the notifications array) and the actions context (`notify`, `dismiss`).
- **`actions`** is memoized with an empty dependency list because `dispatch` is stable, so its identity never changes.
- **`SaveButton`** reads only the actions context. Adding notifications updates the state context, but **`SaveButton` doesn't re-render**.
- **`NotificationList`** reads the state, so it re-renders when notifications change, which is intended.
- **`aria-live="polite"`** makes screen readers announce new notifications.
- The custom Hooks throw helpful errors if used outside the provider.

### Visual Diagram

```mermaid
flowchart TD
    P["NotificationsProvider<br/>useReducer"] --> SC["StateContext<br/>value: notifications (changes)"]
    P --> AC["ActionsContext<br/>value: notify, dismiss (stable)"]
    SC -.->|"re-renders on change"| NL["NotificationList"]
    AC -.->|"never changes"| SB["SaveButton"]
    AC -.-> NL
    SB -->|"notify() dispatches action"| P
```

**Explanation:** the provider exposes two separate contexts. The actions context value never changes, so components that only **trigger** updates (`SaveButton`) don't re-render. Only components that **read** the changing state (`NotificationList`) re-render when notifications are added or removed.

### Real-World Example

A SaaS app uses Context for the **session** (user and permissions), **theme**, **locale**, **feature flags** and **service clients** (an analytics client and an API client). It uses **TanStack Query** for server data and **Zustand** for a complex, frequently updated editor state. Each tool handles what it does best.

### Best Practices

- One context per concern, with a custom Hook for each.
- Split state and actions. Memoize provider values.
- Keep providers close to the components that need them.
- Pass `children` through providers so intermediate components don't re-render.
- Use stores or query libraries for high-frequency or server state.
- Provide a meaningful default, or `null` plus a Hook that throws.

### Common Mistakes

- A single giant `AppContext` that holds everything.
- Inline object values (`value={{ user, setUser }}`) without memoization.
- Expecting `memo` to stop context-triggered re-renders.
- Storing rapidly changing values (text input, mouse position, timers) in widely consumed context.
- Using Context as a server cache (no deduplication, no invalidation, no background refetch).

### Interview Tip

Show that you understand **why Context can be slow** (all consumers re-render and there are no selectors), and present **concrete mitigation patterns**: splitting, state/dispatch separation, memoization, provider placement and `children`. Then explain **when to switch tools**. This is exactly the senior judgment interviewers are looking for.

## Key Takeaways

- Context is best for widely used, rarely changing values and dependency injection.
- All consumers re-render when a context value changes. There are no selectors.
- Split contexts, separate state from actions and memoize values.
- Use `useReducer` + Context for feature-level shared state.
- Use external stores or query libraries for frequent or server state.

## References

- [React – Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [React – Scaling Up with Reducer and Context](https://react.dev/learn/scaling-up-with-reducer-and-context)
- [React – useContext: Optimizing re-renders when passing objects and functions](https://react.dev/reference/react/useContext#optimizing-re-renders-when-passing-objects-and-functions)
- [React – createContext](https://react.dev/reference/react/createContext)
