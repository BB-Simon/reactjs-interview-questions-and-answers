# Question 38: What Is the React Compiler and How Does It Change Performance Optimization?

**Level:** Advanced

**Category:** Performance / Tooling

**Difficulty:** Senior

## Question

What does the React Compiler do, how does it work, what are its requirements (Rules of React), how do you adopt it in an existing codebase, and how does it change the way you use `useMemo`, `useCallback` and `memo`?

## Answer

The **React Compiler** (stable **v1.0, October 2025**) is a **build-time tool** (Babel plugin, with integrations for Vite, Next.js, Expo/React Native and others) that **automatically memoizes** components and Hooks. It analyzes your code's data flow and inserts fine-grained caching so that:

- **Components skip re-rendering** when their inputs haven't changed (like `memo`, but automatic).
- **Expensive values and JSX** are reused when their dependencies haven't changed (like `useMemo`).
- **Callbacks keep stable identities** (like `useCallback`).
- It can memoize **conditionally and at finer granularity** than manual memoization (e.g. after an early return, or individual JSX elements).

Requirements: your code must follow the **Rules of React** — pure render functions, no mutation of props/state, Hooks called unconditionally at the top level, no reading/writing refs during render. When the compiler detects code it can't safely optimize, it **skips that component** (bails out) rather than breaking it.

Adoption:
1. Install `babel-plugin-react-compiler` (or enable it in your framework) and the ESLint rules in **`eslint-plugin-react-hooks`** (the compiler-powered rules ship there in v6+/v7).
2. Fix reported Rules of React violations.
3. Roll out **incrementally** (`compilationMode: "annotation"` with `"use memo"` directives, or by directory), and use `"use no memo"` to opt out problematic components temporarily.
4. Works with **React 17, 18 and 19** (17/18 need the `react-compiler-runtime` package and the `target` option).

Effect on manual memoization: in compiled code, `useMemo`, `useCallback` and `memo` are **mostly unnecessary for performance**. Keep them when you need **guaranteed identity semantics** (e.g. a value used as an effect dependency where re-running would be wrong) — the docs recommend `useMemo`/`useCallback` as an escape hatch in such cases. Don't rush to delete existing memoization; removing it can change compiler output.

### Detailed Explanation

#### What the compiler outputs (conceptually)

```tsx
// Source
function ProductCard({ product, onAdd }) {
  const price = formatPrice(product.price);
  return <Card title={product.name} price={price} onClick={() => onAdd(product.id)} />;
}
```

```js
// Compiled (simplified): a per-component cache array from useMemoCache (exposed via react/compiler-runtime)
function ProductCard({ product, onAdd }) {
  const $ = _c(7);
  let price;
  if ($[0] !== product.price) { price = formatPrice(product.price); $[0] = product.price; $[1] = price; }
  else { price = $[1]; }
  let handleClick;
  if ($[2] !== onAdd || $[3] !== product.id) { handleClick = () => onAdd(product.id); $[2] = onAdd; $[3] = product.id; $[4] = handleClick; }
  else { handleClick = $[4]; }
  let t0;
  if ($[5] !== price || ...) { t0 = <Card ... />; ... }
  return t0;
}
```

When inputs are unchanged, the compiler returns the **same JSX element object**, and React skips re-rendering that subtree — which is how it achieves `memo`-like behavior.

#### Rules of React the compiler relies on

- **Components and Hooks are pure**: same inputs → same output; no side effects during render.
- **Props and state are immutable**: never mutate them; create new objects.
- **Values passed to JSX and Hooks are not mutated afterwards.**
- **Hooks rules**: top-level, unconditional, only in components/Hooks.
- **Refs**: not read or written during render (except lazy initialization).

#### Common bail-out causes

```tsx
function Bad({ items }) {
  items.sort();                         // ❌ mutates a prop
  const ref = useRef(0);
  ref.current++;                        // ❌ writes a ref during render
  return <List items={items} count={ref.current} />;
}
```

The ESLint plugin reports these with explanations.

#### Compiler + concurrent features

The compiler reduces **unnecessary** work; concurrent features (`useTransition`, `useDeferredValue`) manage **necessary** expensive work. Virtualization and code splitting remain separate concerns. The compiler doesn't make a slow algorithm fast.

#### Configuration options (selected)

| Option | Purpose |
|---|---|
| `compilationMode: "infer"` (default) | Compile components and Hooks detected by naming conventions |
| `compilationMode: "annotation"` | Compile only functions with `"use memo"` (gradual adoption) |
| `target: "18"` / `"17"` | Emit code for older React with `react-compiler-runtime` |
| `panicThreshold` | Whether to fail the build on compiler errors (default: skip problem components) |
| `sources` / file filters | Limit compilation to certain paths |

#### Verifying

- React DevTools shows a **"Memo ✨" badge** on compiled components.
- Profile before/after to confirm reduced renders.

### How It Works Behind the Scenes

1. The compiler (a Babel plugin) parses each component or Hook into a control-flow graph and an SSA-based intermediate representation.
2. It infers which values are reactive (derived from props, state or context) and groups computations into **reactive scopes** with their dependencies.
3. For each scope, it emits code that checks dependencies against a per-component cache (`useMemoCache` via `react/compiler-runtime`) and reuses cached values or JSX when unchanged.
4. If validation finds a Rules of React violation, it skips that function and leaves the original code untouched.

### Code Example

Setting up the compiler with Vite, linting, and a component that benefits without manual memoization:

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [
    react({
      babel: {
        plugins: [
          ["babel-plugin-react-compiler", {
            // Gradual rollout example: only compile files under src/features/dashboard
            sources: (filename: string) => filename.includes("src/features/dashboard"),
          }],
        ],
      },
    }),
  ],
});
```

```js
// eslint.config.js — compiler-powered diagnostics live in eslint-plugin-react-hooks
import reactHooks from "eslint-plugin-react-hooks";

export default [
  reactHooks.configs.flat.recommended, // includes Rules of React checks used by the compiler
];
```

```tsx
// src/features/dashboard/Dashboard.tsx — written WITHOUT useMemo/useCallback/memo
import { useState } from "react";

type Order = { id: string; customer: string; totalCents: number; status: "open" | "shipped" };

function summarize(orders: Order[]) {
  // expensive-ish derived data
  return {
    revenueCents: orders.reduce((sum, o) => sum + o.totalCents, 0),
    openCount: orders.filter((o) => o.status === "open").length,
  };
}

function OrderRow({ order, onShip }: { order: Order; onShip: (id: string) => void }) {
  return (
    <tr>
      <td>{order.customer}</td>
      <td>{(order.totalCents / 100).toFixed(2)}</td>
      <td>
        {order.status === "open" ? <button onClick={() => onShip(order.id)}>Ship</button> : "Shipped"}
      </td>
    </tr>
  );
}

export function Dashboard({ initialOrders }: { initialOrders: Order[] }) {
  const [orders, setOrders] = useState(initialOrders);
  const [note, setNote] = useState(""); // unrelated, frequently changing state

  const summary = summarize(orders); // compiler caches this until `orders` changes

  function ship(id: string) {        // compiler keeps this function stable while `setOrders` is stable
    setOrders((prev) => prev.map((o) => (o.id === id ? { ...o, status: "shipped" } : o)));
  }

  return (
    <section>
      <textarea value={note} onChange={(e) => setNote(e.target.value)} aria-label="Notes" />
      <p>
        Revenue: ${(summary.revenueCents / 100).toFixed(2)} · Open orders: {summary.openCount}
      </p>
      <table>
        <tbody>
          {orders.map((order) => (
            <OrderRow key={order.id} order={order} onShip={ship} />
          ))}
        </tbody>
      </table>
    </section>
  );
}
```

```tsx
// Escape hatches
function LegacyWidget() {
  "use no memo"; // temporarily opt this component out while fixing a Rules of React violation
  // ...
}

function OptInComponent() {
  "use memo"; // opt in when using compilationMode: "annotation"
  // ...
}
```

### Code Explanation

- **Vite config** adds the Babel plugin; the `sources` filter enables the compiler for one feature first (incremental rollout).
- **ESLint** (`eslint-plugin-react-hooks` recommended config) reports code that breaks the Rules of React, which would cause the compiler to skip a component.
- **`Dashboard`** has no manual memoization. Typing in the notes textarea changes `note`, but the compiler:
  - Reuses `summary` (cached on `orders`).
  - Keeps `ship` stable and reuses each `<OrderRow>` element whose `order` didn't change, so **rows don't re-render** on keystrokes.
- Without the compiler, achieving this would require `useMemo(summarize)`, `useCallback(ship)` and `memo(OrderRow)`.
- **`"use no memo"` / `"use memo"`** directives control compilation per function during migration.

### Visual Diagram

```mermaid
flowchart LR
    Src["Source code<br/>(plain components and Hooks)"] --> Lint["ESLint: Rules of React checks"]
    Src --> Compiler["React Compiler (Babel plugin)<br/>data-flow analysis"]
    Compiler --> Check{"Follows Rules of React?"}
    Check -->|"Yes"| Opt["Insert fine-grained caching<br/>values, callbacks, JSX"]
    Check -->|"No"| Skip["Bail out: leave component unoptimized"]
    Opt --> Out["Compiled output<br/>(react/compiler-runtime cache)"]
    Skip --> Out
    Out --> Runtime["Runtime: unchanged inputs reuse cached JSX,<br/>React skips subtree re-render"]
```

**Explanation:** the compiler analyzes each component and Hook at build time. If the code follows the Rules of React, it inserts caching for derived values, callbacks and JSX; otherwise it safely leaves that component as is. At runtime, unchanged inputs return cached JSX elements, so React skips re-rendering those parts of the tree.

### Real-World Example

Meta has used the compiler in production (for example on Instagram and Quest Store), reporting faster initial loads and interactions. A team adopting it in a large dashboard first enabled the ESLint rules and fixed about 60 violations (mutating props in sorts, reading refs during render), then enabled the compiler per directory. Re-render counts during typing dropped sharply in the Profiler, and the team stopped writing new `useCallback`s, while keeping a few `useMemo`s for effect-dependency stability.

### Best Practices

- Follow the Rules of React; enable the lint rules first.
- Roll out incrementally (by directory or annotation mode) and profile.
- Don't add new manual memoization for performance in compiled code; keep it for semantic identity needs.
- Don't mass-delete existing memoization without testing.
- Combine with state colocation, virtualization and code splitting — the compiler isn't a silver bullet.

### Common Mistakes

- Expecting the compiler to fix slow algorithms, huge DOMs or large bundles.
- Ignoring lint violations (components silently stay unoptimized).
- Mutating props/state, reading refs in render.
- Assuming it's runtime magic; it's build-time code transformation.
- Removing `useMemo` that was protecting effect dependencies, causing effects to re-run.

### Interview Tip

Explain **what it automates** (memo, useMemo, useCallback), **how** (build-time data-flow analysis, cached JSX), **requirements** (Rules of React, lint), **adoption strategy** (incremental, directives, older React targets), and **limits** (doesn't replace architecture or concurrent features). Mentioning **v1.0 stability (October 2025)** shows you're current.

## Key Takeaways

- The React Compiler automatically memoizes components, values and callbacks at build time.
- It requires code that follows the Rules of React; otherwise it skips components.
- Adopt incrementally with lint rules, directory filters or `"use memo"` / `"use no memo"`.
- Manual memoization becomes mostly unnecessary, except for identity guarantees.
- It complements, not replaces, good state architecture, virtualization and code splitting.

## References

- [React – React Compiler](https://react.dev/learn/react-compiler)
- [React – React Compiler: Introduction](https://react.dev/learn/react-compiler/introduction)
- [React – React Compiler: Incremental Adoption](https://react.dev/learn/react-compiler/incremental-adoption)
- [React Blog – React Compiler v1.0](https://react.dev/blog/2025/10/07/react-compiler-1)
- [React – Rules of React](https://react.dev/reference/rules)
- [React – Compiler configuration](https://react.dev/reference/react-compiler/configuration)
