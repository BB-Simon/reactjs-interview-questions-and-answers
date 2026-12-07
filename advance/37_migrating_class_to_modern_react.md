# Question 37: How Do You Migrate a Legacy React Codebase (Class Components, Old APIs) to Modern React 19?

**Level:** Advanced

**Category:** Migration / Modernization

**Difficulty:** Senior

## Question

You inherit a large React 16/17 codebase with class components, legacy lifecycles, HOCs, Redux without Toolkit, `ReactDOM.render`, PropTypes and string refs. How do you plan and execute a migration to React 19 and modern patterns, safely and incrementally?

## Answer

Migrate **incrementally**, in **ordered phases**, keeping the app shippable at all times:

**Phase 1 — Prepare**
- Add tests around critical flows (RTL integration + a few E2E) to catch regressions.
- Add **TypeScript** gradually (`allowJs`, convert files as you touch them).
- Enable **`<StrictMode>`** to surface unsafe patterns.
- Upgrade tooling: replace **Create React App (deprecated)** with **Vite** or a framework.

**Phase 2 — Upgrade React itself**
- Upgrade to **React 18.3** first: it adds **warnings for every API removed in React 19**.
- Fix warnings, then upgrade to **React 19**, using official **codemods** (`npx codemod@latest react/19/migration-recipe`) and the types codemod.

**React 19 removals/changes to handle:**

| Legacy | Modern replacement |
|---|---|
| `ReactDOM.render`, `ReactDOM.hydrate` (removed) | `createRoot`, `hydrateRoot` |
| `unmountComponentAtNode`, `findDOMNode` (removed) | `root.unmount()`, refs |
| `propTypes` / `defaultProps` on function components (removed / ignored) | TypeScript + default parameter values |
| String refs (removed) | `useRef` / callback refs / `createRef` in classes |
| Legacy Context (`contextTypes`, `getChildContext`) (removed) | `createContext` |
| `react-dom/test-utils` `act` | `act` from `react` |
| `react-test-renderer` (deprecated) | React Testing Library |
| `forwardRef` (no longer needed for function components) | `ref` as a prop |
| `UNSAFE_componentWillMount/ReceiveProps/Update` | Constructor/`componentDidMount`, `getDerivedStateFromProps`, `componentDidUpdate`, or Hooks |

**Phase 3 — Modernize patterns (opportunistically, by priority)**
- Convert class components to function components + Hooks **when you touch them** or when they cause bugs — not as a big-bang rewrite.
- Replace HOCs and render props with custom Hooks where it simplifies code.
- Move server data from Redux/thunks to **TanStack Query or RTK Query**; migrate Redux to **Redux Toolkit**.
- Replace effect-based data fetching with a data library or framework loaders.
- Introduce Actions/`useActionState` for forms where beneficial.
- Optionally enable the **React Compiler** once code follows the Rules of React.

**Keep in mind:** class components are **still supported** in React 19 (except removed legacy APIs). **Error boundaries still require classes** (or a library like `react-error-boundary`).

### Detailed Explanation

#### Lifecycle → Hook mapping

| Class | Function component |
|---|---|
| `constructor` state init | `useState(initial)` / lazy initializer |
| `componentDidMount` | `useEffect(() => {...}, [])` |
| `componentDidUpdate(prevProps)` reacting to prop changes | `useEffect(() => {...}, [prop])` — or derive during render |
| `componentWillUnmount` | Cleanup function returned from `useEffect` |
| `shouldComponentUpdate` / `PureComponent` | `memo` (or React Compiler) |
| `getDerivedStateFromProps` | Compute during render; `key` to reset; "adjust state during render" pattern |
| `getSnapshotBeforeUpdate` | No Hook equivalent; keep a class or use `useLayoutEffect` + refs |
| `componentDidCatch` / `getDerivedStateFromError` | No Hook equivalent; keep a class error boundary |
| `this.setState(updater, callback)` | `setState(updater)` + `useEffect` on the value, or do the work in the handler |
| Instance fields (`this.timer`) | `useRef` |

#### Don't translate lifecycles 1:1

Think in **synchronization**, not lifecycle events. A `componentDidMount` + `componentDidUpdate` + `componentWillUnmount` trio for a subscription becomes **one effect** with cleanup and dependencies. Logic split across lifecycle methods often becomes **one custom Hook**.

#### Prioritizing what to convert

1. Components with bugs related to lifecycles (missing cleanup, stale props).
2. Components you are changing for features anyway.
3. Shared HOCs that complicate typing (replace with Hooks).
4. Leave stable, rarely touched class components alone until needed.

#### Testing migration

- Replace Enzyme (no React 18/19 adapter) with React Testing Library.
- Write tests **before** converting a component (characterization tests), then convert and keep them passing.

#### Data layer migration

- Classic Redux → **Redux Toolkit** (`configureStore`, `createSlice`) incrementally, slice by slice; RTK works with existing reducers.
- Server data in Redux → RTK Query or TanStack Query per endpoint.

### How It Works Behind the Scenes

1. React 18.3 is React 18 plus deprecation warnings for every API removed in React 19, which makes it a safe intermediate step.
2. Codemods parse your code into an AST, apply transformations (for example `ReactDOM.render` → `createRoot`, string refs → callback refs) and print the result.
3. Class and function components produce different fiber types, so both can coexist in the same tree during the migration.
4. Hooks map to fiber data differently from instance fields: state moves from `this.state` to Hook slots, and instance variables move to refs.

### Code Example

Converting a legacy class component with string refs, PropTypes, legacy lifecycles and a subscription:

```jsx
// BEFORE (legacy, JavaScript)
import React from "react";
import PropTypes from "prop-types";

class ChatRoom extends React.Component {
  static propTypes = { roomId: PropTypes.string.isRequired, serverUrl: PropTypes.string };
  static defaultProps = { serverUrl: "wss://chat.example.com" };

  state = { messages: [], draft: "" };

  componentDidMount() {
    this.connection = createConnection(this.props.serverUrl, this.props.roomId);
    this.connection.on("message", this.handleMessage);
    this.connection.connect();
  }

  UNSAFE_componentWillReceiveProps(nextProps) {
    if (nextProps.roomId !== this.props.roomId) {
      this.setState({ messages: [], draft: "" }); // reset on room change
    }
  }

  componentDidUpdate(prevProps) {
    if (prevProps.roomId !== this.props.roomId || prevProps.serverUrl !== this.props.serverUrl) {
      this.connection.disconnect();
      this.connection = createConnection(this.props.serverUrl, this.props.roomId);
      this.connection.on("message", this.handleMessage);
      this.connection.connect();
    }
  }

  componentWillUnmount() {
    this.connection.disconnect();
  }

  handleMessage = (msg) => {
    this.setState((s) => ({ messages: [...s.messages, msg] }));
  };

  send = () => {
    this.connection.send(this.state.draft);
    this.setState({ draft: "" });
    this.refs.input.focus(); // string ref (removed in React 19)
  };

  render() {
    return (
      <div>
        <ul>{this.state.messages.map((m) => <li key={m.id}>{m.text}</li>)}</ul>
        <input ref="input" value={this.state.draft} onChange={(e) => this.setState({ draft: e.target.value })} />
        <button onClick={this.send}>Send</button>
      </div>
    );
  }
}
```

```tsx
// AFTER (React 19, TypeScript, Hooks)
import { useEffect, useRef, useState } from "react";
import { createConnection, type Connection, type Message } from "./chat";

type ChatRoomProps = { roomId: string; serverUrl?: string };

// Custom Hook: one effect describes "stay connected to this room on this server"
function useChatConnection(serverUrl: string, roomId: string, onMessage: (msg: Message) => void) {
  const connectionRef = useRef<Connection | null>(null);
  const onMessageRef = useRef(onMessage);
  onMessageRef.current = onMessage; // or useEffectEvent (React 19.2)

  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.on("message", (msg) => onMessageRef.current(msg));
    connection.connect();
    connectionRef.current = connection;
    return () => {
      connection.disconnect();
      connectionRef.current = null;
    };
  }, [serverUrl, roomId]);

  return connectionRef;
}

function ChatRoomInner({ roomId, serverUrl = "wss://chat.example.com" }: ChatRoomProps) {
  const [messages, setMessages] = useState<Message[]>([]);
  const [draft, setDraft] = useState("");
  const inputRef = useRef<HTMLInputElement>(null);

  const connectionRef = useChatConnection(serverUrl, roomId, (msg) => setMessages((prev) => [...prev, msg]));

  function send() {
    connectionRef.current?.send(draft);
    setDraft("");
    inputRef.current?.focus();
  }

  return (
    <div>
      <ul>{messages.map((m) => <li key={m.id}>{m.text}</li>)}</ul>
      <input
        ref={inputRef}
        value={draft}
        onChange={(e) => setDraft(e.target.value)}
        aria-label={`Message #${roomId}`}
      />
      <button onClick={send}>Send</button>
    </div>
  );
}

// Reset all state on room change with a key — replaces UNSAFE_componentWillReceiveProps
export function ChatRoom(props: ChatRoomProps) {
  return <ChatRoomInner key={props.roomId} {...props} />;
}
```

```tsx
// Entry point: ReactDOM.render → createRoot
// BEFORE: ReactDOM.render(<App />, document.getElementById("root"));
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { App } from "./App";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

### Code Explanation

- **PropTypes/defaultProps → TypeScript + default parameters** (`serverUrl = "wss://..."`); `defaultProps` for function components is removed in React 19.
- **Three lifecycle methods** managing the connection become **one effect** in a custom Hook, with dependencies `[serverUrl, roomId]` and a cleanup — reconnection on prop changes comes for free, and Strict Mode verifies the cleanup.
- **`UNSAFE_componentWillReceiveProps`** resetting state becomes **`key={roomId}`** on an inner component, which resets all state when the room changes (no stale flash, no extra render).
- **String ref → `useRef`**; instance field `this.connection` → a ref returned by the Hook.
- **The message handler** is kept in a ref so the effect doesn't reconnect when the parent re-renders; in React 19.2, `useEffectEvent` expresses this more directly.
- **`ReactDOM.render` → `createRoot`**, wrapped in `StrictMode`.

### Visual Diagram

```mermaid
flowchart TD
    P1["Phase 1: Prepare<br/>tests, TypeScript, StrictMode, Vite"] --> P2["Phase 2: React 18.3<br/>fix deprecation warnings"]
    P2 --> P3["React 19 + codemods<br/>createRoot, refs, context, act"]
    P3 --> P4["Phase 3: Modernize incrementally"]
    P4 --> M1["Classes to Hooks when touched"]
    P4 --> M2["HOCs to custom Hooks"]
    P4 --> M3["Redux to RTK, server data to Query"]
    P4 --> M4["Forms to Actions where useful"]
    M1 --> RC["Optional: enable React Compiler"]
    M2 --> RC
    M3 --> RC
    M4 --> RC
    Keep["Keep: error boundary classes,<br/>stable untouched classes"] -.-> P4
```

**Explanation:** the migration starts by building safety nets and tooling, then upgrades React through 18.3 (to surface warnings) to 19 with codemods. Pattern modernization happens incrementally, prioritized by value and risk. Some classes (error boundaries, stable legacy code) remain. Once code follows modern rules, the React Compiler can be enabled.

### Real-World Example

An insurance company's 600-component React 16 app with Enzyme tests and CRA was migrated over two quarters: Vite replaced CRA (build time from 4 min to 40 s), Enzyme tests were replaced by RTL tests feature by feature, React was upgraded to 18.3 and then 19 with codemods (about 200 string refs and 40 `findDOMNode` calls fixed), and Redux was moved to RTK slice by slice. Class components were converted only when touched; after a year, 70% were Hooks-based, with no big-bang rewrite and no production incidents caused by the migration.

### Best Practices

- Migrate incrementally with tests as a safety net.
- Upgrade through React 18.3 to see deprecation warnings before 19.
- Use official codemods.
- Convert classes when touched; prioritize buggy or frequently changed components.
- Think in synchronization (effects) rather than translating lifecycles 1:1.
- Replace CRA and Enzyme early.

### Common Mistakes

- Big-bang rewrites that stall feature work.
- Translating lifecycles mechanically (multiple effects mimicking `componentDidUpdate` branches).
- Converting error boundaries to function components (not possible without a library).
- Skipping 18.3 and missing warnings.
- Leaving `useEffect` data fetching everywhere instead of introducing a data layer.

### Interview Tip

Present a **phased plan** with **risk management** (tests, StrictMode, 18.3 warnings, codemods), list **React 19 removals** precisely, show a **class → Hooks conversion** that uses modern idioms (`key` reset, custom Hook, cleanup), and mention what **stays** (error boundaries). This shows you can lead real migrations.

## Key Takeaways

- Migrate incrementally: prepare, upgrade React via 18.3, then modernize patterns.
- React 19 removes `ReactDOM.render`, string refs, legacy context, `findDOMNode` and function-component `propTypes`/`defaultProps`.
- Convert classes when touched; error boundaries still need classes.
- Think in synchronization and custom Hooks, not lifecycle-by-lifecycle translation.
- Modernize tooling (Vite, RTL) and the data layer (RTK, TanStack Query).

## References

- [React 19 Upgrade Guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)
- [React CHANGELOG (18.3 deprecation warnings)](https://github.com/facebook/react/blob/main/CHANGELOG.md)
- [React – Component (class components)](https://react.dev/reference/react/Component)
- [React – Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [React Blog – Sunsetting Create React App](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)
- [Redux – Migrating to Modern Redux](https://redux.js.org/usage/migrating-to-modern-redux)
