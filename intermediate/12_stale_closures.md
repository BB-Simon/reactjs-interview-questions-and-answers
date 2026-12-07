# Question 12: What Are Stale Closures in React?

**Level:** Intermediate

**Category:** Hooks / JavaScript Closures

**Difficulty:** Intermediate

## Question

What is a stale closure in React? Why does my interval or event listener keep seeing an old state value, and how do you fix it?

## Answer

A **stale closure** happens when a function **captures variables from an old render** and keeps using them after newer renders have happened. In React, every render creates **new** functions that close over **that render's** props and state (the snapshot). If a long-lived function (an interval callback, an event listener, a memoized callback or an effect that doesn't re-run) was created during render #1, it keeps seeing render #1's values forever.

Classic example:

```tsx
useEffect(() => {
  const id = setInterval(() => {
    setCount(count + 1); // `count` is always 0 here
  }, 1000);
  return () => clearInterval(id);
}, []); // effect created once, so the closure from render #1 is captured
```

The count goes from 0 to 1 and stays at 1.

Fixes, depending on the situation:
1. **Use a state updater function:** `setCount(c => c + 1)`, so you don't need to read `count` at all.
2. **Declare dependencies correctly**, so the effect or callback is recreated with fresh values.
3. **Use a ref** to hold the latest value for long-lived callbacks.
4. **Use `useEffectEvent`** (React 19.2) to read the latest props and state inside an effect without making them dependencies.
5. **Use `useReducer`**, so the logic runs with the current state inside the reducer.

### Detailed Explanation

#### Closures in JavaScript

```js
function makeLogger(value) {
  return () => console.log(value);
}
const log1 = makeLogger(1);
const log2 = makeLogger(2);
log1(); // 1, forever, even after log2 exists
```

Each React render works the same way. Your component function is called again, creating new variables and new inner functions. The old functions still reference the old variables.

#### Where stale closures appear

| Situation | Why it's stale |
|---|---|
| `setInterval`/`setTimeout` in an effect with `[]` | The callback is created once, on the first render |
| `addEventListener` in an effect with missing deps | The listener reads old state |
| `useCallback` / `useMemo` with missing deps | The cached function or value never updates |
| Async functions (`await` then read state) | They read the snapshot from when they started |
| Third-party libraries storing your callback once | They call the first version forever |

#### Fix 1: updater functions

If the new state only depends on the previous state, don't read it from the closure:

```tsx
useEffect(() => {
  const id = setInterval(() => setCount((c) => c + 1), 1000);
  return () => clearInterval(id);
}, []);
```

#### Fix 2: correct dependencies

```tsx
useEffect(() => {
  const id = setInterval(() => setCount(count + step), 1000);
  return () => clearInterval(id);
}, [count, step]); // the interval is recreated whenever they change
```

This is correct but re-creates the interval often, which is acceptable for some cases and wasteful for others.

#### Fix 3: refs for the "latest value"

```tsx
const stepRef = useRef(step);
useEffect(() => {
  stepRef.current = step; // keep the ref in sync after each commit
}, [step]);

useEffect(() => {
  const id = setInterval(() => setCount((c) => c + stepRef.current), 1000);
  return () => clearInterval(id);
}, []);
```

Refs are mutable boxes shared across renders, so the callback always reads the current value.

#### Fix 4: `useEffectEvent` (React 19.2+)

`useEffectEvent` creates an **Effect Event**: a function that is called from an effect and always sees the **latest** props and state, but is **not reactive**, so it doesn't belong in the dependency array.

```tsx
import { useEffect, useEffectEvent } from "react";

function ChatRoom({ roomId, theme }: { roomId: string; theme: string }) {
  const onConnected = useEffectEvent(() => {
    showNotification("Connected!", theme); // always the latest theme
  });

  useEffect(() => {
    const connection = createConnection(roomId);
    connection.on("connected", () => onConnected());
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]); // theme changes do NOT reconnect
}
```

Rules: call Effect Events only from inside effects. Don't pass them to other components or call them during render.

#### Fix 5: `useReducer`

Dispatching an action moves the "read current state" logic into the reducer, which always receives the latest state:

```tsx
const [state, dispatch] = useReducer(reducer, { count: 0, step: 1 });
useEffect(() => {
  const id = setInterval(() => dispatch({ type: "tick" }), 1000);
  return () => clearInterval(id);
}, []); // dispatch is stable
```

### How It Works Behind the Scenes

1. Every render calls your component again, creating **new** functions that close over that render's props and state.
2. A function created in an old render (stored in a `setInterval`, a subscription, or an effect with missing dependencies) keeps reading the **old** values forever.
3. Functional updates (`setCount(c => c + 1)`) read the latest state from React's queue instead of the closure.
4. Refs and `useEffectEvent` give effects access to the latest values without re-subscribing.

### Code Example

A timer with a configurable step, showing the bug and three fixes:

```tsx
import { useEffect, useReducer, useRef, useState } from "react";

// ❌ Bug: stale `count` and `step`
export function BrokenTimer() {
  const [count, setCount] = useState(0);
  const [step, setStep] = useState(1);

  useEffect(() => {
    const id = setInterval(() => setCount(count + step), 1000);
    return () => clearInterval(id);
  }, []); // eslint would warn: missing count and step

  return (
    <div>
      <p>{count}</p>
      <input type="number" value={step} onChange={(e) => setStep(Number(e.target.value))} />
    </div>
  );
}

// ✅ Fix A: updater + ref for the latest step
export function RefTimer() {
  const [count, setCount] = useState(0);
  const [step, setStep] = useState(1);
  const stepRef = useRef(step);

  useEffect(() => {
    stepRef.current = step;
  }, [step]);

  useEffect(() => {
    const id = setInterval(() => setCount((c) => c + stepRef.current), 1000);
    return () => clearInterval(id);
  }, []);

  return (
    <div>
      <p>{count}</p>
      <input type="number" value={step} onChange={(e) => setStep(Number(e.target.value))} />
    </div>
  );
}

// ✅ Fix B: useReducer, where the reducer sees the latest state
type State = { count: number; step: number };
type Action = { type: "tick" } | { type: "setStep"; step: number };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "tick":
      return { ...state, count: state.count + state.step };
    case "setStep":
      return { ...state, step: action.step };
  }
}

export function ReducerTimer() {
  const [state, dispatch] = useReducer(reducer, { count: 0, step: 1 });

  useEffect(() => {
    const id = setInterval(() => dispatch({ type: "tick" }), 1000);
    return () => clearInterval(id);
  }, []);

  return (
    <div>
      <p>{state.count}</p>
      <input
        type="number"
        value={state.step}
        onChange={(e) => dispatch({ type: "setStep", step: Number(e.target.value) })}
      />
    </div>
  );
}
```

### Code Explanation

- **`BrokenTimer`**: the interval callback was created during the first render, when `count = 0` and `step = 1`. Every second it calls `setCount(0 + 1)`, so the display is stuck at `1`. Changing `step` has no effect.
- **`RefTimer`**: the updater `c => c + ...` avoids reading `count` from the closure. `stepRef.current` always holds the latest step (synced in an effect after each commit). The interval is created once and stays correct.
- **`ReducerTimer`**: the interval only dispatches `"tick"`. The reducer receives the **current** state, so it always uses the latest `step`. `dispatch` is stable, so the empty dependency array is correct.
- In React 19.2+, `useEffectEvent` would be another clean fix: `const onTick = useEffectEvent(() => setCount(c => c + step));`.

### Visual Diagram

```mermaid
sequenceDiagram
    participant R1 as Render 1 (count=0, step=1)
    participant I as Interval callback
    participant R2 as Render 2 (count=1, step=5)
    participant R3 as Render 3 (count=1, step=5)

    R1->>I: effect creates callback capturing count=0, step=1
    I->>R2: tick: setCount(0 + 1)
    Note over R2: user changes step to 5
    I->>R3: tick: setCount(0 + 1) again (stale values)
    Note over I: callback still reads Render 1 snapshot
```

**Explanation:** the interval callback was created in render 1 and captured that render's variables. Later renders create new variables (`count=1`, `step=5`), but the old callback never sees them, because the effect didn't re-run. Every tick computes the same stale result.

### Real-World Example

- A **WebSocket handler** registered once that reads `currentRoomId` from state and sends messages to the wrong room after the user switches rooms.
- A **keyboard shortcut** listener (`Ctrl+S`) registered on mount that saves an **old** version of the document.
- A **debounced search** function created once with `useCallback([], ...)` that always searches with the initial filters.

### Best Practices

- Follow the `exhaustive-deps` lint rule. It catches most stale closures.
- Prefer **updater functions** when the next state depends on the previous one.
- Use **`useEffectEvent`** (React 19.2+) for non-reactive logic inside effects.
- Use **refs** for "latest value" patterns in long-lived callbacks.
- Use **`useReducer`** when several state values interact in timed or event-driven logic.

### Common Mistakes

- Silencing the lint rule with `// eslint-disable-next-line` instead of fixing the dependency issue.
- Updating a ref **during render** to hold the latest value. Do it in an effect (or an event handler), because render may run multiple times or be discarded.
- Assuming state read after `await` is current. It is the snapshot from when the function started.
- Using refs for values that should trigger re-renders.

### Interview Tip

Define stale closures in terms of **render snapshots** and JavaScript closures, show the **interval bug**, and present **several fixes with trade-offs** (updater, dependencies, ref, reducer, `useEffectEvent`). Knowing `useEffectEvent` is a strong signal that your knowledge is current.

## Key Takeaways

- Each render creates new closures over that render's props and state.
- Long-lived callbacks created earlier keep reading old values.
- Fix with updater functions, correct dependencies, refs, reducers or `useEffectEvent`.
- The `exhaustive-deps` lint rule catches most stale closure bugs.

## References

- [React – State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)
- [React – Separating Events from Effects](https://react.dev/learn/separating-events-from-effects)
- [React – useEffectEvent](https://react.dev/reference/react/useEffectEvent)
- [React – Removing Effect Dependencies](https://react.dev/learn/removing-effect-dependencies)
- [React – Referencing Values with Refs](https://react.dev/learn/referencing-values-with-refs)
