# Question 09: What Are Class Components?

**Level:** Basic

**Category:** Components / Legacy APIs

**Difficulty:** Beginner

## Question

What is a class component in React? How do state, props, `this` and lifecycle methods work in class components, and are they still used today?

## Answer

A **class component** is an ES6 class that extends `React.Component` (or `React.PureComponent`) and defines a **`render()` method** that returns JSX. Class components were the main way to create stateful components before **Hooks** were introduced in React 16.8.

- Props are available on **`this.props`**.
- State is a single object on **`this.state`**, updated with **`this.setState()`**.
- Side effects use **lifecycle methods** such as `componentDidMount`, `componentDidUpdate` and `componentWillUnmount`.

Class components are **still supported**, but the React documentation lists `Component` under **Legacy APIs** and recommends function components for new code. You still need to understand them, because many existing codebases use them and because **error boundaries** can still only be written as classes.

### Detailed Explanation

#### Anatomy of a class component

```tsx
import { Component } from "react";

type CounterProps = { step: number };
type CounterState = { count: number };

class Counter extends Component<CounterProps, CounterState> {
  // 1. Initial state (class field syntax; older code used a constructor)
  state: CounterState = { count: 0 };

  // 2. Event handler as an arrow function, so `this` is bound automatically
  increment = () => {
    this.setState((previousState) => ({
      count: previousState.count + this.props.step,
    }));
  };

  // 3. render() must be pure and return JSX
  render() {
    return (
      <button onClick={this.increment}>
        Count: {this.state.count}
      </button>
    );
  }
}

export default Counter;
```

#### The `this` binding problem

In JavaScript, a method passed as a callback loses its `this`:

```tsx
class Broken extends Component {
  state = { on: false };
  toggle() {
    this.setState({ on: !this.state.on }); // ❌ `this` is undefined when called from onClick
  }
  render() {
    return <button onClick={this.toggle}>Toggle</button>;
  }
}
```

Solutions used in class components:

1. Bind in the constructor: `this.toggle = this.toggle.bind(this);`
2. Use class field arrow functions: `toggle = () => { ... }` (most common)
3. Use an inline arrow: `onClick={() => this.toggle()}`

Function components avoid this problem entirely.

#### `setState` merges objects

Unlike `useState`, which **replaces** the value, `this.setState` **shallow-merges** the object you pass into the existing state:

```tsx
this.state = { name: "Ada", age: 36 };
this.setState({ age: 37 }); // Result: { name: "Ada", age: 37 }
```

`setState` is also **asynchronous / batched**. Use the updater form when the new state depends on the old one: `this.setState(prev => ({ count: prev.count + 1 }))`.

#### Main lifecycle methods

| Phase | Method | Typical use |
|---|---|---|
| Mounting | `constructor` | Initialize state (legacy style) |
| | `render` | Return JSX (pure) |
| | `componentDidMount` | Fetch data, subscribe, access the DOM |
| Updating | `shouldComponentUpdate` | Skip re-render for performance |
| | `render` | |
| | `getSnapshotBeforeUpdate` | Read the DOM before it changes (for example, scroll position) |
| | `componentDidUpdate` | React to prop or state changes |
| Unmounting | `componentWillUnmount` | Cleanup: unsubscribe, clear timers |
| Errors | `static getDerivedStateFromError`, `componentDidCatch` | Error boundaries |

**Deprecated (legacy) methods:** `componentWillMount`, `componentWillReceiveProps` and `componentWillUpdate` are marked `UNSAFE_`. They are not safe with concurrent rendering and should not be used.

**Removed in React 19:** string refs (`ref="input"`), the legacy context API (`contextTypes`) and `propTypes` checks. Use `createRef`, `static contextType`/`createContext` and TypeScript instead.

### How It Works Behind the Scenes

1. React creates an **instance** of the class (`new MyComponent(props)`) once and keeps it on the fiber as `stateNode`.
2. On each update, React sets `this.props`/`this.state` on the same instance and calls `render()`.
3. `this.setState` enqueues an update on the fiber. React merges the partial state object into the current state when rendering.
4. Lifecycle methods are called at specific phases: `render` during the render phase, and `componentDidMount`/`componentDidUpdate`/`componentWillUnmount` during or after the commit phase.

### Code Example

A class component that fetches data and cleans up, followed by the equivalent function component:

```tsx
import { Component } from "react";

type User = { id: number; name: string };
type Props = { userId: number };
type State = { user: User | null; error: string | null };

class UserProfile extends Component<Props, State> {
  state: State = { user: null, error: null };
  controller: AbortController | null = null;

  componentDidMount() {
    this.loadUser();
  }

  componentDidUpdate(previousProps: Props) {
    if (previousProps.userId !== this.props.userId) {
      this.loadUser(); // re-fetch when the prop changes
    }
  }

  componentWillUnmount() {
    this.controller?.abort(); // cancel an in-flight request
  }

  async loadUser() {
    this.controller?.abort();
    this.controller = new AbortController();
    try {
      const response = await fetch(`/api/users/${this.props.userId}`, {
        signal: this.controller.signal,
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      this.setState({ user: await response.json(), error: null });
    } catch (error) {
      if ((error as Error).name !== "AbortError") {
        this.setState({ error: (error as Error).message });
      }
    }
  }

  render() {
    const { user, error } = this.state;
    if (error) return <p role="alert">Error: {error}</p>;
    if (!user) return <p>Loading...</p>;
    return <h2>{user.name}</h2>;
  }
}
```

```tsx
// Equivalent function component
import { useEffect, useState } from "react";

function UserProfileFn({ userId }: { userId: number }) {
  const [user, setUser] = useState<User | null>(null);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();
    setUser(null);
    setError(null);

    fetch(`/api/users/${userId}`, { signal: controller.signal })
      .then((response) => {
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        return response.json();
      })
      .then(setUser)
      .catch((err) => {
        if (err.name !== "AbortError") setError(err.message);
      });

    return () => controller.abort(); // cleanup on change or unmount
  }, [userId]);

  if (error) return <p role="alert">Error: {error}</p>;
  if (!user) return <p>Loading...</p>;
  return <h2>{user.name}</h2>;
}
```

### Code Explanation

- **Class version:** the fetch logic is spread across three lifecycle methods. `componentDidMount` loads initially, `componentDidUpdate` must manually compare `previousProps.userId`, and `componentWillUnmount` cleans up. Forgetting any of them causes bugs (stale data or leaks).
- **Function version:** one `useEffect` with `[userId]` as a dependency handles mount, prop changes and cleanup together. The cleanup runs before the effect re-runs and on unmount.
- Both versions use an `AbortController` so that a slow response for an old `userId` cannot overwrite newer data. This avoids a **race condition**.

### Visual Diagram

```mermaid
flowchart TD
    subgraph Mounting
        C["constructor / state init"] --> R1["render()"]
        R1 --> DM["componentDidMount()"]
    end
    subgraph Updating["Updating (new props or setState)"]
        SCU["shouldComponentUpdate()"] -->|"true"| R2["render()"]
        R2 --> GSBU["getSnapshotBeforeUpdate()"]
        GSBU --> DU["componentDidUpdate()"]
    end
    subgraph Unmounting
        WU["componentWillUnmount()"]
    end
    DM --> SCU
    DU --> SCU
    DU --> WU
```

**Explanation:** a class component goes through **mounting** (created and inserted into the DOM), any number of **updates** (each new prop or `setState` call can trigger `render` and `componentDidUpdate`), and finally **unmounting**, where cleanup happens. `shouldComponentUpdate` can return `false` to skip an update. `PureComponent` implements it with a shallow comparison of props and state.

### Real-World Example

Many enterprise applications written between 2015 and 2019 still contain class components. Engineers maintaining them must understand `this.setState`, lifecycle methods and `PureComponent`. Most teams migrate gradually: new features use function components, and old classes are converted when they are touched. Error boundaries remain classes (or come from a library like `react-error-boundary`).

### Best Practices

- Write new components as function components.
- When maintaining classes, use class field arrow functions for handlers and the updater form of `setState`.
- Avoid `UNSAFE_` lifecycle methods.
- Write error boundaries as classes, or use `react-error-boundary`.

### Common Mistakes

- Mutating state directly: `this.state.count = 5` does **not** re-render. Always call `setState`.
- Reading `this.state` right after `setState` and expecting the new value.
- Forgetting to bind `this` for event handlers.
- Calling `setState` inside `componentDidUpdate` without a condition, which causes an infinite loop.

### Interview Tip

Interviewers ask about class components to see if you can work with **legacy code** and understand **React's history**. Know the lifecycle methods, `this` binding and `setState` merging. Clearly state that classes are legacy but still supported, and that error boundaries still require them.

## Key Takeaways

- Class components extend `Component` and implement `render()`.
- State lives in `this.state` and is updated with `this.setState` (shallow merge, batched).
- Lifecycle methods handle side effects across mount, update and unmount.
- Classes are legacy APIs. Use function components and Hooks for new code.
- Error boundaries still require classes.

## References

- [React – Component (Legacy API)](https://react.dev/reference/react/Component)
- [React – Legacy React APIs](https://react.dev/reference/react/legacy)
- [React – Migrating a component from a class to a function](https://react.dev/reference/react/Component#alternatives)
- [React Blog – React 19 Upgrade Guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)
