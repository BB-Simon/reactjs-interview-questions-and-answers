# Question 34: How Should You Organize a React Project?

**Level:** Basic

**Category:** Architecture / Project Organization

**Difficulty:** Beginner

## Question

How do you organize files and folders in a React project? What is the difference between type-based and feature-based structure, and what conventions help a project stay maintainable?

## Answer

React does not enforce a folder structure, but good organization makes code **easy to find, change and delete**. The two most common approaches are:

- **Type-based (grouping by file type):** `components/`, `hooks/`, `services/`, `utils/`, `pages/`. This is simple and fine for **small** apps, but related files end up scattered as the app grows.
- **Feature-based (grouping by domain or feature):** `features/auth/`, `features/cart/`, `features/products/`. Each feature contains its own components, hooks, API calls and types. This **scales better** for medium and large apps and teams.

Most real projects use a **hybrid**: a feature-based structure for business logic plus shared folders for truly reusable pieces (`components/ui`, `lib`, `hooks`).

Key principles:
- **Colocate** files that change together (a component, its styles, tests and hooks).
- Keep **shared** code generic, and keep **feature** code in its feature.
- Avoid deep nesting (2–3 levels is enough).
- Use consistent **naming conventions**.

### Detailed Explanation

#### Option 1: Type-based (small apps)

```text
src/
├── components/
│   ├── Button.tsx
│   ├── Navbar.tsx
│   └── ProductCard.tsx
├── hooks/
│   └── useCart.ts
├── pages/
│   ├── HomePage.tsx
│   └── CartPage.tsx
├── services/
│   └── api.ts
├── utils/
│   └── formatPrice.ts
├── App.tsx
└── main.tsx
```

**Pros:** easy to understand at the beginning.
**Cons:** changing the "cart" feature means editing files in five folders. `components/` grows to hundreds of files.

#### Option 2: Feature-based (medium and large apps)

```text
src/
├── app/                      # App-wide setup
│   ├── App.tsx
│   ├── router.tsx
│   └── providers.tsx         # QueryClientProvider, ThemeProvider...
├── features/
│   ├── auth/
│   │   ├── components/
│   │   │   ├── LoginForm.tsx
│   │   │   └── LoginForm.test.tsx
│   │   ├── hooks/useAuth.ts
│   │   ├── api/authApi.ts
│   │   ├── types.ts
│   │   └── index.ts          # Public API of the feature
│   ├── cart/
│   │   ├── components/CartSummary.tsx
│   │   ├── hooks/useCart.ts
│   │   ├── store/cartStore.ts
│   │   └── index.ts
│   └── products/
│       ├── components/ProductCard.tsx
│       ├── api/productsApi.ts
│       └── index.ts
├── components/               # Shared, generic UI (no business logic)
│   └── ui/
│       ├── Button.tsx
│       ├── Modal.tsx
│       └── Input.tsx
├── hooks/                    # Shared generic hooks (useDebounce, useMediaQuery)
├── lib/                      # Configured libraries (apiClient, queryClient)
├── utils/                    # Pure helper functions
├── types/                    # Global shared types
├── pages/ or routes/         # Route components that compose features
└── main.tsx
```

**Pros:** everything about one feature is in one place. Features can be owned by different teams and deleted cleanly. Dependencies between features are visible.
**Cons:** you need discipline: rules about what can import what.

#### Feature public APIs

Each feature exposes only what others need through `index.ts`:

```ts
// features/cart/index.ts
export { CartSummary } from "./components/CartSummary";
export { useCart } from "./hooks/useCart";
export type { CartItem } from "./types";
```

Other code imports `from "@/features/cart"`, not from deep internal paths. This keeps internals free to change. Be careful: large barrel files can slow down some bundlers and dev servers, so keep them small and focused.

#### Dependency direction

A healthy rule:

```text
shared (components/ui, lib, utils)  ←  features  ←  app / pages
```

- Shared code must **not** import from features.
- Features should avoid importing each other's internals.
- Pages and routes **compose** features.

Tools like ESLint `import/no-restricted-paths` or `eslint-plugin-boundaries` can enforce this.

#### Naming conventions

| Item | Convention | Example |
|---|---|---|
| Components | PascalCase | `ProductCard.tsx` |
| Hooks | camelCase with `use` | `useCart.ts` |
| Utilities | camelCase | `formatPrice.ts` |
| Tests | same name + `.test` | `ProductCard.test.tsx` |
| Constants | UPPER_SNAKE_CASE inside files | `MAX_ITEMS` |

#### Framework conventions

Frameworks add their own structure. **Next.js App Router** uses `app/` with `page.tsx`, `layout.tsx`, `loading.tsx` and `error.tsx`. **React Router framework mode** uses route modules in `app/routes/`. Combine these with a `features/` folder for business logic.

#### Tooling for a new project

Use **Vite** (`npm create vite@latest`) for client-side apps, or a framework (Next.js, React Router) for full-stack apps. Create React App was **deprecated in 2025** and should not be used for new projects. Add TypeScript, ESLint (with `eslint-plugin-react-hooks`) and Prettier from the start, and configure a path alias like `@/` for clean imports.

### How It Works Behind the Scenes

1. Bundlers (Vite, webpack, Rspack) build a **module graph** starting from your entry file and following imports. Folder layout itself doesn't change runtime behavior.
2. Structure affects **coupling**: what can import what, how changes ripple, and how well code splitting can separate features.
3. Path aliases (`@/features/...`) are resolved by the bundler and TypeScript using config settings.
4. Lint rules (import boundaries) can enforce the dependency direction that the folder structure is meant to express.

### Visual Diagram

```mermaid
flowchart TD
    App["app/<br/>router, providers"] --> Pages["pages / routes<br/>compose features"]
    Pages --> Auth["features/auth"]
    Pages --> Cart["features/cart"]
    Pages --> Products["features/products"]
    Auth --> Shared["shared layer<br/>components/ui, hooks, lib, utils"]
    Cart --> Shared
    Products --> Shared
    Cart -->|"public API only (index.ts)"| Products
```

**Explanation:** dependencies flow **downward**. The app layer sets up providers and routing. Pages compose features. Features use the shared layer. Shared code never depends on features. When one feature needs another, it imports only through the other feature's public `index.ts`. This keeps coupling low and makes features easy to change or remove.

### Real-World Example

A SaaS product with billing, users, reports and notifications. Each area is a feature folder owned by a different team. The shared `components/ui` folder holds the design system. When the company removes the old "reports" feature, deleting `features/reports/` and its route is almost the whole job, because nothing else reached into its internals.

### Best Practices

- Start simple. Move to a feature-based structure as the app grows.
- Colocate tests, styles and hooks with the component or feature that uses them.
- Keep shared components free of business logic.
- Define and enforce import boundaries.
- Use path aliases (`@/features/cart`) instead of `../../../`.
- Keep the structure flat and predictable. Avoid five or more nested folders.

### Common Mistakes

- A giant `components/` folder with hundreds of unrelated files.
- Shared "utils" that secretly depend on a specific feature.
- Features importing each other's internals, which creates hidden coupling and circular dependencies.
- Reorganizing everything up front before knowing the app's real shape.
- Starting new projects with Create React App.

### Interview Tip

Describe **type-based vs feature-based** structure with trade-offs, explain **colocation** and **dependency direction**, and say that structure should **evolve** with the app. Interviewers want to see that you think about maintainability and team scaling, not just folder names.

## Key Takeaways

- React doesn't enforce a structure. Choose one that fits the app's size.
- Type-based is fine for small apps. Feature-based scales for larger apps and teams.
- Colocate related files and expose feature public APIs.
- Dependencies should flow from app → features → shared.
- Use Vite or a framework for new projects, not Create React App.

## References

- [React – Creating a React App](https://react.dev/learn/creating-a-react-app)
- [React – Build a React App from Scratch](https://react.dev/learn/build-a-react-app-from-scratch)
- [React – Importing and Exporting Components](https://react.dev/learn/importing-and-exporting-components)
- [React Blog – Sunsetting Create React App](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)
- [Next.js – Project Structure](https://nextjs.org/docs/app/getting-started/project-structure)
