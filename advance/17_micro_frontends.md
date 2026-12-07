# Question 17: What Are Micro-Frontends, and When Should You Use Them with React?

**Level:** Advanced

**Category:** Architecture

**Difficulty:** Senior / Staff

## Question

What are micro-frontends? What integration approaches exist (build-time, Module Federation, runtime composition, iframes, server-side composition), how do you handle shared dependencies like React, routing, state and design systems, and what are the trade-offs?

## Answer

**Micro-frontends** split a frontend into **independently developed, tested and deployed applications**, each owned by an autonomous team (usually aligned to a business domain), that are **composed** into one product for users.

Integration approaches:

| Approach | How | Pros | Cons |
|---|---|---|---|
| **Build-time packages** (npm) | Each MFE is a package, the host builds them together | Simple, type-safe, one bundle | **No independent deployment** (host must rebuild) |
| **Module Federation** (webpack/Rspack, Vite plugins) | Host loads remote modules at **runtime** from separately deployed builds; shared singletons (React) | Independent deploys, shared deps, React-native composition | Runtime version risks, complex config, debugging |
| **Runtime JS composition** (single-spa, custom loader) | Shell mounts each app into a DOM node | Framework-agnostic | Larger overhead, multiple roots |
| **Web Components** | MFEs exposed as custom elements | Framework-agnostic, standard | Prop/event bridging, SSR complexity |
| **iframes** | Each MFE in an iframe | Strong isolation (security, CSS, JS) | Poor UX integration, performance, accessibility, routing |
| **Server-side / edge composition** | Server assembles HTML fragments (route-based: each path served by a different app) | Simple, fast, SEO-friendly | Full page loads between apps, limited shared state |

**When to use:** many teams (often 5+) that need **independent release cycles**, distinct domains, or **incremental migration** from a legacy stack. **When not to:** small/medium teams, a single product team, or when a **well-structured monorepo** solves the coordination problem. Micro-frontends add runtime complexity, duplicate dependencies, UX inconsistency risk and operational overhead.

### Detailed Explanation

#### Shared dependencies (React must be a singleton)

Two copies of React break Hooks ("Invalid hook call") and Context. With Module Federation:

```js
shared: {
  react: { singleton: true, requiredVersion: "^19.0.0" },
  "react-dom": { singleton: true, requiredVersion: "^19.0.0" },
}
```

Teams must coordinate major React upgrades, which limits true independence.

#### Communication between micro-frontends

Prefer **loose coupling**:
- **URL / routing** (the most robust shared state).
- **Props/callbacks** at the composition boundary (host passes data to remotes).
- **Custom DOM events** or a tiny typed **event bus** for cross-app notifications ("cart updated").
- **Backend as the source of truth** (each MFE fetches what it needs).

Avoid a **shared global store** across MFEs: it recreates the coupling you were trying to remove.

#### Routing

- **Top-level routing** in the shell: `/catalog/*` → catalog MFE, `/checkout/*` → checkout MFE.
- Each MFE handles its **sub-routes** internally.
- Coordinate history: use a single router in the host and pass a base path, or use the browser History API carefully.

#### Design consistency

A **shared design system** package (versioned), shared design tokens (CSS variables) and lint rules. Without them, the product looks like several different apps.

#### Performance

- Risk of downloading multiple framework copies or duplicate libraries.
- Use shared singletons, set performance budgets per MFE, and lazy-load remotes per route.

#### Failure isolation

Wrap each remote in an **error boundary** and a **Suspense** boundary, so a failing or slow remote doesn't break the whole page.

#### Decision checklist

1. Do teams **need** to deploy independently, and does a monorepo with good CI not solve it?
2. Are domains clearly separable with few cross-cutting interactions?
3. Is there platform capacity to maintain the shell, shared libraries and infrastructure?
4. Is incremental migration of a legacy app a goal?

If most answers are "no," choose a **modular monolith** (Question 16).

### How It Works Behind the Scenes

1. With Module Federation, each remote build publishes a manifest (or `remoteEntry.js`) describing its exposed modules and shared dependencies.
2. At runtime, the host loads the remote's manifest, negotiates shared singletons (one React version), then loads the exposed module's chunks on demand.
3. `lazy(() => import("remote/Widget"))` makes the remote a normal lazy component, so Suspense and error boundaries handle loading and failures.
4. Each remote renders into the host's React tree (shared React), so Context, events and state behave as if it were local code.

### Code Example

A React host loading a remote checkout widget via Module Federation, with error and loading isolation:

```ts
// checkout-app/rsbuild.config.ts (remote) — conceptual Module Federation config
import { defineConfig } from "@rsbuild/core";
import { pluginReact } from "@rsbuild/plugin-react";
import { pluginModuleFederation } from "@module-federation/rsbuild-plugin";

export default defineConfig({
  plugins: [
    pluginReact(),
    pluginModuleFederation({
      name: "checkout",
      exposes: { "./CheckoutWidget": "./src/CheckoutWidget.tsx" },
      shared: {
        react: { singleton: true, requiredVersion: "^19.0.0" },
        "react-dom": { singleton: true, requiredVersion: "^19.0.0" },
      },
    }),
  ],
});
```

```ts
// host-app/rsbuild.config.ts (host)
pluginModuleFederation({
  name: "host",
  remotes: { checkout: "checkout@https://checkout.example.com/mf-manifest.json" },
  shared: {
    react: { singleton: true, requiredVersion: "^19.0.0" },
    "react-dom": { singleton: true, requiredVersion: "^19.0.0" },
  },
});
```

```tsx
// host-app/src/CheckoutSlot.tsx
import { Component, lazy, Suspense, type ReactNode } from "react";

// Typed contract between host and remote (shared types package in practice)
type CheckoutWidgetProps = { cartId: string; onOrderPlaced: (orderId: string) => void };

const CheckoutWidget = lazy(
  () => import("checkout/CheckoutWidget") as Promise<{ default: React.ComponentType<CheckoutWidgetProps> }>
);

class RemoteErrorBoundary extends Component<{ fallback: ReactNode; children: ReactNode }, { failed: boolean }> {
  state = { failed: false };
  static getDerivedStateFromError() {
    return { failed: true };
  }
  componentDidCatch(error: unknown) {
    console.error("Remote 'checkout' failed:", error); // report to monitoring
  }
  render() {
    return this.state.failed ? this.props.fallback : this.props.children;
  }
}

export function CheckoutSlot({ cartId }: { cartId: string }) {
  return (
    <RemoteErrorBoundary fallback={<p>Checkout is temporarily unavailable. <a href="/checkout">Try the full page</a>.</p>}>
      <Suspense fallback={<p>Loading checkout…</p>}>
        <CheckoutWidget
          cartId={cartId}
          onOrderPlaced={(orderId) => {
            // Loose coupling: notify other parts of the page through a DOM event
            window.dispatchEvent(new CustomEvent("order:placed", { detail: { orderId } }));
          }}
        />
      </Suspense>
    </RemoteErrorBoundary>
  );
}
```

### Code Explanation

- **The remote** (checkout team) exposes `CheckoutWidget` and declares React as a **shared singleton**. It is deployed independently to its own URL.
- **The host** declares the remote's manifest URL and the same shared singletons, so only one React instance exists.
- **`lazy(() => import("checkout/CheckoutWidget"))`** loads the remote code at runtime, only when the slot renders.
- **`Suspense`** handles loading. **`RemoteErrorBoundary`** isolates failures (network errors, remote crashes) and offers a fallback link.
- **The props contract** (`CheckoutWidgetProps`) should live in a shared, versioned types package, so breaking changes are caught.
- **`CustomEvent`** notifies other MFEs (for example the cart badge) without a shared store.
- The configuration shown uses Rsbuild's Module Federation plugin. Webpack, Rspack and Vite have equivalent setups.

### Visual Diagram

```mermaid
flowchart TD
    User["Browser"] --> Shell["Host / shell app<br/>routing, layout, auth, design system"]
    Shell -->|"/catalog/*"| Catalog["Catalog MFE<br/>(team A, own deploy)"]
    Shell -->|"/checkout/*"| Checkout["Checkout MFE<br/>(team B, own deploy)"]
    Shell -->|"widget slot"| Reco["Recommendations MFE<br/>(team C, own deploy)"]
    Shared["Shared singletons<br/>react, react-dom, design system"] -.-> Catalog
    Shared -.-> Checkout
    Shared -.-> Reco
    Checkout -->|"CustomEvent order:placed"| Bus["Browser events / URL"]
    Bus --> Catalog
    CDN1[("CDN: catalog build")] --> Catalog
    CDN2[("CDN: checkout build")] --> Checkout
```

**Explanation:** the shell owns top-level concerns and composes micro-frontends by route or slot. Each MFE is built and deployed independently to its own location, while React and the design system are shared singletons. Communication happens through URLs and browser events rather than a shared store, keeping teams decoupled.

### Real-World Example

A large retailer migrated from a legacy AngularJS app by wrapping it in a shell and progressively replacing sections with React micro-frontends (the "strangler fig" pattern). Each domain team (search, product, checkout, account) deployed several times a day without coordinating releases. Costs: a dedicated platform team maintaining the shell, the shared design system and Module Federation configuration, plus careful coordination when upgrading React itself.

### Best Practices

- Adopt micro-frontends only for clear organizational or migration reasons.
- Split by **business domain**, not by technical layer.
- Share React and the design system as **singletons**; keep other shared dependencies minimal.
- Communicate through URL, props at boundaries and events; avoid shared global stores.
- Isolate failures with error and Suspense boundaries.
- Version and type the contracts between host and remotes.
- Set performance budgets per micro-frontend.

### Common Mistakes

- Using micro-frontends for a single team ("resume-driven architecture").
- Multiple React copies in the page.
- Tight coupling through a shared Redux store.
- Inconsistent UX because there is no shared design system.
- Splitting by technical layer (header MFE, footer MFE) instead of domain.

### Interview Tip

Show balance: explain the **integration options** and their trade-offs, the **singleton problem**, **communication patterns**, **failure isolation**, and then say **when not** to use micro-frontends, recommending a modular monolith first. That judgment is what interviewers look for.

## Key Takeaways

- Micro-frontends enable independent development and deployment per team or domain.
- Module Federation, runtime composition, Web Components, iframes and server composition are the main approaches.
- React must be a shared singleton; coordinate major upgrades.
- Communicate through URL and events; isolate failures with boundaries.
- Prefer a well-structured monorepo unless independent deployment is truly required.

## References

- [Martin Fowler – Micro Frontends](https://martinfowler.com/articles/micro-frontends.html)
- [Module Federation – Documentation](https://module-federation.io/)
- [webpack – Module Federation](https://webpack.js.org/concepts/module-federation/)
- [single-spa – Documentation](https://single-spa.js.org/docs/getting-started-overview)
- [React – lazy](https://react.dev/reference/react/lazy)
- [React – Error boundaries](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)
