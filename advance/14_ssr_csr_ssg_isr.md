# Question 14: Compare CSR, SSR, SSG and ISR. How Do You Choose a Rendering Strategy?

**Level:** Advanced

**Category:** Architecture / Rendering Strategies

**Difficulty:** Senior

## Question

Compare Client-Side Rendering (CSR), Server-Side Rendering (SSR), Static Site Generation (SSG) and Incremental Static Regeneration (ISR), plus newer hybrids like streaming and partial pre-rendering. How do you choose a strategy per route in a real application?

## Answer

| Strategy | When HTML is built | Data freshness | First paint | Server cost | Best for |
|---|---|---|---|---|---|
| **CSR** | In the browser, after JS loads | Real-time (client fetches) | Slow (blank until JS) | Low (static files) | Dashboards behind login, highly interactive apps |
| **SSR** | On **each request** | Fresh per request | Fast | High (render per request) | Personalized pages, frequently changing data, SEO + freshness |
| **Streaming SSR** | Per request, sent **progressively** | Fresh | Fast shell, progressive content | High | Pages with slow, non-critical sections |
| **SSG** | At **build time** | Stale until rebuild | Fastest (CDN) | Lowest | Marketing pages, docs, blogs |
| **ISR** (framework feature) | Build time + **background regeneration** after a revalidate time or on demand | Near-fresh (configurable) | Fastest (CDN) | Low | Large catalogs, content sites with periodic updates |
| **Partial pre-rendering** | Static shell at build time, **dynamic holes** per request | Mixed | Fastest shell | Medium | Mostly static pages with personalized parts |

Modern frameworks let you **mix strategies per route** (and even per component with RSC + Suspense). Choosing means weighing **SEO needs, data freshness, personalization, performance targets, infrastructure and cost**.

Note: **Create React App is deprecated** (February 2025). For new CSR apps, use **Vite** (or a framework in SPA mode). For SSR/SSG/ISR, use a framework like **Next.js** or **React Router (framework mode)**.

### Detailed Explanation

#### CSR

```text
Browser: GET / → empty HTML shell → download JS → render → fetch data → render data
```

- ✅ Simple hosting, rich interactivity, cheap servers.
- ❌ Slow first content (especially on slow devices), weaker SEO for content pages, loading waterfalls (JS → data).
- Best when content is behind authentication and SEO doesn't matter.

#### SSR

```text
Browser: GET /product/1 → server fetches data + renders HTML → browser paints → hydrate
```

- ✅ Fast first content, SEO-friendly, always fresh.
- ❌ Server cost per request, TTFB depends on the slowest data (unless streaming), hydration cost.

#### SSG

```text
Build: render every page → upload HTML to CDN
Browser: GET /docs/intro → CDN returns HTML instantly
```

- ✅ Fastest and cheapest, highly reliable.
- ❌ Data is as old as the last build. Builds are slow for huge sites. No per-user content.

#### ISR (Next.js; other frameworks have similar caching features)

```text
First request after revalidate window → serve stale HTML, regenerate in background → next visitor gets new HTML
On-demand: CMS webhook → revalidatePath("/product/1") → regenerated
```

- ✅ Static performance with periodic or event-driven freshness. Pages can be generated on first request (no giant builds).
- ❌ Users may see slightly stale data. Requires platform support for caching and regeneration.

#### Hybrids

- **Streaming SSR:** send the shell immediately, stream slow sections (Question 08).
- **Partial pre-rendering:** a static shell (from the CDN) + dynamic per-request holes in the same response (React 19.2 `prerender`/`resume` APIs; Next.js implements this).
- **RSC:** decides *which components* run on the server, orthogonal to *when* (build time or request time).
- **SPA mode in frameworks:** React Router framework mode and others can produce a pure SPA, while keeping file routing and loaders that run on the client.

#### Decision framework

1. **Does the page need SEO or social previews?** No → CSR is acceptable.
2. **Is the content the same for all users?** Yes → SSG/ISR. No → SSR (or static shell + client/dynamic personalization).
3. **How fresh must it be?** Seconds → SSR or client fetching. Minutes/hours → ISR. Rarely changes → SSG.
4. **How many pages?** Millions → ISR or on-demand generation instead of a full build.
5. **Are some parts slow?** → Streaming / Suspense boundaries.
6. **Is most of the page static with a small personalized part?** → Partial pre-rendering, or SSG + client-fetched personalization.

#### Example route map for an e-commerce site

| Route | Strategy | Why |
|---|---|---|
| `/` (home, marketing) | SSG / ISR (revalidate 10 min) | Same for everyone, SEO |
| `/products/[slug]` | ISR + on-demand revalidation on price change; stock via streaming or client | SEO, huge catalog, mostly static |
| `/search?q=` | SSR (streaming) | Query-dependent, SEO for some queries |
| `/cart` | CSR or SSR without caching | Per-user, no SEO |
| `/account/*` | CSR (or SSR behind auth) | Private, interactive |
| `/blog/*` | SSG | Rarely changes |

### How It Works Behind the Scenes

1. **CSR:** the server sends a static HTML shell. `createRoot` renders everything in the browser after the JS bundle runs.
2. **SSR:** a server render API (`renderToPipeableStream`) produces HTML per request, then `hydrateRoot` attaches behavior.
3. **SSG:** the same render (or `prerender`) runs at build time, and the HTML is stored as files served by a CDN.
4. **ISR:** the framework caches generated HTML with a revalidation time or tag. After expiry or on-demand revalidation, the next request triggers a background re-render that replaces the cached page.

### Code Example

Mixing strategies per route in a Next.js App Router project (other frameworks have equivalents):

```tsx
// app/blog/[slug]/page.tsx — SSG: pre-render all posts at build time
export async function generateStaticParams() {
  const posts = await getAllPosts();
  return posts.map((post) => ({ slug: post.slug }));
}

export default async function BlogPost({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await getPost(slug); // runs at build time
  return <article><h1>{post.title}</h1><div>{post.content}</div></article>;
}
```

```tsx
// app/products/[slug]/page.tsx — ISR: static, regenerated at most every 10 minutes
export const revalidate = 600;

export default async function ProductPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const product = await getProduct(slug);
  return (
    <main>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <StockBadge productId={product.id} /> {/* client component fetching live stock */}
    </main>
  );
}
```

```ts
// app/api/revalidate/route.ts — on-demand regeneration from a CMS webhook
import { revalidatePath } from "next/cache";

export async function POST(request: Request) {
  const secret = request.headers.get("x-webhook-secret");
  if (secret !== process.env.CMS_WEBHOOK_SECRET) return new Response("Unauthorized", { status: 401 });
  const { slug } = (await request.json()) as { slug: string };
  revalidatePath(`/products/${slug}`);
  return Response.json({ revalidated: true });
}
```

```tsx
// app/search/page.tsx — dynamic SSR per request (reads searchParams)
import { Suspense } from "react";

export default async function SearchPage({ searchParams }: { searchParams: Promise<{ q?: string }> }) {
  const { q = "" } = await searchParams;
  return (
    <main>
      <h1>Results for “{q}”</h1>
      <Suspense fallback={<p>Searching…</p>}>
        <Results query={q} />  {/* streamed */}
      </Suspense>
    </main>
  );
}
```

```tsx
// Pure CSR alternative for a private dashboard (Vite + React Router + TanStack Query)
import { createRoot } from "react-dom/client";
createRoot(document.getElementById("root")!).render(<DashboardApp />);
```

### Code Explanation

- **Blog (SSG):** `generateStaticParams` enumerates pages at build time. They're served as static files from the CDN.
- **Product (ISR):** `revalidate = 600` makes the page static, regenerated in the background at most every 10 minutes. Live stock is fetched on the client (or streamed), so the cached HTML never shows wrong availability. A **webhook** triggers **on-demand revalidation** when the CMS changes a product, protected by a secret.
- **Search (SSR + streaming):** reading `searchParams` makes the page dynamic. Results stream inside Suspense.
- **Dashboard (CSR):** a plain Vite SPA is the simplest option for private, highly interactive UI.
- Framework APIs (`revalidate`, `generateStaticParams`, `revalidatePath`) and caching defaults change between versions. Check your framework's current docs.

### Visual Diagram

```mermaid
flowchart TD
    Start["New route"] --> SEO{"Needs SEO or fast first content?"}
    SEO -->|"No (private, interactive)"| CSR["CSR (Vite SPA or SPA mode)"]
    SEO -->|"Yes"| Same{"Same content for all users?"}
    Same -->|"No (personalized)"| Mostly{"Mostly static with small personal parts?"}
    Mostly -->|"Yes"| PPR["Static shell + dynamic holes<br/>(partial pre-rendering or client fetch)"]
    Mostly -->|"No"| SSR["SSR with streaming"]
    Same -->|"Yes"| Fresh{"How fresh must data be?"}
    Fresh -->|"Seconds"| SSR
    Fresh -->|"Minutes to hours, or on content change"| ISR["ISR / on-demand revalidation"]
    Fresh -->|"Changes only on deploy"| SSG["SSG"]
```

**Explanation:** start with SEO and first-paint needs, then personalization, then data freshness. Private interactive routes are often CSR. Shared content picks among SSG, ISR and SSR by freshness. Mostly-static pages with small personalized pieces combine a static shell with dynamic parts.

### Real-World Example

A travel site initially rendered everything with SSR, so server costs grew with traffic and every page waited for slow pricing APIs. The team moved destination guides to **SSG**, hotel pages to **ISR** with webhook revalidation, used **streaming** for live prices, and kept the booking flow as **CSR behind auth**. Server costs dropped about 70% and LCP improved on most routes.

### Best Practices

- Choose the strategy **per route**, not per app.
- Default to static (SSG/ISR) where possible: cheapest and fastest.
- Stream slow sections instead of blocking whole pages.
- Keep personalized or volatile data out of cached HTML (fetch on the client, or stream).
- Protect revalidation endpoints with secrets.
- Measure LCP, INP, TTFB and server cost after choosing.

### Common Mistakes

- SSR for everything "for SEO," including private dashboards.
- Caching personalized pages at the CDN, leaking one user's data to others.
- Full static builds for millions of pages instead of ISR or on-demand generation.
- Using CRA for new projects (deprecated).
- Ignoring hydration cost when choosing SSR.

### Interview Tip

Use a **comparison table**, then a **decision process** (SEO → personalization → freshness → scale → slow parts), and give a **route map** for a realistic app. Mentioning **partial pre-rendering**, **streaming** and the **CDN caching risk with personalized data** shows senior architecture skills.

## Key Takeaways

- CSR: client renders; simple but slower first content and weaker SEO.
- SSR: per-request HTML; fresh but costs server time.
- SSG: build-time HTML; fastest and cheapest but static.
- ISR: static plus background or on-demand regeneration.
- Mix strategies per route; streaming and partial pre-rendering combine their strengths.

## References

- [React – Creating a React App (frameworks)](https://react.dev/learn/creating-a-react-app)
- [React Blog – Sunsetting Create React App](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)
- [React – Server React DOM APIs](https://react.dev/reference/react-dom/server)
- [React – Static React DOM APIs (prerender)](https://react.dev/reference/react-dom/static)
- [Next.js – Incremental Static Regeneration](https://nextjs.org/docs/app/guides/incremental-static-regeneration)
- [React Router – Rendering Strategies](https://reactrouter.com/start/framework/rendering)
- [web.dev – Rendering on the Web](https://web.dev/articles/rendering-on-the-web)
