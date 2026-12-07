# Question 06: What Is the Difference Between the Render Phase and the Commit Phase?

**Level:** Intermediate

**Category:** React Internals / Rendering

**Difficulty:** Intermediate

## Question

React work is split into a render phase and a commit phase. What happens in each phase, what code runs in each, and why must the render phase be pure?

## Answer

| | **Render phase** | **Commit phase** |
|---|---|---|
| Purpose | Work out **what** should change | **Apply** the changes to the screen |
| What happens | Call components, reconcile children, mark fibers with flags | Mutate the DOM, attach and detach refs, run layout effects, schedule passive effects |
| Touches the DOM? | ❌ Never | ✅ Yes |
| Interruptible? | ✅ Yes, for concurrent updates (transitions, Suspense) | ❌ No, it is synchronous and atomic |
| May run more than once? | ✅ Yes: can be paused, restarted or discarded. Strict Mode double-invokes it in development. | ❌ Once per committed update |
| Your code that runs here | Component bodies, `useState`/`useReducer` initializers and updaters, `useMemo` callbacks, class `render`/`constructor`/`getDerivedStateFromProps` | Ref callbacks, `useLayoutEffect`, `useInsertionEffect`, `componentDidMount/Update/WillUnmount`, then (after paint) `useEffect` |

Because the render phase may run multiple times, be paused or thrown away, **code in it must be pure**. It must not have side effects such as network requests, subscriptions, DOM changes or mutations of outside variables. Side effects belong in **event handlers** or in **effects**, which run in or after the commit phase, and only for work that was actually committed.

### Detailed Explanation

#### Render phase in detail

1. React starts from the fiber that has an update (or the root).
2. For each fiber (`beginWork`):
   - Function components: React calls the function with props, processes the Hook state queues and gets child elements.
   - Host components (`div`): React prepares new props.
   - It **reconciles** the returned children against existing child fibers (creating, reusing or deleting them).
3. When a fiber's children are done (`completeWork`), React:
   - For host components, creates DOM nodes **off-screen** (for new nodes) or computes the **list of changed attributes**.
   - Marks the fiber with **flags** (Placement, Update, ChildDeletion...).
4. With concurrent rendering, React checks between fibers whether it should **yield** to the browser.

The result is a finished work-in-progress tree plus the set of changes to apply. **Nothing is visible yet.**

#### Commit phase in detail

The commit is split into sub-phases:

1. **Before mutation:** read the DOM before changes (`getSnapshotBeforeUpdate`).
2. **Mutation:** insert, move, update and delete DOM nodes. Run `useInsertionEffect`. Detach old refs. Run cleanup of layout effects for removed or updated components.
3. **Switch trees:** the work-in-progress tree becomes the current tree.
4. **Layout:** attach refs, run `useLayoutEffect` setups and class `componentDidMount/Update`. These run **synchronously before the browser paints**, so they can measure the DOM and update state without flicker.
5. **Passive effects:** `useEffect` cleanups and setups are scheduled and run **after paint** (they can run earlier if another update needs them flushed).

The commit is **atomic**: users never see a half-applied update.

#### Why purity matters (concrete failures)

```tsx
let renderCount = 0;
function Impure() {
  renderCount++;                          // ❌ mutates an outside variable
  fetch("/api/track");                    // ❌ network side effect
  document.title = "Hello";               // ❌ DOM mutation
  return <p>Rendered {renderCount}</p>;
}
```

- In **Strict Mode** development, React calls it twice, so the count jumps by 2 and two requests are sent.
- In a **transition** that gets interrupted, React may call it for a render that is **never committed**. The request is sent, but the UI never shows it.
- With **Suspense**, a component may render, suspend and render again later.

Mutating **local** variables created during the same render is fine:

```tsx
function Pure({ items }: { items: string[] }) {
  const result: string[] = [];         // ✅ local to this render
  for (const item of items) result.push(item.toUpperCase());
  return <ul>{result.map((r) => <li key={r}>{r}</li>)}</ul>;
}
```

### How It Works Behind the Scenes

1. **Render phase:** pure computation. React calls components and diffs output. It can be paused, restarted or discarded in concurrent rendering.
2. **Commit phase:** synchronous and uninterruptible. It runs in sub-phases: before mutation, mutation (DOM writes, ref detach), layout (ref attach, `useLayoutEffect`).
3. Passive effects (`useEffect`) run after commit, usually after the browser paints.
4. Because render may run more than once, side effects belong in effects or event handlers, never in render.

### Code Example

Logging that shows which code runs in which phase:

```tsx
import { useEffect, useLayoutEffect, useMemo, useRef, useState } from "react";

export function PhaseLogger() {
  const [count, setCount] = useState(() => {
    console.log("[render] useState initializer (first render only)");
    return 0;
  });

  console.log("[render] component body, count =", count);

  const doubled = useMemo(() => {
    console.log("[render] useMemo calculation");
    return count * 2;
  }, [count]);

  const paragraphRef = useRef<HTMLParagraphElement>(null);

  useLayoutEffect(() => {
    console.log("[commit] useLayoutEffect, DOM text =", paragraphRef.current?.textContent);
  });

  useEffect(() => {
    console.log("[after paint] useEffect");
  });

  return (
    <div>
      <p ref={paragraphRef}>Doubled: {doubled}</p>
      <button
        onClick={() => {
          console.log("[event] click handler");
          setCount((c) => {
            console.log("[render] updater function");
            return c + 1;
          });
        }}
      >
        Increment
      </button>
    </div>
  );
}
```

### Code Explanation

After clicking "Increment" (production build):

```text
[event] click handler
[render] updater function
[render] component body, count = 1
[render] useMemo calculation
[commit] useLayoutEffect, DOM text = Doubled: 2
[after paint] useEffect
```

- The **event handler** runs first. It only *queues* the update.
- The **updater function** runs during the next render, when React processes the queue. (In some cases React may call it eagerly, but it is still treated as render-phase code and must be pure.)
- The **component body** and **`useMemo`** run in the render phase.
- **`useLayoutEffect`** sees the **already-updated DOM** ("Doubled: 2"), because the mutation step happened first, but it runs before the browser paints.
- **`useEffect`** runs after paint.
- In development with Strict Mode, render-phase logs (body, updater, `useMemo`) appear **twice**. Commit-phase logs don't, except for the extra effect setup/cleanup on the initial mount.

### Visual Diagram

```mermaid
flowchart LR
    subgraph RenderPhase["Render phase (pure, interruptible)"]
        R1["Process update queues"] --> R2["Call components<br/>useMemo, initializers"]
        R2 --> R3["Reconcile children"]
        R3 --> R4["Prepare DOM changes<br/>set flags on fibers"]
    end
    subgraph CommitPhase["Commit phase (synchronous)"]
        C1["Before mutation<br/>getSnapshotBeforeUpdate"] --> C2["Mutation<br/>DOM insert, update, delete"]
        C2 --> C3["Swap current tree"]
        C3 --> C4["Layout<br/>refs, useLayoutEffect, didMount/didUpdate"]
    end
    RenderPhase --> CommitPhase
    C4 --> Paint["Browser paint"]
    Paint --> Passive["Passive effects<br/>useEffect"]
```

**Explanation:** the render phase works entirely in memory. It can be paused or discarded without any visible effect. The commit phase applies all prepared changes in one synchronous pass, then runs layout effects before the browser paints. `useEffect` runs after the paint, so it doesn't block the visual update.

### Real-World Example

- **Measuring a tooltip** position must happen in `useLayoutEffect` (commit, before paint) to avoid a visible jump.
- **Analytics or data fetching** must not be in the component body (render). Put it in effects or event handlers, or the app may send duplicate events under Strict Mode or concurrent rendering.
- **Third-party DOM libraries** (charts, maps) are initialized in effects, after the DOM node exists.

### Best Practices

- Keep everything in component bodies, initializers, updaters and `useMemo` pure.
- Put side effects in event handlers first, and in effects when they sync with external systems.
- Use `useLayoutEffect` only for layout measurement and synchronous DOM fixes. Prefer `useEffect` otherwise.
- Keep `<StrictMode>` on to catch impure render code.

### Common Mistakes

- Sending requests or logging analytics in the component body.
- Mutating props, state or module-level variables during render.
- Reading refs that point to DOM nodes during render (they are set during commit).
- Assuming one render equals one commit.

### Interview Tip

Clearly assign code to phases: **component bodies, initializers, updaters and `useMemo` → render; DOM mutations, refs and layout effects → commit; `useEffect` → after paint.** Explain *why* render must be pure: it **may run multiple times or be discarded** under Strict Mode and concurrent rendering. This is a key senior-level signal.

## Key Takeaways

- Render phase: compute changes. It is pure and interruptible, and may run multiple times.
- Commit phase: apply DOM changes, refs and layout effects synchronously.
- `useEffect` runs after the browser paints. `useLayoutEffect` runs before.
- Side effects never belong in the render phase.
- Strict Mode double-invokes render-phase code in development to find impurities.

## References

- [React – Render and Commit](https://react.dev/learn/render-and-commit)
- [React – Keeping Components Pure](https://react.dev/learn/keeping-components-pure)
- [React – Components and Hooks must be pure](https://react.dev/reference/rules/components-and-hooks-must-be-pure)
- [React – useLayoutEffect](https://react.dev/reference/react/useLayoutEffect)
- [React – StrictMode](https://react.dev/reference/react/StrictMode)
