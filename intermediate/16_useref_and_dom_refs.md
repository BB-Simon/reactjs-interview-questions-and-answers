# Question 16: How Do `useRef` and Refs Work in React?

**Level:** Intermediate

**Category:** Hooks / Refs

**Difficulty:** Intermediate

## Question

What is `useRef`, how is it different from state, and how do you use refs to access DOM elements, including passing refs to child components (`ref` as a prop in React 19, `forwardRef` before) and exposing custom handles with `useImperativeHandle`?

## Answer

`useRef(initialValue)` returns a **mutable object** `{ current: initialValue }` that **persists across renders** and **does not trigger a re-render when changed**.

It has two main uses:

1. **Accessing DOM nodes:** pass the ref to an element (`<input ref={inputRef} />`), and React sets `inputRef.current` to the DOM node after commit. This is useful for focus, scrolling, measuring and integrating non-React libraries.
2. **Storing mutable values that don't affect rendering:** timer IDs, the latest callback, previous values or instance-like data.

| | `useState` | `useRef` |
|---|---|---|
| Triggers re-render on change | ✅ Yes | ❌ No |
| Value during render | Snapshot (immutable) | Mutable `.current` |
| Use for | Data displayed in the UI | Data not displayed (IDs, DOM nodes, latest values) |
| Read or write during render | Read: ✅ | ❌ Avoid (except lazy initialization) |

**Passing refs to your own components:**
- **React 19+:** `ref` is a **regular prop** for function components. Accept it and pass it to an element.
- **React 18 and earlier:** wrap the component in **`forwardRef`**. `forwardRef` still works in React 19, but is expected to be deprecated in a future version.

**`useImperativeHandle`** lets a component expose a **limited custom API** through its ref (for example only `focus()` and `clear()`) instead of the whole DOM node.

### Detailed Explanation

#### Refs as "escape hatches"

React manages the DOM declaratively. Refs let you step outside that model when you need imperative access:
- `inputRef.current.focus()`
- `videoRef.current.play()`
- `listRef.current.scrollTop = 0`
- `chart = new Chart(canvasRef.current, config)`

Use them **only** for things React doesn't express declaratively. Don't use refs to change content or styles that React controls.

#### When `.current` is set

- During **render**, `ref.current` for DOM refs is not yet set on the first render (`null`), or still points to the old node.
- React sets refs during the **commit phase**, before layout effects run.
- So read DOM refs in **effects or event handlers**, never during render.

#### Refs for mutable values

```tsx
function Stopwatch() {
  const [elapsed, setElapsed] = useState(0);
  const intervalRef = useRef<number | null>(null);

  function start() {
    if (intervalRef.current !== null) return;
    const startTime = Date.now() - elapsed;
    intervalRef.current = window.setInterval(() => setElapsed(Date.now() - startTime), 10);
  }

  function stop() {
    if (intervalRef.current !== null) window.clearInterval(intervalRef.current);
    intervalRef.current = null;
  }

  useEffect(() => stop, []); // cleanup on unmount
  // ...
}
```

The interval ID doesn't affect the UI, so storing it in state would cause pointless re-renders.

#### Don't read or write `ref.current` during render

```tsx
function Bad() {
  const count = useRef(0);
  count.current++;                 // ❌ render may run multiple times
  return <p>{count.current}</p>;   // ❌ the UI won't update when the ref changes
}
```

Exception: lazy initialization is fine:

```tsx
const playerRef = useRef<VideoPlayer | null>(null);
if (playerRef.current === null) {
  playerRef.current = new VideoPlayer(); // created only once
}
```

#### Ref callbacks (and cleanup in React 19)

Instead of a ref object, you can pass a **function**, which is useful for lists or for setting something up when the node appears:

```tsx
<li
  ref={(node) => {
    if (!node) return;
    itemsMap.set(item.id, node);
    return () => itemsMap.delete(item.id); // React 19: cleanup function
  }}
/>
```

#### Passing a ref to a child component

```tsx
// React 19+: ref is a normal prop
function TextInput({ ref, ...props }: React.ComponentProps<"input">) {
  return <input ref={ref} {...props} />;
}

// React 18 style (still supported)
const TextInputLegacy = forwardRef<HTMLInputElement, React.ComponentProps<"input">>(
  function TextInputLegacy(props, ref) {
    return <input ref={ref} {...props} />;
  }
);
```

#### `useImperativeHandle`

Exposes only the methods you choose:

```tsx
type VideoHandle = { play: () => void; pause: () => void };

function VideoPlayer({ src, ref }: { src: string; ref?: React.Ref<VideoHandle> }) {
  const videoRef = useRef<HTMLVideoElement>(null);

  useImperativeHandle(ref, () => ({
    play: () => videoRef.current?.play(),
    pause: () => videoRef.current?.pause(),
  }), []);

  return <video ref={videoRef} src={src} />;
}
```

The parent can call `play()` and `pause()`, but can't change the video element's styles or attributes directly. That is good encapsulation.

### How It Works Behind the Scenes

1. `useRef(initial)` stores a plain mutable object `{ current }` in its Hook slot. The same object is returned on every render.
2. Changing `ref.current` doesn't schedule a render, because React doesn't track it.
3. For DOM refs, React sets `ref.current` to the DOM node during the commit's layout phase and resets it to `null` on removal.
4. Callback refs (`ref={node => ...}`) are called with the node on attach. In React 19 they can return a cleanup function.

### Code Example

A search field that the parent can focus and clear, plus auto-scroll in a message list:

```tsx
import { useEffect, useImperativeHandle, useRef, useState, type Ref } from "react";

export type SearchFieldHandle = { focus: () => void; clear: () => void };

type SearchFieldProps = {
  onSearch: (query: string) => void;
  ref?: Ref<SearchFieldHandle>;
};

export function SearchField({ onSearch, ref }: SearchFieldProps) {
  const inputRef = useRef<HTMLInputElement>(null);
  const [value, setValue] = useState("");

  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current?.focus(),
    clear: () => {
      setValue("");
      inputRef.current?.focus();
    },
  }), []);

  return (
    <input
      ref={inputRef}
      value={value}
      onChange={(event) => {
        setValue(event.target.value);
        onSearch(event.target.value);
      }}
      aria-label="Search"
    />
  );
}

export function MessagesPage({ messages }: { messages: string[] }) {
  const searchRef = useRef<SearchFieldHandle>(null);
  const listEndRef = useRef<HTMLDivElement>(null);

  // Scroll to the newest message after each commit where messages changed
  useEffect(() => {
    listEndRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages.length]);

  // Keyboard shortcut: "/" focuses the search field
  useEffect(() => {
    function onKeyDown(event: KeyboardEvent) {
      if (event.key === "/" && document.activeElement?.tagName !== "INPUT") {
        event.preventDefault();
        searchRef.current?.focus();
      }
    }
    window.addEventListener("keydown", onKeyDown);
    return () => window.removeEventListener("keydown", onKeyDown);
  }, []);

  return (
    <div>
      <SearchField ref={searchRef} onSearch={(q) => console.log("search", q)} />
      <button onClick={() => searchRef.current?.clear()}>Clear search</button>
      <ul>
        {messages.map((message, index) => (
          <li key={index}>{message}</li>
        ))}
      </ul>
      <div ref={listEndRef} />
    </div>
  );
}
```

### Code Explanation

- **`SearchField`** receives `ref` as a normal prop (React 19). With `useImperativeHandle`, the parent's `searchRef.current` becomes `{ focus, clear }`, not the raw `<input>`.
- **`clear()`** updates internal state and focuses the input. The parent can trigger behavior without knowing the implementation.
- **`listEndRef`** points to an empty `<div>` at the end of the list. After a commit with new messages, the effect scrolls it into view. The DOM node is available because effects run after the commit.
- **The keyboard shortcut** uses `searchRef` inside a window listener. Refs always hold the latest handle, so there is no stale closure problem.
- The messages list uses index keys only because it is append-only in this demo. Use real ids in production.

### Visual Diagram

```mermaid
sequenceDiagram
    participant P as MessagesPage
    participant R as React
    participant S as SearchField
    participant DOM as DOM

    P->>R: render (searchRef.current = null)
    R->>S: render SearchField with ref prop
    R->>DOM: commit: create input element
    R->>S: set inputRef.current = input node
    R->>P: useImperativeHandle sets searchRef.current = focus, clear
    Note over P: later, user presses "/"
    P->>S: searchRef.current.focus()
    S->>DOM: inputRef.current.focus()
```

**Explanation:** during render, refs are not populated yet. In the commit phase, React attaches DOM nodes to ref objects, and `useImperativeHandle` assigns the custom handle to the parent's ref. Afterwards, event handlers and effects can safely call methods on `ref.current`.

### Real-World Example

- **Forms:** focusing the first invalid field after a failed submit.
- **Modals:** moving focus into the dialog on open and restoring it on close (accessibility).
- **Media players:** play and pause controls.
- **Third-party libraries:** maps (Leaflet, Mapbox), charts (Chart.js, D3) and rich-text editors that need a DOM container.
- **Design systems:** `Input`, `Button` and `Select` components accept `ref` so form libraries (React Hook Form) can register them.

### Best Practices

- Use refs for imperative needs (focus, scroll, measure, media, third-party integration) only.
- Read and write `ref.current` in effects and event handlers, not during render.
- Expose minimal APIs with `useImperativeHandle`.
- Accept `ref` as a prop in React 19 components. Use `forwardRef` only for React 18 compatibility.
- Clean up resources created with refs (intervals, library instances).

### Common Mistakes

- Using refs to store data that should update the UI (the UI won't re-render).
- Reading DOM refs during render, where they are `null` on the first render.
- Overusing `useImperativeHandle` to build imperative APIs where props would do.
- Directly changing DOM content that React manages (React may overwrite it, or crash during reconciliation).
- In React 18, forgetting `forwardRef` and getting a warning that function components can't receive refs.

### Interview Tip

Contrast **refs vs state** (mutable and no re-render vs snapshot and re-render), explain **when refs are attached** (commit phase), and show both uses (DOM access and mutable values). Mentioning **React 19's `ref` as a prop**, **ref cleanup functions** and `useImperativeHandle` shows up-to-date knowledge.

## Key Takeaways

- `useRef` gives a persistent mutable `{ current }` object that doesn't trigger re-renders.
- Use it for DOM access and for values not shown in the UI.
- Refs are set during commit, so use them in effects and handlers.
- React 19: `ref` is a regular prop for function components. `forwardRef` is the legacy way.
- `useImperativeHandle` exposes a limited, custom API through a ref.

## References

- [React – useRef](https://react.dev/reference/react/useRef)
- [React – Referencing Values with Refs](https://react.dev/learn/referencing-values-with-refs)
- [React – Manipulating the DOM with Refs](https://react.dev/learn/manipulating-the-dom-with-refs)
- [React – useImperativeHandle](https://react.dev/reference/react/useImperativeHandle)
- [React – forwardRef](https://react.dev/reference/react/forwardRef)
- [React Blog – React 19: ref as a prop](https://react.dev/blog/2024/12/05/react-19#ref-as-a-prop)
