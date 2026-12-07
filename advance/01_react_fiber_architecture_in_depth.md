# Question 01: Explain React Fiber Architecture in Depth

**Level:** Advanced

**Category:** React Internals / Fiber

**Difficulty:** Senior

## Question

Describe React Fiber's internals in depth: the fiber node structure, the work loop (`beginWork` / `completeWork`), lanes and priorities, the Scheduler and time slicing, double buffering, how Hooks are stored, and how the commit phase walks the tree. How does this architecture enable concurrent features?

## Answer

React Fiber is a **cooperative, priority-based, incremental rendering engine**. Its key ideas:

1. **Fibers as units of work.** Every element in the tree is backed by a fiber (an object with `type`, `key`, `stateNode`, `child`/`sibling`/`return` pointers, `pendingProps`/`memoizedProps`, `memoizedState`, `updateQueue`, `flags`/`subtreeFlags`, `lanes`/`childLanes` and `alternate`).
2. **An iterative work loop** walks the tree depth-first with `beginWork` (going down: render a component, reconcile its children) and `completeWork` (going back up: create or diff host nodes and bubble flags). Because the walk is iterative, React can **stop after any fiber** and resume later.
3. **Lanes** (a 31-bit bitmask) represent **priorities** of updates. Each update gets a lane based on its source (discrete input → `SyncLane`, continuous input → `InputContinuousLane`, default → `DefaultLane`, `startTransition` → a `TransitionLane`, Suspense retries → `RetryLanes`, `IdleLane`, `OffscreenLane`). React renders the **highest-priority pending lanes** first, and can **batch** lanes and **interrupt** lower-priority work.
4. **The Scheduler** (a separate package) runs work in **time slices** (about 5 ms by default) using a `MessageChannel` macrotask loop, and **yields** to the browser (`shouldYield()`) so input and paint can happen. Synchronous lanes use `workLoopSync`, which never yields.
5. **Double buffering:** the `current` tree is on screen and the `workInProgress` tree is being built. They are linked through `alternate`. On commit, the root's `current` pointer swaps. Interrupted or discarded work never affects the screen.
6. **Two phases:** the **render phase** (interruptible, pure, may be restarted) and the **commit phase** (synchronous: before-mutation → mutation → layout, then passive effects scheduled). Since React 18, the commit walks the tree using **`subtreeFlags`** to skip subtrees with no work, replacing the older "effect list."
7. **Hooks live on `fiber.memoizedState`** as a linked list in call order. Each Hook has its own update queue (a circular linked list of updates with lanes), which allows lower-priority updates to be **skipped and rebased** when higher-priority renders happen.

These pieces enable **transitions, Suspense, `useDeferredValue`, streaming SSR, selective hydration and `<Activity>`**.

### Detailed Explanation

#### 1. Fiber node structure (simplified)

```ts
interface Fiber {
  tag: WorkTag;               // FunctionComponent, ClassComponent, HostComponent, HostText, SuspenseComponent, ...
  key: null | string;
  elementType: any;
  type: any;                  // function/class or "div"
  stateNode: any;             // DOM node, class instance or FiberRoot

  return: Fiber | null;       // parent
  child: Fiber | null;        // first child
  sibling: Fiber | null;      // next sibling
  index: number;

  ref: any;
  pendingProps: any;          // props for this render
  memoizedProps: any;         // props from the last committed render
  updateQueue: any;           // class/host updates, effect lists for function components
  memoizedState: any;         // class state, or the first Hook in the Hook list
  dependencies: any;          // contexts read by this fiber (for context propagation)

  flags: Flags;               // Placement, Update, ChildDeletion, Passive, Ref, ...
  subtreeFlags: Flags;        // union of flags in the subtree (used to skip clean subtrees)
  deletions: Fiber[] | null;

  lanes: Lanes;               // pending work on this fiber
  childLanes: Lanes;          // pending work somewhere in the subtree

  alternate: Fiber | null;    // the counterpart in the other tree
}
```

`lanes` and `childLanes` let React **bail out** quickly. If neither this fiber nor any child has work in the lanes being rendered, React skips the whole subtree and **reuses** (clones) the existing fibers.

#### 2. The work loop

```js
function workLoopConcurrent() {
  while (workInProgress !== null && !shouldYield()) {
    performUnitOfWork(workInProgress);
  }
}

function performUnitOfWork(unitOfWork) {
  const current = unitOfWork.alternate;
  const next = beginWork(current, unitOfWork, renderLanes); // go down
  unitOfWork.memoizedProps = unitOfWork.pendingProps;
  if (next === null) {
    completeUnitOfWork(unitOfWork);                         // go up and sideways
  } else {
    workInProgress = next;
  }
}
```

- **`beginWork`**: depending on `tag`, it calls the component (`renderWithHooks` for function components), processes update queues, and calls **`reconcileChildren`** to create or update child fibers from the returned elements. It may **bail out** if props, context and lanes indicate there is nothing to do.
- **`completeWork`**: for host components it creates DOM instances (on mount, off-screen) or computes an **update payload** (the changed attributes). It **bubbles** `subtreeFlags` and `childLanes` up to the parent. Then it moves to the sibling, or returns to the parent.

The traversal order is a depth-first walk: begin(A) → begin(B) → complete(B) → begin(C) → complete(C) → complete(A).

#### 3. Lanes and priorities

| Source of update | Typical lane |
|---|---|
| `flushSync`, discrete events (click, keydown, input) | `SyncLane` |
| Continuous events (pointermove, scroll, drag) | `InputContinuousLane` |
| Updates outside events (timeouts, network callbacks) | `DefaultLane` |
| `startTransition` / `useTransition` / `useDeferredValue` background render | `TransitionLanes` (several, so independent transitions can be tracked) |
| Suspense retry after data resolves | `RetryLanes` |
| Idle / offscreen work (hidden `<Activity>`) | `IdleLane`, `OffscreenLane` |

Lanes are bitmasks, so React can **merge** (`a | b`), **check** (`(set & lane) !== 0`) and **pick the highest priority** (lowest set bit) cheaply. **Entanglement** forces certain lanes to render together (for example, related transitions or `useDeferredValue` updates) to avoid inconsistent UI.

**Starvation prevention:** lanes that wait too long are marked **expired** and rendered synchronously, so transitions eventually finish even under constant input.

#### 4. The Scheduler and time slicing

- React registers a callback with the Scheduler (`scheduleCallback(priority, performConcurrentWorkOnRoot)`).
- The Scheduler keeps a **min-heap task queue** sorted by expiration time, and posts a **MessageChannel** message to run work in a macrotask (this avoids `setTimeout`'s minimum delay and runs before the next frame in most browsers).
- During work, `shouldYield()` returns `true` once the time slice (about 5 ms) has elapsed. React stops after the current fiber, and the Scheduler schedules continuation in a new task, letting the browser process input and paint.
- If a **higher-priority update** arrives while a transition is rendering, React **throws away** the work-in-progress tree (or pauses it) and starts the urgent render. The transition restarts later on top of the new state.

#### 5. Hooks and update queues

```text
fiber.memoizedState → Hook1 { memoizedState, baseState, baseQueue, queue, next }
                       → Hook2 → Hook3 → null
```

- `useState`/`useReducer` Hooks keep a **queue** of pending updates, each tagged with a **lane**.
- During a render at certain lanes, React processes updates whose lane is included. Updates with **insufficient priority are skipped**, but kept in a `baseQueue`, and the state is **rebased** later so the final result matches applying all updates in order.
- Effects (`useEffect`, `useLayoutEffect`) are stored as effect objects in the fiber's `updateQueue`, with flags (`HasEffect`, `Passive`, `Layout`) indicating whether they must run.

#### 6. The commit phase

`commitRoot(root)`:
1. **Before mutation**: `getSnapshotBeforeUpdate`, plus focus-related bookkeeping.
2. **Mutation**: walk fibers with relevant `subtreeFlags`: insert (`Placement`), update DOM attributes (`Update`), delete subtrees (`ChildDeletion`, running unmount cleanups and detaching refs), and run layout-effect destroy functions for updated fibers.
3. **Switch**: `root.current = finishedWork`.
4. **Layout**: attach refs, run `useLayoutEffect` create functions and `componentDidMount`/`DidUpdate`.
5. **Passive effects**: scheduled (normally after paint) to run `useEffect` cleanups, then creates. They are flushed synchronously before the next render if needed, and earlier for discrete input updates.

#### 7. How this enables concurrent features

| Feature | Fiber capability used |
|---|---|
| `useTransition` / `startTransition` | Transition lanes, interruptible render, discarding the WIP tree |
| `useDeferredValue` | Renders twice: urgent with the old value, then a background lane with the new one |
| Suspense | A fiber throws a thenable, React shows the fallback, and a ping schedules a retry lane |
| Streaming SSR / selective hydration | Hydration as fiber work with priorities, boosted when the user interacts |
| `<Activity mode="hidden">` | Offscreen lane: hidden subtrees keep their fibers and state and render at low priority |

### How It Works Behind the Scenes

1. `setState` → `scheduleUpdateOnFiber` marks the fiber's `lanes` and every ancestor's `childLanes`, then `ensureRootIsScheduled` registers a Scheduler task for the root.
2. The task runs `performWorkOnRoot`, which picks lanes with `getNextLanes` and enters `workLoopSync` or `workLoopConcurrent`.
3. Each unit of work runs `beginWork` (bail out or render + reconcile children) and then `completeWork` (host instances, bubbling `subtreeFlags`).
4. When `workInProgress` is null, `commitRoot` applies mutations, swaps `root.current`, runs layout effects and schedules passive effects.

### Code Example

You can observe lane priorities: an urgent update interrupts a transition in progress.

```tsx
import { useState, useTransition } from "react";

function heavyCompute(n: number) {
  const start = performance.now();
  while (performance.now() - start < 2) {} // ~2ms per item
  return n * 2;
}

function SlowList({ seed }: { seed: number }) {
  // 200 items × 2ms ≈ 400ms of render work, split across many time slices
  const items = Array.from({ length: 200 }, (_, i) => heavyCompute(seed + i));
  return <ul>{items.map((value, i) => <li key={i}>{value}</li>)}</ul>;
}

export function LanesDemo() {
  const [text, setText] = useState("");
  const [seed, setSeed] = useState(0);
  const [isPending, startTransition] = useTransition();

  return (
    <div>
      <input
        value={text}
        onChange={(event) => {
          setText(event.target.value);                              // SyncLane (discrete input)
          startTransition(() => setSeed(event.target.value.length)); // TransitionLane
        }}
        aria-label="Type quickly"
      />
      <p>{isPending ? "Rendering list in background…" : "Up to date"}</p>
      <SlowList seed={seed} />
    </div>
  );
}
```

### Code Explanation

- Each keystroke enqueues **two updates** with different lanes: `setText` (sync, from a discrete event) and `setSeed` (transition).
- React renders the **sync lane first**: the input updates immediately, and `isPending` becomes `true` in the same urgent render.
- The transition render starts, processing `SlowList`'s fibers in time slices. Because `SlowList` is a single component, its own render can't be split. In real apps, work is split across **many** components, which gives React yield points between them. Here, yielding happens before and after the slow component.
- If another keystroke arrives, the pending transition work is **discarded**, the new sync update commits, and a new transition starts with the latest seed. Intermediate seeds are never committed.
- Once the transition commits, `isPending` becomes `false`.

### Visual Diagram

```mermaid
flowchart TD
    subgraph Scheduling
        U1["Discrete event: setText"] --> L1["SyncLane"]
        U2["startTransition: setSeed"] --> L2["TransitionLane"]
        L1 --> Root["FiberRoot.pendingLanes"]
        L2 --> Root
        Root --> Pick["getNextLanes: pick highest priority"]
    end
    Pick --> Loop{"Lane type?"}
    Loop -->|"Sync"| WS["workLoopSync<br/>(no yielding)"]
    Loop -->|"Transition / Default"| WC["workLoopConcurrent<br/>(yield every ~5ms)"]
    WS --> BW["beginWork: call component,<br/>reconcile children"]
    WC --> BW
    BW --> CW["completeWork: create or diff host nodes,<br/>bubble subtreeFlags and childLanes"]
    CW -->|"more fibers"| BW
    CW -->|"tree complete"| Commit["commitRoot<br/>before mutation, mutation, layout"]
    Commit --> Swap["root.current = workInProgress"]
    Swap --> Passive["schedule passive effects"]
    WC -. "higher priority update arrives" .-> Discard["discard WIP tree, render urgent lane first"]
```

**Explanation:** updates are tagged with lanes and recorded on the root. React picks the highest-priority lanes and runs either the synchronous or the time-sliced work loop. Each fiber goes through `beginWork` and `completeWork`, bubbling flags upward. When the tree is complete, React commits it atomically and swaps the current pointer. A higher-priority update during concurrent work can cause React to abandon the in-progress tree and restart later.

### Real-World Example

A collaborative design tool receives continuous WebSocket updates (`DefaultLane`), handles pointer drags (`InputContinuousLane`) and filters a large layers panel inside a transition. Fiber's lanes ensure that **drag feedback** is never blocked by the layers re-render, and that the panel eventually updates when interaction pauses, or when the transition expires.

### Best Practices

- Keep render functions **pure and idempotent**. They can be called, interrupted and restarted.
- Mark heavy, non-urgent updates as **transitions**.
- Split expensive UIs into **many smaller components**, which gives the scheduler more yield points.
- Avoid `flushSync` except for DOM-coupled needs. It forces the sync lane and blocks.
- Use the **React DevTools Profiler** and React 19.2 **Performance Tracks** in Chrome DevTools to see scheduler and lane activity.

### Common Mistakes

- Assuming each `setState` commits immediately and in order of calls across lanes.
- Side effects during render (they may run for discarded work).
- One huge component doing all the work, which leaves React no chance to yield.
- Expecting transitions to make slow code fast. They make the UI **responsive**, but the work still has to happen.

### Interview Tip

A senior answer connects **data structures** (fiber pointers, `alternate`, Hook lists, flags, lanes) with **algorithms** (the begin/complete work loop, bail-outs, update queue rebasing), **scheduling** (the Scheduler, time slicing, starvation prevention) and **features** (transitions, Suspense, selective hydration). Mentioning the move from the effect list to **`subtreeFlags`** and **lane entanglement** shows genuine depth.

## Key Takeaways

- Fibers form a linked tree with child, sibling and return pointers, which makes rendering iterative and interruptible.
- `beginWork` goes down (render and reconcile). `completeWork` goes up (host nodes, bubbling flags).
- Lanes encode priorities as bitmasks. The Scheduler time-slices concurrent lanes.
- Double buffering (`current`/`workInProgress`) keeps the screen consistent until commit.
- Hooks live on `memoizedState`, with lane-aware update queues that support rebasing.

## References

- [React – Render and Commit](https://react.dev/learn/render-and-commit)
- [React – useTransition](https://react.dev/reference/react/useTransition)
- [React Fiber Architecture (Andrew Clark)](https://github.com/acdlite/react-fiber-architecture)
- [React source – ReactFiberWorkLoop](https://github.com/facebook/react/blob/main/packages/react-reconciler/src/ReactFiberWorkLoop.js)
- [React source – ReactFiberLane](https://github.com/facebook/react/blob/main/packages/react-reconciler/src/ReactFiberLane.js)
- [React Blog – React 19.2 (Performance Tracks, Activity)](https://react.dev/blog/2025/10/01/react-19-2)
