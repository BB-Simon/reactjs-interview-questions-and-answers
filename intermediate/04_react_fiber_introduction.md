# Question 04: What Is React Fiber?

**Level:** Intermediate

**Category:** React Fiber / React Internals

**Difficulty:** Intermediate

## Question

What is React Fiber? What problem did it solve compared to the old "stack reconciler," and what is a "fiber" as a data structure?

## Answer

**React Fiber** is the **reimplementation of React's core reconciliation engine**, introduced in **React 16** (2017). The name refers both to the architecture and to its basic unit of work, a **fiber**: a JavaScript object that represents **one component instance or DOM node** in the tree, together with its state, props, effects and links to related fibers.

**The problem it solved:** the old **stack reconciler** processed updates **recursively and synchronously**. Once React started rendering a large tree, it could not stop until it finished. Long renders blocked the main thread, so typing, animations and clicks felt janky.

**Fiber's solution:** it turns rendering into **small, incremental units of work** that React can:

- **Pause** and give control back to the browser (for user input or painting).
- **Resume** later.
- **Prioritize** (urgent updates like typing before non-urgent ones like rendering a big list).
- **Abort** or **restart** if newer data makes the work obsolete.
- **Reuse** previously completed work.

This is the foundation for **concurrent rendering**, **transitions** (`useTransition`), **Suspense** and **selective hydration**.

### Detailed Explanation

#### Stack reconciler vs Fiber

| | Stack reconciler (≤ React 15) | Fiber reconciler (React 16+) |
|---|---|---|
| Traversal | Recursive function calls (the JS call stack) | A loop over a linked fiber tree |
| Interruptible | ❌ No, it runs to completion | ✅ Yes, in concurrent rendering |
| Priorities | None | Lanes (priority levels) |
| Phases | Mixed | Separate **render** (interruptible) and **commit** (synchronous) phases |
| Enables | Basic updates | Transitions, Suspense, streaming SSR, selective hydration |

A recursive function can't be paused halfway, because its state lives on the call stack. Fiber **reimplements the stack in memory** as linked objects, so React controls when to stop and continue.

#### What a fiber contains (simplified)

```ts
type Fiber = {
  tag: number;                  // FunctionComponent, HostComponent ("div"), etc.
  type: any;                    // the component function or a "div" string
  key: string | null;

  stateNode: any;               // the DOM node (for host elements) or class instance
  return: Fiber | null;         // parent
  child: Fiber | null;          // first child
  sibling: Fiber | null;        // next sibling

  pendingProps: any;            // new props for this render
  memoizedProps: any;           // props from the last completed render
  memoizedState: any;           // for function components: the linked list of Hooks
  updateQueue: any;             // pending state updates and effects

  flags: number;                // what to do in commit (Placement, Update, Deletion...)
  lanes: number;                // priority of pending work
  alternate: Fiber | null;      // the matching fiber in the other tree (double buffering)
};
```

Key points:

- **`child` / `sibling` / `return`** form a **linked tree**. React walks it with a loop instead of recursion, so it can stop after any fiber.
- **`memoizedState`** is where your **Hooks** live, as a linked list in call order. That is why the Rules of Hooks exist.
- **`flags`** mark the work that the commit phase must do.
- **`lanes`** encode priority.

#### Double buffering: current and work-in-progress trees

React keeps **two** fiber trees:

- **Current:** what is on the screen now.
- **Work-in-progress (WIP):** being built during render.

Each fiber links to its counterpart through `alternate`. When rendering finishes, the commit phase applies the changes and **swaps the pointers**: the WIP tree becomes current. If rendering is interrupted or thrown away, the current tree (and the screen) is untouched. This is like double buffering in graphics.

#### The work loop (conceptually)

```js
function workLoopConcurrent() {
  while (workInProgress !== null && !shouldYield()) {
    workInProgress = performUnitOfWork(workInProgress);
  }
}
```

- `performUnitOfWork` renders one fiber (calls the component, reconciles its children) and returns the next fiber to work on.
- `shouldYield()` checks whether React has used its time slice (about 5 ms). If so, it yields to the browser, which can handle events and paint, and React continues later.
- For **synchronous** (urgent, or legacy) updates, React uses `workLoopSync`, which doesn't yield.

#### Two phases

1. **Render phase** (interruptible): walk fibers, call components, diff and set flags. This must be pure, because it may run more than once.
2. **Commit phase** (synchronous): apply the flagged DOM mutations, run layout effects, then schedule passive effects.

### How It Works Behind the Scenes

1. Each component instance or DOM element is represented by a **fiber**: an object with `type`, `props`, state, and `child`/`sibling`/`return` pointers.
2. React processes the tree as a loop over fibers (`performUnitOfWork`), not as deep recursion, so it can stop between fibers.
3. A work-in-progress tree is built off-screen while the current tree stays on screen (double buffering), linked via `alternate`.
4. Updates carry priorities (lanes), so urgent work can interrupt lower-priority rendering.

### Code Example

You don't use Fiber directly, but you can observe its effects. This demo shows how a **transition** (built on Fiber's interruptible rendering) keeps typing responsive while rendering a slow list:

```tsx
import { useState, useTransition } from "react";

function SlowItem({ text }: { text: string }) {
  const start = performance.now();
  while (performance.now() - start < 1) {
    // artificially slow: about 1ms per item
  }
  return <li>{text}</li>;
}

export function SearchList() {
  const [input, setInput] = useState("");
  const [query, setQuery] = useState("");
  const [isPending, startTransition] = useTransition();

  const items = Array.from({ length: 300 }, (_, i) => `Item ${i} – ${query}`);

  return (
    <div>
      <input
        value={input}
        onChange={(event) => {
          setInput(event.target.value);                        // urgent: keep the input responsive
          startTransition(() => setQuery(event.target.value)); // non-urgent: may be interrupted
        }}
        aria-label="Search"
      />
      {isPending && <p>Updating list...</p>}
      <ul style={{ opacity: isPending ? 0.6 : 1 }}>
        {items.map((text) => (
          <SlowItem key={text} text={text} />
        ))}
      </ul>
    </div>
  );
}
```

### Code Explanation

- **`setInput`** is an **urgent** update (default priority for input events), so the text box updates immediately.
- **`startTransition(() => setQuery(...))`** marks the list update as **non-urgent** (a transition lane).
- Rendering 300 `SlowItem`s takes about 300 ms. Because it is a transition, React renders it **in small chunks** and checks `shouldYield()` between fibers.
- If the user types another character, React **abandons** the in-progress list render (the work-in-progress tree is discarded), handles the urgent input update, and starts the transition again with the newest query.
- Without Fiber's interruptible render phase, every keystroke would freeze the input for about 300 ms.

### Visual Diagram

```mermaid
flowchart TD
    subgraph FiberTree["Fiber tree as a linked structure"]
        App["App fiber"] -->|"child"| Header["Header fiber"]
        Header -->|"sibling"| List["List fiber"]
        List -->|"child"| Item1["Item fiber 1"]
        Item1 -->|"sibling"| Item2["Item fiber 2"]
        Item2 -->|"return"| List
        List -->|"return"| App
    end
    subgraph Buffers["Double buffering"]
        Cur["current tree<br/>(on screen)"] <-->|"alternate"| WIP["work-in-progress tree<br/>(being rendered)"]
        WIP -->|"commit: swap pointers"| Cur
    end
```

**Explanation:** each fiber points to its first **child**, its next **sibling** and its parent (**return**). That lets React walk the tree with a simple loop and stop at any fiber. React keeps a **current** tree (what is displayed) and a **work-in-progress** tree (what is being computed), linked through `alternate`. Only when the work-in-progress tree is complete does the commit phase swap it in.

### Real-World Example

- **Typing in a search box** that filters a large table stays smooth when the filtering is wrapped in a transition.
- **Suspense** can "pause" a part of the tree that is waiting for data and show a fallback, because Fiber can leave a subtree incomplete.
- **Selective hydration** on server-rendered pages can hydrate the part the user clicks first, because hydration work is split into fibers with priorities.

### Best Practices

- Keep render functions **pure**. Fiber may call them multiple times or discard their results.
- Use **transitions** for expensive, non-urgent updates.
- Don't rely on render order or render counts for side effects.
- Use React DevTools Profiler to see what renders and why.

### Common Mistakes

- Thinking Fiber makes every render interruptible. Only **concurrent** updates (transitions, deferred values, Suspense) are rendered in interruptible chunks. Urgent updates render synchronously.
- Thinking Fiber changed the public API. It mostly changed internals, while enabling new APIs later.
- Doing side effects during render, which can run twice or run for work that is never committed.

### Interview Tip

Explain the **problem** (synchronous recursive rendering blocked the main thread), the **solution** (fibers as units of work in a linked tree, interruptible rendering, priorities through lanes), and the **two phases**. Mentioning **double buffering** (`alternate`) and that Hooks live in `memoizedState` will impress interviewers.

## Key Takeaways

- Fiber is React's reconciliation engine since React 16.
- A fiber is an object for one component or DOM node, linked by child, sibling and return.
- Rendering is split into units of work that can be paused, prioritized and resumed.
- React keeps current and work-in-progress trees (double buffering).
- Fiber is the foundation for concurrent features like transitions and Suspense.

## References

- [React – Render and Commit](https://react.dev/learn/render-and-commit)
- [React – useTransition](https://react.dev/reference/react/useTransition)
- [React Fiber Architecture (Andrew Clark, GitHub)](https://github.com/acdlite/react-fiber-architecture)
- [React Blog – React v18.0 (concurrent rendering)](https://react.dev/blog/2022/03/29/react-v18)
