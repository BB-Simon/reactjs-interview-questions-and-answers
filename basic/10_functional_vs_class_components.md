# Question 10: What Are the Differences Between Function and Class Components?

**Level:** Basic

**Category:** Components

**Difficulty:** Beginner

## Question

Compare function components and class components. What are the practical differences, and why did the React community move to function components?

## Answer

Both create React components, but they differ in **syntax, how they handle state and side effects, how they reuse logic and how they behave with closures**.

| Aspect | Function component | Class component |
|---|---|---|
| Syntax | A function that returns JSX | A class extending `Component` with `render()` |
| State | `useState`, `useReducer` (multiple independent values) | One `this.state` object, `this.setState` (merges) |
| Side effects | `useEffect` / `useLayoutEffect` | Lifecycle methods |
| `this` keyword | Not used | Required. Handlers must be bound. |
| Logic reuse | Custom Hooks | HOCs, render props (wrapper nesting) |
| Values in event handlers | Captured from **that** render (snapshot) | Read from mutable `this.props` / `this.state` (latest) |
| Error boundaries | ❌ Not possible yet | ✅ Supported |
| New features (Server Components, Actions, Compiler) | ✅ | ❌ |
| Status | Recommended | Legacy, still supported |

Function components became the standard because Hooks give them **all the capabilities of classes**, with **less code**, **better logic reuse**, **related logic kept together**, and **compatibility with modern React features**.

### Detailed Explanation

#### 1. Organization of side-effect logic

In classes, one feature is often split across several lifecycle methods, and one lifecycle method mixes several features:

```tsx
class ChatRoom extends Component<{ roomId: string }> {
  componentDidMount() {
    this.connect(this.props.roomId);       // feature A: chat connection
    document.title = this.props.roomId;    // feature B: page title
  }
  componentDidUpdate(prev: { roomId: string }) {
    if (prev.roomId !== this.props.roomId) {
      this.disconnect(prev.roomId);        // feature A again
      this.connect(this.props.roomId);
      document.title = this.props.roomId;  // feature B again
    }
  }
  componentWillUnmount() {
    this.disconnect(this.props.roomId);    // feature A again
  }
  // ...
}
```

With Hooks, each feature lives in its own effect:

```tsx
function ChatRoom({ roomId }: { roomId: string }) {
  useEffect(() => {
    const connection = connect(roomId);
    return () => connection.disconnect();
  }, [roomId]); // feature A: all in one place

  useEffect(() => {
    document.title = roomId;
  }, [roomId]); // feature B

  // ...
}
```

#### 2. Logic reuse

Classes reused logic with **Higher-Order Components** and **render props**, which nested components inside each other ("wrapper hell") and made data sources unclear:

```tsx
export default withRouter(withTheme(withAuth(Dashboard)));
```

Function components use **custom Hooks**, which are plain function calls:

```tsx
function Dashboard() {
  const user = useAuth();
  const theme = useTheme();
  const navigate = useNavigate();
  // ...
}
```

#### 3. The "snapshot" behavior (an important subtle difference)

Function components **capture** props and state from the render in which an event handler was created. Classes read `this.props` at the moment the code runs, which can be a **newer** value.

```tsx
// Function component
function ProfilePage({ user }: { user: string }) {
  const showMessage = () => alert("Followed " + user);
  const handleClick = () => setTimeout(showMessage, 3000);
  return <button onClick={handleClick}>Follow</button>;
}
```

If you click "Follow" on Ada's profile and then switch to Grace within 3 seconds, the function component alerts **"Followed Ada"**, which is correct. A class version using `this.props.user` inside the timeout would alert **"Followed Grace"**, because `this` is mutable and now points to the new props. This is a real bug that classes make easy to write.

The flip side is **stale closures**: if you *want* the latest value inside a long-lived callback, function components need refs or functional updates. This is covered in the intermediate section.

#### 4. Performance

There is no meaningful performance difference in rendering speed. Optimization tools differ:

- Classes: `PureComponent`, `shouldComponentUpdate`.
- Functions: `memo`, `useMemo`, `useCallback`, and the **React Compiler**, which memoizes function components automatically and does not optimize classes.

#### 5. Lifecycle mapping

| Class lifecycle | Function component equivalent |
|---|---|
| `constructor` (state init) | `useState(initialValue)` |
| `componentDidMount` | `useEffect(() => {...}, [])` |
| `componentDidUpdate` (for specific props) | `useEffect(() => {...}, [prop])` |
| `componentWillUnmount` | Cleanup function returned from `useEffect` |
| `shouldComponentUpdate` / `PureComponent` | `memo(Component)` |
| `getSnapshotBeforeUpdate` | No exact equivalent. `useLayoutEffect` covers most cases. |
| `componentDidCatch` | No Hook. Use a class error boundary or `react-error-boundary`. |

Note: `useEffect` is **not** a 1:1 lifecycle replacement. The modern mental model is "synchronize with an external system based on these dependencies," not "run code at mount time."

### How It Works Behind the Scenes

1. Classes keep data on a long-lived **instance** (`this`). Function components keep data in **Hooks** stored on the fiber.
2. In classes, `this.props` is mutable over time, so async callbacks can read **newer** props than the ones that were rendered.
3. Function components capture props and state per render in closures, so each render sees consistent values.
4. Both kinds become fibers. React treats them differently only in how it calls them (instantiate + `render()` vs call the function).

### Code Example

The same toggle in both styles:

```tsx
import { Component, useState } from "react";

// Class component
class ToggleClass extends Component<{ label: string }, { on: boolean }> {
  state = { on: false };

  toggle = () => this.setState((previous) => ({ on: !previous.on }));

  render() {
    return (
      <button aria-pressed={this.state.on} onClick={this.toggle}>
        {this.props.label}: {this.state.on ? "ON" : "OFF"}
      </button>
    );
  }
}

// Function component
function ToggleFunction({ label }: { label: string }) {
  const [on, setOn] = useState(false);
  return (
    <button aria-pressed={on} onClick={() => setOn((previous) => !previous)}>
      {label}: {on ? "ON" : "OFF"}
    </button>
  );
}

export { ToggleClass, ToggleFunction };
```

### Code Explanation

- Both render a button that toggles between ON and OFF and expose the state with `aria-pressed` for accessibility.
- The class needs `this.state`, `this.props`, `this.setState` and an arrow-function class field to keep `this` bound.
- The function version uses `useState` and an inline handler. There is no `this`, and there are fewer lines.
- Both use the **updater form** (`previous => ...`) because the new value depends on the old value.

### Visual Diagram

```mermaid
flowchart LR
    subgraph Class["Class component"]
        CS["this.state (one object)"] --> CR["render()"]
        CP["this.props (mutable, latest)"] --> CR
        CL["Lifecycle methods<br/>didMount / didUpdate / willUnmount"] --> CR
        CH["HOCs / render props<br/>for reuse"] --> CR
    end
    subgraph Function["Function component"]
        FS["useState / useReducer<br/>(many independent values)"] --> FR["Function body"]
        FP["props (snapshot per render)"] --> FR
        FE["useEffect per concern<br/>(setup + cleanup together)"] --> FR
        FH["Custom Hooks for reuse"] --> FR
    end
```

**Explanation:** class components group behavior by **lifecycle time** and use mutable `this`. Function components group behavior by **concern** (each effect or custom Hook handles one thing) and see an immutable **snapshot** of props and state in each render.

### Real-World Example

A team migrating a dashboard turns `withUser(withPermissions(withTheme(Dashboard)))` into one function component that calls `useUser()`, `usePermissions()` and `useTheme()`. The component tree in React DevTools shrinks from four levels to one. Data sources become explicit, and TypeScript types get simpler.

### Best Practices

- Use function components for all new code.
- Do not rewrite stable class components only for style. Migrate when you are changing them anyway, and add tests first.
- Keep at least one error boundary (class or `react-error-boundary`) at important boundaries in the tree.

### Common Mistakes

- Treating `useEffect(fn, [])` as an exact copy of `componentDidMount` and ignoring dependencies.
- Copying class patterns into Hooks, such as one giant state object updated with spread everywhere.
- Saying function components are "stateless." That was true before Hooks, not today.

### Interview Tip

Go beyond "classes use `this`." Mention **logic reuse (Hooks vs HOCs)**, **co-location of effect logic**, the **snapshot/closure behavior** and the fact that **modern features (Compiler, Server Components, Actions) only support function components**. Admit the remaining gap: error boundaries.

## Key Takeaways

- Function components plus Hooks can do everything classes can, except error boundaries.
- Hooks group logic by concern. Lifecycle methods group it by time.
- Custom Hooks replace HOCs and render props for reuse.
- Function components see a snapshot of props and state for each render.
- Classes are legacy but still supported.

## References

- [React – Component (Legacy API) and alternatives](https://react.dev/reference/react/Component#alternatives)
- [React – Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [React – Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [React – State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)
