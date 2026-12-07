# Question 39: System Design — How Would You Architect a Production React Application, and What Trade-offs Would You Make?

**Level:** Advanced

**Category:** System Design / Architecture

**Difficulty:** Staff

## Question

"Design the frontend for a large e-commerce platform (product catalog, search, product pages, cart, checkout, account, admin) used by millions of users." Walk through your architecture: framework and rendering strategy per route, Server Components vs Client Components, data fetching and caching, state management, concurrent interactions, performance, reliability, security, observability, and team structure. Explain the trade-offs you make.

## Answer

A strong system design answer is **structured**, **driven by requirements**, and **explicit about trade-offs**. A recommended structure:

**1. Clarify requirements**
- Functional: browse, search, product details, cart, checkout, accounts, admin.
- Non-functional: SEO for catalog/product pages, LCP < 2.5 s and INP < 200 ms on mid-range mobile, high availability, internationalization, accessibility (WCAG 2.2 AA), security (PCI scope for payments), multiple teams.

**2. Framework & rendering strategy per route**
- An RSC-capable framework (e.g. **Next.js App Router** or **React Router framework mode**) for mixed rendering.

| Route | Strategy | Reason |
|---|---|---|
| Home, category pages | Static / ISR (revalidate on CMS change) | SEO, same for everyone, CDN-fast |
| Product page | Static shell + streamed dynamic parts (price/stock/personalization) — partial pre-rendering where available | SEO + freshness without per-request full render |
| Search | SSR with streaming (results), client-side filters with URL state | Query-dependent, shareable URLs |
| Cart, checkout | Dynamic, no shared caching; client interactivity | Personalized, sensitive |
| Account | Dynamic behind auth | Private |
| Admin | Client-heavy SPA section (could be a separate app) | Rich interactions, no SEO |

**3. Server vs Client Components**
- Server Components for layout, product info, descriptions, reviews, recommendations rendering (zero JS).
- Client Components for interactive islands: gallery, variant picker, add-to-cart, filters, search box, cart drawer.

**4. Data layer**
- Server: data access layer with DTOs, per-request `cache()`, framework caching with **tag-based revalidation** (`revalidateTag("product:123")` from CMS/inventory webhooks).
- Client: TanStack Query for client-driven data (cart, infinite scroll, admin tables) with key factories; Server Functions/Actions for mutations with `useOptimistic`.
- URL as state for filters, sort, pagination.

**5. State management**
- Mostly server + URL state. Small client store (Zustand) for UI state like cart drawer open, recently viewed. No global store for server data.

**6. Concurrent interactions**
- Navigations in transitions (old page stays visible).
- Filters: `useDeferredValue` / transitions so typing and clicking stay responsive.
- Suspense boundaries per section (reviews, recommendations) for streaming and selective hydration.

**7. Performance**
- Budgets per route; React Compiler; image optimization (responsive `srcset`, AVIF/WebP, priority for LCP image); font optimization; prefetch on intent; virtualization for long lists; RUM with Web Vitals.

**8. Reliability**
- Error boundaries per route and widget; graceful degradation (recommendations fail → hide section); retry with backoff; timeouts and `abort()` for slow streams; feature flags and canary releases.

**9. Security**
- HttpOnly cookies, CSRF protection, CSP with nonces, validated Server Functions with authorization, payment via provider-hosted fields (reducing PCI scope), dependency monitoring.

**10. Observability**
- Error tracking with source maps, RUM (Web Vitals with attribution), structured logs and tracing across server rendering and APIs, business metrics (conversion funnel).

**11. Team structure & codebase**
- Monorepo with feature packages (catalog, search, checkout, account), shared design system, enforced boundaries, CODEOWNERS; micro-frontends only if teams need independent deploys (e.g. admin as separate app).

**12. Trade-offs to discuss**
- RSC/SSR complexity and server cost vs bundle size and SEO gains.
- Caching freshness vs performance (stale prices/stock risks → dynamic islands for volatile data).
- Optimistic UI vs correctness (cart yes, payment no).
- Monorepo vs micro-frontends (coordination vs autonomy).
- Framework lock-in vs productivity.

### Detailed Explanation

#### Handling volatile data on cached pages

Product descriptions change rarely; price and stock change often. Cache the page shell aggressively, and render **price/stock** in a dynamic, streamed Server Component or a client-fetched island. This avoids both stale prices and per-request full renders.

#### Search architecture

- Search box (client) updates URL `?q=` in a transition.
- Server renders results for the URL (SEO for popular queries), streamed.
- Facet filters update URL params; results use `useDeferredValue`/transitions to keep the UI responsive.
- Typeahead suggestions: client query with debounced requests and cancellation.

#### Checkout

- Server-validated cart (never trust client prices).
- Payment fields from the payment provider (iframe/hosted fields) — card data never touches your servers.
- Idempotency keys on order placement; disable double submits; clear error recovery.
- No optimistic "order placed" UI.

#### Concurrency and consistency

- Cart mutations: optimistic quantity updates with rollback; server is the source of truth; `revalidateTag("cart:<user>")` or query invalidation.
- Multi-tab cart: refetch on focus, BroadcastChannel.

#### Failure modes

| Failure | Strategy |
|---|---|
| Recommendation service down | Error boundary hides the widget; page still works |
| Slow reviews API | Suspense boundary + streaming; `abort` after timeout → client renders later |
| CMS outage | Serve last cached static pages (ISR keeps stale content) |
| Payment provider error | Clear message, retry option, no double charge (idempotency) |
| Deployment regression | Canary + feature flags + fast rollback; RUM alerts |

### How It Works Behind the Scenes

1. Requests first hit the CDN. Cached static shells return immediately, and misses go to the framework server.
2. The server renders Server Components, streams HTML with Suspense boundaries, and inlines the RSC payload for client hydration.
3. Client islands hydrate selectively. Interactions call Server Functions or client queries, which update data and trigger revalidation.
4. Webhooks from CMS and inventory systems invalidate tagged cache entries, so the next request regenerates only affected pages.

### Code Example

A product page combining static content, streamed volatile data, client islands, optimistic cart updates and error isolation:

```tsx
// app/products/[slug]/page.tsx — Server Component (static shell, ISR/tag revalidation)
import { Suspense } from "react";
import { notFound } from "next/navigation";
import { getProductBySlug } from "@/features/catalog/server/products";     // cached, tagged by product
import { PriceAndStock } from "@/features/catalog/server/PriceAndStock";  // dynamic, streamed
import { Reviews } from "@/features/reviews/server/Reviews";
import { Recommendations } from "@/features/recommendations/server/Recommendations";
import { Gallery } from "@/features/catalog/client/Gallery";              // "use client"
import { AddToCart } from "@/features/cart/client/AddToCart";             // "use client"
import { WidgetBoundary } from "@/shared/ui/WidgetBoundary";              // error boundary wrapper

export default async function ProductPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const product = await getProductBySlug(slug);
  if (!product) notFound();

  return (
    <main>
      <Gallery images={product.images} alt={product.name} />
      <h1>{product.name}</h1>
      <p>{product.shortDescription}</p>

      {/* Volatile data: streamed per request, never served stale from the static shell */}
      <Suspense fallback={<p aria-busy="true">Checking price and availability…</p>}>
        <PriceAndStock productId={product.id}>
          {(inStock) => <AddToCart productId={product.id} disabled={!inStock} />}
        </PriceAndStock>
      </Suspense>

      <section aria-labelledby="desc-heading">
        <h2 id="desc-heading">Description</h2>
        <div>{product.descriptionHtmlSanitized && <ProductDescription html={product.descriptionHtmlSanitized} />}</div>
      </section>

      {/* Non-critical sections: isolated failures and independent streaming/hydration */}
      <WidgetBoundary fallback={null}>
        <Suspense fallback={<p>Loading reviews…</p>}>
          <Reviews productId={product.id} />
        </Suspense>
      </WidgetBoundary>

      <WidgetBoundary fallback={null}>
        <Suspense fallback={null}>
          <Recommendations productId={product.id} />
        </Suspense>
      </WidgetBoundary>
    </main>
  );
}

function ProductDescription({ html }: { html: string }) {
  // html was sanitized on the server when the CMS content was ingested and again before render
  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}
```

```tsx
// features/cart/client/AddToCart.tsx — Client Component with optimistic feedback
"use client";
import { useOptimistic, useTransition } from "react";
import { addToCartAction } from "../server/actions"; // Server Function: validates, authorizes, revalidates cart tag
import { useCartCount } from "./useCartCount";

export function AddToCart({ productId, disabled }: { productId: string; disabled: boolean }) {
  const cartCount = useCartCount();
  const [optimisticCount, addOptimistic] = useOptimistic(cartCount, (count: number, delta: number) => count + delta);
  const [isPending, startTransition] = useTransition();

  return (
    <div>
      <button
        disabled={disabled || isPending}
        onClick={() =>
          startTransition(async () => {
            addOptimistic(1);
            const result = await addToCartAction({ productId, quantity: 1 });
            if (!result.ok) {
              // optimistic value reverts automatically when the transition ends
              announce(result.message);
            }
          })
        }
      >
        {disabled ? "Out of stock" : isPending ? "Adding…" : "Add to cart"}
      </button>
      <span aria-live="polite"> Cart: {optimisticCount}</span>
    </div>
  );
}

function announce(message: string) {
  document.getElementById("live-region")?.replaceChildren(message);
}
```

```ts
// features/cart/server/actions.ts — Server Function
"use server";
import { z } from "zod";
import { revalidateTag } from "next/cache";
import { requireSessionOrGuest } from "@/lib/session";
import { cartService } from "./cart-service";

const Input = z.object({ productId: z.string().min(1), quantity: z.number().int().min(1).max(10) });

export async function addToCartAction(raw: unknown) {
  const session = await requireSessionOrGuest();
  const parsed = Input.safeParse(raw);
  if (!parsed.success) return { ok: false as const, message: "Invalid request." };

  const result = await cartService.addItem(session.cartId, parsed.data); // checks stock, server-side price
  if (!result.ok) return { ok: false as const, message: result.reason };

  revalidateTag(`cart:${session.cartId}`); // cart badge and cart page refresh
  return { ok: true as const };
}
```

### Code Explanation

- **The page** is a Server Component: static parts (gallery data, name, description) can be cached and revalidated by product tag when the CMS changes.
- **`PriceAndStock`** is dynamic and streamed inside Suspense, so price/stock are always fresh without making the whole page dynamic. It passes `inStock` to a render function that places the client `AddToCart` island.
- **Reviews and recommendations** are wrapped in error boundaries (`WidgetBoundary`) and Suspense: failures hide the widget instead of breaking the page; slow responses stream later and hydrate independently.
- **`AddToCart`** gives instant optimistic feedback with `useOptimistic` inside a transition; failures revert automatically and are announced accessibly.
- **`addToCartAction`** validates input, uses a session (or guest cart), checks stock and price **on the server**, and revalidates only the cart's tag.
- HTML from the CMS is sanitized before rendering.

### Visual Diagram

```mermaid
flowchart TD
    User["Browser"] --> CDN["CDN / edge cache"]
    CDN -->|"static shells (home, category, product)"| User
    CDN -->|"dynamic requests"| App["React framework server<br/>RSC + streaming SSR"]
    App --> DAL["Data access layer<br/>DTOs, cache(), tags"]
    DAL --> Catalog[("Catalog / CMS")]
    DAL --> Pricing[("Pricing and inventory")]
    DAL --> Reviews[("Reviews service")]
    DAL --> Reco[("Recommendations")]
    App -->|"Server Functions"| Cart[("Cart and orders")]
    Catalog -->|"webhook: revalidateTag"| App
    Pricing -->|"webhook: revalidateTag"| App
    User -->|"client islands: TanStack Query, Actions"| App
    User --> Pay["Payment provider hosted fields"]
    App --> Obs["Observability<br/>errors, RUM, traces"]
    User --> Obs
```

**Explanation:** static shells are served from the CDN, while dynamic parts are rendered by the framework server using Server Components and streaming. A data access layer talks to backend services and returns safe DTOs, with tag-based revalidation triggered by content and inventory webhooks. Client islands handle interactivity and mutations through Server Functions or client queries. Payments go directly to the provider, and observability spans both client and server.

### Real-World Example

Large retailers commonly converge on this shape: static or incrementally regenerated catalog pages for SEO and speed, dynamic islands for price/stock/personalization, client-heavy cart and checkout flows, a separate admin application, and a shared design system. The key lesson from such migrations is that **per-route rendering choices** and **isolating volatile data** deliver most of the performance and cost benefits, while **error isolation** keeps revenue flowing when non-critical services fail.

### Best Practices

- Start from requirements and constraints; state assumptions.
- Choose rendering per route; isolate volatile data from cacheable content.
- Server Components by default; small client islands.
- Use the URL for shareable state; a cache library for client-driven server data.
- Isolate failures with error and Suspense boundaries.
- Secure every server entry point; minimize PCI scope.
- Measure everything (RUM, errors, business metrics) and set budgets.
- Explain trade-offs explicitly.

### Common Mistakes

- Jumping into libraries before clarifying requirements.
- One rendering strategy for the whole app.
- Caching personalized or volatile data at the CDN.
- A single global store for all data.
- Ignoring failure modes, security and observability.
- Not discussing team structure and how the architecture scales organizationally.

### Interview Tip

Use a **clear structure** (requirements → rendering → components → data → state → interactions → performance → reliability → security → observability → teams → trade-offs). Draw a diagram, give concrete examples (price/stock islands, tag revalidation, optimistic cart, idempotent checkout), and **explicitly name trade-offs**. Interviewers evaluate reasoning, not a single "correct" architecture.

## Key Takeaways

- Start with functional and non-functional requirements.
- Choose rendering strategies per route; isolate volatile data in dynamic islands.
- Combine Server Components, streaming, client islands and appropriate data/state tools.
- Design for failure, security and observability from the start.
- Articulate trade-offs: complexity, cost, freshness, autonomy and lock-in.

## References

- [React – Server Components](https://react.dev/reference/rsc/server-components)
- [React – Suspense](https://react.dev/reference/react/Suspense)
- [React – useOptimistic](https://react.dev/reference/react/useOptimistic)
- [Next.js – Caching and Revalidating](https://nextjs.org/docs/app/getting-started/caching-and-revalidating)
- [React Router – Rendering Strategies](https://reactrouter.com/start/framework/rendering)
- [web.dev – Web Vitals](https://web.dev/articles/vitals)
- [OWASP – Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
