# Question 13: What Causes Hydration Mismatches, and How Do You Fix Them?

**Level:** Advanced

**Category:** Server Rendering / Debugging

**Difficulty:** Senior

## Question

What is a hydration mismatch? What are its common causes, what does React do when it encounters one, and what are the correct patterns to render client-only or time-dependent content without mismatches?

## Answer

A **hydration mismatch** occurs when the HTML React renders **on the client during hydration** differs from the **server-rendered HTML**. React expects the first client render to produce **exactly** the same output as the server.

What React does:
- **Text or attribute differences:** in development, React reports an error with a **diff** (React 19 shows a single consolidated message). React does **not** patch attributes during hydration, so mismatched attributes can remain wrong in the DOM.
- **Structural mismatches** (different element types, missing nodes): React **throws away the server HTML up to the nearest Suspense boundary** (or the root) and **client-renders** that part. This is reported through `onRecoverableError` and costs performance, causes flicker, and may lose scroll or focus.

Common causes:
1. **Non-deterministic values:** `Date.now()`, `new Date().toLocaleString()`, `Math.random()`, random IDs.
2. **Browser-only APIs in render:** `window`, `localStorage`, `navigator`, `matchMedia`, `typeof window !== "undefined"` branches.
3. **Locale and time zone differences** between server and client (`Intl` formatting).
4. **Invalid HTML nesting** (`<p>` inside `<p>`, `<div>` inside `<p>`, `<a>` inside `<a>`, missing `<tbody>`), which the browser's HTML parser "fixes," so the DOM no longer matches.
5. **Data differences:** the client uses different data than the server (stale caches, missing serialized state).
6. **Browser extensions and third-party scripts** modifying the DOM before hydration (React 19 tolerates many of these in `<head>`/`<body>`).
7. **CSS-in-JS or ID generators** that aren't SSR-aware.

Fixes:
- Make render **deterministic**: pass time or random values from the server as data; use **`useId`** for IDs.
- Render client-only content **after mount** (a two-pass render with `useEffect` / `useSyncExternalStore` with a server snapshot), or wrap it in a Suspense boundary that is rendered only on the client.
- Fix **invalid HTML nesting**.
- Use the **same data** on server and client (serialize it, or use framework loaders/RSC).
- As a last resort for unavoidable text differences (for example a timestamp): **`suppressHydrationWarning`** on that single element (one level deep only).

### Detailed Explanation

#### Example: time-dependent rendering

```tsx
// ❌ Server renders at 10:00:00.120, client hydrates at 10:00:01.430 → mismatch
function Clock() {
  return <span>{new Date().toLocaleTimeString()}</span>;
}
```

Options:

```tsx
// ✅ Option 1: render a server-provided timestamp (deterministic)
function Updated({ updatedAt }: { updatedAt: string }) {
  return <time dateTime={updatedAt}>{formatInUtc(updatedAt)}</time>;
}

// ✅ Option 2: client-only value after mount
function Clock() {
  const [now, setNow] = useState<Date | null>(null);
  useEffect(() => {
    setNow(new Date());
    const id = setInterval(() => setNow(new Date()), 1000);
    return () => clearInterval(id);
  }, []);
  return <span>{now ? now.toLocaleTimeString() : "--:--:--"}</span>;
}

// ✅ Option 3: unavoidable single text difference
<time suppressHydrationWarning>{new Date().toLocaleTimeString()}</time>
```

#### Example: browser-only branches

```tsx
// ❌ Server renders "desktop" (no window), client renders "mobile" → mismatch
const isMobile = typeof window !== "undefined" && window.innerWidth < 768;
```

```tsx
// ✅ Hook that renders the server snapshot during hydration, then updates
import { useSyncExternalStore } from "react";

function subscribe(callback: () => void) {
  const mql = window.matchMedia("(max-width: 767px)");
  mql.addEventListener("change", callback);
  return () => mql.removeEventListener("change", callback);
}

export function useIsMobile() {
  return useSyncExternalStore(
    subscribe,
    () => window.matchMedia("(max-width: 767px)").matches, // client snapshot
    () => false                                            // server snapshot, also used during hydration
  );
}
```

`useSyncExternalStore` uses the **server snapshot during hydration**, then re-renders with the client value. No mismatch. Better still, use **CSS media queries** for purely visual differences.

#### Example: invalid HTML nesting

```tsx
// ❌ The browser parser closes the first <p> before the <div>, so the DOM differs from React's tree
<p>Intro <div>Details</div></p>
```

React warns in development about invalid DOM nesting (`validateDOMNesting`). Fix the markup.

#### Example: IDs

```tsx
// ❌ Different random values on server and client
const id = `field-${Math.random()}`;

// ✅ Stable across server and client
const id = useId();
```

#### Example: theme from localStorage

Reading `localStorage.theme` during render mismatches the server. Common fixes:
- Store the theme in a **cookie**, so the server renders the right theme.
- Or inject a tiny **blocking inline script** in `<head>` that sets a `data-theme` attribute on `<html>` before paint, and put `suppressHydrationWarning` on `<html>` (since only that attribute differs).

#### Debugging steps

1. Read React's diff in the console (React 19 shows server vs client values).
2. Look for time, random, locale, window and storage access in render.
3. View page source (server HTML) vs Elements panel (DOM after parsing): differences hint at invalid nesting.
4. Disable browser extensions to rule them out.
5. Monitor `onRecoverableError` in production.

### How It Works Behind the Scenes

1. While hydrating, React compares each claimed DOM node's tag (and text content) with what the client render expects.
2. If a node can't be claimed, React throws a hydration error that is caught at the nearest Suspense boundary (or the root).
3. React then discards the server HTML for that region and client-renders it, reporting the error through `onRecoverableError`.
4. Attribute differences are only reported in development. React doesn't patch them during hydration, so the DOM may keep the server values.

### Code Example

A reusable `ClientOnly` helper and a correctly hydrated "last seen" component:

```tsx
import { useSyncExternalStore, type ReactNode } from "react";

// Returns false on the server and during hydration, true after hydration on the client
const emptySubscribe = () => () => {};
export function useHydrated() {
  return useSyncExternalStore(emptySubscribe, () => true, () => false);
}

export function ClientOnly({ children, fallback = null }: { children: ReactNode; fallback?: ReactNode }) {
  const hydrated = useHydrated();
  return <>{hydrated ? children : fallback}</>;
}

// Deterministic on the server, relative time enhanced on the client
export function LastSeen({ isoTimestamp }: { isoTimestamp: string }) {
  const hydrated = useHydrated();
  const date = new Date(isoTimestamp);

  // Server and first client render: fixed UTC format (identical on both sides)
  const absolute = date.toISOString().slice(0, 16).replace("T", " ") + " UTC";

  return (
    <time dateTime={isoTimestamp} title={absolute}>
      {hydrated ? formatRelative(date) : absolute}
    </time>
  );
}

function formatRelative(date: Date) {
  const seconds = Math.round((date.getTime() - Date.now()) / 1000);
  const rtf = new Intl.RelativeTimeFormat(undefined, { numeric: "auto" });
  const abs = Math.abs(seconds);
  if (abs < 60) return rtf.format(seconds, "second");
  if (abs < 3600) return rtf.format(Math.round(seconds / 60), "minute");
  if (abs < 86400) return rtf.format(Math.round(seconds / 3600), "hour");
  return rtf.format(Math.round(seconds / 86400), "day");
}

// Usage
export function Profile({ lastSeenAt }: { lastSeenAt: string }) {
  return (
    <section>
      <p>Last seen: <LastSeen isoTimestamp={lastSeenAt} /></p>
      <ClientOnly fallback={<p>Loading map…</p>}>
        <p>Your local time zone: {Intl.DateTimeFormat().resolvedOptions().timeZone}</p>
      </ClientOnly>
    </section>
  );
}
```

### Code Explanation

- **`useHydrated`** uses `useSyncExternalStore` with a server snapshot of `false` and a client snapshot of `true`. During SSR and hydration React uses the **server snapshot** (`false`), so markup matches. After hydration, React re-renders with `true`. For components mounted later on the client (not hydrating), it returns `true` immediately.
- **`ClientOnly`** renders the fallback during SSR/hydration and the real content afterwards: ideal for content that depends on browser APIs.
- **`LastSeen`** renders a **deterministic UTC string** on the server and during hydration (identical on both sides), then upgrades to a **locale-aware relative time** on the client.
- The time zone line uses `Intl` APIs that differ between server and client, so it's wrapped in `ClientOnly`.
- No `suppressHydrationWarning` was needed.

### Visual Diagram

```mermaid
flowchart TD
    S["Server render: HTML"] --> C["Client hydration render"]
    C --> Cmp{"Same output as server HTML?"}
    Cmp -->|"Yes"| OK["Attach listeners, reuse DOM"]
    Cmp -->|"Text or attribute differs"| Warn["Dev error with diff<br/>DOM value may stay wrong"]
    Cmp -->|"Structure differs"| Discard["Discard server HTML up to nearest Suspense boundary"]
    Discard --> CR["Client render that subtree<br/>onRecoverableError reported"]
    subgraph Causes
        T["Date / random / locale in render"]
        W["window / localStorage / matchMedia in render"]
        N["Invalid HTML nesting"]
        D["Different data on client"]
    end
    Causes --> Cmp
    subgraph Fixes
        F1["Deterministic data from server, useId"]
        F2["useSyncExternalStore server snapshot / ClientOnly"]
        F3["Fix markup"]
        F4["Same serialized data"]
    end
```

**Explanation:** during hydration React compares the client render with the server HTML. Matching output is reused. Text and attribute differences produce development errors and may leave stale values. Structural differences force React to discard server HTML up to the nearest Suspense boundary and client-render it. The fixes target each root cause.

### Real-World Example

An e-commerce site showed prices formatted with `toLocaleString()`. The server (in `en-US`, UTC) and European browsers (`de-DE`) produced different strings, causing hydration errors and, in some components, client re-rendering of entire product grids. The fix: format prices on the server using the user's locale from the `Accept-Language` header or profile, and pass the formatted strings as data. Mismatch reports in monitoring dropped to zero.

### Best Practices

- Keep the first client render **identical** to the server render.
- Pass time, locale and random-dependent values from the server as data.
- Use `useId` for IDs and `useSyncExternalStore` (with a server snapshot) for browser state.
- Prefer CSS media queries over JS for responsive visual differences.
- Validate HTML nesting.
- Use `suppressHydrationWarning` **only** for unavoidable, single-element text differences.
- Monitor recoverable errors in production.

### Common Mistakes

- `typeof window !== "undefined"` branches that change rendered markup.
- Reading `localStorage` during render.
- Rendering `Date.now()` or `Math.random()` directly.
- Using `suppressHydrationWarning` broadly to hide real bugs.
- Assuming mismatches are harmless warnings (they can cause client re-rendering and wrong DOM attributes).

### Interview Tip

List the **causes** (non-determinism, browser APIs, locale/time zone, invalid nesting, data differences, extensions), explain **what React does** (warn vs discard to the nearest Suspense boundary) and give **correct patterns** (`useId`, `useSyncExternalStore` server snapshot, `ClientOnly`, server-provided data). Treating `suppressHydrationWarning` as a last resort shows good judgment.

## Key Takeaways

- A hydration mismatch is a difference between server HTML and the first client render.
- Structural mismatches make React client-render up to the nearest Suspense boundary.
- Common causes: time, randomness, browser APIs, locale, invalid HTML, data differences.
- Fix with deterministic data, `useId`, `useSyncExternalStore` server snapshots, client-only rendering after hydration.
- `suppressHydrationWarning` is a narrow last resort.

## References

- [React – hydrateRoot: Handling different client and server content](https://react.dev/reference/react-dom/client/hydrateRoot#handling-different-client-and-server-content)
- [React – hydrateRoot: Suppressing unavoidable hydration mismatch errors](https://react.dev/reference/react-dom/client/hydrateRoot#suppressing-unavoidable-hydration-mismatch-errors)
- [React – useId](https://react.dev/reference/react/useId)
- [React – useSyncExternalStore: Adding support for server rendering](https://react.dev/reference/react/useSyncExternalStore#adding-support-for-server-rendering)
- [Next.js – Text content does not match server-rendered HTML](https://nextjs.org/docs/messages/react-hydration-error)
