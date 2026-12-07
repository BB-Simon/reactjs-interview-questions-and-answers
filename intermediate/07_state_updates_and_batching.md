# Question 07: How Does React Batch State Updates?

**Level:** Intermediate

**Category:** State / Rendering

**Difficulty:** Intermediate

## Question

What is batching in React? What changed with automatic batching in React 18, why is my state update not immediately reflected, and how do you opt out of batching when needed?

## Answer

**Batching** means React **groups multiple state updates into a single re-render** instead of re-rendering after each `setState` call. This avoids wasted renders and prevents the UI from showing "half-updated" intermediate states.

- **Before React 18:** batching happened only inside **React event handlers**. Updates in `setTimeout`, promises, `fetch` callbacks or native event listeners caused **one render per `setState`**.
- **React 18+ (automatic batching):** when you use `createRoot`, **all updates are batched by default**, wherever they come from: event handlers, timeouts, promises or native events.

State updates are not "immediately reflected" because:
1. **`setState` doesn't change the current variable.** State is a **snapshot** for the current render. The new value appears in the **next render**.
2. React **queues** the update and processes it later, together with other updates (batching).

To force React to apply an update synchronously (rarely needed), wrap it in **`flushSync`** from `react-dom`.

### Detailed Explanation

#### Without batching (hypothetical)

```tsx
function handleClick() {
  setCount((c) => c + 1); // render #1
  setFlag((f) => !f);     // render #2
  setName("Ada");         // render #3
}
```

Three renders, and two intermediate states where only some of the values were updated.

#### With batching

All three updates are queued, and React renders **once** with all of them applied.

#### React 17 vs React 18

```tsx
// React 17 (legacy ReactDOM.render)
setTimeout(() => {
  setCount((c) => c + 1); // render
  setFlag((f) => !f);     // render again
}, 1000);

// React 18+ with createRoot
setTimeout(() => {
  setCount((c) => c + 1);
  setFlag((f) => !f);     // ONE render for both
}, 1000);
```

The same applies to `fetch().then(...)`, `async/await` and `addEventListener` callbacks.

#### When does a batch end?

React batches updates that happen in the **same task / microtask cycle**. In an `async` function, updates **before** an `await` and updates **after** it are in **different** batches:

```tsx
async function handleSubmit() {
  setStatus("saving");      // batch 1: renders "saving"
  await api.save(data);
  setStatus("saved");       // batch 2
  setLastSaved(new Date()); // batch 2 (same render as "saved")
}
```

This is usually what you want: the "saving" state is shown while the request is in flight.

#### Why your state "doesn't update"

```tsx
function handleClick() {
  setCount(count + 1);
  console.log(count); // old value: this render's snapshot
}
```

`count` is a `const` in this render's closure. It never changes. The new value exists only in the **next** call of your component function.

If you need the new value right away, **compute it first**:

```tsx
function handleClick() {
  const nextCount = count + 1;
  setCount(nextCount);
  console.log(nextCount); // new value
  analytics.track("count_changed", { value: nextCount });
}
```

#### Multiple updates to the same state: use updaters

```tsx
setCount(count + 1);
setCount(count + 1); // both use the same snapshot: the result is +1

setCount((c) => c + 1);
setCount((c) => c + 1); // the queue applies them in order: the result is +2
```

#### Opting out: `flushSync`

```tsx
import { flushSync } from "react-dom";

function handleAddMessage(message: Message) {
  flushSync(() => {
    setMessages((previous) => [...previous, message]);
  });
  // The DOM is updated here, so it is safe to scroll to the new message
  listRef.current?.lastElementChild?.scrollIntoView();
}
```

`flushSync` forces React to render and commit **synchronously** before continuing. Use it sparingly. It hurts performance and is mainly for integrating with code that reads the DOM immediately after an update (scrolling, focus or third-party libraries).

#### Batching and Strict Mode / concurrent features

- Batching is independent of Strict Mode.
- Transitions (`startTransition`) are batched separately at a lower priority.
- Updates of different priorities (urgent typing vs a transition) can be rendered separately.

### How It Works Behind the Scenes

1. Each `setState` call adds an update object to the Hook's queue and marks the fiber (and its ancestors) as having pending work.
2. React schedules one render for the root instead of rendering after each call. In React 18+ this **automatic batching** works in event handlers, timeouts, promises and native events.
3. During the render, all queued updates are processed in order. Functional updaters receive the result of the previous update.
4. `flushSync` forces an immediate synchronous render when you must read the updated DOM right away.

### Code Example

Counting renders to see batching:

```tsx
import { useRef, useState } from "react";
import { flushSync } from "react-dom";

export function BatchingDemo() {
  const [a, setA] = useState(0);
  const [b, setB] = useState(0);
  const renders = useRef(0);
  renders.current += 1; // demo only: counting renders (development may double count with StrictMode)

  function inHandler() {
    setA((x) => x + 1);
    setB((x) => x + 1); // 1 render
  }

  function inTimeout() {
    setTimeout(() => {
      setA((x) => x + 1);
      setB((x) => x + 1); // 1 render (React 18+ automatic batching)
    }, 0);
  }

  async function inAsync() {
    setA((x) => x + 1);                         // batch 1
    await new Promise((r) => setTimeout(r, 100));
    setB((x) => x + 1);                         // batch 2: 2 renders total
  }

  function withFlushSync() {
    flushSync(() => setA((x) => x + 1));        // render + commit now
    flushSync(() => setB((x) => x + 1));        // render + commit now: 2 renders
  }

  return (
    <div>
      <p>a = {a}, b = {b}, renders = {renders.current}</p>
      <button onClick={inHandler}>Event handler</button>
      <button onClick={inTimeout}>Timeout</button>
      <button onClick={inAsync}>Async with await</button>
      <button onClick={withFlushSync}>flushSync</button>
    </div>
  );
}
```

### Code Explanation

- **Event handler** and **timeout**: both updates are batched, so the render counter goes up by 1 per click (with `createRoot`).
- **Async with await**: the update before `await` renders in one batch, the update after in another, so the counter goes up by 2.
- **flushSync**: each call forces its own synchronous render and commit, so the counter goes up by 2.
- The `renders` ref is incremented during render **only for demonstration**. Mutating a ref during render is normally discouraged because render may run multiple times (Strict Mode will double count in development).

### Visual Diagram

```mermaid
sequenceDiagram
    participant H as Event handler / timeout / promise
    participant Q as Update queue
    participant R as React scheduler
    participant C as Component

    H->>Q: setA(x => x + 1)
    H->>Q: setB(x => x + 1)
    H->>Q: setC(value)
    Note over H,Q: Handler finishes, current render still sees old values
    Q->>R: schedule ONE render
    R->>C: render with a, b, c all updated
    C-->>R: new JSX
    R->>R: commit DOM changes once
```

**Explanation:** all `setState` calls in the same synchronous block only **enqueue** updates. When the block finishes, React processes the whole queue in **one** render and one commit. That is why the handler itself keeps seeing the old values, and why the UI never shows a half-updated state.

### Real-World Example

A "Save" button sets `isSaving`, clears errors and closes a menu in one handler. Without batching, the UI would flash through three states. After the server responds (`await`), it sets `isSaving=false`, updates the data and shows a toast, again in one render.

### Best Practices

- Use **updater functions** when an update depends on previous state.
- Compute the next value in a variable if you need it in the same handler.
- Use `flushSync` only for DOM-dependent integrations (scroll, focus, measurements).
- Use `createRoot` (legacy `ReactDOM.render` was removed in React 19).
- Use `useEffect` (or better, event handler logic) to react to committed state, not `console.log` right after `setState`.

### Common Mistakes

- Expecting `state` to change right after `setState`.
- Using `count + 1` multiple times and expecting multiple increments.
- Overusing `flushSync` to "fix" timing bugs instead of restructuring the logic.
- Assuming code after `await` is part of the same batch as code before it.

### Interview Tip

Explain the **snapshot model**, the **update queue** and **automatic batching in React 18** (including timeouts and promises). Show the `count + 1` vs updater difference, and mention `flushSync` as an escape hatch. Interviewers often ask *"What does this log?"*, so practice tracing snapshots.

## Key Takeaways

- Batching groups multiple state updates into one render.
- React 18+ batches everywhere automatically (with `createRoot`).
- State is a snapshot: the new value is visible in the next render.
- Use updater functions for sequential updates to the same state.
- `flushSync` forces a synchronous update. Use it sparingly.

## References

- [React – Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)
- [React – State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)
- [React – flushSync](https://react.dev/reference/react-dom/flushSync)
- [React Blog – React v18.0: Automatic batching](https://react.dev/blog/2022/03/29/react-v18#new-feature-automatic-batching)
