# Question 24: What Is Prop Drilling and How Do You Avoid It?

**Level:** Basic

**Category:** Props and State

**Difficulty:** Beginner

## Question

What is prop drilling, why is it a problem, and what are the ways to avoid it?

## Answer

**Prop drilling** happens when you pass data through **several layers of components that don't need it**, only so that a deeply nested component can use it.

```text
App (has user) → Layout → Sidebar → Profile → Avatar (needs user)
```

`Layout`, `Sidebar` and `Profile` receive `user` only to pass it along. This makes code **verbose**, **tightly coupled** (intermediate components must know about data they don't use) and **hard to refactor** (adding or renaming a prop touches many files).

Ways to avoid it, roughly in order of preference:

1. **Component composition:** pass the already-built element (`children` or slot props) instead of the data.
2. **React Context:** provide the value once at the top and read it anywhere below with `useContext`.
3. **A state management library** (Zustand, Redux Toolkit, Jotai) for complex, frequently updated global state.
4. **A server-state library** (TanStack Query) so components fetch or cache their own server data by key.

Some prop passing is **normal and good**. Explicit props make data flow obvious. Prop drilling becomes a problem when many layers only forward data.

### Detailed Explanation

#### Example of prop drilling

```tsx
function App() {
  const [theme, setTheme] = useState<"light" | "dark">("light");
  return <Layout theme={theme} onToggleTheme={() => setTheme(t => (t === "light" ? "dark" : "light"))} />;
}

function Layout({ theme, onToggleTheme }: LayoutProps) {
  return <Header theme={theme} onToggleTheme={onToggleTheme} />; // only forwards
}

function Header({ theme, onToggleTheme }: HeaderProps) {
  return <ThemeToggle theme={theme} onToggle={onToggleTheme} />; // only forwards
}

function ThemeToggle({ theme, onToggle }: ThemeToggleProps) {
  return <button onClick={onToggle}>Current: {theme}</button>; // actually uses it
}
```

#### Solution 1: composition

Let the component that **has** the data create the element that **needs** it, and pass the element through:

```tsx
function App() {
  const [theme, setTheme] = useState<"light" | "dark">("light");
  const toggle = <ThemeToggle theme={theme} onToggle={() => setTheme(t => (t === "light" ? "dark" : "light"))} />;
  return <Layout headerActions={toggle} />;
}

function Layout({ headerActions }: { headerActions: React.ReactNode }) {
  return <Header actions={headerActions} />;
}

function Header({ actions }: { actions: React.ReactNode }) {
  return <header>{actions}</header>;
}
```

`Layout` and `Header` no longer know anything about themes. The React docs recommend trying composition **before** reaching for context.

#### Solution 2: Context

When many components at different depths need the same value (theme, current user, locale), use Context:

```tsx
import { createContext, useContext, useState, type ReactNode } from "react";

type Theme = "light" | "dark";
type ThemeContextValue = { theme: Theme; toggleTheme: () => void };

const ThemeContext = createContext<ThemeContextValue | null>(null);

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<Theme>("light");
  const toggleTheme = () => setTheme((t) => (t === "light" ? "dark" : "light"));
  return <ThemeContext value={{ theme, toggleTheme }}>{children}</ThemeContext>;
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) throw new Error("useTheme must be used inside ThemeProvider");
  return context;
}
```

```tsx
function ThemeToggle() {
  const { theme, toggleTheme } = useTheme(); // no props needed
  return <button onClick={toggleTheme}>Current: {theme}</button>;
}
```

Note: in React 19 you can render `<ThemeContext value={...}>` directly. In React 18 and earlier, you write `<ThemeContext.Provider value={...}>`.

#### Solution 3: external stores

For complex global state that updates often (a shopping cart, a canvas editor), a store like **Zustand** or **Redux Toolkit** lets components subscribe to just the slice they need:

```tsx
const itemCount = useCartStore((state) => state.items.length);
```

#### Trade-offs

| Approach | Good for | Watch out for |
|---|---|---|
| Plain props | Shallow trees, explicit data flow | Verbosity when deep |
| Composition | Layout components that just place content | Can feel unusual at first |
| Context | Low-frequency global values (theme, user, locale) | Every consumer re-renders when the value changes |
| External store | Large, frequently updated shared state | Extra dependency and concepts |
| Server-state library | Data from APIs | Not for pure UI state |

### How It Works Behind the Scenes

1. Props only flow from a parent to its direct children, so data needed deep in the tree must be passed through every level in between.
2. Each intermediate component re-renders when the drilled prop changes, even if it only forwards it.
3. **Context** lets a deep component read a value from the nearest provider above it: React walks up the fiber tree to find it, and re-renders consumers when the value changes.
4. **Composition** avoids drilling by letting the parent render the deep component directly and pass it down as `children`.

### Visual Diagram

```mermaid
flowchart TD
    subgraph Drilling["Prop drilling"]
        A1["App<br/>state: theme"] -->|"theme"| L1["Layout (forwards)"]
        L1 -->|"theme"| H1["Header (forwards)"]
        H1 -->|"theme"| T1["ThemeToggle (uses)"]
    end
    subgraph WithContext["With Context"]
        P2["ThemeProvider<br/>state: theme"] --> L2["Layout"]
        L2 --> H2["Header"]
        H2 --> T2["ThemeToggle<br/>useTheme()"]
        P2 -.->|"context value"| T2
    end
```

**Explanation:** on the left, `theme` is passed through `Layout` and `Header`, which don't use it. On the right, the provider makes the value available to the whole subtree. `ThemeToggle` reads it directly (dotted arrow), and the components in between stay unaware of it.

### Real-World Example

- **Authentication:** the current user is needed by the navbar, the profile page, permission checks and comment forms. This is a good fit for Context (or the framework's session API).
- **Theme and locale:** read in many places, changed rarely. A good fit for Context.
- **Shopping cart:** updated often and read in many places (header badge, cart page, product buttons). A good fit for Zustand or Redux Toolkit.
- **Page layout:** composition with slot props keeps layout components generic.

### Best Practices

- Pass props explicitly when the tree is shallow. It is clear and easy to trace.
- Try **composition** first for layout-style components.
- Use **Context** for widely needed, rarely changing values. Wrap it in a custom Hook with a helpful error.
- Use a store for complex, frequently changing global state.
- Keep state as **local** as possible. Not every value needs to be global.

### Common Mistakes

- Putting everything into one giant context, which makes every consumer re-render on any change.
- Using Context for high-frequency updates (like mouse position) without care.
- Reaching for Redux to solve a 2-level prop chain.
- Thinking all prop passing is bad. Explicit props are often the clearest solution.

### Interview Tip

Define prop drilling clearly, then present solutions **in order of complexity**: composition → Context → external store. Mention the **re-render trade-off** of Context. Interviewers like candidates who don't jump straight to Redux.

## Key Takeaways

- Prop drilling is passing data through components that don't use it.
- It causes verbosity and coupling, but explicit props are fine for shallow trees.
- Prefer composition, then Context, then external stores.
- Context consumers re-render when the context value changes.

## References

- [React – Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [React – Before you use context](https://react.dev/learn/passing-data-deeply-with-context#before-you-use-context)
- [React – createContext](https://react.dev/reference/react/createContext)
- [React – useContext](https://react.dev/reference/react/useContext)
