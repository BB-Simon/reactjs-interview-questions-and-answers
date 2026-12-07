# Question 14: What Are Custom Hooks and How Do You Design Them?

**Level:** Intermediate

**Category:** Hooks / Design Patterns

**Difficulty:** Intermediate

## Question

What is a custom Hook? How do you build one, what makes a good custom Hook API, and do custom Hooks share state between components?

## Answer

A **custom Hook** is a JavaScript function whose name **starts with `use`** and that **calls other Hooks**. It lets you **extract and reuse stateful logic** (state, effects, context, refs) across components, without changing the component tree (unlike HOCs or render props).

```tsx
function useWindowWidth() {
  const [width, setWidth] = useState(() => window.innerWidth);
  useEffect(() => {
    const onResize = () => setWidth(window.innerWidth);
    window.addEventListener("resize", onResize);
    return () => window.removeEventListener("resize", onResize);
  }, []);
  return width;
}
```

Important facts:
- **Custom Hooks share logic, not state.** Each component that calls `useWindowWidth()` gets **its own** independent state and effects. To share state, you need lifting state up, Context or an external store.
- They follow the **Rules of Hooks** and must be **pure** during render, like components.
- Their parameters and return values are **reactive**: when the component re-renders with new arguments, the Hook re-runs with them.
- The `use` prefix tells React's lint rules (and other developers) that the function contains Hooks.

### Detailed Explanation

#### Why custom Hooks?

Before Hooks, logic reuse used **HOCs** and **render props**, which nested components ("wrapper hell") and hid where props came from. Custom Hooks are plain function calls:

```tsx
function Dashboard() {
  const user = useCurrentUser();
  const isOnline = useOnlineStatus();
  const { data: stats } = useStats(user.teamId);
  // ...
}
```

The data sources are explicit, typed and composable.

#### Designing a good custom Hook

1. **Name it after its purpose**, not its implementation: `useOnlineStatus`, not `useEventListenerWithState`.
2. **Keep a focused responsibility.** Avoid "god Hooks" that do everything.
3. **Choose a clear return shape:**
   - A single value: `const isOnline = useOnlineStatus();`
   - A tuple (like `useState`), for easy renaming: `const [value, setValue] = useLocalStorage("key", 0);`
   - An object, when there are many fields: `const { data, error, isLoading, refetch } = useApi(url);`
4. **Return stable functions** (with `useCallback`, or rely on the React Compiler) so consumers can use them in dependency arrays.
5. **Accept options objects** for configuration, but be careful with object identity in dependencies.
6. **Encapsulate cleanup** so consumers can't forget it.
7. **Type it** with TypeScript generics when it handles generic data.

#### What not to make into a custom Hook

- Functions that don't call Hooks. Make them regular functions (`formatDate`), not `useFormatDate`.
- "Lifecycle wrappers" like `useMount(fn)` or `useUpdateEffect`. The React docs discourage these because they hide dependencies and fight the synchronization model. Prefer concrete, high-level Hooks (`useChatRoom`, `useData`).

#### Custom Hooks re-run on every render

A custom Hook is called on **every render** of the component that uses it, and receives the latest props and state:

```tsx
function ChatRoom({ roomId }: { roomId: string }) {
  const [serverUrl, setServerUrl] = useState("https://localhost:1234");
  useChatRoom({ roomId, serverUrl }); // when roomId changes, the effect inside re-syncs
}
```

### How It Works Behind the Scenes

1. A custom Hook is just a function that calls other Hooks. React doesn't treat it specially.
2. The Hooks it calls are stored on the **calling component's** fiber, in order, as if they were written inline.
3. Each component that uses the custom Hook gets its own independent state. Custom Hooks share **logic**, not state.
4. The `use` prefix lets linters and the React Compiler apply the Rules of Hooks to it.

### Code Example

A reusable, typed `useLocalStorage` Hook, plus a `useDebouncedValue` Hook combined in a search component:

```tsx
// useLocalStorage.ts
import { useCallback, useEffect, useState } from "react";

export function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    try {
      const stored = window.localStorage.getItem(key);
      return stored !== null ? (JSON.parse(stored) as T) : initialValue;
    } catch {
      return initialValue; // corrupted JSON or storage unavailable
    }
  });

  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch {
      // quota exceeded or private mode: ignore
    }
  }, [key, value]);

  const remove = useCallback(() => {
    window.localStorage.removeItem(key);
    setValue(initialValue);
    // initialValue is assumed to be stable or primitive
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [key]);

  return [value, setValue, remove] as const;
}
```

```tsx
// useDebouncedValue.ts
import { useEffect, useState } from "react";

export function useDebouncedValue<T>(value: T, delayMs = 300): T {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const timeoutId = setTimeout(() => setDebounced(value), delayMs);
    return () => clearTimeout(timeoutId); // cancel if value changes before the delay
  }, [value, delayMs]);

  return debounced;
}
```

```tsx
// ProductSearch.tsx
import { useLocalStorage } from "./useLocalStorage";
import { useDebouncedValue } from "./useDebouncedValue";

export function ProductSearch() {
  const [query, setQuery, clearQuery] = useLocalStorage("product-search", "");
  const debouncedQuery = useDebouncedValue(query, 400);

  return (
    <div>
      <input value={query} onChange={(event) => setQuery(event.target.value)} aria-label="Search products" />
      <button onClick={clearQuery}>Clear</button>
      <p>Searching for: {debouncedQuery || "(nothing)"}</p>
      {/* <Results query={debouncedQuery} /> would fetch only after typing pauses */}
    </div>
  );
}
```

### Code Explanation

- **`useLocalStorage<T>`**:
  - Lazily reads and parses the stored value **once** (with error handling for bad JSON).
  - Syncs to `localStorage` in an effect whenever `key` or `value` changes (an external system).
  - Returns a **tuple** `[value, setValue, remove]` with `as const`, so TypeScript knows the exact types and consumers can rename freely.
  - The documented lint suppression is a conscious trade-off: `initialValue` is assumed to be a primitive or stable value. In a stricter version, you would store it in a ref.
- **`useDebouncedValue<T>`**:
  - Each time `value` changes, it starts a timer. The cleanup cancels the previous timer, so only the value from the **last** change (after a pause) is applied.
- **`ProductSearch`** composes both Hooks: the query persists across reloads, and expensive work (like fetching) can use the debounced value.
- Two `ProductSearch` components on the same page would each have **their own state**. They only share the storage key, not React state.

### Visual Diagram

```mermaid
flowchart TD
    subgraph Components
        A["ProductSearch A"]
        B["ProductSearch B"]
    end
    subgraph HookLogic["Custom Hook logic (shared code)"]
        L["useLocalStorage<br/>useState + useEffect"]
        D["useDebouncedValue<br/>useState + useEffect"]
    end
    A -->|"calls"| L
    A -->|"calls"| D
    B -->|"calls"| L
    B -->|"calls"| D
    A --- SA["A's own state:<br/>query, debounced, timer"]
    B --- SB["B's own state:<br/>query, debounced, timer"]
```

**Explanation:** both components run the same Hook **code**, but each call creates **separate** state and effects attached to that component's fiber. Custom Hooks are a way to share **behavior**. If you need A and B to share the same **data**, lift the state up, use Context or use a store.

### Real-World Example

Common custom Hooks in production codebases:
- `useAuth()`: wraps auth context and adds convenience methods.
- `useMediaQuery("(min-width: 768px)")`: responsive logic.
- `useDebounce`, `useThrottle`: input handling.
- `usePermissions()`: checks roles from the current user.
- `useProducts(filters)`: wraps TanStack Query with app-specific query keys and defaults.
- `useOutsideClick(ref, onClose)`: closes dropdowns and modals.

Libraries expose their APIs as custom Hooks too: `useQuery`, `useSelector`, `useNavigate`, `useForm`.

### Best Practices

- Start with the component code, and extract a Hook when logic repeats or when it makes a component clearer.
- Give Hooks **concrete, purpose-driven names**.
- Return stable callbacks, and document what's reactive.
- Encapsulate cleanup and error handling.
- Test Hooks through components that use them, or with `renderHook` from React Testing Library.
- Keep Hooks pure during render. Side effects go into effects.

### Common Mistakes

- Expecting two components that call the same Hook to share state.
- Calling Hooks conditionally inside custom Hooks.
- Naming non-Hook functions `useX`, or naming Hooks without `use`.
- Generic "lifecycle" Hooks (`useMount`) that hide dependencies.
- Returning new object or function references each render without memoization, which causes consumers' effects to re-run.

### Interview Tip

Highlight that custom Hooks **reuse logic, not state**, that they follow the Rules of Hooks, and that they replace **HOCs and render props** for most logic reuse. Show a small, well-designed Hook with cleanup and types, and explain its API design choices (tuple vs object, stable callbacks).

## Key Takeaways

- Custom Hooks are `use`-prefixed functions that call other Hooks.
- They share stateful logic. Each call has its own state.
- Design them around a clear purpose, with a clean return API and encapsulated cleanup.
- They replace HOCs and render props for most reuse scenarios.
- Avoid generic lifecycle wrapper Hooks.

## References

- [React – Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [React – Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [React Testing Library – renderHook](https://testing-library.com/docs/react-testing-library/api/#renderhook)
