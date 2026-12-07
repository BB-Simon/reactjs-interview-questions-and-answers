# Question 11: When Is Memoization Useful, and When Is It Unnecessary?

**Level:** Intermediate

**Category:** Performance

**Difficulty:** Intermediate

## Question

Developers often wrap everything in `memo`, `useMemo` and `useCallback`. When does memoization actually help, when is it unnecessary or even harmful, and how does the React Compiler change this?

## Answer

Memoization is useful when **all** of these are true:

1. There is **real, measurable work** to skip: an expensive calculation, or a large or slow component subtree.
2. The inputs are **often unchanged** between renders, so the cache actually gets hit.
3. Something **depends on referential equality**: a `memo` component, a dependency array, or an external API that compares references.

It is **unnecessary or harmful** when:

- The work is cheap. Comparing dependencies and storing the cache costs time and memory too.
- The inputs change on every render, so the cache never hits.
- Nobody compares the reference (for example, `useCallback` for a function passed to a plain `<button>`).
- It hides a **design problem** that state colocation or composition would fix better.
- It makes code harder to read and maintain, and adds **stale value bugs** when dependencies are wrong.

The **React Compiler** (stable v1.0 since October 2025) memoizes components and values **automatically at build time**, and more precisely than manual code. In projects that use it, most hand-written `memo`/`useMemo`/`useCallback` can be removed. Keep manual memoization only as an escape hatch, for example to control effect dependencies precisely.

### Detailed Explanation

#### The cost of memoization

```tsx
const label = useMemo(() => `${firstName} ${lastName}`, [firstName, lastName]);
```

On each render, React must: store the dependency array, compare each dependency with `Object.is`, and keep the old value in memory. Concatenating two strings is **cheaper** than all of that. This memoization makes the component (slightly) slower and harder to read.

#### A decision checklist

| Question | If "no" |
|---|---|
| Did I measure a performance problem (Profiler, slow interactions)? | Don't memoize yet |
| Is the calculation or subtree expensive (≥ 1 ms, large lists, charts)? | Probably not worth it |
| Do the inputs usually stay the same between renders? | The cache won't hit |
| Does something compare this reference (`memo`, deps)? | `useCallback`/`useMemo` for identity is pointless |
| Can I fix it by moving state down or passing `children`? | Prefer that fix |

#### Better first steps than memoization

1. **State colocation:** move fast-changing state into the smallest component that needs it.
2. **Composition:** pass static subtrees as `children` so a stateful wrapper doesn't re-render them.
3. **Avoid unnecessary effects** that cause extra renders.
4. **Virtualize** long lists. This is often the real fix for slow lists.
5. **Transitions / `useDeferredValue`** for expensive updates that can wait.
6. **Fix slow rendering code**, such as inefficient algorithms or heavy work during render.

#### When memoization is clearly right

- **Expensive derived data:** sorting or filtering thousands of items.
- **Context provider values:** keep the value object stable so all consumers don't re-render.
- **Stable callbacks returned from custom Hooks:** consumers may put them in dependency arrays.
- **Props passed to memoized heavy components:** charts, editors, maps.
- **Values used in effect dependencies** that would otherwise re-run effects every render (though moving them inside the effect is often better).

#### The React Compiler

```tsx
// You write:
function ProductPage({ products, filter }: Props) {
  const visible = products.filter((p) => p.category === filter);
  const handleBuy = (id: string) => buy(id);
  return <ProductGrid items={visible} onBuy={handleBuy} />;
}

// The compiler outputs code roughly equivalent to memoizing `visible`, `handleBuy`
// and the <ProductGrid> element, each keyed on its real inputs.
```

How it works:
- A Babel plugin (`babel-plugin-react-compiler`) analyzes your components and Hooks.
- It caches values and JSX at a **fine-grained level**, even conditionally, which manual Hooks can't do.
- It relies on your code following the **Rules of React** (pure components, immutable props and state). Code that breaks the rules is skipped, and the ESLint plugin reports it.
- It works with React 17, 18 and 19 (via `react-compiler-runtime` for versions before 19).

What it means for interviews: *"With the compiler, I write plain code and let it memoize. Without it, I memoize only where profiling shows a benefit."*

### How It Works Behind the Scenes

1. Memoization trades **memory and comparison cost** (storing values, checking deps every render) for **skipped work**.
2. `memo` only helps if props are referentially stable, which usually requires `useMemo`/`useCallback` in the parent.
3. Skipping a component also skips its entire subtree, which is where the big wins come from.
4. The React Compiler applies this caching automatically and more granularly, so manual memoization is mostly for identity guarantees.

### Code Example

Over-memoized vs reasonable code:

```tsx
import { memo, useCallback, useMemo, useState } from "react";

// ❌ Over-memoized: every Hook here adds cost without benefit
function ProfileHeaderOver({ firstName, lastName }: { firstName: string; lastName: string }) {
  const fullName = useMemo(() => `${firstName} ${lastName}`, [firstName, lastName]); // cheap work
  const handleClick = useCallback(() => alert(fullName), [fullName]);               // passed to a DOM element
  const style = useMemo(() => ({ fontWeight: "bold" }), []);                         // could be a module constant
  return <h1 style={style} onClick={handleClick}>{fullName}</h1>;
}

// ✅ Simple and just as fast
const headerStyle = { fontWeight: "bold" } as const;

function ProfileHeader({ firstName, lastName }: { firstName: string; lastName: string }) {
  const fullName = `${firstName} ${lastName}`;
  return <h1 style={headerStyle} onClick={() => alert(fullName)}>{fullName}</h1>;
}

// ✅ Memoization justified: expensive work and a memoized heavy child
type Point = { x: number; y: number };
const ScatterPlot = memo(function ScatterPlot({ points }: { points: Point[] }) {
  // imagine an expensive canvas/SVG render of thousands of points
  return <svg aria-label={`Scatter plot with ${points.length} points`} />;
});

function Analytics({ rawData }: { rawData: number[][] }) {
  const [hoveredLabel, setHoveredLabel] = useState("");

  const points = useMemo(
    () => rawData.map(([x, y]) => ({ x: Math.log(x + 1), y: Math.sqrt(y) })), // tens of thousands of rows
    [rawData]
  );

  return (
    <>
      <p onMouseMove={() => setHoveredLabel("chart")}>Hovering: {hoveredLabel}</p>
      <ScatterPlot points={points} />
    </>
  );
}

export { ProfileHeaderOver, ProfileHeader, Analytics };
```

### Code Explanation

- **`ProfileHeaderOver`**: `useMemo` for string concatenation, `useCallback` for a handler passed to a native `<h1>` (React doesn't compare handlers on DOM elements to skip work), and `useMemo` for a constant object. All of that is overhead.
- **`ProfileHeader`**: the same behavior with plain code. The style object is a module-level constant, so it is created once.
- **`Analytics`**: transforming tens of thousands of rows is expensive, and `ScatterPlot` is heavy. Hover updates re-render `Analytics` often, but `points` keeps the same reference, so the memoized `ScatterPlot` skips. Here memoization clearly pays off.

### Visual Diagram

```mermaid
flowchart TD
    A["Slow interaction found?"] -->|"No"| Stop["Do not memoize"]
    A -->|"Yes"| B["Profile: what is slow?"]
    B --> C{"Can state be moved down<br/>or content passed as children?"}
    C -->|"Yes"| Fix1["Restructure components"]
    C -->|"No"| D{"Expensive calculation?"}
    D -->|"Yes"| UM["useMemo the calculation"]
    D -->|"No"| E{"Expensive child re-rendering<br/>with same props?"}
    E -->|"Yes"| MEMO["memo the child +<br/>stabilize object and function props"]
    E -->|"No"| F{"Long list?"}
    F -->|"Yes"| V["Virtualize / paginate"]
    F -->|"No"| T["Consider useTransition /<br/>useDeferredValue"]
    Compiler["React Compiler enabled"] -.->|"automates useMemo / memo / useCallback"| UM
    Compiler -.-> MEMO
```

**Explanation:** start from a measured problem. Prefer structural fixes (moving state, composition) first. Use `useMemo` for expensive calculations and `memo` plus stable props for expensive children. Virtualize long lists, and use concurrent features when work can be deferred. The React Compiler automates the memoization branches.

### Real-World Example

A team noticed typing lag in a CRM form. The Profiler showed that every keystroke re-rendered a 2,000-row customer table on the same page. Wrapping every component in `memo` barely helped, because inline callbacks broke it. The real fix was moving the form's state into the form component (state colocation) and virtualizing the table. Later, they enabled the React Compiler and deleted most of the manual `useCallback` calls.

### Best Practices

- **Measure first** with React DevTools Profiler and browser performance tools.
- Prefer **restructuring** over memoization.
- Memoize **expensive** work and **identity-sensitive** values only.
- Keep dependency arrays correct (use the ESLint rule).
- Adopt the **React Compiler** for automatic, precise memoization where possible.

### Common Mistakes

- "Memoize everything" policies.
- `useCallback` without a `memo` consumer or dependency array.
- `memo` components that receive new objects or `children` on every render.
- Measuring in development mode only. Development builds are slower and Strict Mode double-renders, so confirm in production builds.
- Using memoization to hide impure rendering or side effects.

### Interview Tip

Show **judgment**: memoization has a cost, it requires reference-sensitive consumers to help, and structural fixes often work better. Mentioning the **React Compiler v1.0** and how it changes the default answer ("write plain code, let the compiler optimize") signals current knowledge.

## Key Takeaways

- Memoize only expensive work or identity-sensitive values, after measuring.
- Memoization has overhead and can introduce stale value bugs.
- Prefer state colocation, composition and virtualization first.
- `useCallback` is pointless without a consumer that compares references.
- The React Compiler automates most memoization.

## References

- [React – useMemo: Should you add useMemo everywhere?](https://react.dev/reference/react/useMemo#should-you-add-usememo-everywhere)
- [React – memo: Should you add memo everywhere?](https://react.dev/reference/react/memo#should-you-add-memo-everywhere)
- [React – React Compiler](https://react.dev/learn/react-compiler)
- [React Blog – React Compiler v1.0](https://react.dev/blog/2025/10/07/react-compiler-1)
