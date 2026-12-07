# Question 16: How Do You Architect a Large-Scale React Application?

**Level:** Advanced

**Category:** Architecture

**Difficulty:** Senior / Staff

## Question

You're leading the frontend for a large product with many teams and hundreds of screens. How do you structure the React application: layers, module boundaries, state, data access, shared UI, tooling and governance, so it stays maintainable as it grows?

## Answer

A scalable React architecture focuses on **boundaries and ownership**, not on a specific folder template. Key decisions:

1. **Feature-based modules (vertical slices):** code is organized by **business domain** (`features/checkout`, `features/catalog`), each owning its UI, Hooks, data access, state and tests. Features expose a **public API** (`index.ts`) and don't import each other's internals.
2. **Layered dependencies:** `app` (routing, providers, composition) → `features` → `shared` (design system, utilities, API client). Dependencies point **one way** and are **enforced by lint rules** (for example `eslint-plugin-boundaries`, `import/no-restricted-paths`, Nx module boundaries).
3. **State by category:**
   - **Server state** → TanStack Query / RTK Query / RSC + framework loaders.
   - **URL state** → router (filters, pagination, tabs).
   - **Form state** → form library or Actions.
   - **Local UI state** → `useState` / `useReducer`, colocated.
   - **Global client state** (small) → Zustand / Redux Toolkit / Context.
4. **A data access layer:** typed API clients (generated from OpenAPI/GraphQL), query key factories, consistent error handling.
5. **A design system:** accessible primitives (often headless: Radix, React Aria) + tokens, documented in Storybook, consumed by all features.
6. **A framework and rendering strategy** chosen per route (Next.js, React Router framework mode, or Vite SPA).
7. **Quality infrastructure:** TypeScript strict mode, ESLint (including the React Hooks and React Compiler rules), testing pyramid (unit/integration with RTL + MSW, E2E with Playwright), visual regression, performance budgets, CI with affected-only builds.
8. **Scaling organization:** a **monorepo** (pnpm workspaces + Nx/Turborepo) with clear **ownership (CODEOWNERS)**. Micro-frontends **only** when independent deployment by autonomous teams is truly needed.
9. **Observability:** error tracking, Web Vitals, feature flags, structured logging.

The guiding principles: **high cohesion within features, low coupling between them, explicit contracts, and automated enforcement.**

### Detailed Explanation

#### Folder structure example

```text
src/
├── app/                      # composition root
│   ├── routes/               # route modules (or app/ in Next.js)
│   ├── providers.tsx         # QueryClient, theme, auth, i18n
│   └── router.tsx
├── features/
│   ├── catalog/
│   │   ├── api/              # queries, mutations, query keys, DTO mapping
│   │   ├── components/       # feature UI
│   │   ├── hooks/
│   │   ├── model/            # types, domain logic (pure functions), store slices
│   │   ├── routes/           # route-level components
│   │   └── index.ts          # PUBLIC API of the feature
│   ├── checkout/
│   └── account/
├── shared/
│   ├── ui/                   # design system primitives
│   ├── lib/                  # generic utilities (dates, formatting)
│   ├── api/                  # HTTP client, auth interceptors, error types
│   └── config/
└── test/                     # test utils, MSW handlers
```

#### Dependency rules

```text
app      → can import features, shared
features → can import shared, and other features ONLY via their public index (or not at all)
shared   → can import nothing above it
```

Cross-feature interactions go through: the **app layer** composing features, **shared events or stores**, **URL**, or explicit **public APIs**. Enforce this in CI.

#### Domain logic outside components

Keep business rules in **pure functions** (`model/pricing.ts`) that are easy to test and reuse (on the server too). Components orchestrate. Hooks connect components to data and state.

#### The data access layer

```ts
// features/catalog/api/queries.ts
export const productKeys = {
  all: ["products"] as const,
  list: (filters: ProductFilters) => [...productKeys.all, "list", filters] as const,
  detail: (id: string) => [...productKeys.all, "detail", id] as const,
};

export const productQueries = {
  list: (filters: ProductFilters) => queryOptions({
    queryKey: productKeys.list(filters),
    queryFn: ({ signal }) => api.get("/products", { params: filters, signal }).then(toProductList),
  }),
  detail: (id: string) => queryOptions({
    queryKey: productKeys.detail(id),
    queryFn: ({ signal }) => api.get(`/products/${id}`, { signal }).then(toProduct),
  }),
};
```

Query key factories + `queryOptions` give type-safe reuse in components, loaders (prefetching) and invalidation.

#### Cross-cutting concerns

| Concern | Approach |
|---|---|
| Auth | Session provider + route guards/loaders + server enforcement |
| Errors | Route-level error boundaries + `createRoot` error callbacks + monitoring |
| i18n | Message catalogs per feature, lazy-loaded |
| Feature flags | Provider + typed flag hooks, server-evaluated where possible |
| Analytics | Event layer with a typed schema, not scattered calls |
| Performance | Budgets in CI, route-level code splitting, React Compiler, profiling |
| Accessibility | Accessible design-system primitives + automated checks (axe) + manual audits |

#### Scaling teams

- **Monorepo:** shared tooling, atomic changes across packages, affected-only CI (Nx/Turborepo).
- **Packages:** `@acme/ui`, `@acme/api-client`, `@acme/eslint-config`.
- **Ownership:** CODEOWNERS per feature, ADRs (architecture decision records) for significant choices.
- **Micro-frontends:** consider only for independent deployment needs (see Question 17).

### How It Works Behind the Scenes

1. At build time, the bundler follows imports from each entry point, and feature boundaries determine how code can be split into chunks.
2. Lint rules (module boundaries) run on the import graph to block dependencies that break the layering.
3. At runtime, providers at the composition root supply shared services (query client, auth, theme) through Context to all features.
4. Monorepo tools compute an affected graph from changed files, so CI only builds and tests the impacted packages.

### Code Example

A feature module with a public API, boundary enforcement and composition at the app layer:

```ts
// src/features/cart/model/cart.ts — pure domain logic
export type CartLine = { productId: string; unitPriceCents: number; quantity: number };

export function cartTotalCents(lines: CartLine[], discountPercent = 0): number {
  const subtotal = lines.reduce((sum, line) => sum + line.unitPriceCents * line.quantity, 0);
  return Math.round(subtotal * (1 - discountPercent / 100));
}
```

```ts
// src/features/cart/api/cart-queries.ts — data access
import { queryOptions, useMutation, useQueryClient } from "@tanstack/react-query";
import { api } from "@/shared/api/client";
import type { CartLine } from "../model/cart";

export const cartKeys = { current: ["cart"] as const };

export const cartQuery = queryOptions({
  queryKey: cartKeys.current,
  queryFn: ({ signal }) => api.get<CartLine[]>("/cart", { signal }),
});

export function useAddToCart() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (line: Pick<CartLine, "productId" | "quantity">) => api.post("/cart/lines", line),
    onSettled: () => queryClient.invalidateQueries({ queryKey: cartKeys.current }),
  });
}
```

```tsx
// src/features/cart/components/AddToCartButton.tsx
import { Button } from "@/shared/ui/Button";
import { useAddToCart } from "../api/cart-queries";

export function AddToCartButton({ productId }: { productId: string }) {
  const addToCart = useAddToCart();
  return (
    <Button
      onClick={() => addToCart.mutate({ productId, quantity: 1 })}
      loading={addToCart.isPending}
    >
      Add to cart
    </Button>
  );
}
```

```ts
// src/features/cart/index.ts — PUBLIC API (everything else is private)
export { AddToCartButton } from "./components/AddToCartButton";
export { CartSummary } from "./components/CartSummary";
export { cartQuery } from "./api/cart-queries";
```

```tsx
// src/app/routes/product.tsx — composition at the app layer
import { ProductDetails } from "@/features/catalog";
import { AddToCartButton } from "@/features/cart";

export function ProductRoute({ productId }: { productId: string }) {
  return (
    <ProductDetails productId={productId} actions={<AddToCartButton productId={productId} />} />
  );
}
```

```js
// eslint.config.js — enforce boundaries (eslint-plugin-boundaries)
import boundaries from "eslint-plugin-boundaries";

export default [
  {
    plugins: { boundaries },
    settings: {
      "boundaries/elements": [
        { type: "app", pattern: "src/app/*" },
        { type: "feature", pattern: "src/features/*", capture: ["feature"] },
        { type: "shared", pattern: "src/shared/*" },
      ],
    },
    rules: {
      "boundaries/element-types": ["error", {
        default: "disallow",
        rules: [
          { from: "app", allow: ["feature", "shared"] },
          { from: "feature", allow: ["shared"] },
          { from: "shared", allow: ["shared"] },
        ],
      }],
    },
  },
];
```

### Code Explanation

- **`model/cart.ts`** holds business rules as pure functions: trivial to unit test, reusable on the server.
- **`api/cart-queries.ts`** encapsulates server state (query options, keys, mutations, invalidation). Components never call `fetch` directly.
- **`AddToCartButton`** combines shared UI with feature data logic.
- **`index.ts`** is the feature's **public API**. Other code imports only from `@/features/cart`.
- **The app layer** composes features: `ProductDetails` (catalog) receives `AddToCartButton` (cart) through a slot prop, so **catalog never imports cart**.
- **ESLint boundaries** make the architecture **enforceable** in CI: a feature importing another feature, or shared code importing a feature, fails the build.

### Visual Diagram

```mermaid
flowchart TD
    subgraph App["app layer (routing, providers, composition)"]
        Routes["Route modules"]
        Providers["Providers: QueryClient, auth, theme, i18n"]
    end
    subgraph Features["features (vertical slices)"]
        Catalog["catalog<br/>api, components, model, index.ts"]
        Cart["cart<br/>api, components, model, index.ts"]
        Account["account<br/>api, components, model, index.ts"]
    end
    subgraph Shared["shared"]
        UI["ui (design system)"]
        APIClient["api client, errors"]
        Lib["lib utilities"]
    end
    Routes --> Catalog
    Routes --> Cart
    Routes --> Account
    Catalog --> UI
    Cart --> UI
    Account --> UI
    Catalog --> APIClient
    Cart --> APIClient
    Account --> APIClient
    Catalog -.-x|"forbidden: import internals"| Cart
```

**Explanation:** dependencies flow downward: the app layer composes features, features depend on shared code, and shared code depends on nothing above it. Features don't reach into each other. When they need to cooperate, the app layer composes them through public APIs or slots. Lint rules enforce these arrows automatically.

### Real-World Example

A fintech company with 12 frontend teams had a single "components" folder with 900 files and frequent merge conflicts. Restructuring into a pnpm + Nx monorepo with feature libraries, a shared design system package, CODEOWNERS and module-boundary lint rules allowed teams to work independently. Affected-only CI cut pipeline time from 40 to 9 minutes. Micro-frontends were evaluated and rejected, because a monorepo with independent ownership solved the actual problems.

### Best Practices

- Organize by **feature/domain**, with explicit public APIs.
- **Enforce** boundaries with tooling, not documentation alone.
- Categorize state and use the right tool for each category.
- Keep domain logic in pure functions; keep components thin.
- Build on a shared, accessible design system.
- Invest in types, tests, performance budgets and observability early.
- Document key decisions in ADRs.

### Common Mistakes

- Organizing purely by type (`components/`, `hooks/`, `utils/`) at scale.
- One global store for everything, including server data.
- Features importing each other's internals (a "big ball of mud").
- Micro-frontends adopted for fashion rather than need.
- No automated enforcement, so the architecture decays.

### Interview Tip

Structure your answer around **boundaries (features, layers, public APIs)**, **state categories**, **data access**, **design system**, **tooling and enforcement**, and **team scaling**. Concrete examples (lint rules, query key factories, CODEOWNERS) and honest trade-offs (monorepo vs micro-frontends) show staff-level thinking.

## Key Takeaways

- Organize by feature with explicit public APIs and one-way dependencies.
- Enforce boundaries with lint rules and tooling.
- Use the right tool per state category, especially for server state.
- Keep business logic pure and testable; build on a shared design system.
- Scale teams with monorepos and ownership before considering micro-frontends.

## References

- [React – Thinking in React](https://react.dev/learn/thinking-in-react)
- [React – Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
- [TanStack Query – Query Options](https://tanstack.com/query/latest/docs/framework/react/guides/query-options)
- [eslint-plugin-boundaries](https://github.com/javierbrea/eslint-plugin-boundaries)
- [Nx – Enforce Module Boundaries](https://nx.dev/features/enforce-module-boundaries)
- [Feature-Sliced Design](https://feature-sliced.design/)
