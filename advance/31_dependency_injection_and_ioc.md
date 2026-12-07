# Question 31: How Do You Apply Dependency Injection and Inversion of Control in React?

**Level:** Advanced

**Category:** Architecture / Design Patterns

**Difficulty:** Senior

## Question

React has no built-in DI container. How do you apply dependency injection (DI) and inversion of control (IoC) in React apps — for API clients, analytics, feature flags, storage or logging — to improve testability and decouple features? What are the options and trade-offs?

## Answer

**Dependency injection** means a component or Hook **receives the services it depends on** from outside instead of importing and constructing them directly. **Inversion of control** means the framework or a parent decides **what implementation** is used and **when** code runs (React itself is IoC: you provide components, React calls them).

DI options in React:

| Technique | How | Best for |
|---|---|---|
| **Props** | Pass the dependency (`fetchUser`, `onSave`, `formatter`) as a prop | Leaf components, explicit and simple |
| **Context as a service container** | Provide service implementations at the root (`<ServicesProvider services={...}>`); consume via Hooks (`useApi()`) | App-wide services: API clients, analytics, feature flags, logger, i18n |
| **Composition / slots** | Parent injects UI (`renderItem`, `children`, `actions={<X/>}`) | UI-level IoC, decoupling features |
| **Hook injection** | Components call Hooks that resolve dependencies from Context | Hiding wiring from components |
| **Module-level injection** (bundler aliases, `vi.mock`) | Replace modules at build or test time | Tests and environment-specific builds (use sparingly) |
| **Framework mechanisms** | Router loaders/actions with `context`, React Router middleware context, server request context | Server-side services per request |

Benefits: **testability** (inject fakes instead of mocking modules), **environment flexibility** (mock API in Storybook, real in production), **decoupling** (features depend on interfaces, not implementations), **per-tenant/per-request** configuration.

Trade-offs: indirection makes code harder to follow; Context-based services must be **stable** (memoized) to avoid re-renders; over-abstracting small apps adds ceremony.

### Detailed Explanation

#### Interfaces first

```ts
export interface AnalyticsService {
  track(event: string, properties?: Record<string, unknown>): void;
}
export interface UserApi {
  getUser(id: string, signal?: AbortSignal): Promise<User>;
}
```

Features depend on the **interface**. Implementations (Segment, console logger, in-memory fake) are chosen at the composition root.

#### The composition root

The app's entry point (or a root layout) is the **one place** that wires implementations:

```tsx
const services = createServices({ env: import.meta.env.MODE });
createRoot(el).render(<ServicesProvider value={services}><App /></ServicesProvider>);
```

#### Context as a service container: stable values

Services rarely change, so the context value should be created **once** (module level, `useState` initializer or `useMemo`). Then consumers never re-render due to the provider.

#### Typed accessors

```ts
export function useServices() {
  const services = use(ServicesContext); // React 19: use() can read context (even conditionally)
  if (!services) throw new Error("useServices must be used within <ServicesProvider>");
  return services;
}
export const useAnalytics = () => useServices().analytics;
```

#### Testing with DI

```tsx
render(
  <ServicesProvider value={{ ...defaultFakes, userApi: { getUser: async () => fakeUser } }}>
    <UserProfile id="1" />
  </ServicesProvider>
);
```

No module mocking, no network. MSW is still great for testing the real HTTP client; DI is great for testing UI behavior against service contracts.

#### Inversion of control in UI

Instead of `Catalog` importing `Cart` (coupling features), the app injects the cart UI into catalog's slot:

```tsx
<ProductCard product={p} actions={<AddToCartButton productId={p.id} />} />
```

#### Scope: global vs nested providers

Context allows **scoped overrides**: a subtree can get a different implementation (for example, a "preview mode" API client in an admin preview panel, or a different logger per micro-frontend).

#### Server side

On the server, avoid module-level singletons that hold **per-request** data (user, tenant) — they leak across requests. Use per-request context (framework request context, React Router middleware context, or passing services through loaders). React's `cache()` scopes memoization to a request.

### How It Works Behind the Scenes

1. Context providers store the current value on a stack during rendering. `use(Context)`/`useContext` reads the nearest provided value.
2. A stable value (same object reference) never triggers re-renders in consumers, so service containers created once are free after the first render.
3. Nested providers override the value for their subtree only, which enables scoped implementations (tests, previews, tenants).
4. React itself is IoC: it decides when components render and when effects run, while your code supplies the functions.

### Code Example

A service container with typed interfaces, environment-specific implementations, Hooks and a test using fakes:

```ts
// services/types.ts
export type User = { id: string; name: string };

export interface UserApi {
  getUser(id: string, signal?: AbortSignal): Promise<User>;
}
export interface Analytics {
  track(event: string, properties?: Record<string, unknown>): void;
}
export interface FeatureFlags {
  isEnabled(flag: "newProfile" | "betaSearch"): boolean;
}
export type Services = { userApi: UserApi; analytics: Analytics; flags: FeatureFlags };
```

```ts
// services/create-services.ts — composition root helpers
import type { Services } from "./types";

export function createServices(env: "production" | "development" | "test"): Services {
  const userApi = {
    async getUser(id: string, signal?: AbortSignal) {
      const res = await fetch(`/api/users/${encodeURIComponent(id)}`, { signal });
      if (!res.ok) throw new Error(`Failed to load user ${id}`);
      return res.json();
    },
  };

  const analytics =
    env === "production"
      ? { track: (event: string, props?: Record<string, unknown>) => navigator.sendBeacon("/analytics", JSON.stringify({ event, props })) }
      : { track: (event: string, props?: Record<string, unknown>) => console.debug("[analytics]", event, props) };

  const enabled = new Set(env === "production" ? ["newProfile"] : ["newProfile", "betaSearch"]);
  const flags = { isEnabled: (flag: string) => enabled.has(flag) };

  return { userApi, analytics, flags };
}
```

```tsx
// services/ServicesProvider.tsx
import { createContext, use, type ReactNode } from "react";
import type { Services } from "./types";

const ServicesContext = createContext<Services | null>(null);

export function ServicesProvider({ services, children }: { services: Services; children: ReactNode }) {
  // React 19: <Context value> works as a provider
  return <ServicesContext value={services}>{children}</ServicesContext>;
}

export function useServices(): Services {
  const services = use(ServicesContext);
  if (!services) throw new Error("useServices must be used within <ServicesProvider>.");
  return services;
}

export const useUserApi = () => useServices().userApi;
export const useAnalytics = () => useServices().analytics;
export const useFlags = () => useServices().flags;
```

```tsx
// features/profile/UserProfile.tsx — depends on interfaces only
import { useQuery } from "@tanstack/react-query";
import { useAnalytics, useFlags, useUserApi } from "@/services/ServicesProvider";

export function UserProfile({ id }: { id: string }) {
  const userApi = useUserApi();
  const analytics = useAnalytics();
  const flags = useFlags();

  const { data: user, isPending, isError } = useQuery({
    queryKey: ["users", id],
    queryFn: ({ signal }) => userApi.getUser(id, signal),
  });

  if (isPending) return <p>Loading…</p>;
  if (isError) return <p role="alert">Could not load the profile.</p>;

  return (
    <section>
      <h1>{user.name}</h1>
      {flags.isEnabled("newProfile") && <p>Welcome to the new profile page!</p>}
      <button onClick={() => analytics.track("profile_follow_clicked", { userId: id })}>Follow</button>
    </section>
  );
}
```

```tsx
// main.tsx — composition root
import { createRoot } from "react-dom/client";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { createServices } from "@/services/create-services";
import { ServicesProvider } from "@/services/ServicesProvider";
import { App } from "./App";

const services = createServices(import.meta.env.PROD ? "production" : "development"); // created once
const queryClient = new QueryClient();

createRoot(document.getElementById("root")!).render(
  <ServicesProvider services={services}>
    <QueryClientProvider client={queryClient}>
      <App />
    </QueryClientProvider>
  </ServicesProvider>
);
```

```tsx
// features/profile/UserProfile.test.tsx — inject fakes, no module mocks
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { expect, it, vi } from "vitest";
import { ServicesProvider } from "@/services/ServicesProvider";
import type { Services } from "@/services/types";
import { UserProfile } from "./UserProfile";

it("tracks follow clicks for the loaded user", async () => {
  const track = vi.fn();
  const services: Services = {
    userApi: { getUser: async (id) => ({ id, name: "Ada Lovelace" }) },
    analytics: { track },
    flags: { isEnabled: () => false },
  };

  render(
    <ServicesProvider services={services}>
      <QueryClientProvider client={new QueryClient({ defaultOptions: { queries: { retry: false } } })}>
        <UserProfile id="42" />
      </QueryClientProvider>
    </ServicesProvider>
  );

  expect(await screen.findByRole("heading", { name: "Ada Lovelace" })).toBeInTheDocument();
  await userEvent.click(screen.getByRole("button", { name: /follow/i }));
  expect(track).toHaveBeenCalledWith("profile_follow_clicked", { userId: "42" });
});
```

### Code Explanation

- **Interfaces** (`UserApi`, `Analytics`, `FeatureFlags`) define contracts; features import only types and Hooks.
- **`createServices`** builds environment-specific implementations (beacon analytics in production, console logging in development).
- **`ServicesProvider`** uses React 19's `<Context value>` provider syntax; `useServices` uses `use(Context)` and throws a clear error if the provider is missing.
- **The composition root** (`main.tsx`) creates services **once** at module level, so the context value is stable and never triggers re-renders.
- **`UserProfile`** depends on interfaces through Hooks; it doesn't know whether it's talking to a real API or a fake.
- **The test** injects simple fakes and a spy, without `vi.mock` or network setup, and asserts behavior.

### Visual Diagram

```mermaid
flowchart TD
    Root["Composition root (main.tsx)<br/>createServices(env)"] --> Provider["ServicesProvider<br/>(stable context value)"]
    Provider --> Hooks["useUserApi, useAnalytics, useFlags"]
    Hooks --> Feature["UserProfile<br/>depends on interfaces"]
    subgraph Implementations
        Prod["Production: fetch API, beacon analytics"]
        Dev["Development: console analytics, all flags"]
        Test["Test: fakes and spies"]
    end
    Prod -.-> Root
    Dev -.-> Root
    Test -.->|"test render"| Provider
```

**Explanation:** the composition root chooses implementations and provides them once through Context. Features consume services through typed Hooks that depend on interfaces, not concrete modules. Tests or Storybook can supply different implementations at the provider level without changing feature code.

### Real-World Example

A white-label banking app served multiple banks with different analytics vendors, feature sets and API gateways. A per-tenant service container injected at the root (based on the domain) let the same feature code run for every tenant. Tests and Storybook used in-memory fakes, removing hundreds of brittle `jest.mock` calls and making component tests 3x faster.

### Best Practices

- Define **interfaces** for cross-cutting services.
- Wire implementations in a single **composition root**.
- Keep provided service objects **stable** (created once).
- Expose **typed Hooks** with helpful errors for missing providers.
- Inject **fakes** in tests and stories instead of module mocking.
- Use per-request scoping on the server; never store per-user data in module singletons.

### Common Mistakes

- Creating service objects inside render (new context value every render).
- One giant context containing frequently changing state and services together.
- Over-abstracting small apps (DI for a single fetch call).
- Module singletons holding per-request data on the server.
- Using DI to hide unclear ownership instead of designing clear module boundaries.

### Interview Tip

Explain DI as **"receive dependencies, don't construct them"**, show **Context as a service container** with a **composition root**, and highlight **testability** and **environment/tenant flexibility**. Mention **stable values**, **scoped overrides** and **server-side per-request scoping**.

## Key Takeaways

- DI in React is done through props, Context-based service containers, composition and Hooks.
- Features depend on interfaces; the composition root chooses implementations.
- Stable context values avoid unnecessary re-renders.
- DI makes tests and stories simpler than module mocking.
- Scope per-request services on the server.

## References

- [React – Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [React – createContext](https://react.dev/reference/react/createContext)
- [React – use](https://react.dev/reference/react/use)
- [React Blog – React 19: `<Context>` as a provider](https://react.dev/blog/2024/12/05/react-19#context-as-a-provider)
- [Martin Fowler – Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html)
