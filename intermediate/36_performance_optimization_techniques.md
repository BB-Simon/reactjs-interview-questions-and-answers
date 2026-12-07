# Question 36: What Performance Optimization Techniques Do You Use in React?

**Level:** Intermediate

**Category:** Performance

**Difficulty:** Intermediate

## Question

What techniques do you use to optimize the performance of a React application? How do you find the bottleneck first, and which optimization fits which problem?

## Answer

Performance work follows a **measure → identify → fix → verify** loop. The main categories of problems and fixes:

| Problem | Typical fixes |
|---|---|
| **Too many re-renders** | State colocation, composition (`children`), `memo` + stable props, splitting contexts, selector-based stores, the **React Compiler** |
| **Expensive renders** | `useMemo` for heavy calculations, moving work out of render, Web Workers for CPU-heavy tasks |
| **Large lists / big DOM** | **Virtualization** (TanStack Virtual, react-window), pagination, infinite loading |
| **Janky interactions under load** | **`useTransition`**, **`useDeferredValue`**, debouncing or throttling input |
| **Large bundles / slow first load** | **Code splitting** (`lazy`, route-based), tree-shaking, removing heavy dependencies, analyzing bundles |
| **Slow data loading** | Caching (TanStack Query), **prefetching**, parallel requests (avoid waterfalls), server rendering or streaming, Server Components |
| **Layout shifts / slow images** | Image dimensions, modern formats, `loading="lazy"`, `fetchpriority`, skeletons with fixed sizes |
| **Memory leaks** | Effect cleanup, aborting requests, removing listeners |

Tools: **React DevTools Profiler** (what rendered, why and how long), **Chrome Performance panel**, **Lighthouse / Web Vitals** (LCP, INP, CLS) and **bundle analyzers**. Always measure in a **production build**.

### Detailed Explanation

#### Step 1: Measure

- **React DevTools → Profiler:** record an interaction, then inspect the flame graph (render time per component), the ranked chart and "Why did this render?"
- **Highlight updates** in React DevTools to see components flash as they render.
- **Chrome Performance panel:** long tasks, scripting vs layout vs paint time.
- **Web Vitals:** **INP** (Interaction to Next Paint) for responsiveness, **LCP** for loading, **CLS** for visual stability.
- `<Profiler onRender>` or the `web-vitals` library for production monitoring.

#### Step 2: Reduce unnecessary renders

1. **Move state down:** fast-changing state belongs in the smallest component that needs it.
2. **Lift content up:** pass static subtrees as `children` to stateful wrappers.
3. **`memo`** for expensive components with stable props, plus `useMemo`/`useCallback` for those props, or let the **React Compiler** do it.
4. **Context:** split by concern, separate state and dispatch, memoize values.
5. **Stores with selectors** (Redux, Zustand) and narrow selectors.

#### Step 3: Make necessary renders cheaper

- Precompute or index data instead of filtering huge arrays repeatedly.
- `useMemo` for expensive derived data.
- Avoid creating large objects during render if you can.
- Move CPU-intensive work (parsing, image processing) to a **Web Worker**.

#### Step 4: Render less DOM

**Virtualization** renders only visible rows:

```tsx
import { useVirtualizer } from "@tanstack/react-virtual";
// renders ~20 DOM rows instead of 10,000
```

Also consider pagination, "show more" and collapsing hidden sections. For content that is hidden but should keep its state (inactive tabs, back-navigation caches), React 19.2's `<Activity mode="hidden">` keeps the state while deprioritizing updates.

#### Step 5: Keep interactions responsive

```tsx
const [query, setQuery] = useState("");
const deferredQuery = useDeferredValue(query); // the input stays responsive, results lag behind
const results = useMemo(() => filterHuge(items, deferredQuery), [items, deferredQuery]);
```

Or mark expensive state updates as transitions with `startTransition`.

#### Step 6: Load less JavaScript

- Route-based code splitting and lazy-loading heavy widgets.
- Import only what you need (`import debounce from "lodash/debounce"`, or native APIs).
- Analyze the bundle (`rollup-plugin-visualizer`, `@next/bundle-analyzer`).
- Use Server Components (where available) to keep non-interactive code on the server.

#### Step 7: Load data smarter

- Cache and deduplicate (TanStack Query, RTK Query).
- Prefetch on hover or route intent.
- Fetch in parallel. Avoid waterfalls.
- Stream server-rendered HTML with Suspense.

#### The React Compiler

React Compiler v1.0 (stable since October 2025) automatically memoizes components, values and callbacks at build time. Many teams enable it first, then handle the remaining bottlenecks (lists, bundles, data) manually.

### How It Works Behind the Scenes

1. Each state update costs a **render** (calling components), a **diff** (reconciliation) and possibly a **commit** (DOM changes, layout and paint).
2. Bail-outs (`memo`, stable props, compiler caching) skip whole subtrees in the render phase.
3. Virtualization keeps the number of fibers and DOM nodes small, so every phase gets cheaper.
4. Concurrent features (transitions, deferred values) split non-urgent rendering into interruptible time slices so input stays responsive.

### Code Example

Optimizing a slow product filter page step by step:

```tsx
import { memo, useDeferredValue, useMemo, useRef, useState } from "react";
import { useVirtualizer } from "@tanstack/react-virtual";

type Product = { id: string; name: string; category: string; price: number };

// 1) Memoized row: re-renders only when its product changes
const ProductRow = memo(function ProductRow({ product }: { product: Product }) {
  return (
    <div className="row">
      {product.name} — {product.category} — ${product.price.toFixed(2)}
    </div>
  );
});

// 2) Virtualized list: renders only visible rows
function VirtualProductList({ products }: { products: Product[] }) {
  const parentRef = useRef<HTMLDivElement>(null);
  const virtualizer = useVirtualizer({
    count: products.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 36,
    overscan: 8,
  });

  return (
    <div ref={parentRef} style={{ height: 480, overflow: "auto" }}>
      <div style={{ height: virtualizer.getTotalSize(), position: "relative" }}>
        {virtualizer.getVirtualItems().map((item) => (
          <div
            key={products[item.index].id}
            style={{ position: "absolute", top: 0, left: 0, right: 0, transform: `translateY(${item.start}px)` }}
          >
            <ProductRow product={products[item.index]} />
          </div>
        ))}
      </div>
    </div>
  );
}

// 3) Search input stays responsive with useDeferredValue
export function ProductCatalog({ products }: { products: Product[] }) {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  // 4) Expensive filtering memoized on its real inputs
  const filtered = useMemo(() => {
    const q = deferredQuery.trim().toLowerCase();
    return q ? products.filter((p) => p.name.toLowerCase().includes(q)) : products;
  }, [products, deferredQuery]);

  return (
    <div>
      <input
        value={query}
        onChange={(event) => setQuery(event.target.value)}
        placeholder="Search 50,000 products"
        aria-label="Search products"
      />
      <p aria-live="polite">{filtered.length.toLocaleString()} results</p>
      <div style={{ opacity: isStale ? 0.6 : 1 }}>
        <VirtualProductList products={filtered} />
      </div>
    </div>
  );
}
```

### Code Explanation

- **Before:** typing re-filtered 50,000 products and rendered 50,000 rows on every keystroke, which froze the input.
- **`useDeferredValue(query)`:** the input updates immediately (urgent). The expensive list renders with a **deferred** value that React can interrupt if the user keeps typing. `isStale` dims the list while it catches up.
- **`useMemo`** recomputes the filter only when `products` or `deferredQuery` change, not on unrelated re-renders.
- **Virtualization** renders about 20 visible rows (plus overscan) instead of 50,000 DOM nodes.
- **`memo(ProductRow)`** skips re-rendering rows whose product didn't change while scrolling.
- With the React Compiler, `useMemo` and `memo` could be omitted. Virtualization and the deferred value would still be needed.

### Visual Diagram

```mermaid
flowchart TD
    M["Measure<br/>Profiler, Performance panel, Web Vitals"] --> I{"What is slow?"}
    I -->|"Many components re-render"| R1["Colocate state, children pattern,<br/>memo + stable props, React Compiler"]
    I -->|"A single render is expensive"| R2["useMemo, move work out of render,<br/>Web Worker"]
    I -->|"Too many DOM nodes"| R3["Virtualize / paginate"]
    I -->|"Input lags during big updates"| R4["useDeferredValue / useTransition"]
    I -->|"Slow first load"| R5["Code splitting, smaller deps,<br/>SSR / streaming / RSC"]
    I -->|"Slow data"| R6["Cache, prefetch, parallel requests"]
    R1 --> V["Verify with a production build"]
    R2 --> V
    R3 --> V
    R4 --> V
    R5 --> V
    R6 --> V
    V --> M
```

**Explanation:** performance work starts with measurement, then matches the **type** of bottleneck to the right technique. Every fix is verified with a production build, and the loop repeats. Applying random optimizations without identifying the bottleneck often adds complexity without benefit.

### Real-World Example

An internal analytics tool had an INP of over 500 ms when typing in filters. The Profiler showed that the whole page re-rendered because the filter state lived in `App`, and the results table rendered 8,000 rows. Fixes: colocate filter state, `useDeferredValue` for results, and virtualize the table. INP dropped below 100 ms. Later, enabling the React Compiler removed most manual `useCallback`s with no regression.

### Best Practices

- Measure in **production builds**, with CPU throttling, on realistic data.
- Fix the **architecture** first (state placement, composition), then memoize.
- Virtualize long lists. Split code by route.
- Use concurrent features for expensive, non-urgent updates.
- Track Web Vitals (INP, LCP, CLS) in production.
- Consider enabling the React Compiler.

### Common Mistakes

- Optimizing without measuring.
- "Memo everything" without stable props.
- Profiling only in development mode (Strict Mode double renders, dev checks).
- Ignoring bundle size and data waterfalls while focusing only on re-renders.
- Debouncing everything instead of using transitions or deferred values where they fit better.

### Interview Tip

Structure your answer: **measure first**, then **categories of bottlenecks**, each with **targeted techniques**, then **verify**. Name the tools (Profiler, Performance panel, Web Vitals, bundle analyzer) and modern features (`useDeferredValue`, `useTransition`, React Compiler, `<Activity>`). Interviewers value a methodical approach over a list of tricks.

## Key Takeaways

- Measure before optimizing, using production builds.
- Reduce re-renders with state colocation, composition and memoization (or the React Compiler).
- Virtualize large lists, and split bundles by route.
- Use `useDeferredValue`/`useTransition` to keep interactions responsive.
- Optimize data loading with caching, prefetching and parallel requests.

## References

- [React – React Developer Tools (Profiler)](https://react.dev/learn/react-developer-tools)
- [React – Profiler](https://react.dev/reference/react/Profiler)
- [React – useDeferredValue](https://react.dev/reference/react/useDeferredValue)
- [React – useTransition](https://react.dev/reference/react/useTransition)
- [React – React Compiler](https://react.dev/learn/react-compiler)
- [React – Activity](https://react.dev/reference/react/Activity)
- [web.dev – Web Vitals](https://web.dev/articles/vitals)
- [TanStack Virtual](https://tanstack.com/virtual/latest)
