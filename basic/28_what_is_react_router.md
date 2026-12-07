# Question 28: What Is React Router?

**Level:** Basic

**Category:** Routing

**Difficulty:** Beginner

## Question

What is React Router, why do we need it, and how do you set up basic routes, links, URL parameters and programmatic navigation?

## Answer

**React Router** is the most widely used routing library for React. It maps **URLs to components**, so different "pages" can be shown in a single-page application without full page reloads. It keeps the UI in sync with the browser URL and supports:

- Declaring **routes** (`/`, `/products`, `/products/:id`).
- **Navigation** with `<Link>`/`<NavLink>` and programmatic navigation with `useNavigate()`.
- **Dynamic URL parameters** (`useParams`) and **query strings** (`useSearchParams`).
- **Nested routes and layouts** (`<Outlet />`).
- **404 / catch-all** routes.

React Router v7 (the current major version) can be used in three **modes**:

1. **Declarative mode:** `<BrowserRouter>` + `<Routes>`/`<Route>`. Simple client-side routing.
2. **Data mode:** `createBrowserRouter` + `RouterProvider`, with **loaders** and **actions** for data loading and mutations.
3. **Framework mode:** a full-stack framework (the successor of Remix) with file-based route modules, server rendering and code splitting.

In v7 you import from **`react-router`**. `react-router-dom` still exists as a re-export for older code.

### Detailed Explanation

#### Why routing is needed in an SPA

An SPA has one HTML page. Without a router, the URL never changes, users cannot bookmark or share specific views, and the browser's back button does not work as expected. A router:

1. Reads the current URL.
2. Renders the component that matches it.
3. Updates the URL with the History API when the user navigates, without reloading the page.
4. Listens to back/forward navigation (the `popstate` event).

#### Core building blocks (declarative mode)

| API | Purpose |
|---|---|
| `<BrowserRouter>` | Provides routing using the browser's History API |
| `<Routes>` / `<Route path element>` | Declares which component renders for which path |
| `<Link to>` | Navigation link without a reload |
| `<NavLink>` | A `Link` that knows whether it is active (for styling) |
| `useNavigate()` | Navigate in code (after a form submit, for example) |
| `useParams()` | Read dynamic segments like `:id` |
| `useSearchParams()` | Read and update the query string (`?page=2`) |
| `<Outlet />` | Where nested child routes render inside a layout |
| `<Navigate to>` | Redirect while rendering |

### How It Works Behind the Scenes

1. The router listens to URL changes (the History API's `popstate`, plus its own `navigate` calls).
2. On each location change, it **matches** the URL against the route configuration and builds the list of matched routes (parent → child).
3. It renders the matched route elements, nesting children through `<Outlet />`.
4. `<Link>` renders a real `<a>`, but intercepts clicks to call `history.pushState` instead of reloading the page. In data mode, loaders run before rendering.

### Code Example

```tsx
// main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router";
import App from "./App";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>
);
```

```tsx
// App.tsx
import { Routes, Route, NavLink, Outlet, useParams, useNavigate, useSearchParams } from "react-router";

function Layout() {
  return (
    <>
      <nav>
        <NavLink to="/" end>Home</NavLink>{" | "}
        <NavLink to="/products">Products</NavLink>
      </nav>
      <main>
        <Outlet /> {/* child routes render here */}
      </main>
    </>
  );
}

function Home() {
  return <h1>Welcome</h1>;
}

function ProductList() {
  const [searchParams, setSearchParams] = useSearchParams();
  const sort = searchParams.get("sort") ?? "name";

  return (
    <>
      <h1>Products (sorted by {sort})</h1>
      <button onClick={() => setSearchParams({ sort: "price" })}>Sort by price</button>
      {/* render product links like <Link to="/products/42">...</Link> */}
    </>
  );
}

function ProductDetails() {
  const { productId } = useParams(); // string | undefined
  const navigate = useNavigate();

  return (
    <>
      <h1>Product #{productId}</h1>
      <button onClick={() => navigate(-1)}>Back</button>
      <button onClick={() => navigate("/products", { replace: true })}>All products</button>
    </>
  );
}

function NotFound() {
  return <h1>404 – Page not found</h1>;
}

export default function App() {
  return (
    <Routes>
      <Route element={<Layout />}>
        <Route index element={<Home />} />
        <Route path="products" element={<ProductList />} />
        <Route path="products/:productId" element={<ProductDetails />} />
        <Route path="*" element={<NotFound />} />
      </Route>
    </Routes>
  );
}
```

### Code Explanation

- **`<BrowserRouter>`** wraps the app and connects routing to the browser URL.
- **`<Route element={<Layout />}>`** without a `path` is a **layout route**. All child routes render inside its `<Outlet />`, so the navigation bar stays on every page.
- **`index`** marks the default child route for `/`.
- **`products/:productId`** has a **dynamic segment**. For `/products/42`, `useParams()` returns `{ productId: "42" }`. Params are always **strings**, so convert them if you need numbers.
- **`path="*"`** catches any unmatched URL and shows a 404 page.
- **`NavLink`** automatically gets an `active` class (and `aria-current="page"`) when its route matches. `end` on the Home link stops it from matching every path.
- **`useSearchParams`** reads and writes `?sort=price`. URL state is shareable and survives reloads.
- **`useNavigate`**: `navigate(-1)` goes back in history. `replace: true` replaces the current history entry instead of adding a new one.

### Visual Diagram

```mermaid
flowchart TD
    URL["Browser URL: /products/42"] --> BR["BrowserRouter<br/>(reads location)"]
    BR --> RS["Routes: find the best match"]
    RS --> LR["Layout route<br/>renders nav + Outlet"]
    LR --> OUT["Outlet"]
    OUT --> PD["ProductDetails<br/>useParams: productId = 42"]
    PD -->|"navigate or Link click"| HIST["history.pushState<br/>(no page reload)"]
    HIST --> URL
```

**Explanation:** the router reads the URL, `Routes` matches it against the route configuration, the layout route renders its shared UI, and the matched child renders inside `Outlet`. When the user clicks a link or code calls `navigate`, the router updates the URL with the History API and the cycle repeats, all without reloading the page.

### Real-World Example

An e-commerce SPA has `/` (home), `/products` (list with `?category=shoes&page=2` filters), `/products/:id` (details), `/cart`, `/checkout` and `/account/*` (nested settings pages that share a sidebar layout). Protected routes redirect unauthenticated users to `/login`. That pattern is covered in the intermediate section.

### Best Practices

- Use **layout routes** with `<Outlet />` for shared UI (navigation, sidebars).
- Keep filter, sort and pagination state in the **URL** with `useSearchParams` so it can be bookmarked and shared.
- Add a **catch-all 404 route**.
- Lazy-load route components to reduce the initial bundle size.
- For data-heavy apps, consider **data mode** (loaders/actions) or **framework mode** to avoid request waterfalls.
- Configure your server to return `index.html` for all client routes.

### Common Mistakes

- Using `<a href="/about">` for internal links, which causes a full reload. Use `<Link to="/about">`.
- Forgetting that `useParams` values are strings, or `undefined`.
- Calling `navigate()` during render. Use it in event handlers or effects, or render `<Navigate />`.
- Mixing up imports between versions (`react-router-dom` v5 APIs like `Switch`, `useHistory` and `component=` no longer exist).

### Interview Tip

Explain **why** client-side routing exists (SPA without reloads, shareable URLs, back button), show the core APIs, and mention that **React Router v7 has declarative, data and framework modes**. Saying that the URL is a great place for shareable state (filters, pagination) shows practical maturity.

## Key Takeaways

- React Router maps URLs to components without page reloads.
- Core APIs: `Routes`, `Route`, `Link`, `NavLink`, `Outlet`, `useParams`, `useNavigate`, `useSearchParams`.
- Layout routes plus `Outlet` provide shared UI for nested pages.
- v7 supports declarative, data and framework modes. Import from `react-router`.
- Store shareable UI state (filters, pages) in the URL.

## References

- [React Router – Picking a Mode](https://reactrouter.com/start/modes)
- [React Router – Declarative mode: Routing](https://reactrouter.com/start/declarative/routing)
- [React Router – Declarative mode: Navigating](https://reactrouter.com/start/declarative/navigating)
- [React Router – Data mode: Routing](https://reactrouter.com/start/data/routing)
