# Question 08: What Are Function Components?

**Level:** Basic

**Category:** Components

**Difficulty:** Beginner

## Question

What is a function component in React, how do you write one, and why is it the recommended way to write components today?

## Answer

A **function component** is a plain JavaScript (or TypeScript) function that:

1. Receives a single argument, a **props object**.
2. Returns **JSX** (or `null`, a string, a number, or an array).
3. Can use **Hooks** (`useState`, `useEffect`, `useContext`, ...) to hold state, run side effects and read context.

Since Hooks were introduced in React 16.8 (2019), function components can do everything class components could do, with less code and better ways to reuse logic. They are the **standard way to write React components**, and all new React features (Hooks, Server Components, the React Compiler, Actions) are designed for them.

### Detailed Explanation

#### Different ways to declare them

```tsx
// 1. Function declaration (common and clear in stack traces)
function Hello({ name }: { name: string }) {
  return <p>Hello, {name}</p>;
}

// 2. Arrow function assigned to a constant
const Hello2 = ({ name }: { name: string }) => <p>Hello, {name}</p>;

// 3. Default export
export default function Page() {
  return <Hello name="Ada" />;
}
```

All three are equivalent. Pick one style for your team and stay consistent.

#### Props are the function's input

```tsx
type ButtonProps = {
  label: string;
  variant?: "primary" | "secondary";
  disabled?: boolean;
  onClick: () => void;
};

function Button({ label, variant = "primary", disabled = false, onClick }: ButtonProps) {
  return (
    <button className={`btn btn-${variant}`} disabled={disabled} onClick={onClick}>
      {label}
    </button>
  );
}
```

- **Destructuring** in the parameter list makes props easy to read.
- **Default values** (`variant = "primary"`) replace the old `defaultProps`. In React 19, `defaultProps` is no longer supported for function components.

#### Hooks give function components "memory" and side effects

| Need | Hook |
|---|---|
| Local state | `useState`, `useReducer` |
| Side effects (subscriptions, syncing with external systems) | `useEffect` |
| Read context | `useContext` (or `use` in React 19) |
| Reference to a DOM node or a mutable value | `useRef` |
| Performance optimizations | `useMemo`, `useCallback` |
| Concurrent UI | `useTransition`, `useDeferredValue` |
| Forms and Actions (React 19) | `useActionState`, `useOptimistic`, `useFormStatus` |

#### Rendering is just calling the function

Each time React renders a function component, it **calls the function again**. Local variables are recreated on each call. That is why plain variables cannot "remember" values between renders, and why `useState` exists. React stores state outside the function, in the component's Fiber, and gives it back on each call.

```tsx
function Broken() {
  let count = 0; // ❌ Reset to 0 on every render
  return <button onClick={() => { count++; }}>{count}</button>; // Always shows 0
}
```

#### Why function components are preferred

1. **Less code:** no `this`, no constructor, no binding of event handlers.
2. **Logic reuse with custom Hooks:** class components needed HOCs or render props, which caused "wrapper hell."
3. **Related logic stays together:** a subscription's setup and cleanup live in one `useEffect`, instead of being split across `componentDidMount` and `componentWillUnmount`.
4. **Future features target them:** Server Components, the React Compiler and Actions all work with function components.
5. **Easier to test and type** with TypeScript.

### How It Works Behind the Scenes

1. React calls your function with `props` each time the component renders and uses the returned elements.
2. State and other Hook data are **not** stored in the function. They live on the component's fiber as an ordered list of Hooks.
3. Each render is a fresh call with its own props, state and closures (a "snapshot" of that moment).
4. In React 19, `ref` is passed as a normal prop to function components, so `forwardRef` is no longer needed.

### Code Example

A complete function component with state, an effect and an event handler:

```tsx
import { useEffect, useState } from "react";

type ClockProps = { timeZone: string };

export function Clock({ timeZone }: ClockProps) {
  const [now, setNow] = useState(() => new Date());

  useEffect(() => {
    const intervalId = setInterval(() => setNow(new Date()), 1000);
    return () => clearInterval(intervalId); // cleanup when unmounting
  }, []);

  const formatted = now.toLocaleTimeString("en-US", { timeZone });

  return (
    <p>
      Time in {timeZone}: <time>{formatted}</time>
    </p>
  );
}
```

### Code Explanation

- **`useState(() => new Date())`** uses a *lazy initializer*. The function runs only on the first render, not on every render.
- **`useEffect(..., [])`** runs after the component appears on screen. It starts a timer that updates the state every second. The empty dependency array means "set this up once after mount."
- **The cleanup function** (`return () => clearInterval(...)`) runs when the component unmounts (and, in development Strict Mode, once after the first mount to test cleanup). Without it, the interval would keep running and leak memory.
- **`formatted`** is **derived** from state during render. It does not need its own state.
- Every second: `setNow` → React re-renders `Clock` → a new `formatted` string → React updates only the text inside `<time>`.

**Expected behavior:** a paragraph like "Time in Europe/London: 10:42:07 AM" that updates every second.

### Visual Diagram

```mermaid
flowchart LR
    P["Props<br/>(timeZone)"] --> F["Clock(props)<br/>function call"]
    S["State stored by React<br/>(now)"] --> F
    F --> J["Returns JSX"]
    J --> D["DOM updated"]
    D --> E["useEffect runs after commit<br/>(starts interval)"]
    E -->|"setNow every second"| S
```

**Explanation:** a function component is called with props, and React supplies the current state. It returns JSX, which React commits to the DOM. Effects run **after** the commit. Here the effect schedules state updates, which trigger new renders: the function is called again with the updated state.

### Real-World Example

Almost every modern React codebase is written with function components: forms, data tables, modals, dashboards. Teams migrating older apps replace class components with function components and custom Hooks (for example, `withAuth` HOCs become a `useAuth()` Hook).

### Best Practices

- Use function components for all new code.
- Destructure props and give default values in the parameter list.
- Keep render logic pure and derive values instead of storing duplicated state.
- Extract reusable logic into custom Hooks (`useClock`, `useAuth`).
- Use TypeScript types or interfaces for props. You do not need `React.FC`. Typing the props parameter directly is clearer.

### Common Mistakes

- Using regular variables to store data that should persist between renders.
- Calling Hooks conditionally or inside loops. This breaks the Rules of Hooks.
- Forgetting cleanup in effects (intervals, subscriptions, event listeners).
- Doing side effects (API calls, DOM mutations) directly in the function body during render.

### Interview Tip

Explain that a function component is **called on every render**, and that React keeps state and Hooks **outside** the function, associated with the component's position in the tree. This shows you understand *why* Hooks exist and why plain variables reset. Mention that `defaultProps` for function components was removed in React 19 in favor of default parameters.

## Key Takeaways

- A function component is a function of props that returns JSX.
- Hooks let function components hold state, read context and run effects.
- The function runs again on every render. Use state or refs to remember values.
- Function components are the modern standard and the target of all new React features.

## References

- [React – Your First Component](https://react.dev/learn/your-first-component)
- [React – Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [React – Built-in Hooks](https://react.dev/reference/react/hooks)
- [React Blog – React 19 (removed defaultProps for functions)](https://react.dev/blog/2024/12/05/react-19)
