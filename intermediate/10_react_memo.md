# Question 10: What Is `React.memo`?

**Level:** Intermediate

**Category:** Performance

**Difficulty:** Intermediate

## Question

What does `React.memo` do, how does it compare props, and what are its limitations? How is it different from `useMemo`?

## Answer

`memo` is a **higher-order function** that wraps a component and lets React **skip re-rendering it when its props are unchanged**:

```tsx
import { memo } from "react";

const UserCard = memo(function UserCard({ user }: { user: User }) {
  return <div>{user.name}</div>;
});
```

When the parent re-renders, React compares the **new props with the previous props** using a **shallow comparison**: `Object.is` for each prop. If every prop is equal, React reuses the previous result and doesn't call the component.

Limitations:
- A memoized component **still re-renders** when **its own state** changes or a **context it uses** changes.
- The comparison is **shallow**. New objects, arrays or functions (even with identical contents) count as changed, so you often need `useMemo`/`useCallback` or stable values for `memo` to work.
- It is a **performance hint**, not a guarantee. React may still re-render in some cases.

**`memo` vs `useMemo`:** `memo` wraps a **component** to skip re-renders based on props. `useMemo` is a **Hook** that caches a **value** inside a component.

### Detailed Explanation

#### Shallow comparison

```tsx
Object.is(1, 1)                      // true
Object.is("a", "a")                  // true
Object.is({ a: 1 }, { a: 1 })        // false: different objects
Object.is(fn, fn)                    // true only if it is the same function reference
```

So:

```tsx
<UserCard user={user} />                    // ✅ can skip if `user` is the same object
<UserCard user={{ ...user }} />             // ❌ a new object every time: never skips
<UserCard style={{ margin: 8 }} />          // ❌ a new object every render
<UserCard onClick={() => select(user.id)} />// ❌ a new function every render
<UserCard>{<Icon />}</UserCard>             // ❌ children are a new element each render
```

The last one surprises many developers. JSX `children` creates a new element object on every render, so passing children to a memoized component usually defeats `memo`.

#### Custom comparison function

```tsx
const Chart = memo(
  function Chart({ data, title }: ChartProps) { /* ... */ },
  (previousProps, nextProps) =>
    previousProps.title === nextProps.title &&
    previousProps.data.length === nextProps.data.length &&
    previousProps.data.every((point, i) => point.value === nextProps.data[i].value)
);
```

- Return `true` if the props are **equal** (skip render). This is the opposite of class `shouldComponentUpdate`.
- Be careful: a wrong comparison causes **stale UI** (for example, ignoring a callback prop that captured new values).
- Deep comparisons can be **slower** than re-rendering. Use them rarely.

#### When `memo` helps

- The component renders **often with the same props** (for example, rows in a list when one unrelated parent value changes).
- Rendering it is **noticeably expensive** (large subtrees, heavy computations, charts).
- You can keep its props **stable** (primitive values, memoized objects and callbacks).

#### When `memo` doesn't help

- Props change on almost every render anyway.
- The component is cheap to render.
- It receives `children` or inline objects and functions that you can't stabilize.
- The re-render is caused by its own state or by context.

#### Alternatives that are often better

1. **Move state down** so the parent doesn't re-render.
2. **Pass content as `children`** from a higher component.
3. **Enable the React Compiler**, which memoizes JSX and values automatically. Wrapping components in `memo` becomes mostly unnecessary.

### How It Works Behind the Scenes

1. `memo(Component)` creates a special fiber type (`MemoComponent`/`SimpleMemoComponent`).
2. When the parent re-renders, React compares the old and new props shallowly (`Object.is` per prop), or with your custom `arePropsEqual`.
3. If equal and there's no pending state or context update for the component, React skips calling it and reuses the previous child fibers.
4. State changes inside the component and context changes still re-render it: `memo` only guards against parent-driven re-renders.

### Code Example

A chat window where typing shouldn't re-render the message list:

```tsx
import { memo, useCallback, useState } from "react";

type Message = { id: string; author: string; text: string };

const MessageList = memo(function MessageList({
  messages,
  onDelete,
}: {
  messages: Message[];
  onDelete: (id: string) => void;
}) {
  console.log("MessageList render");
  return (
    <ul>
      {messages.map((message) => (
        <li key={message.id}>
          <b>{message.author}:</b> {message.text}{" "}
          <button onClick={() => onDelete(message.id)} aria-label="Delete message">×</button>
        </li>
      ))}
    </ul>
  );
});

export function ChatWindow() {
  const [messages, setMessages] = useState<Message[]>([
    { id: "1", author: "Ada", text: "Hi!" },
    { id: "2", author: "Grace", text: "Hello!" },
  ]);
  const [draft, setDraft] = useState("");

  const handleDelete = useCallback((id: string) => {
    setMessages((previous) => previous.filter((message) => message.id !== id));
  }, []);

  function send() {
    if (!draft.trim()) return;
    setMessages((previous) => [...previous, { id: crypto.randomUUID(), author: "Me", text: draft }]);
    setDraft("");
  }

  return (
    <div>
      <MessageList messages={messages} onDelete={handleDelete} />
      <input value={draft} onChange={(event) => setDraft(event.target.value)} aria-label="Message" />
      <button onClick={send}>Send</button>
    </div>
  );
}
```

### Code Explanation

- **Typing** updates `draft`, which re-renders `ChatWindow`. `MessageList` receives the **same `messages` array** (not changed) and the **same `handleDelete`** (memoized with `[]`), so `memo` skips it. There is no log on each keystroke.
- **Sending** creates a new `messages` array, so `MessageList` re-renders. That is correct.
- **Deleting** uses an updater function, so `handleDelete` doesn't depend on `messages` and stays stable.
- An alternative design avoids `memo` entirely: move the `draft` state into a separate `<Composer onSend={...}>` component, so typing never re-renders `ChatWindow` at all.

### Visual Diagram

```mermaid
flowchart TD
    PR["Parent re-renders"] --> W{"Child wrapped in memo?"}
    W -->|"No"| RR["Child re-renders"]
    W -->|"Yes"| CMP["Compare each prop with Object.is<br/>(or custom arePropsEqual)"]
    CMP -->|"Any prop changed"| RR
    CMP -->|"All props equal"| SK["Skip: reuse previous output"]
    SS["Child's own state changes"] --> RR
    CX["Context the child reads changes"] --> RR
```

**Explanation:** `memo` adds a check only for re-renders **caused by the parent**. If all props are shallowly equal, React reuses the previous output. State changes inside the child, and changes to context it reads, always re-render it, regardless of `memo`.

### Real-World Example

- **Large lists or tables** where each row is memoized, so updating one row's selection doesn't re-render every row (combined with stable callbacks and per-row props like `isSelected`).
- **Charts** that are expensive to render and receive memoized data.
- **Sidebars and headers** that receive stable props while the main content updates frequently.

### Best Practices

- Profile first. Use `memo` for measurably expensive components that re-render with the same props.
- Pass primitive props where possible (`isSelected={id === selectedId}` instead of the whole selection object).
- Stabilize object and function props with `useMemo`/`useCallback`, or define them outside the component.
- Avoid deep custom comparisons.
- Consider the React Compiler instead of manual `memo`.

### Common Mistakes

- Using `memo` but passing inline objects, arrays, functions or `children`.
- Expecting `memo` to prevent context-triggered or state-triggered renders.
- Writing a custom comparison that ignores function props, so the component keeps calling stale callbacks.
- Mixing up `memo` (components) and `useMemo` (values).

### Interview Tip

Explain the **shallow prop comparison**, that `memo` only stops **parent-caused** re-renders, and why **referential stability** of props is needed. Mention that **`children` breaks memo**, show alternatives (state colocation, composition) and mention the React Compiler.

## Key Takeaways

- `memo` skips re-rendering a component when its props are shallowly equal.
- New object, array, function or JSX props break memoization.
- It doesn't prevent re-renders from the component's own state or context.
- Use it for expensive components with stable props, after measuring.
- `memo` is for components. `useMemo` is for values.

## References

- [React – memo](https://react.dev/reference/react/memo)
- [React – useMemo](https://react.dev/reference/react/useMemo)
- [React – useCallback](https://react.dev/reference/react/useCallback)
- [React – React Compiler](https://react.dev/learn/react-compiler)
