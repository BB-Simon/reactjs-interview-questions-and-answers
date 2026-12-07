# Question 27: How Do You Design Advanced, Reusable Custom Hooks?

**Level:** Advanced

**Category:** Hooks / API Design

**Difficulty:** Senior

## Question

What makes a custom Hook well-designed at scale? Discuss API shape (return values, options objects), stable references, controlled/uncontrolled support, composing Hooks, subscribing to external stores with `useSyncExternalStore`, `useEffectEvent`, SSR safety, TypeScript generics and testing.

## Answer

A good custom Hook is a **small, composable, well-typed API** that hides implementation details while respecting React's rules. Key design principles:

1. **Name by purpose**, not mechanics: `useOnlineStatus`, `useDebouncedValue`, `useDisclosure`. A Hook must start with `use` **and** call other Hooks (otherwise it's just a function).
2. **Shape the API deliberately:**
   - **Tuple** (`[value, setValue]`) for 1–2 values that callers rename (like `useState`).
   - **Object** for richer results (`{ data, error, isLoading, refetch }`) — easy to extend without breaking callers.
   - **Options object** for configuration (`useX(key, { enabled, onSuccess })`).
3. **Return stable references** for functions and objects callers might put in dependency arrays or pass to memoized children (`useCallback`, `useMemo`, or the React Compiler).
4. **Support controlled and uncontrolled usage** for UI-state Hooks (`value`/`onChange` vs `defaultValue`).
5. **Use the right primitive:**
   - External mutable sources → **`useSyncExternalStore`** (tearing-safe, SSR-aware).
   - Non-reactive logic inside effects (latest callback without re-subscribing) → **`useEffectEvent`** (React 19.2).
   - Expensive one-time initialization → lazy `useState` initializer or a ref.
6. **Be SSR-safe:** no browser APIs during render; provide server snapshots.
7. **Clean up** everything the Hook starts.
8. **Type with generics** and inference so callers rarely write types.
9. **Compose** small Hooks into bigger ones rather than building monoliths.
10. **Test** Hooks through components or `renderHook`, with fake timers where needed.

Also know when **not** to write a Hook: if logic doesn't use Hooks, write a plain function; if a Hook only wraps `useEffect` to sync state, you may not need an effect at all.

### Detailed Explanation

#### Tuple vs object

```ts
const [isOpen, { open, close, toggle }] = useDisclosure();        // tuple + actions object
const { data, error, isPending } = useUser(id);                    // object
```

#### Stable callbacks and `useEffectEvent`

A Hook that accepts a callback (`onMessage`) shouldn't re-subscribe every render just because the parent passed a new inline function. `useEffectEvent` (React 19.2) creates a function that always sees the latest props/state but **isn't a reactive dependency**:

```tsx
function useChatConnection(roomId: string, onMessage: (msg: Message) => void) {
  const onMessageEvent = useEffectEvent(onMessage);
  useEffect(() => {
    const connection = connect(roomId);
    connection.on("message", (msg) => onMessageEvent(msg));
    return () => connection.disconnect();
  }, [roomId]); // reconnects only when roomId changes
}
```

Effect Events can only be called from inside effects, never during render or passed to other components.

#### External stores: `useSyncExternalStore`

```ts
function useMediaQuery(query: string) {
  const subscribe = useCallback(
    (onChange: () => void) => {
      const mql = window.matchMedia(query);
      mql.addEventListener("change", onChange);
      return () => mql.removeEventListener("change", onChange);
    },
    [query]
  );
  return useSyncExternalStore(subscribe, () => window.matchMedia(query).matches, () => false);
}
```

- `subscribe` must be stable (or defined outside the component), or React re-subscribes every render.
- `getSnapshot` must return the **same value** if nothing changed (return primitives or cached objects), or React loops.
- `getServerSnapshot` makes it SSR- and hydration-safe.

#### Controlled/uncontrolled state Hook

```ts
function useControllableState<T>({ value, defaultValue, onChange }: {
  value?: T; defaultValue: T; onChange?: (value: T) => void;
}) {
  const [internal, setInternal] = useState(defaultValue);
  const isControlled = value !== undefined;
  const current = isControlled ? value : internal;
  const setValue = useCallback((next: T) => {
    if (!isControlled) setInternal(next);
    onChange?.(next);
  }, [isControlled, onChange]);
  return [current, setValue] as const;
}
```

Design-system components (Tabs, Accordion, Select) build on this.

#### Generic Hooks

```ts
function useLocalStorage<T>(key: string, initialValue: T): readonly [T, (value: T) => void] { ... }
const [theme, setTheme] = useLocalStorage("theme", "light" as "light" | "dark"); // T inferred
```

#### Composition

```ts
function useProductSearch() {
  const [query, setQuery] = useUrlState("q", "");
  const debounced = useDebouncedValue(query, 250);
  const results = useQuery(productSearchOptions(debounced));
  return { query, setQuery, results, isStale: query !== debounced };
}
```

#### Anti-patterns

- Hooks that return **new objects/functions every render** used in dependency arrays.
- "God Hooks" returning dozens of values.
- Hooks that **hide effects that sync state** (`useEffect(() => setFullName(first + last))`); derive instead.
- Calling Hooks conditionally inside the custom Hook.
- Reading `window` during render (breaks SSR).

### How It Works Behind the Scenes

1. Every Hook a custom Hook calls is stored on the calling component's fiber, in order. Custom Hooks have no state of their own.
2. `useSyncExternalStore` subscribes once per `subscribe` identity, and calls `getSnapshot` on every render and store change, comparing results with `Object.is`.
3. During hydration, it uses `getServerSnapshot`, then re-renders with the client snapshot if they differ.
4. `useEffectEvent` returns a function that always calls the latest version of your callback, without being a reactive dependency of the effect.

### Code Example

A production-grade `useLocalStorage` Hook: typed, SSR-safe, synchronized across tabs and components, with stable setters:

```tsx
import { useCallback, useSyncExternalStore } from "react";

type Serializer<T> = { parse: (raw: string) => T; stringify: (value: T) => string };
const jsonSerializer = { parse: JSON.parse, stringify: JSON.stringify };

// One shared event channel so all hook instances in this tab stay in sync
const LOCAL_EVENT = "local-storage-change";

function subscribe(onChange: () => void) {
  window.addEventListener("storage", onChange);   // other tabs
  window.addEventListener(LOCAL_EVENT, onChange); // this tab
  return () => {
    window.removeEventListener("storage", onChange);
    window.removeEventListener(LOCAL_EVENT, onChange);
  };
}

export function useLocalStorage<T>(
  key: string,
  initialValue: T,
  serializer: Serializer<T> = jsonSerializer as Serializer<T>
) {
  // Snapshot = raw string (a primitive), so React can compare it cheaply and it stays stable
  const raw = useSyncExternalStore(
    subscribe,
    () => window.localStorage.getItem(key),
    () => null // server snapshot: no storage on the server
  );

  let value: T = initialValue;
  if (raw !== null) {
    try {
      value = serializer.parse(raw);
    } catch {
      value = initialValue; // corrupted or incompatible data
    }
  }

  const setValue = useCallback(
    (next: T | ((previous: T) => T)) => {
      const previousRaw = window.localStorage.getItem(key);
      let previous = initialValue;
      if (previousRaw !== null) {
        try { previous = serializer.parse(previousRaw); } catch { /* keep initial */ }
      }
      const resolved = typeof next === "function" ? (next as (p: T) => T)(previous) : next;
      try {
        window.localStorage.setItem(key, serializer.stringify(resolved));
      } catch (error) {
        console.warn(`useLocalStorage: could not save "${key}"`, error); // quota or privacy mode
      }
      window.dispatchEvent(new Event(LOCAL_EVENT));
    },
    // initialValue may be an inline literal; it's only used as a fallback, so we intentionally
    // depend on key and serializer only
    // eslint-disable-next-line react-hooks/exhaustive-deps
    [key, serializer]
  );

  const remove = useCallback(() => {
    window.localStorage.removeItem(key);
    window.dispatchEvent(new Event(LOCAL_EVENT));
  }, [key]);

  return [value, setValue, remove] as const;
}

// Usage
type Theme = "light" | "dark";

export function ThemeToggle() {
  const [theme, setTheme] = useLocalStorage<Theme>("theme", "light");
  return (
    <button onClick={() => setTheme((t) => (t === "light" ? "dark" : "light"))} aria-pressed={theme === "dark"}>
      Theme: {theme}
    </button>
  );
}
```

```tsx
// useLocalStorage.test.tsx
import { act, renderHook } from "@testing-library/react";
import { beforeEach, expect, it } from "vitest";
import { useLocalStorage } from "./useLocalStorage";

beforeEach(() => localStorage.clear());

it("returns the initial value and persists updates", () => {
  const { result } = renderHook(() => useLocalStorage("count", 0));
  expect(result.current[0]).toBe(0);

  act(() => result.current[1]((n) => n + 1));

  expect(result.current[0]).toBe(1);
  expect(localStorage.getItem("count")).toBe("1");
});

it("keeps two hook instances in sync", () => {
  const a = renderHook(() => useLocalStorage("name", "Ada"));
  const b = renderHook(() => useLocalStorage("name", "Ada"));

  act(() => a.result.current[1]("Grace"));

  expect(b.result.current[0]).toBe("Grace");
});
```

### Code Explanation

- **`useSyncExternalStore`** treats `localStorage` as an external store: the snapshot is the **raw string** (a primitive, so stable between reads), the server snapshot is `null` (SSR and hydration render `initialValue`, avoiding mismatches).
- **`subscribe`** is defined at module level, so it's stable and React never re-subscribes unnecessarily. It listens to the `storage` event (other tabs) and a custom event (same tab), so **every component** using the same key updates together.
- **Parsing errors** and **storage exceptions** (quota exceeded, private mode) are handled gracefully.
- **`setValue`** supports functional updates (like `useState`) and is **stable** across renders (memoized on `key` and `serializer`).
- **The return shape** is a readonly tuple `[value, setValue, remove]`, familiar to `useState` users.
- **Generics** infer `T` from `initialValue` or an explicit type argument.
- **Tests** use `renderHook` and `act` to verify persistence and cross-instance synchronization.

### Visual Diagram

```mermaid
flowchart TD
    C1["Component A<br/>useLocalStorage(theme)"] --> USES["useSyncExternalStore"]
    C2["Component B<br/>useLocalStorage(theme)"] --> USES
    USES -->|"getSnapshot"| LS[("localStorage")]
    USES -->|"getServerSnapshot = null"| SSR["SSR and hydration render initialValue"]
    C1 -->|"setValue"| Write["write localStorage<br/>dispatch local event"]
    Write --> Sub["subscribe listeners"]
    OtherTab["Other tab writes"] -->|"storage event"| Sub
    Sub -->|"snapshot changed"| C1
    Sub -->|"snapshot changed"| C2
```

**Explanation:** all instances of the Hook read the same external store through `useSyncExternalStore`. Writes go to storage and trigger a notification; changes from other tabs arrive through the `storage` event. React compares snapshots and re-renders only the components whose value changed. During SSR and hydration, the server snapshot keeps markup consistent.

### Real-World Example

A design-system team shipped `useDisclosure`, `useControllableState`, `useMediaQuery`, `useLocalStorage` and `useEventListener` as a shared Hooks package. Before that, every team had its own version, half of them broke SSR (reading `window` during render) and several leaked listeners. Centralized, tested Hooks with `useSyncExternalStore` and proper cleanup eliminated a whole class of bugs across 30 apps.

### Best Practices

- Name Hooks by purpose; keep them small and composable.
- Choose tuple vs object returns intentionally; use options objects for configuration.
- Return stable functions and memoized objects.
- Use `useSyncExternalStore` for external sources and `useEffectEvent` for non-reactive effect logic.
- Make Hooks SSR-safe and clean up resources.
- Type with generics; test with `renderHook` or through components.

### Common Mistakes

- Unstable returned functions causing effect loops in consumers.
- `getSnapshot` returning a new object each call (infinite re-render).
- Re-subscribing on every render because `subscribe` isn't stable.
- Reading browser APIs during render.
- Wrapping plain functions in Hooks unnecessarily.

### Interview Tip

Talk about **API design** (shape, naming, stability), the right **primitives** (`useSyncExternalStore`, `useEffectEvent`, lazy init), **SSR safety**, **TypeScript generics** and **testing**. Building a robust Hook live (like `useLocalStorage` or `useMediaQuery`) is a common senior exercise.

## Key Takeaways

- Custom Hooks are APIs: design their names, shapes and stability carefully.
- Use `useSyncExternalStore` for external stores and `useEffectEvent` for non-reactive callbacks in effects.
- Support controlled and uncontrolled modes for UI-state Hooks.
- Make Hooks SSR-safe, cleaned up, typed and tested.
- Compose small Hooks; avoid "god Hooks" and effect-based state syncing.

## References

- [React – Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [React – useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore)
- [React – useEffectEvent](https://react.dev/reference/react/useEffectEvent)
- [React – Separating Events from Effects](https://react.dev/learn/separating-events-from-effects)
- [React Testing Library – renderHook](https://testing-library.com/docs/react-testing-library/api#renderhook)
