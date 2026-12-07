# Question 13: How Do Dependency Arrays Work, and Why Does `useEffect` Run Twice in Development?

**Level:** Intermediate

**Category:** Hooks / Effects

**Difficulty:** Intermediate

## Question

How does React compare dependency arrays? What should (and shouldn't) be a dependency, how do you avoid infinite loops and unnecessary effect runs, and why does `useEffect` run twice in development?

## Answer

A dependency array lists the **reactive values** an effect (or `useMemo`/`useCallback`) reads. **Reactive values** are props, state, context values and anything calculated from them inside the component body. After each render, React compares **each item** with its value from the previous render using **`Object.is`**. If **any** item changed, the effect cleans up and runs again.

- **Include every reactive value you read.** The `react-hooks/exhaustive-deps` lint rule enforces this. Leaving dependencies out causes stale data.
- **Don't include** values that aren't reactive: module constants, `setState` functions, `dispatch` and refs (`ref.current`) are stable or not tracked.
- **Objects and functions created during render are new on every render**, so they make effects re-run every time, and can cause **infinite loops** if the effect sets state. Fix this by moving them inside the effect, outside the component, or by depending on primitive values.

**Why effects run twice in development:** with `<StrictMode>`, React deliberately **mounts, unmounts and remounts** every component once in development, so every effect runs **setup → cleanup → setup**. This is a **stress test**: it exposes missing cleanup logic (duplicate subscriptions, connections or listeners). It **doesn't happen in production**. The right fix is to write proper cleanup, not to disable Strict Mode.

### Detailed Explanation

#### How the comparison works

```tsx
useEffect(() => { ... }, [a, b, c]);
```

After a render, React checks `Object.is(prevA, a) && Object.is(prevB, b) && Object.is(prevC, c)`. If any are `false`, the effect re-runs.

| Value | Stable across renders? |
|---|---|
| Primitives (`"abc"`, `42`, `true`) with the same value | ✅ Equal |
| `setState`, `dispatch`, `useRef` objects | ✅ Same identity always |
| Module-level constants and functions | ✅ Not reactive, don't list them |
| Objects, arrays and functions created in the component body | ❌ New every render |
| Values from `useMemo`/`useCallback` | ✅ Stable while their deps are stable |

#### Infinite loop example

```tsx
function Products({ category }: { category: string }) {
  const [products, setProducts] = useState<Product[]>([]);
  const filters = { category, inStock: true }; // ❌ new object every render

  useEffect(() => {
    fetchProducts(filters).then(setProducts); // sets state → re-render → new filters → effect again...
  }, [filters]);
}
```

Fix: depend on primitives and build the object **inside** the effect:

```tsx
useEffect(() => {
  const filters = { category, inStock: true };
  let ignore = false;
  fetchProducts(filters).then((data) => {
    if (!ignore) setProducts(data);
  });
  return () => {
    ignore = true;
  };
}, [category]);
```

#### Techniques to reduce dependencies (without lying)

1. **Move non-reactive objects and functions outside the component.**
2. **Move objects and functions used only by the effect inside it.**
3. **Use updater functions** (`setItems(prev => [...prev, x])`) instead of reading state.
4. **Read primitives** from objects outside the effect: `const { id } = options;` then depend on `id`.
5. **Use `useEffectEvent`** (React 19.2+) for logic that needs the latest values but shouldn't re-trigger the effect.
6. **Ask whether you need an effect at all.** Maybe the code belongs in an event handler or can be derived during render.

Never "fix" dependency warnings by suppressing the lint rule. That hides stale-closure bugs.

#### The three forms, again

```tsx
useEffect(fn);         // after every render
useEffect(fn, []);     // after mount only (setup once, cleanup on unmount)
useEffect(fn, [a, b]); // after mount and when a or b changes
```

`[]` is only correct when the effect truly uses **no** reactive values.

#### Strict Mode double execution in detail

In development, `<StrictMode>`:

1. **Renders components twice** (calls the function twice and discards one result) to detect impure rendering.
2. **Runs effects setup → cleanup → setup on mount** to detect missing cleanup.
3. **Re-runs ref callbacks** an extra time on mount (React 19) to detect missing ref cleanup.
4. Warns about deprecated APIs.

If your effect connects to a chat server without cleanup, you'll see **two connections**, which is exactly the bug that would happen in production when users navigate away and back.

Correct pattern:

```tsx
useEffect(() => {
  const connection = createConnection(roomId);
  connection.connect();
  return () => connection.disconnect(); // makes the double run harmless
}, [roomId]);
```

With cleanup, the development sequence is: connect → disconnect → connect. The end state is one connection, the same as in production.

**What about data fetching?** Two requests will be sent in development. Make the first one harmless with an abort or an `ignore` flag. Data libraries (TanStack Query) deduplicate requests automatically.

**What about things that must happen only once per app load** (like initializing analytics)? Put them **outside** components (module level, or guarded by a module variable), not in an effect.

### How It Works Behind the Scenes

1. React stores each effect's dependency array and compares it with the previous one item by item using `Object.is`.
2. No array → the effect runs after every commit. `[]` → only on mount (and cleanup on unmount). `[a, b]` → when `a` or `b` changes.
3. Objects and functions created during render are new every time, so they make effects re-run unless stabilized.
4. In development Strict Mode, React mounts, unmounts and remounts components once (setup → cleanup → setup) to expose missing cleanups.

### Code Example

```tsx
import { useEffect, useState } from "react";

type Options = { serverUrl: string; roomId: string };

function createConnection({ serverUrl, roomId }: Options) {
  return {
    connect: () => console.log(`✅ Connecting to ${roomId} at ${serverUrl}`),
    disconnect: () => console.log(`❌ Disconnected from ${roomId}`),
  };
}

const SERVER_URL = "https://chat.example.com"; // module constant: not a dependency

export function ChatRoom({ roomId }: { roomId: string }) {
  const [message, setMessage] = useState("");

  useEffect(() => {
    const connection = createConnection({ serverUrl: SERVER_URL, roomId }); // object created inside
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]); // the only reactive value used

  return (
    <>
      <h2>Welcome to {roomId}</h2>
      <input value={message} onChange={(event) => setMessage(event.target.value)} aria-label="Message" />
    </>
  );
}
```

### Code Explanation

- `SERVER_URL` is a **module constant**, so it isn't reactive and isn't a dependency.
- The `options` object is created **inside the effect**, so it doesn't create a new dependency on every render.
- `roomId` is the only reactive value, so `[roomId]` is complete and correct.
- Typing a message re-renders the component, but `roomId` is unchanged, so **the effect doesn't re-run** and the connection stays open.
- **Development console on mount (Strict Mode):**
  ```text
  ✅ Connecting to general at https://chat.example.com
  ❌ Disconnected from general
  ✅ Connecting to general at https://chat.example.com
  ```
- **When `roomId` changes to "travel":** `❌ Disconnected from general` → `✅ Connecting to travel ...`.

### Visual Diagram

```mermaid
flowchart TD
    subgraph Dev["Development mount with StrictMode"]
        D1["Mount: setup (connect)"] --> D2["Simulated unmount: cleanup (disconnect)"]
        D2 --> D3["Remount: setup (connect)"]
    end
    subgraph Prod["Production mount"]
        P1["Mount: setup (connect)"]
    end
    subgraph Update["Any later render"]
        U1{"Object.is on every dependency"} -->|"all equal"| U2["Skip effect"]
        U1 -->|"any changed"| U3["Cleanup old, then setup new"]
    end
    D3 --> Update
    P1 --> Update
```

**Explanation:** in development, Strict Mode adds an extra cleanup/setup cycle on mount to prove your cleanup works. After that, development and production behave the same: each render compares dependencies and only re-runs the effect (with cleanup first) when something changed.

### Real-World Example

A team reported "duplicate analytics events" and "two WebSocket connections" in development. Instead of removing `<StrictMode>`, they added cleanup (unsubscribe, close the socket) and moved the analytics initialization to module scope. That also fixed a real production bug, where navigating back and forth created duplicate socket listeners.

### Best Practices

- Treat the dependency list as **derived from your code**, not chosen by you.
- Keep `<StrictMode>` on, and make every effect resilient to setup → cleanup → setup.
- Depend on primitives. Create objects and functions inside the effect.
- Use `useEffectEvent` for non-reactive reads (React 19.2+).
- Use data libraries for fetching (they deduplicate and cache).

### Common Mistakes

- Using `[]` while reading props or state inside the effect, which leads to stale values.
- Putting objects or functions created during render into the dependency array, which re-runs the effect every render or causes infinite loops.
- Disabling the lint rule.
- Using a `useRef` flag ("didRun") to block the second Strict Mode run. That hides bugs instead of fixing cleanup.
- Thinking Strict Mode's double invocation happens in production.

### Interview Tip

Explain **`Object.is` comparison**, what counts as a **reactive value**, how **unstable references** cause re-runs or loops, and **why Strict Mode double-runs effects** (to verify cleanup). The expected answer to "how do I stop it running twice?" is: **"Don't. Implement cleanup so that running twice is harmless."**

## Key Takeaways

- Dependencies are compared with `Object.is`. Any change re-runs the effect after cleanup.
- Include every reactive value. Don't include stable setters, refs or module constants.
- Objects and functions created during render are new every time. Move them inside the effect or depend on primitives.
- Strict Mode runs setup → cleanup → setup in development to reveal missing cleanup.
- Fix the cleanup, not Strict Mode.

## References

- [React – useEffect](https://react.dev/reference/react/useEffect)
- [React – Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects)
- [React – Removing Effect Dependencies](https://react.dev/learn/removing-effect-dependencies)
- [React – Synchronizing with Effects: How to handle the Effect firing twice in development](https://react.dev/learn/synchronizing-with-effects#how-to-handle-the-effect-firing-twice-in-development)
- [React – StrictMode](https://react.dev/reference/react/StrictMode)
