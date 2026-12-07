# Question 29: What Is the Container and Presentational Components Pattern?

**Level:** Intermediate

**Category:** Design Patterns

**Difficulty:** Intermediate

## Question

What are container ("smart") and presentational ("dumb") components? Is this pattern still relevant with Hooks, and how does it relate to separation of concerns and single responsibility?

## Answer

The pattern splits components by responsibility:

- **Presentational (dumb) components** handle **how things look**. They receive data and callbacks through **props**, render UI, and have **no knowledge of data sources** (APIs, stores, routing). They may keep small **UI-only state** (like "is this dropdown open?").
- **Container (smart) components** handle **how things work**. They **fetch data, connect to stores, handle business logic**, and pass the results to presentational components.

Benefits: **separation of concerns**, **reusability** (presentational components work anywhere), **easier testing** (render presentational components with props, and test logic separately) and a **clear design-system boundary**.

**With Hooks**, the original strict split (popularized in 2015) became less necessary. **Custom Hooks** now often play the "container" role:

```tsx
function UserProfilePage({ userId }: { userId: string }) {
  const { data: user, isPending } = useUser(userId); // logic in a Hook
  if (isPending) return <ProfileSkeleton />;
  return <UserProfileCard user={user} />;           // presentational
}
```

The **principle** (separate data and logic from presentation) is still very relevant. The **rigid folder split** ("containers/" vs "components/") is rarely used anymore.

### Detailed Explanation

#### Characteristics

| | Presentational | Container |
|---|---|---|
| Concern | UI and markup, styling | Data, behavior, side effects |
| Data source | Props only | APIs, stores, context, router |
| State | Only UI state (if any) | Business and server state |
| Reusable across features | ✅ High | ❌ Usually feature-specific |
| Testing | Render with props (Storybook, RTL) | Mock APIs and stores, test behavior |
| Examples | `UserCard`, `DataTable`, `Button` | `UserCardContainer`, `OrdersPage` |

#### Modern interpretation with Hooks

1. **Logic → custom Hooks** (`useOrders`, `useCheckout`).
2. **Page or feature components** call Hooks and compose presentational pieces.
3. **Presentational components** live in a design system or shared folder.

This gives the same separation without extra wrapper components.

#### Single responsibility and separation of concerns

- **Single responsibility:** a component should have **one reason to change**. A `ProductCard` shouldn't change because the API endpoint moved, and a data Hook shouldn't change because the design changed.
- **Separation of concerns:** split by **what changes together**. In React, that is usually by **feature** (logic and UI of the cart together), with **presentation** extracted when it is reusable.

#### When not to split

- Small, one-off components where splitting adds files and indirection without benefit.
- When the "presentational" part would only ever be used by one container. Keep them together until reuse appears.

#### Server Components angle

In frameworks with **React Server Components**, a similar split appears naturally:
- **Server Components** fetch data (container-like, with direct database or API access).
- **Client Components** handle interactivity and presentation.

### How It Works Behind the Scenes

1. React has no special support for this pattern: it's a way to split one component into two fibers with different responsibilities.
2. The container component owns data fetching and state, and re-renders when they change.
3. It passes plain props to the presentational component, which renders UI from props only.
4. In modern React, custom Hooks (or Server Components) usually replace the container layer.

### Code Example

A product list split into logic (Hook), container (page) and presentational components:

```tsx
// features/products/useProducts.ts: "container logic" as a Hook
import { useQuery } from "@tanstack/react-query";

export type Product = { id: string; name: string; price: number; imageUrl: string };

export function useProducts(category: string) {
  return useQuery({
    queryKey: ["products", category],
    queryFn: async (): Promise<Product[]> => {
      const response = await fetch(`/api/products?category=${encodeURIComponent(category)}`);
      if (!response.ok) throw new Error("Failed to load products");
      return response.json();
    },
  });
}
```

```tsx
// components/ui/ProductGrid.tsx: presentational (no data fetching, no store)
import type { Product } from "@/features/products/useProducts";

type ProductGridProps = {
  products: Product[];
  onAddToCart: (productId: string) => void;
};

export function ProductGrid({ products, onAddToCart }: ProductGridProps) {
  if (products.length === 0) return <p>No products in this category.</p>;

  return (
    <ul className="product-grid">
      {products.map((product) => (
        <li key={product.id} className="product-card">
          <img src={product.imageUrl} alt="" width={160} height={160} />
          <h3>{product.name}</h3>
          <p>${product.price.toFixed(2)}</p>
          <button onClick={() => onAddToCart(product.id)}>Add to cart</button>
        </li>
      ))}
    </ul>
  );
}
```

```tsx
// features/products/ProductsPage.tsx: container (wires data and behavior)
import { useSearchParams } from "react-router";
import { useProducts } from "./useProducts";
import { useCartStore } from "@/features/cart/cartStore";
import { ProductGrid } from "@/components/ui/ProductGrid";

export function ProductsPage() {
  const [searchParams] = useSearchParams();
  const category = searchParams.get("category") ?? "all";
  const { data, isPending, error } = useProducts(category);
  const addToCart = useCartStore((state) => state.add);

  if (isPending) return <p aria-busy="true">Loading products…</p>;
  if (error) return <p role="alert">{error.message}</p>;

  return <ProductGrid products={data} onAddToCart={addToCart} />;
}
```

### Code Explanation

- **`useProducts`** encapsulates **how** products are fetched and cached (TanStack Query). If the API changes, only this Hook changes.
- **`ProductGrid`** is **pure presentation**: given products and a callback, it renders the grid and an empty state. It can be used in Storybook, on other pages or in tests with fake data.
- **`ProductsPage`** is the **container**: it reads the category from the URL, uses the data Hook and the cart store, handles loading and error states, and passes plain data down.
- The `alt=""` on the product image marks it as decorative, because the product name is already in the `<h3>`.
- Testing:
  - `ProductGrid`: render with an array and assert that clicking calls `onAddToCart` with the right id.
  - `ProductsPage`: mock the API (for example with MSW) and test loading, error and success.

### Visual Diagram

```mermaid
flowchart TD
    URL["URL search params"] --> Page["ProductsPage (container)"]
    Hook["useProducts (data Hook)"] --> Page
    Store["Cart store"] --> Page
    API[("Products API")] --> Hook
    Page -->|"props: products, onAddToCart"| Grid["ProductGrid (presentational)"]
    Grid -->|"onAddToCart(id)"| Page
    Story["Storybook / tests"] -->|"fake props"| Grid
```

**Explanation:** the container gathers inputs from the URL, data Hooks and stores, and passes **plain props** to the presentational component. The presentational component doesn't know where the data came from, so Storybook and tests can drive it with fake props. Data and behavior concerns stay in the container and the Hooks.

### Real-World Example

A company's design system team maintains presentational components (`DataTable`, `Card`, `EmptyState`). Product teams build containers and Hooks that connect those components to APIs and business rules. When the design team restyles `DataTable`, no data logic changes. When the backend changes an endpoint, no visual components change.

### Best Practices

- Keep presentational components free of data fetching, global stores and routing.
- Put business and data logic in custom Hooks, and compose in page or feature components.
- Pass **callbacks and plain data** to presentational components.
- Don't split prematurely. Extract when reuse or complexity demands it.
- Document presentational components in Storybook.

### Common Mistakes

- Treating the pattern as a strict rule and creating wrapper components for everything.
- "Presentational" components that secretly call `useQuery` or read global stores.
- Containers that also contain large amounts of markup and styling.
- Passing giant objects when a component needs only a few fields.

### Interview Tip

Explain the **original pattern**, then show you understand **how Hooks changed it** (custom Hooks as containers). Connect it to **single responsibility**, **testability**, **design systems** and even the **Server/Client Component** split. That shows both historical context and modern practice.

## Key Takeaways

- Presentational components render UI from props. Containers handle data and behavior.
- The principle (separate logic from presentation) is still valuable.
- Custom Hooks now commonly replace container components.
- The split improves reuse, testing and design-system boundaries.
- Avoid rigid or premature splitting.

## References

- [React – Thinking in React](https://react.dev/learn/thinking-in-react)
- [React – Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [React – Keeping Components Pure](https://react.dev/learn/keeping-components-pure)
- [Dan Abramov – Presentational and Container Components (with 2019 update)](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0)
