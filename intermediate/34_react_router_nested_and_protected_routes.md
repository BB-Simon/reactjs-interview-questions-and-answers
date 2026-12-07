# Question 34: How Do You Implement Nested Routes and Protected Routes with React Router?

**Level:** Intermediate

**Category:** Routing

**Difficulty:** Intermediate

## Question

How do nested routes and layouts work in React Router, and how do you implement protected (authenticated or role-based) routes, including redirecting to login and back? How do loaders change this in data mode?

## Answer

**Nested routes** mirror nested UI. A parent route renders a **layout** (navigation, sidebar), and child routes render **inside it** through `<Outlet />`. URLs compose: `/dashboard` + `settings` = `/dashboard/settings`. Layouts stay mounted when navigating between children, so their state is preserved and they don't re-render unnecessarily.

**Protected routes** restrict access based on authentication or roles:
- **Declarative mode:** a **guard layout route** (`<RequireAuth>`) checks the session and either renders `<Outlet />` or returns `<Navigate to="/login" state={{ from: location }} replace />`.
- **Data / framework mode:** check auth in a **`loader`** (or middleware) and `throw redirect("/login?redirectTo=...")` **before** rendering. This avoids rendering protected UI or starting its data requests.

Client-side guards are **UX only**. The **server/API must enforce authorization** for every request.

### Detailed Explanation

#### Nested routes and layouts

```tsx
<Routes>
  <Route path="/" element={<RootLayout />}>
    <Route index element={<Home />} />
    <Route path="dashboard" element={<DashboardLayout />}>
      <Route index element={<Overview />} />          {/* /dashboard */}
      <Route path="settings" element={<Settings />} /> {/* /dashboard/settings */}
      <Route path="projects/:projectId" element={<Project />} />
    </Route>
  </Route>
</Routes>
```

- `RootLayout` and `DashboardLayout` render `<Outlet />` where the child should appear.
- **Index routes** render at the parent's exact path.
- **Layout routes without a `path`** group routes under a shared UI or guard without adding URL segments.
- **Relative links**: inside `DashboardLayout`, `<Link to="settings">` resolves to `/dashboard/settings`.
- `<Outlet context={value} />` + `useOutletContext()` pass data to child routes.

#### Protected routes in declarative mode

The guard is a layout route:

```tsx
<Route element={<RequireAuth />}>
  <Route path="dashboard" element={<DashboardLayout />}>...</Route>
  <Route path="account" element={<Account />} />
</Route>
```

Role-based checks nest a second guard: `<Route element={<RequireRole role="admin" />}>`.

#### Redirect back after login

1. The guard redirects to `/login` with `state={{ from: location }}` (or a `?redirectTo=` param).
2. After a successful login, navigate to `from.pathname` (with `replace: true` so "back" doesn't return to the login page).
3. Validate `redirectTo` so it is a **relative internal path**, to prevent open-redirect vulnerabilities.

#### Data mode: loaders

```tsx
import { createBrowserRouter, redirect } from "react-router";

async function requireUser(request: Request) {
  const user = await getSessionUser();
  if (!user) {
    const url = new URL(request.url);
    throw redirect(`/login?redirectTo=${encodeURIComponent(url.pathname + url.search)}`);
  }
  return user;
}

const router = createBrowserRouter([
  {
    path: "/dashboard",
    loader: async ({ request }) => {
      const user = await requireUser(request);
      return { user, stats: await fetchStats(user.id) };
    },
    Component: Dashboard,
  },
]);
```

Benefits: the redirect happens **before** render (no flash of protected content), data loading starts **in parallel** for all matched routes, and the same pattern works on the server in framework mode. React Router also supports **middleware** for cross-cutting checks like auth in newer versions.

#### Flash-of-content and loading states

In declarative mode, while the session is loading, show a loading state in the guard. Otherwise users briefly see a redirect to login even though they are logged in.

### How It Works Behind the Scenes

1. The router matches the URL against the route tree and produces an ordered list of matches (root → leaf).
2. Each matched route element renders, and `<Outlet />` renders the next match in the list inside its parent.
3. Guard layout routes are just route elements: they decide between rendering `<Outlet />` or `<Navigate />`.
4. In data mode, loaders for all matched routes run in parallel **before** rendering, and a thrown `redirect` response stops navigation and redirects.

### Code Example

Declarative-mode nested layout with authentication, role guards and redirect-back:

```tsx
// auth-guards.tsx
import { Navigate, Outlet, useLocation } from "react-router";
import { useAuth } from "./AuthContext";

export function RequireAuth() {
  const { user, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) return <p aria-busy="true">Checking your session…</p>;
  if (!user) {
    return <Navigate to="/login" replace state={{ from: location }} />;
  }
  return <Outlet />;
}

export function RequireRole({ role }: { role: "admin" | "member" }) {
  const { user } = useAuth();
  if (user?.role !== role) return <Navigate to="/forbidden" replace />;
  return <Outlet />;
}
```

```tsx
// LoginPage.tsx
import { useLocation, useNavigate } from "react-router";
import { useAuth } from "./AuthContext";

export function LoginPage() {
  const { login } = useAuth();
  const navigate = useNavigate();
  const location = useLocation();
  const from = (location.state as { from?: Location } | null)?.from?.pathname ?? "/dashboard";
  const safeFrom = from.startsWith("/") && !from.startsWith("//") ? from : "/dashboard";

  async function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const form = new FormData(event.currentTarget);
    await login(String(form.get("email")), String(form.get("password")));
    navigate(safeFrom, { replace: true });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="email" type="email" aria-label="Email" required />
      <input name="password" type="password" aria-label="Password" required />
      <button type="submit">Log in</button>
    </form>
  );
}
```

```tsx
// App.tsx
import { NavLink, Outlet, Route, Routes } from "react-router";
import { RequireAuth, RequireRole } from "./auth-guards";
import { LoginPage } from "./LoginPage";

function DashboardLayout() {
  return (
    <div className="dashboard">
      <nav aria-label="Dashboard">
        <NavLink to="." end>Overview</NavLink>
        <NavLink to="projects">Projects</NavLink>
        <NavLink to="admin">Admin</NavLink>
      </nav>
      <section>
        <Outlet />
      </section>
    </div>
  );
}

export function App() {
  return (
    <Routes>
      <Route path="/login" element={<LoginPage />} />
      <Route path="/forbidden" element={<h1>403 – Forbidden</h1>} />

      <Route element={<RequireAuth />}>
        <Route path="/dashboard" element={<DashboardLayout />}>
          <Route index element={<h2>Overview</h2>} />
          <Route path="projects" element={<h2>Projects</h2>} />
          <Route element={<RequireRole role="admin" />}>
            <Route path="admin" element={<h2>Admin panel</h2>} />
          </Route>
        </Route>
      </Route>

      <Route path="*" element={<h1>404 – Not found</h1>} />
    </Routes>
  );
}
```

### Code Explanation

- **`RequireAuth`** is a **pathless layout route**: it doesn't add a URL segment. It shows a loading state while the session resolves, redirects anonymous users to `/login` (storing the attempted location), and otherwise renders the matched child through `<Outlet />`.
- **`replace`** on `<Navigate>` replaces the history entry, so the back button doesn't bounce users between the protected page and login.
- **`RequireRole`** nests inside the authenticated area to protect `/dashboard/admin`.
- **`LoginPage`** reads `location.state.from`, **validates** that it is an internal path, and navigates back after login.
- **`DashboardLayout`** stays mounted while switching between Overview, Projects and Admin, and only the `<Outlet />` content changes. `NavLink to="." end` links to the index route.

### Visual Diagram

```mermaid
flowchart TD
    URL["URL /dashboard/admin"] --> Match["Router matches route branch"]
    Match --> G1{"RequireAuth:<br/>user logged in?"}
    G1 -->|"loading"| Load["Show session loading"]
    G1 -->|"no"| Login["Navigate to /login<br/>state.from = /dashboard/admin"]
    G1 -->|"yes"| L["DashboardLayout<br/>(nav + Outlet)"]
    L --> G2{"RequireRole admin?"}
    G2 -->|"no"| Forbidden["Navigate to /forbidden"]
    G2 -->|"yes"| Admin["Admin panel rendered in Outlet"]
    Login -->|"after successful login"| Back["navigate(from, replace)"]
    Back --> URL
```

**Explanation:** the router matches a branch of nested routes. Each guard in the branch runs in order: authentication first, then the role. Failing a guard redirects. Passing renders the next level through `<Outlet />`. After login, the user returns to the originally requested URL. Layouts stay mounted across sibling navigations.

### Real-World Example

A B2B SaaS app has public marketing pages, an authenticated `/app` area with a shared sidebar layout, nested settings pages (`/app/settings/profile`, `/app/settings/billing`), and an admin-only `/app/admin` section. In framework mode, the auth check moves into loaders and middleware so protected HTML and data never reach unauthenticated users, and the API checks permissions on every request.

### Best Practices

- Model the URL hierarchy as **nested routes with layouts**.
- Use **pathless layout routes** for guards and shared UI.
- Show a loading state while the session is unknown.
- Preserve the intended destination, and **validate** redirect targets.
- Prefer **loaders and middleware** (data or framework mode) for auth checks before rendering.
- Always enforce authorization on the **server**.

### Common Mistakes

- Checking auth in every page component instead of one guard route.
- Redirecting before the session has loaded, which logs users out on refresh.
- Using `navigate()` during render instead of `<Navigate />` or a loader `redirect`.
- Open redirects (`?redirectTo=https://evil.com`).
- Treating hidden routes as security.

### Interview Tip

Explain **layouts + `<Outlet />`**, **index and pathless routes**, and show a **guard layout route** with `Navigate`, a **loading state** and **redirect-back**. Then mention **loader-based protection** in data or framework mode and **server-side authorization**. This shows both practical skill and security awareness.

## Key Takeaways

- Nested routes compose URLs and render children in parent layouts through `<Outlet />`.
- Pathless layout routes are ideal for guards and shared UI.
- Protected routes redirect unauthenticated users and remember where they wanted to go.
- Loaders (data or framework mode) can redirect before rendering.
- Client guards are UX. The server must enforce authorization.

## References

- [React Router – Declarative mode: Routing (nested routes, layouts)](https://reactrouter.com/start/declarative/routing)
- [React Router – Navigating](https://reactrouter.com/start/declarative/navigating)
- [React Router – Data mode: Data Loading](https://reactrouter.com/start/data/data-loading)
- [React Router – redirect](https://reactrouter.com/api/utils/redirect)
- [OWASP – Unvalidated Redirects and Forwards Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)
