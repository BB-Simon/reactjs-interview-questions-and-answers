# Question 08: What Is the Difference Between `useEffect` and `useLayoutEffect`?

**Level:** Intermediate

**Category:** Hooks / Rendering

**Difficulty:** Intermediate

## Question

How do `useEffect` and `useLayoutEffect` differ in timing and use cases? When would `useEffect` cause a visual flicker, and why should `useLayoutEffect` be used sparingly?

## Answer

Both Hooks have the same API (setup, cleanup, dependencies). The difference is **when** they run relative to the browser painting the screen:

| | `useEffect` | `useLayoutEffect` |
|---|---|---|
| When it runs | **After** the browser paints (asynchronous, non-blocking) | **After DOM mutations but before paint** (synchronous, blocking) |
| Blocks painting? | No | Yes: the browser waits until it finishes |
| State updates inside | Cause another render **after** the user may have seen the first one (possible flicker) | Processed synchronously **before** paint, so the user only sees the final result |
| Typical use | Subscriptions, data fetching, logging, timers, syncing with external systems | **Measuring layout** (size, position) and adjusting the DOM before the user sees it |
| Server rendering | Ignored on the server | Doesn't run on the server (consider alternatives for SSR) |

**Rule of thumb:** use `useEffect` by default. Switch to `useLayoutEffect` **only** when you must read layout and apply a visual change **before** the user sees the screen. Otherwise you will see a flicker. Because it blocks painting, overusing it slows down your app.

### Detailed Explanation

#### Timeline

```text
setState → render (compute) → commit (DOM mutated)
         → useLayoutEffect runs (can read layout, can setState → re-render synchronously)
         → browser paints
         → useEffect runs
```

#### The classic flicker problem

A tooltip must appear above its target. If there isn't enough space, it should appear below. To know that, you must **measure the tooltip's height after it is in the DOM**.

With `useEffect`:
1. React commits the tooltip at a default position.
2. **The browser paints it** (the user sees it at the wrong position).
3. The effect measures it and sets a new position.
4. React re-renders and the browser paints again (the tooltip jumps).

With `useLayoutEffect`:
1. React commits the tooltip.
2. The layout effect measures it and sets the new position.
3. React re-renders **synchronously** before paint.
4. The browser paints **once** at the correct position. There is no flicker.

#### Why not always use `useLayoutEffect`?

- It **blocks** painting. Slow code inside it delays the first frame the user sees.
- State updates inside it **force synchronous re-renders**, which skip concurrent features.
- On the server, it does nothing. React used to print a warning when it was used during SSR (removed in React 19). Content that depends on it may mismatch after hydration.

#### Related Hook: `useInsertionEffect`

`useInsertionEffect` runs even earlier, before layout effects. It is meant **only for CSS-in-JS libraries** to inject `<style>` tags before any layout is read. Application code should not use it.

### How It Works Behind the Scenes

1. Both effects are recorded during render and stored on the fiber with different flags (`Layout` vs `Passive`).
2. `useLayoutEffect` runs **synchronously during the commit**, after DOM mutations but **before the browser paints**. State updates inside it re-render synchronously before paint.
3. `useEffect` is scheduled to run **after paint** (asynchronously), so it doesn't block visual updates.
4. On the server, layout effects can't run (there's no layout), so React warns. Use `useEffect` or render client-only content.

### Code Example

A tooltip that positions itself without flicker:

```tsx
import { useLayoutEffect, useRef, useState, type ReactNode } from "react";

type TooltipProps = {
  targetRect: DOMRect; // the position of the element the tooltip belongs to
  children: ReactNode;
};

export function Tooltip({ targetRect, children }: TooltipProps) {
  const tooltipRef = useRef<HTMLDivElement>(null);
  const [tooltipHeight, setTooltipHeight] = useState(0);

  useLayoutEffect(() => {
    // Runs after the tooltip is in the DOM, but before the browser paints
    const { height } = tooltipRef.current!.getBoundingClientRect();
    setTooltipHeight(height); // triggers a synchronous re-render before paint
  }, []);

  let top = targetRect.top - tooltipHeight; // try to place it above
  if (top < 0) {
    top = targetRect.bottom;                  // not enough space: place it below
  }

  return (
    <div
      ref={tooltipRef}
      role="tooltip"
      style={{ position: "fixed", left: targetRect.left, top }}
    >
      {children}
    </div>
  );
}
```

### Code Explanation

1. **First render:** `tooltipHeight` is `0`, so `top` is computed as if the tooltip had no height.
2. **Commit:** the tooltip is inserted into the DOM at that temporary position.
3. **`useLayoutEffect`** runs **before paint**. It measures the real height (for example 40px) and calls `setTooltipHeight(40)`.
4. React **re-renders synchronously** with the correct height and recalculates `top` (above or below).
5. The browser paints **once**, with the final position.

If you replace `useLayoutEffect` with `useEffect`, step 3 happens **after** the first paint, so users may briefly see the tooltip in the wrong spot.

### Visual Diagram

```mermaid
sequenceDiagram
    participant R as React
    participant D as DOM
    participant L as useLayoutEffect
    participant P as Browser paint
    participant E as useEffect

    R->>D: commit DOM mutations
    R->>L: run layout effects (synchronous)
    L->>D: measure (getBoundingClientRect)
    L->>R: setState (optional)
    R->>D: re-render and commit synchronously
    D->>P: paint final frame (no flicker)
    P->>E: run passive effects (after paint)
    E->>R: setState here causes a SECOND paint
```

**Explanation:** layout effects run in the gap between DOM mutation and painting, so measurements and corrections are invisible to the user. Passive effects run after the paint. Any visual correction made there shows up as a second frame, which is the flicker.

### Real-World Example

- **Tooltips, popovers and dropdowns** that position themselves near an anchor (libraries like Floating UI use layout effects internally).
- **Auto-scrolling a chat** to the bottom before the new message is painted.
- **Measuring text** to decide whether to show a "Read more" button.
- **Animations** that need the start position (FLIP technique).

For data fetching, subscriptions, analytics and timers, use `useEffect`.

### Best Practices

- Default to `useEffect`.
- Use `useLayoutEffect` only for layout reads and immediate visual adjustments.
- Keep layout effect code fast.
- For SSR apps, render a safe fallback on the server, or render layout-dependent UI only on the client.
- Prefer CSS solutions (`position: sticky`, CSS anchor positioning, container queries) when they can avoid JavaScript measurement entirely.

### Common Mistakes

- Using `useLayoutEffect` for data fetching or other heavy work, which blocks painting.
- Using `useEffect` for measurements that change visible layout, which causes a flicker.
- Expecting `useLayoutEffect` to run on the server.
- Using `useInsertionEffect` in application code.

### Interview Tip

Explain the **timeline** (commit → layout effect → paint → effect), give the **tooltip flicker** example, and emphasize that `useLayoutEffect` **blocks paint**, so it should be the exception. Mentioning SSR behavior and `useInsertionEffect` for CSS-in-JS shows depth.

## Key Takeaways

- `useEffect` runs after paint. `useLayoutEffect` runs after DOM mutation but before paint.
- Use layout effects to measure and adjust layout without flicker.
- Layout effects block painting, so keep them rare and fast.
- Default to `useEffect` for everything else.
- `useInsertionEffect` is only for CSS-in-JS libraries.

## References

- [React – useLayoutEffect](https://react.dev/reference/react/useLayoutEffect)
- [React – useEffect](https://react.dev/reference/react/useEffect)
- [React – useInsertionEffect](https://react.dev/reference/react/useInsertionEffect)
- [React – Render and Commit](https://react.dev/learn/render-and-commit)
