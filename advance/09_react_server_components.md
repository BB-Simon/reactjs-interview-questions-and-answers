# Question 09: What Are React Server Components (RSC) and How Do They Work?

**Level:** Advanced

**Category:** Server Components / Architecture

**Difficulty:** Senior

## Question

What are React Server Components? How do they execute, what is the RSC payload, how do `"use client"` and `"use server"` directives define boundaries, and what problems do Server Components solve compared with client-only React?

## Answer

**React Server Components (RSC)** are components that **run only on the server** (at build time or per request). Their code is **never shipped to the browser**. They can be **`async`**, read data directly (databases, file system, internal services, secrets), and render to a serialized description of UI called the **RSC payload**. Interactive parts are delegated to **Client Components**, marked by a **`"use client"`** directive at the top of a module.

How it works:

1. The server renders the **Server Component tree**. Server Components execute, `await` data and return JSX.
2. When React reaches a **Client Component** import (a module behind `"use client"`), it doesn't run it for the RSC payload. Instead, it emits a **reference** (module id + export name) plus the **serialized props** passed to it.
3. The result is the **RSC payload**: a streaming, JSON-like format describing host elements, text, client references, props and Suspense boundaries (with promises that resolve later).
4. On the client, React **reconstructs the tree** from the payload, loads the referenced Client Component code, and renders it. For the first page load, the framework **also** renders HTML with SSR (server-rendering both Server and Client Components to HTML), then hydrates the Client Components.
5. On navigation or refresh, the client fetches a **new RSC payload** and **reconciles** it into the existing tree, **preserving client state** (form inputs, open menus) where identity matches.

**`"use server"`** marks **Server Functions** (called "Server Actions" when used as form or transition actions): async functions defined on the server that client code can call like regular functions. React serializes the arguments, sends a request, runs the function on the server and returns the serialized result.

Problems solved:
- **Zero bundle cost** for server-only code (Markdown parsers, date libraries, data access).
- **Data fetching close to the data source**, without client waterfalls or an API endpoint for every view.
- **Secrets stay on the server.**
- **Streaming UI** with Suspense from the server.

RSC is a **React architecture**, but you use it through a **framework or bundler integration** (Next.js App Router, React Router's RSC support, Parcel, Vite plugins). The low-level bundler APIs aren't intended for direct app use.

### Detailed Explanation

#### Server Component capabilities and limits

| Can | Cannot |
|---|---|
| Be `async` and `await` data | Use state or effects (`useState`, `useEffect`, `useReducer`) |
| Access databases, files, secrets | Use browser APIs (`window`, `localStorage`) |
| Import server-only libraries without bundle cost | Attach event handlers (`onClick`) |
| Render Client Components and pass them serializable props | Provide or consume Context (`useContext`) |
| Pass Server Components as `children` to Client Components | Pass non-serializable values (functions, class instances) to Client Components, except Server Functions |

#### Serializable props across the boundary

Allowed: primitives, plain objects and arrays, `Date`, `Map`, `Set`, typed arrays, `Promise`s (which the client can `use()`), JSX elements (including Server Component output) and **Server Functions**. Not allowed: regular functions, class instances, unregistered symbols.

#### The boundary is a module boundary

`"use client"` marks a **module and everything it imports** as client code. You don't mark every component, only the **entry points** from the server graph into the client graph. Server Components are the **default** in RSC frameworks.

#### Composition: server content inside client components

```tsx
// Server Component
<ClientTabs>
  <ServerRenderedReport />  {/* rendered on the server, passed as children */}
</ClientTabs>
```

The Client Component receives already-rendered output as `children`. It can show or hide it without importing server code.

#### Server Functions

```tsx
// actions.ts
"use server";
export async function addComment(postId: string, formData: FormData) {
  const session = await auth();                 // ALWAYS check authorization
  if (!session) throw new Error("Unauthorized");
  await db.comment.create({ data: { postId, body: String(formData.get("body")) } });
  revalidatePath(`/posts/${postId}`);           // framework API: refresh RSC data
}
```

Server Functions are, in effect, **public HTTP endpoints**: validate input and check authorization in every one.

#### The RSC payload (simplified)

```text
0:["$","main",null,{"children":[["$","h1",null,{"children":"Post"}],["$","$L1",null,{"postId":"42"}]]}]
1:I["./LikeButton.js",["chunk-abc"],"LikeButton"]
```

Line `1` is a **client reference**: "load `LikeButton` from this chunk." `$L1` in the tree marks where it renders. The exact format is an implementation detail, but understanding the idea (tree + references + streamed chunks) helps with debugging.

### How It Works Behind the Scenes

1. The RSC renderer (Flight) executes Server Components on the server and serializes their output into a streaming row-based payload.
2. Imports from `"use client"` modules are replaced by **client references** (module id + export name) that the bundler maps to client chunks.
3. On the client, the Flight client parses the stream into React elements, loading referenced chunks. Unresolved parts are represented as lazy/promise nodes that suspend.
4. Server Function references serialize to ids. Calling one sends the encoded arguments to the server, which runs the function and streams back the result (and often a new payload).

### Code Example

A blog post page in an RSC framework (Next.js App Router style):

```tsx
// app/posts/[id]/page.tsx — Server Component (default)
import { Suspense } from "react";
import { db } from "@/lib/db";            // server-only module (never sent to the browser)
import { renderMarkdown } from "@/lib/md"; // heavy library, zero client bundle cost
import { LikeButton } from "./LikeButton";

export default async function PostPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const post = await db.post.findUnique({ where: { id } });
  if (!post) return <h1>Post not found</h1>;

  return (
    <article>
      <h1>{post.title}</h1>
      {/* renderMarkdown must sanitize its output */}
      <div dangerouslySetInnerHTML={{ __html: await renderMarkdown(post.body) }} />
      <LikeButton postId={post.id} initialLikes={post.likes} />
      <Suspense fallback={<p>Loading comments…</p>}>
        <Comments postId={post.id} />
      </Suspense>
    </article>
  );
}

async function Comments({ postId }: { postId: string }) {
  const comments = await db.comment.findMany({ where: { postId }, orderBy: { createdAt: "desc" } });
  return (
    <ul>
      {comments.map((comment) => (
        <li key={comment.id}>{comment.body}</li>
      ))}
    </ul>
  );
}
```

```tsx
// app/posts/[id]/LikeButton.tsx — Client Component
"use client";
import { useOptimistic, useTransition } from "react";
import { likePost } from "./actions";

export function LikeButton({ postId, initialLikes }: { postId: string; initialLikes: number }) {
  const [optimisticLikes, addOptimisticLike] = useOptimistic(initialLikes, (count: number) => count + 1);
  const [, startTransition] = useTransition();

  return (
    <button
      onClick={() =>
        startTransition(async () => {
          addOptimisticLike(null);
          await likePost(postId); // Server Function call
        })
      }
    >
      ♥ {optimisticLikes}
    </button>
  );
}
```

```tsx
// app/posts/[id]/actions.ts — Server Functions
"use server";
import { revalidatePath } from "next/cache";
import { db } from "@/lib/db";
import { getSession } from "@/lib/auth";

export async function likePost(postId: string) {
  const session = await getSession();
  if (!session) throw new Error("You must be signed in.");
  await db.like.upsert({
    where: { postId_userId: { postId, userId: session.userId } },
    create: { postId, userId: session.userId },
    update: {},
  });
  revalidatePath(`/posts/${postId}`);
}
```

### Code Explanation

- **`PostPage`** is an `async` Server Component. It queries the database directly and renders Markdown on the server. **Neither `db` nor `renderMarkdown` ends up in the client bundle.**
- **`Comments`** is a separate async Server Component inside `<Suspense>`, so the post streams immediately and comments stream when ready.
- **`LikeButton`** is a Client Component (`"use client"`). It receives only serializable props (`postId`, `initialLikes`). Its JavaScript is the only code shipped for this page's interactivity.
- **`likePost`** is a Server Function. The client calls it like a normal async function. It checks the **session** (authorization), writes to the database, and asks the framework to **revalidate** the page, producing a fresh RSC payload. `useOptimistic` shows the new count immediately and settles to the server value afterwards.
- `params` is a Promise in recent Next.js versions, hence `await params`.

### Visual Diagram

```mermaid
flowchart TD
    subgraph Server
        SC["PostPage (Server Component)<br/>await db, renderMarkdown"] --> SC2["Comments (async Server Component)"]
        SC --> Ref1["LikeButton reference + props"]
        SC --> Payload["RSC payload (streamed)"]
        SC2 --> Payload
        Ref1 --> Payload
        SF["likePost Server Function<br/>auth + DB write"]
    end
    subgraph Browser
        Payload --> Recon["React reconstructs tree<br/>loads client chunks"]
        Recon --> CC["LikeButton (hydrated, interactive)"]
        CC -->|"call likePost(postId)"| SF
        SF -->|"revalidate: new RSC payload"| Recon
    end
```

**Explanation:** Server Components execute on the server and produce an RSC payload containing rendered output plus references to Client Components. The browser reconstructs the tree and loads only the client chunks. Client Components call Server Functions, which mutate data and trigger a fresh payload that React merges into the existing tree while preserving client state.

### Real-World Example

A documentation site renders thousands of pages with heavy syntax highlighting and Markdown processing. Moving these to Server Components removed about 300 KB of JavaScript from every page. Only the search box, theme toggle and copy-code buttons remain Client Components. Performance scores and INP improved, and content became readable without waiting for JavaScript.

### Best Practices

- Keep components **server by default**. Add `"use client"` only for interactivity, state, effects or browser APIs.
- Push `"use client"` **down to the leaves** (small interactive islands).
- Pass Server Components to Client Components as **`children`/props** instead of importing them.
- Treat Server Functions as **public endpoints**: validate input, check authorization, rate-limit.
- Use the `server-only` package to prevent server modules from being imported into client code.
- Wrap slow data sections in **Suspense** to stream.

### Common Mistakes

- Adding `"use client"` at the top of the tree, which turns the whole app into Client Components.
- Passing plain functions or class instances as props to Client Components.
- Thinking `"use server"` marks Server Components (it marks Server Functions).
- Leaking secrets by passing whole database records to Client Components.
- Assuming Server Components re-render on client state changes (they re-render on navigation or revalidation).

### Interview Tip

Explain the **execution model** (server-only, async, zero bundle), the **payload with client references**, the **directives** (`"use client"` = boundary into the client graph, `"use server"` = Server Functions), the **serialization rules** and the **composition pattern**. Emphasize **security for Server Functions**.

## Key Takeaways

- Server Components run only on the server and ship no JavaScript.
- They can be async and access data and secrets directly.
- The RSC payload contains rendered output plus references to Client Components.
- `"use client"` marks the boundary into client code. `"use server"` marks Server Functions.
- Server Functions are public endpoints: validate and authorize every call.

## References

- [React – Server Components](https://react.dev/reference/rsc/server-components)
- [React – Server Functions](https://react.dev/reference/rsc/server-functions)
- [React – 'use client'](https://react.dev/reference/rsc/use-client)
- [React – 'use server'](https://react.dev/reference/rsc/use-server)
- [Next.js – Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
