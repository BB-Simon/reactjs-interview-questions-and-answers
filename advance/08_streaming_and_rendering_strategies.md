# Question 08: How Does Streaming Server Rendering Work, and What Rendering Strategies Does Modern React Support?

**Level:** Advanced

**Category:** Server Rendering / Architecture

**Difficulty:** Senior

## Question

Explain streaming SSR in React: how `renderToPipeableStream` / `renderToReadableStream` work, what the "shell" is, how out-of-order streaming and progressive hydration work, and how static pre-rendering (`prerender`) and partial pre-rendering fit in. What are the trade-offs?

## Answer

**Traditional SSR** (`renderToString`) renders the **entire** page to an HTML string before sending anything. One slow data dependency delays the whole response (a slow TTFB), and the client must download all JavaScript and hydrate the **entire** page before anything is interactive.

**Streaming SSR** (React 18+) sends HTML **progressively**:

1. React renders the **shell**: the UI outside (or above) any suspended Suspense boundaries, with **fallbacks** in place of pending content. It **flushes it immediately**.
2. As each suspended boundary's data resolves, React streams the **completed HTML for that boundary** (in any order, so it is "out-of-order streaming") along with a tiny inline script that **swaps** the fallback for the content.
3. The client can **start hydrating** as soon as the shell and the JavaScript arrive. Each Suspense boundary hydrates **independently** (**selective hydration**), and React prioritizes the boundaries the user interacts with.

APIs:
- **`renderToPipeableStream`** (Node.js streams) with callbacks `onShellReady`, `onShellError`, `onAllReady` and `onError`.
- **`renderToReadableStream`** (Web Streams: edge runtimes, Deno, Bun, Cloudflare). Returns a promise for a stream, with `stream.allReady`.
- **`prerender` / `prerenderToNodeStream`** (`react-dom/static`, React 19): render to static HTML **waiting for all data**, for **SSG** at build time.
- **Partial pre-rendering** (React 19.2 APIs: `prerender` producing a "postponed" state, then `resume` / `resumeAndPrerender`): pre-render the **static shell** at build time, serve it from a CDN, and **resume** rendering the dynamic holes per request. Frameworks like Next.js build on this.

Trade-offs: streaming improves **TTFB, FCP and perceived performance**, but it requires **Suspense-aware data fetching**, careful **status code and header** handling (headers are sent with the shell), **SEO** considerations for content streamed late (crawlers generally wait for the full response), and infrastructure that supports streaming (some proxies and CDNs buffer responses).

### Detailed Explanation

#### Timeline comparison

```text
renderToString:   [server: fetch all data + render all ───────────]──send──▶[download JS][hydrate ALL]▶ interactive

Streaming:        [shell]─send─▶ (browser paints shell + fallbacks)
                  [comments data]────send chunk──▶ (swap in)
                  [download JS][hydrate shell][hydrate boundary A][hydrate B]... interactive progressively
```

#### The shell and errors

- **Shell:** everything not wrapped in a pending boundary. If the shell itself throws, `onShellError` fires. Send a fallback error page with status 500.
- **Errors inside a boundary** after the shell was sent: React streams the boundary's **fallback** and logs the error with `onError`. The client then tries to render that boundary on the client (a recoverable error).
- **Status codes:** once the shell is flushed, headers (including the status) are already sent. Decide on 404 or 500 **before** the shell is ready (for example, data needed for the status code should be loaded outside Suspense or in a loader).

#### Bots and `onAllReady`

For crawlers or static generation, you might wait for **all** content (`onAllReady` / `stream.allReady`) before sending, so the HTML is complete. Frameworks detect bots, or let you configure this.

#### Out-of-order streaming (simplified HTML)

```html
<!-- shell -->
<main>
  <h1>Product</h1>
  <!--$?--><template id="B:0"></template><p>Loading reviews…</p><!--/$-->
</main>

<!-- later in the same response -->
<div hidden id="S:0"><section>…reviews HTML…</section></div>
<script>$RC("B:0", "S:0")</script>  <!-- moves the content into place, removes the fallback -->
```

Exact markers are implementation details, but the idea is: placeholders + hidden content + small swap scripts.

#### Selective hydration

- `hydrateRoot(document, <App />)` starts hydrating.
- Boundaries hydrate as their code and data become available.
- **User interaction** in a non-hydrated boundary bumps its priority. React hydrates it first and replays the event.

#### Static and partial pre-rendering

| Strategy | When HTML is generated | API / mechanism |
|---|---|---|
| CSR | In the browser | `createRoot` |
| SSR (buffered) | Per request, all at once | `renderToString` (legacy for streaming purposes) |
| Streaming SSR | Per request, progressively | `renderToPipeableStream` / `renderToReadableStream` |
| SSG | At build time, waits for all data | `prerender` / `prerenderToNodeStream` |
| Partial pre-rendering | Static shell at build time, dynamic holes per request | `prerender` (postpone) + `resume` (frameworks such as Next.js) |
| ISR (framework feature) | Static, re-generated in the background after a time or on demand | Next.js `revalidate`, on-demand revalidation |

### How It Works Behind the Scenes

1. Fizz (React's streaming server renderer) renders the tree into **segments**. Suspended boundaries become pending segments with their fallback HTML.
2. When the shell is complete, `onShellReady` fires and React starts writing completed segments to the stream.
3. As each boundary's data resolves, Fizz renders its segment and writes it as hidden HTML plus a small inline instruction script that swaps it into place.
4. On the client, `hydrateRoot` hydrates the shell, and boundaries hydrate independently once their HTML and code are available.

### Code Example

A minimal Node.js streaming server with Express:

```tsx
// server.tsx
import express from "express";
import { renderToPipeableStream } from "react-dom/server";
import { App } from "./App";

const app = express();

app.get("*", (req, res) => {
  let didError = false;

  const { pipe, abort } = renderToPipeableStream(<App url={req.url} />, {
    bootstrapScripts: ["/assets/client.js"], // starts hydration on the client
    onShellReady() {
      // The shell is ready: send headers and start streaming
      res.statusCode = didError ? 500 : 200;
      res.setHeader("Content-Type", "text/html; charset=utf-8");
      pipe(res);
    },
    onShellError(error) {
      // Nothing could be rendered: send a minimal fallback page
      res.statusCode = 500;
      res.setHeader("Content-Type", "text/html; charset=utf-8");
      res.send("<!doctype html><h1>Something went wrong</h1>");
      console.error(error);
    },
    onAllReady() {
      // Everything (including Suspense content) finished rendering.
      // For crawlers you could wait for this before piping.
    },
    onError(error) {
      didError = true;
      console.error("Streaming error:", error);
    },
  });

  // Don't keep the connection open forever if some data never resolves
  setTimeout(() => abort(), 10_000);
});

app.listen(3000);
```

```tsx
// App.tsx (shared by server and client)
import { Suspense } from "react";
import { Reviews } from "./Reviews"; // suspends while loading data (Suspense-enabled source)

export function App({ url }: { url: string }) {
  return (
    <html lang="en">
      <head>
        <meta charSet="utf-8" />
        <title>Product</title>
      </head>
      <body>
        <header>My Store</header>
        <main>
          <h1>Mechanical Keyboard</h1>
          <p>$129.00</p>
          <Suspense fallback={<p>Loading reviews…</p>}>
            <Reviews productId="kb-1" />
          </Suspense>
        </main>
      </body>
    </html>
  );
}
```

```tsx
// client.tsx
import { hydrateRoot } from "react-dom/client";
import { App } from "./App";

hydrateRoot(document, <App url={window.location.pathname} />);
```

### Code Explanation

- **`renderToPipeableStream`** starts rendering immediately. React renders the header, title and price, and when `Reviews` suspends, it emits the fallback.
- **`onShellReady`** fires once the shell is complete. We set the status and headers and `pipe` to the response. The browser can paint the product title and price right away.
- When `Reviews`' data resolves, React **streams** its HTML and a swap script into the **same** response.
- **`bootstrapScripts`** injects the client bundle. `hydrateRoot` on the client attaches to the existing HTML and hydrates boundaries as they become ready.
- **`onShellError`** handles failures before anything was sent. **`onError`** logs errors inside boundaries (the client will retry those boundaries).
- **`abort()`** after a timeout stops waiting for slow data. Remaining boundaries are left with fallbacks and are rendered on the client.
- In practice, frameworks (Next.js, React Router framework mode) handle all of this for you.

### Visual Diagram

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server (React)
    participant DB as Data source

    B->>S: GET /product/kb-1
    S->>S: render shell (Reviews suspends: fallback)
    S-->>B: stream shell HTML + fallback + script tags
    B->>B: paint header, title, price, "Loading reviews"
    S->>DB: load reviews
    B->>S: GET /assets/client.js
    S-->>B: client.js
    B->>B: hydrateRoot: hydrate shell
    DB-->>S: reviews data
    S-->>B: stream reviews HTML + swap script (same response)
    B->>B: swap fallback for reviews, hydrate Reviews boundary
```

**Explanation:** the server sends the shell as soon as possible, so the user sees meaningful content early. Data for suspended parts keeps loading on the server, and the client downloads JavaScript and hydrates the shell in parallel. When the slow data is ready, the server streams the missing HTML into the same response, and the client swaps it in and hydrates that boundary independently.

### Real-World Example

A news site moved from `renderToString` to streaming: the article body (cached and fast) is in the shell, while personalized recommendations and comments are inside Suspense boundaries. TTFB dropped from about 800 ms (blocked by the recommendation service) to about 120 ms, and LCP improved significantly. Partial pre-rendering later let the static article shell be served from the CDN, with only the personalized parts rendered per request.

### Best Practices

- Put **critical, fast content** in the shell. Put **slow or personalized** content inside Suspense boundaries.
- Decide on **status codes** and redirects before flushing the shell.
- Use **`abort` timeouts** so slow dependencies don't hang responses.
- Make sure proxies and CDNs **don't buffer** streamed responses (check compression and buffering settings).
- Wait for `onAllReady` for bots or static generation if complete HTML is required.
- Prefer a **framework** that implements streaming, caching and pre-rendering correctly.

### Common Mistakes

- Wrapping the entire page in one boundary, so the shell is empty.
- Fetching data in `useEffect`, which doesn't run on the server and doesn't stream.
- Setting headers or cookies after streaming has started.
- Assuming streamed content is always indexed by crawlers.
- Infrastructure that buffers the whole response, which removes the benefits of streaming.

### Interview Tip

Contrast **`renderToString`** with **streaming**, explain the **shell**, **out-of-order streaming with swap scripts**, **error and status handling**, and **selective hydration**, and connect them to **SSG (`prerender`)** and **partial pre-rendering (`resume`)**. Discussing infrastructure pitfalls (buffering proxies, status codes) is a strong senior signal.

## Key Takeaways

- Streaming SSR sends the shell first and streams Suspense content as it resolves.
- `renderToPipeableStream` (Node) and `renderToReadableStream` (Web) are the streaming APIs.
- Headers and status are fixed when the shell flushes. Decide them early.
- Selective hydration hydrates boundaries independently, prioritizing user interaction.
- `prerender` enables SSG, and partial pre-rendering combines a static shell with dynamic holes.

## References

- [React – renderToPipeableStream](https://react.dev/reference/react-dom/server/renderToPipeableStream)
- [React – renderToReadableStream](https://react.dev/reference/react-dom/server/renderToReadableStream)
- [React – prerender (react-dom/static)](https://react.dev/reference/react-dom/static/prerender)
- [React – resume](https://react.dev/reference/react-dom/server/resume)
- [React – hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot)
- [React Blog – React 19.2: Partial Pre-rendering](https://react.dev/blog/2025/10/01/react-19-2)
- [React Working Group – New Suspense SSR Architecture in React 18](https://github.com/reactwg/react-18/discussions/37)
