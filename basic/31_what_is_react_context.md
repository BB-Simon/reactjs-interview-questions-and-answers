# Question 31: What Is React Context?

**Level:** Basic

**Category:** State Management / Context

**Difficulty:** Beginner

## Question

What is React Context, how do you create, provide and consume it, and when should you use it?

## Answer

**Context** lets a parent component make a value available to **every component below it in the tree**, no matter how deep, **without passing it through props** at every level. It solves **prop drilling** for data that many components need, such as the current theme, the logged-in user or the language.

Using Context takes three steps:

1. **Create** a context: `const ThemeContext = createContext(defaultValue);`
2. **Provide** a value: `<ThemeContext value={theme}>...</ThemeContext>` (React 19), or `<ThemeContext.Provider value={theme}>` (React 18 and earlier).
3. **Consume** it in any descendant: `const theme = useContext(ThemeContext);` (or `use(ThemeContext)` in React 19).

When the provided value changes, **every component that reads that context re-renders**. That is why Context works best for values that change **infrequently**. Context is a **dependency-injection mechanism**, not a full state management solution. It is often combined with `useState` or `useReducer`.

### Detailed Explanation

#### How a component finds its context value

When a component calls `useContext(ThemeContext)`, React looks **up** the tree for the **closest** provider of `ThemeContext`, and uses its `value`. If there is no provider, it gets the **default value** passed to `createContext`.

Providers can be **nested and overridden**. An inner provider overrides the value for its own subtree:

```tsx
<ThemeContext value="dark">
  <Page />                      {/* sees "dark" */}
  <ThemeContext value="light">
    <Sidebar />                 {/* sees "light" */}
  </ThemeContext>
</ThemeContext>
```

#### Good use cases

- Theme (light/dark), language and locale.
- The current authenticated user and permissions.
- Router information (React Router uses Context internally).
- Dependency injection: API clients, feature flags, analytics.
- Shared state inside a compound component (`Tabs` → `TabList` → `Tab`).

#### When not to use Context

- To avoid passing props **one or two levels**. Plain props are clearer.
- For **frequently changing** values used by many components, such as mouse position or text typed on every keystroke. Every consumer re-renders on each change.
- As a replacement for a **server cache**. Use TanStack Query or similar tools.

#### Re-render behavior

```tsx
function App() {
  const [user, setUser] = useState<User | null>(null);
  return (
    <UserContext value={{ user, setUser }}> {/* new object every render! */}
      <Page />
    </UserContext>
  );
}
```

The object `{ user, setUser }` is **re-created on every render of `App`**, so all consumers re-render even if `user` didn't change. Fixes:

- Memoize the value with `useMemo` (the React Compiler can do this automatically).
- Split contexts: one for the data, one for the update functions.

### How It Works Behind the Scenes

1. `createContext(default)` creates a context object. `<Context value={v}>` (React 19) provides a value to its subtree.
2. `useContext`/`use` reads the value from the **nearest provider above** in the tree, or the default if there is none.
3. When a provider's `value` changes (by `Object.is`), React re-renders every component that reads that context, even if a parent in between skipped rendering.
4. That's why stable (memoized) context values and split contexts matter for performance.

### Code Example

A typed authentication context with a provider and a safe custom Hook:

```tsx
// AuthContext.tsx
import { createContext, useContext, useMemo, useState, type ReactNode } from "react";

type User = { id: string; name: string; role: "admin" | "member" };

type AuthContextValue = {
  user: User | null;
  login: (user: User) => void;
  logout: () => void;
};

const AuthContext = createContext<AuthContextValue | null>(null);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<User | null>(null);

  const value = useMemo<AuthContextValue>(
    () => ({
      user,
      login: (nextUser) => setUser(nextUser),
      logout: () => setUser(null),
    }),
    [user]
  );

  return <AuthContext value={value}>{children}</AuthContext>;
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (context === null) {
    throw new Error("useAuth must be used within an AuthProvider");
  }
  return context;
}
```

```tsx
// App.tsx
import { AuthProvider, useAuth } from "./AuthContext";

function NavBar() {
  const { user, login, logout } = useAuth();
  return (
    <nav>
      {user ? (
        <>
          <span>Hello, {user.name}</span>
          <button onClick={logout}>Log out</button>
        </>
      ) : (
        <button onClick={() => login({ id: "1", name: "Ada", role: "admin" })}>Log in</button>
      )}
    </nav>
  );
}

function AdminPanel() {
  const { user } = useAuth();
  if (user?.role !== "admin") return null;
  return <section>Admin tools</section>;
}

export default function App() {
  return (
    <AuthProvider>
      <NavBar />
      <main>
        <AdminPanel />
      </main>
    </AuthProvider>
  );
}
```

### Code Explanation

- **`createContext<AuthContextValue | null>(null)`**: the default is `null`, which means "no provider." The type documents what the context holds.
- **`AuthProvider`** owns the state (`user`) and exposes it with `login` and `logout`. The `value` is memoized, so it is a new object **only when `user` changes**.
- **`<AuthContext value={value}>`** is the React 19 syntax for providing the context.
- **`useAuth()`** is a custom Hook that reads the context and **throws a clear error** if it is used outside the provider. Consumers never deal with `null` checks.
- **`NavBar`** and **`AdminPanel`** read the same user without any props being passed through `main`.
- When "Log in" is clicked: `setUser` → the provider re-renders → a new `value` → both consumers re-render and update.

Note: hiding the admin panel on the client is UX only. Real authorization must happen on the server.

### Visual Diagram

```mermaid
flowchart TD
    P["AuthProvider<br/>state: user<br/>value: user, login, logout"] --> Nav["NavBar<br/>useAuth()"]
    P --> Main["main (does not use context)"]
    Main --> Admin["AdminPanel<br/>useAuth()"]
    P -.->|"context value"| Nav
    P -.->|"context value"| Admin
    Nav -->|"login() calls setUser"| P
```

**Explanation:** the provider sits above the components that need the value. Consumers (`NavBar`, `AdminPanel`) read the value directly through `useAuth()` (dotted arrows), skipping intermediate components like `main`. When a consumer calls `login`, the provider's state changes, a new value is provided, and every consumer re-renders with the new user.

### Real-World Example

- `ThemeProvider` in UI libraries (MUI, Chakra) provides design tokens to every component.
- `QueryClientProvider` (TanStack Query) and `Provider` (Redux) use Context to make a store or client available. The store itself handles fine-grained updates.
- Internationalization libraries provide the current locale and translations through Context.

### Best Practices

- Wrap each context in a **custom Hook** (`useAuth`) with a helpful error if the provider is missing.
- **Memoize** the provider value, or rely on the React Compiler.
- **Split** large contexts by concern (`AuthContext`, `ThemeContext`), and split state from actions when helpful.
- Place providers as **low** in the tree as possible.
- Use Context for low-frequency values. Use a store for complex, high-frequency state.

### Common Mistakes

- Forgetting the provider, so components silently receive the default value.
- Creating a new value object on every render, which re-renders all consumers.
- Putting all app state in one giant context.
- Using Context when composition or simple props would be clearer.

### Interview Tip

Explain the **three steps** (create, provide, consume), the **closest provider wins** rule, and the **re-render trade-off**. Describe Context as **dependency injection** rather than a state manager, and know the React 19 change (`<Context>` as provider, `use(Context)`).

## Key Takeaways

- Context passes values deeply without prop drilling.
- `createContext` → provider → `useContext`/`use`.
- All consumers re-render when the provided value changes.
- Best for theme, auth, locale and dependency injection. Not ideal for high-frequency updates.
- Wrap contexts in custom Hooks and memoize values.

## References

- [React – Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [React – createContext](https://react.dev/reference/react/createContext)
- [React – useContext](https://react.dev/reference/react/useContext)
- [React – use](https://react.dev/reference/react/use)
- [React Blog – React 19: Context as a provider](https://react.dev/blog/2024/12/05/react-19#context-as-a-provider)
