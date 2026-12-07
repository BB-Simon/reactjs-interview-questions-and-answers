# Question 32: What Are React Hooks?

**Level:** Basic

**Category:** Hooks

**Difficulty:** Beginner

## Question

What are React Hooks, why were they introduced, and what are the most important built-in Hooks?

## Answer

**Hooks** are special functions whose names start with `use`. They let function components **"hook into" React features** such as state, context, refs, effects and concurrent rendering. They were introduced in **React 16.8 (2019)**.

Before Hooks, only class components could have state and lifecycle logic. Hooks were introduced to solve three problems:

1. **Reusing stateful logic was hard.** Classes needed Higher-Order Components or render props, which caused "wrapper hell."
2. **Complex components were hard to understand.** Related logic was split across lifecycle methods, and unrelated logic was mixed together.
3. **Classes confused both people and tools.** There was `this` binding, verbose syntax, and classes were harder to optimize and minify.

With Hooks, you can also write **custom Hooks**: your own functions that combine built-in Hooks to share logic between components.

### Detailed Explanation

#### Built-in Hooks by category

| Category | Hook | Purpose |
|---|---|---|
| **State** | `useState` | Local state value + setter |
| | `useReducer` | State managed by a reducer function (complex transitions) |
| **Context** | `useContext` | Read a context value |
| **Refs** | `useRef` | Mutable value that does not trigger re-renders, and DOM access |
| | `useImperativeHandle` | Customize what a ref exposes to the parent |
| **Effects** | `useEffect` | Sync with external systems after paint |
| | `useLayoutEffect` | Run before paint (measure layout) |
| | `useInsertionEffect` | For CSS-in-JS libraries to inject styles |
| | `useEffectEvent` | Read the latest values in an effect without making it re-run (React 19.2) |
| **Performance** | `useMemo` | Cache a calculated value |
| | `useCallback` | Cache a function definition |
| | `useTransition` | Mark updates as non-urgent |
| | `useDeferredValue` | Defer updating part of the UI |
| **Actions / forms (React 19)** | `useActionState` | State that updates from an Action's result, plus pending status |
| | `useOptimistic` | Show an optimistic value while an async action runs |
| | `useFormStatus` (from `react-dom`) | Read the parent form's pending status |
| **Other** | `useId` | Generate unique IDs for accessibility attributes |
| | `useSyncExternalStore` | Subscribe to an external store safely |
| | `useDebugValue` | Label custom Hooks in DevTools |
| **API** | `use` | Read a Promise or Context during render (can be called conditionally) |

You do not need to know all of these as a junior developer. You should master `useState`, `useEffect`, `useContext`, `useRef`, and understand `useMemo`/`useCallback` and custom Hooks.

#### How Hooks work (simplified)

React stores Hook data in a **list attached to the component's Fiber**. Each time the component renders, React walks through that list **in the same order** as the Hook calls. That is why Hooks must:

- Be called at the **top level** of a component or custom Hook.
- Never be called inside conditions, loops or nested functions.

(See the next question on the Rules of Hooks. `use` is the exception: it can be called conditionally.)

#### Custom Hooks

A custom Hook is a function that starts with `use` and calls other Hooks:

```tsx
import { useEffect, useState } from "react";

export function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(() => navigator.onLine);

  useEffect(() => {
    const goOnline = () => setIsOnline(true);
    const goOffline = () => setIsOnline(false);
    window.addEventListener("online", goOnline);
    window.addEventListener("offline", goOffline);
    return () => {
      window.removeEventListener("online", goOnline);
      window.removeEventListener("offline", goOffline);
    };
  }, []);

  return isOnline;
}
```

Every component that calls `useOnlineStatus()` gets its **own** state. Custom Hooks share **logic**, not state.

### How It Works Behind the Scenes

1. Hooks are functions that read and write data stored on the **currently rendering component's fiber**.
2. React keeps a pointer to the current fiber while calling your component, and each Hook call takes the next slot in that fiber's Hook list.
3. On updates, Hooks return the stored values (and apply queued updates) instead of recreating them.
4. Effects are recorded during render and executed after commit.

### Code Example

A component that combines several built-in Hooks:

```tsx
import { useEffect, useId, useRef, useState } from "react";
import { useOnlineStatus } from "./useOnlineStatus";

export function NoteEditor() {
  const [text, setText] = useState(() => localStorage.getItem("note") ?? "");
  const textareaRef = useRef<HTMLTextAreaElement>(null);
  const id = useId();
  const isOnline = useOnlineStatus();

  // Focus the editor on mount
  useEffect(() => {
    textareaRef.current?.focus();
  }, []);

  // Persist the note whenever it changes
  useEffect(() => {
    localStorage.setItem("note", text);
  }, [text]);

  return (
    <div>
      <label htmlFor={id}>Your note</label>
      <textarea
        id={id}
        ref={textareaRef}
        value={text}
        onChange={(event) => setText(event.target.value)}
      />
      <p>{text.length} characters · {isOnline ? "Online" : "Offline – saved locally"}</p>
    </div>
  );
}
```

### Code Explanation

- **`useState`** with a lazy initializer loads the saved note from `localStorage` only once.
- **`useRef`** gets a reference to the `<textarea>` DOM node so we can call `.focus()`.
- **`useId`** creates a unique, stable id to connect the `<label>` and the `<textarea>`. It is safe with server rendering, unlike `Math.random()`.
- **`useOnlineStatus`** is a **custom Hook** that hides the event-listener logic.
- **First `useEffect`** focuses the textarea after the DOM exists.
- **Second `useEffect`** syncs the text to `localStorage` (an external system) whenever `text` changes.

### Visual Diagram

```mermaid
flowchart TD
    C["NoteEditor component"] --> H1["useState: text"]
    C --> H2["useRef: textareaRef"]
    C --> H3["useId: id"]
    C --> H4["useOnlineStatus (custom Hook)"]
    C --> H5["useEffect: focus on mount"]
    C --> H6["useEffect: save to localStorage"]
    H4 --> H4a["useState: isOnline"]
    H4 --> H4b["useEffect: online/offline listeners"]
    subgraph Fiber["React stores Hook data on the component's Fiber, in call order"]
        F1["1: text"] --> F2["2: ref"] --> F3["3: id"] --> F4["4: isOnline"] --> F5["5: listener effect"] --> F6["6: focus effect"] --> F7["7: save effect"]
    end
```

**Explanation:** the component calls built-in Hooks and a custom Hook. The custom Hook's internal Hooks become part of the **same ordered list** stored on the component's Fiber. React relies on this order to return the right state for each call on every render. That is the reason for the Rules of Hooks.

### Real-World Example

- `useState` for UI state, `useEffect` for subscriptions, and `useContext` for theme or auth.
- Libraries are exposed as Hooks: `useQuery` (TanStack Query), `useSelector` (Redux), `useNavigate` (React Router), `useForm` (React Hook Form).
- Teams build custom Hooks like `useDebounce`, `useLocalStorage`, `useMediaQuery` and `usePermissions`.

### Best Practices

- Follow the Rules of Hooks and enable `eslint-plugin-react-hooks`.
- Extract repeated logic into custom Hooks with clear names (`useSomething`).
- Use the simplest Hook that works. Don't add `useMemo` or `useCallback` everywhere.
- Avoid unnecessary effects. Derive values during render instead.

### Common Mistakes

- Calling Hooks conditionally or in loops.
- Calling Hooks in regular (non-component, non-Hook) functions.
- Naming a function `useSomething` when it doesn't call any Hooks (this is confusing), or not naming a Hook with `use` (linting won't check it).
- Thinking custom Hooks share state between components. Each call has its own state.

### Interview Tip

Explain **why** Hooks exist (logic reuse, related logic kept together, simpler than classes), name the key Hooks by category, and briefly explain that Hooks rely on **call order**. Mentioning the React 19 Hooks (`useActionState`, `useOptimistic`, `use`) shows that you are up to date.

## Key Takeaways

- Hooks let function components use state, context, refs, effects and more.
- They replaced classes as the main way to write stateful components.
- Custom Hooks share logic, not state.
- Hooks rely on call order, which is the reason for the Rules of Hooks.
- React 19 added Action-related Hooks and the `use` API.

## References

- [React – Built-in React Hooks](https://react.dev/reference/react/hooks)
- [React – Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [React – Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [React – useId](https://react.dev/reference/react/useId)
- [React Blog – React 19](https://react.dev/blog/2024/12/05/react-19)
