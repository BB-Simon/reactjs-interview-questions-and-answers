# Question 11: How Are Server Components Different from Traditional SSR?

**Level:** Advanced

**Category:** Server Components / Server Rendering

**Difficulty:** Senior

## Question

Server-Side Rendering (SSR) and React Server Components both "render on the server." What is the actual difference? Can they be used together, and what does each one solve?

## Answer

They solve **different problems** and are **complementary**:

| | Traditional SSR | React Server Components |
|---|---|---|
| **Output** | **HTML** for the initial page load | **RSC payload** (serialized component tree), which can also be turned into HTML |
| **Which components run on the server** | **All** components (they also run again on the client) | Only **Server Components**. Client Components run on the client (and also during SSR) |
| **JavaScript shipped** | Code for **every** component (needed for hydration) | Code for **Client Components only** |
| **Hydration** | Entire tree hydrates | Only Client Components hydrate |
| **Data fetching** | Before render (`getServerSideProps`, loaders), passed as props, then serialized for hydration | Inside components (`async` + `await`), at any depth |
| **Runs** | Initial request only; client takes over afterwards | Initial request **and** subsequent navigations or refreshes (re-fetches payload) |
| **Client state on refresh** | N/A (navigation is client-side) | Preserved: new payload is reconciled into the existing tree |
| **Main benefit** | Fast first paint, SEO | Smaller bundles, direct data access, server-driven UI updates |

In short: **SSR is about *when and where* HTML is produced for the first load. RSC is about *which components ever need to exist in the browser*.**

Modern frameworks use **both**: RSC generates the payload, then SSR turns that payload (plus Client Components) into HTML for the first request. Later navigations fetch only the RSC payload.

### Detailed Explanation

#### Traditional SSR flow

1. The server fetches data (often all of it, before rendering).
2. React renders the **whole tree** to HTML.
3. The data is serialized into the page (for example `__NEXT_DATA__` or a `window.__INITIAL_STATE__` script).
4. The browser shows HTML, downloads **all component code**, and **hydrates** the whole tree by re-running every component.
5. After that, the app behaves like a SPA: data is fetched from APIs, components render on the client.

Cost: the **"double data" and "double render" problem**. Static content is rendered on the server, sent as HTML, **and** its code plus data are sent again so the client can hydrate it.

#### RSC + SSR flow

1. Server Components run and produce the RSC payload (static output + references to Client Components).
2. For the initial request, **SSR** renders that payload plus Client Components to HTML (streaming).
3. The browser shows HTML, loads the **Client Component code only**, and hydrates only those parts. Static Server Component output never hydrates; it is already final.
4. On navigation, the client fetches a new **RSC payload** (not HTML) and reconciles it.

#### Can you use one without the other?

- **SSR without RSC:** classic Next.js Pages Router, Remix v1/v2, React Router framework mode without RSC. This is still widely used and valid.
- **RSC without SSR:** possible. For example, an SPA that fetches RSC payloads from a server, or Server Components rendered at build time into a static payload. The first paint then depends on client JS.
- **Both:** Next.js App Router and other RSC frameworks (the common setup).

#### What RSC doesn't replace

- **Interactivity:** client state, events and effects still live in Client Components.
- **Client data libraries:** TanStack Query remains useful for highly interactive, client-driven data (infinite scroll, polling, optimistic UI in client-heavy areas).
- **SSR itself:** RSC benefits first paint only when combined with SSR or static generation.

#### Trade-offs of RSC

- Requires a framework or bundler integration (more infrastructure).
- A server is needed at runtime unless pages are fully static.
- New mental model (boundaries, serialization, caching, revalidation).
- Server work on every navigation (mitigated by caching).

### How It Works Behind the Scenes

1. Traditional SSR: `renderToPipeableStream` renders every component to HTML, and the client re-renders everything with `hydrateRoot` to attach behavior.
2. RSC: the Flight renderer produces a component payload. Server Component output is static data in that payload, with no client code to run.
3. For the first request, the framework feeds the RSC payload to the SSR renderer to produce HTML and inlines the payload so the client doesn't refetch it.
4. On navigation, only a new RSC payload is fetched and reconciled into the existing tree, which preserves Client Component state.

### Code Example

The same product page in both models.

**Traditional SSR (data fetched up front, every component hydrates):**

```tsx
// Pages-style SSR (conceptual)
export async function getServerSideProps({ params }: { params: { id: string } }) {
  const product = await fetchProduct(params.id);
  const reviews = await fetchReviews(params.id);
  return { props: { product, reviews } }; // serialized into the HTML for hydration
}

export default function ProductPage({ product, reviews }: { product: Product; reviews: Review[] }) {
  return (
    <main>
      <ProductGallery images={product.images} />           {/* JS shipped + hydrated */}
      <MarkdownDescription markdown={product.description} /> {/* Markdown lib shipped to client! */}
      <AddToCartButton productId={product.id} />
      <ReviewList reviews={reviews} />                      {/* JS shipped + hydrated */}
    </main>
  );
}
```

**RSC (server-only components, data fetched where used, only interactive parts shipped):**

```tsx
// app/products/[id]/page.tsx — Server Component
import { Suspense } from "react";
import { AddToCartButton } from "./AddToCartButton"; // "use client"
import { ImageCarousel } from "./ImageCarousel";     // "use client"

export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await fetchProduct(id);
  return (
    <main>
      <ImageCarousel images={product.images} />     {/* client: interactive */}
      <MarkdownDescription markdown={product.description} /> {/* server: no JS shipped */}
      <AddToCartButton productId={product.id} />    {/* client: interactive */}
      <Suspense fallback={<p>Loading reviews…</p>}>
        <ReviewList productId={id} />                {/* server: fetches its own data, streams */}
      </Suspense>
    </main>
  );
}

async function MarkdownDescription({ markdown }: { markdown: string }) {
  const { renderMarkdown } = await import("@/lib/markdown"); // stays on the server
  return <div dangerouslySetInnerHTML={{ __html: await renderMarkdown(markdown) }} />;
}

async function ReviewList({ productId }: { productId: string }) {
  const reviews = await fetchReviews(productId);
  return <ul>{reviews.map((r) => <li key={r.id}>{r.text}</li>)}</ul>;
}
```

### Code Explanation

- **SSR version:** all data is fetched before rendering, serialized into the page, and **every component's code** (including the Markdown library) ships to the browser to hydrate the entire tree. Reviews block the whole response.
- **RSC version:** `MarkdownDescription` and `ReviewList` are Server Components. Their code and the Markdown library **never ship**, and they never hydrate. Only `ImageCarousel` and `AddToCartButton` ship JavaScript.
- `ReviewList` fetches **its own data** inside Suspense, so it streams after the main content (no up-front waterfall blocking the page).
- In an RSC framework, the first request still produces **HTML via SSR**, so first paint is just as fast as the SSR version, but the hydration and JS costs are much lower.

### Visual Diagram

```mermaid
flowchart LR
    subgraph SSR["Traditional SSR"]
        A1["Fetch all data"] --> A2["Render ALL components to HTML"]
        A2 --> A3["Send HTML + serialized data"]
        A3 --> A4["Download JS for ALL components"]
        A4 --> A5["Hydrate entire tree"]
    end
    subgraph RSC["RSC + SSR"]
        B1["Server Components run<br/>fetch data where needed"] --> B2["RSC payload<br/>+ client references"]
        B2 --> B3["SSR payload to HTML (streamed)"]
        B3 --> B4["Download JS for Client Components only"]
        B4 --> B5["Hydrate Client Components only"]
        B6["Navigation: fetch new RSC payload,<br/>reconcile, keep client state"] --> B2
    end
```

**Explanation:** traditional SSR renders everything on the server for the first paint, then ships and re-runs everything on the client. RSC keeps server-only components on the server permanently, so the client downloads and hydrates only interactive parts. SSR is still used with RSC to produce the initial HTML, and later navigations exchange RSC payloads instead of HTML.

### Real-World Example

A marketplace on the Next.js Pages Router shipped 450 KB of JavaScript per product page, most of it for static content (descriptions, specification tables, related products) that only existed to hydrate. After migrating to the App Router with Server Components, the shipped JavaScript dropped to about 140 KB (carousel, cart, filters), hydration time was cut by more than half, and backend calls moved closer to the components that needed them.

### Best Practices

- Explain the difference clearly to your team: **SSR = HTML for first load, RSC = server-only components**.
- Use RSC to eliminate client code for static or data-display components.
- Keep SSR (or static generation) for fast first paint and SEO.
- Cache server data and payloads to keep navigations fast.
- Keep using client data libraries where interactions are client-driven.

### Common Mistakes

- Saying "RSC is just SSR" or "RSC replaces SSR."
- Assuming Server Components hydrate (they don't; there is nothing to hydrate).
- Assuming Client Components don't run on the server (they do, during SSR).
- Ignoring server costs and caching when every navigation renders on the server.

### Interview Tip

Use the table: **output (HTML vs payload)**, **which components ship JS**, **what hydrates**, **when it runs (first load vs every navigation)** and **state preservation**. Then say they're **complementary** and frameworks combine them. A precise answer here clears up one of the most common misunderstandings in modern React.

## Key Takeaways

- SSR produces HTML for the first load. All components still ship and hydrate.
- RSC keeps Server Components on the server permanently. Only Client Components ship JS.
- Server Component output never hydrates.
- RSC payloads are also fetched on navigation, preserving client state.
- Frameworks use RSC and SSR together.

## References

- [React – Server Components](https://react.dev/reference/rsc/server-components)
- [React – Server React DOM APIs](https://react.dev/reference/react-dom/server)
- [React – hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot)
- [Next.js – Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [React Blog – Introducing Zero-Bundle-Size React Server Components (2020)](https://legacy.reactjs.org/blog/2020/12/21/data-fetching-with-react-server-components.html)
