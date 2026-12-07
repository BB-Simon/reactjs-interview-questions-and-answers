# Question 33: What Security Considerations Apply to React Applications?

**Level:** Advanced

**Category:** Security

**Difficulty:** Senior

## Question

React escapes output by default, so are React apps "safe" from XSS? What security risks remain (XSS vectors, `dangerouslySetInnerHTML`, URL injection, token storage, CSRF, Server Functions, SSR data leaks, dependencies), and how do you mitigate them?

## Answer

React **escapes** values rendered in JSX (`{userInput}` becomes text, not HTML), which prevents the most common XSS. But React apps still face many risks:

| Risk | Example | Mitigation |
|---|---|---|
| **XSS via `dangerouslySetInnerHTML`** | Rendering user-generated HTML/Markdown | Sanitize with **DOMPurify** (or a sanitizing Markdown renderer); prefer rendering structured data |
| **XSS via URLs** | `<a href={userUrl}>` with `javascript:alert(1)` | Validate URL protocols (allow `http:`, `https:`, `mailto:`). React has deprecated and guards against `javascript:` URLs, but validate yourself instead of relying on that |
| **XSS via SSR state injection** | `<script>window.__STATE__ = ${JSON.stringify(state)}</script>` with `</script>` inside data | Serialize safely (escape `<`, `>`, `&`, U+2028/2029) or use framework-provided serialization |
| **DOM manipulation** | `ref.current.innerHTML = input`, `eval`, `new Function`, `document.write` | Avoid; sanitize; enforce **Trusted Types** |
| **Token theft** | Storing JWTs in `localStorage` (readable by any XSS) | Prefer **HttpOnly, Secure, SameSite cookies**; short-lived tokens; BFF (backend-for-frontend) pattern |
| **CSRF** | Cookie-authenticated mutation triggered from another site | `SameSite=Lax/Strict` cookies, CSRF tokens, Origin checks (frameworks protect Server Functions with origin checks) |
| **Server Functions / API exposure** | Any `"use server"` function is a public endpoint | **Validate input** (Zod), **authenticate and authorize** in every function, rate-limit, never trust client-sent IDs blindly |
| **Data leaks via RSC/SSR props** | Passing a full DB user object (with `passwordHash`) to a Client Component | DTOs/data access layer, `server-only` package, taint APIs |
| **Secrets in the client bundle** | `VITE_`/`NEXT_PUBLIC_` env vars or hard-coded API keys | Keep secrets on the server; public env vars are public |
| **Client-side authorization only** | Hiding admin buttons but API allows the action | Enforce authorization on the server |
| **Open redirects** | `navigate(searchParams.get("next"))` | Allow only relative internal paths or an allowlist |
| **Supply chain** | Compromised npm packages | Lockfiles, `npm audit`/Dependabot/Renovate, minimal dependencies, provenance, pinned CI actions |
| **Clickjacking** | Your app framed by a malicious site | `Content-Security-Policy: frame-ancestors` / `X-Frame-Options` |

**Defense in depth:** a strong **Content Security Policy** (nonce-based scripts, no `unsafe-inline`), security headers, server-side validation, least-privilege APIs and regular dependency audits.

### Detailed Explanation

#### What React escapes (and what it doesn't)

```tsx
const input = '<img src=x onerror="alert(1)">';
<p>{input}</p>                                     // ✅ rendered as text
<div dangerouslySetInnerHTML={{ __html: input }} /> // ❌ executes
<a href={input}>link</a>                           // attribute value is escaped, but protocol isn't checked
<a href="javascript:alert(1)">x</a>                // ❌ dangerous protocol (React warns)
```

Escaping protects **text content and attribute values**, not the **semantics** of attributes like `href`, `src`, `formAction`, or `style` with user-controlled URLs.

#### Sanitizing HTML

```tsx
import DOMPurify from "dompurify";
const clean = DOMPurify.sanitize(dirtyHtml, { USE_PROFILES: { html: true } });
<div dangerouslySetInnerHTML={{ __html: clean }} />
```

Sanitize **on render** (or on the server with a server-compatible sanitizer like `isomorphic-dompurify`) — not only when saving.

#### URL validation

```ts
export function safeUrl(url: string): string | undefined {
  try {
    const parsed = new URL(url, window.location.origin);
    return ["http:", "https:", "mailto:"].includes(parsed.protocol) ? parsed.toString() : undefined;
  } catch {
    return undefined;
  }
}
```

#### Token storage

- `localStorage`/`sessionStorage`: readable by any script (XSS → token stolen).
- In-memory: lost on reload; still accessible to XSS during the session.
- **HttpOnly cookies**: not readable by JavaScript; combine with `Secure`, `SameSite`, CSRF protection.
- **BFF pattern**: the browser talks to your backend with a session cookie; the backend holds OAuth tokens.

#### Server Functions security

```ts
"use server";
export async function deleteProject(projectId: string) {
  const session = await requireSession();                     // authentication
  const parsed = z.string().uuid().parse(projectId);          // validation
  const project = await db.project.findUnique({ where: { id: parsed } });
  if (!project || project.ownerId !== session.userId) {       // authorization (ownership)
    throw new Error("Not found");
  }
  await db.project.delete({ where: { id: parsed } });
}
```

Even though Server Functions look like local function calls, attackers can call them directly with any arguments.

#### Preventing server data leaks

- Return **DTOs** from a data access layer (only fields the UI needs).
- `import "server-only"` in modules containing secrets/DB access: importing them from client code fails the build.
- Experimental **taint APIs** (`experimental_taintObjectReference`, `experimental_taintUniqueValue`) prevent specific objects/values from crossing to the client.

#### Content Security Policy

```text
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-{random}' 'strict-dynamic';
  object-src 'none';
  base-uri 'none';
  frame-ancestors 'none';
  require-trusted-types-for 'script';
```

Nonce-based CSP blocks injected scripts even if an XSS bug exists. React's SSR APIs accept a `nonce` option for the inline scripts they generate. **Trusted Types** forces DOM sinks (`innerHTML`) to receive sanitized objects.

#### Keeping React itself up to date

Security fixes ship in patch releases (for example, critical vulnerabilities in React Server Components packages were patched in late 2025). Monitor advisories and update promptly, especially for server-side packages (`react-server-dom-*`) and frameworks.

### How It Works Behind the Scenes

1. When rendering text, `react-dom` sets text content or escaped attribute values, so markup in strings is never parsed as HTML.
2. `dangerouslySetInnerHTML` assigns `innerHTML` directly: the browser parses the string, including event handler attributes.
3. Server Functions are exposed as HTTP endpoints identified by an id. Any client can call them with arbitrary serialized arguments.
4. CSP is enforced by the browser: scripts without a valid nonce or hash (or from disallowed origins) are blocked even if injected.

### Code Example

Safe rendering utilities and a secured Server Function:

```tsx
// security/SafeHtml.tsx
import DOMPurify from "dompurify";

export function SafeHtml({ html, className }: { html: string; className?: string }) {
  const clean = DOMPurify.sanitize(html, {
    USE_PROFILES: { html: true },
    FORBID_TAGS: ["style", "form"],
    FORBID_ATTR: ["style"],
  });
  return <div className={className} dangerouslySetInnerHTML={{ __html: clean }} />;
}
```

```tsx
// security/SafeLink.tsx
import type { ComponentProps } from "react";

const ALLOWED_PROTOCOLS = new Set(["http:", "https:", "mailto:"]);

export function toSafeHref(href: string): string | undefined {
  try {
    const url = new URL(href, "https://placeholder.invalid"); // base resolves relative URLs
    if (!ALLOWED_PROTOCOLS.has(url.protocol)) return undefined;
    return href;
  } catch {
    return undefined;
  }
}

export function SafeLink({ href, children, ...rest }: ComponentProps<"a"> & { href: string }) {
  const safeHref = toSafeHref(href);
  if (!safeHref) return <span>{children}</span>;
  const isExternal = /^https?:\/\//i.test(safeHref) && !safeHref.startsWith(window.location.origin);
  return (
    <a
      href={safeHref}
      {...(isExternal ? { target: "_blank", rel: "noopener noreferrer" } : {})}
      {...rest}
    >
      {children}
    </a>
  );
}
```

```ts
// app/projects/actions.ts — Server Function with validation and authorization
"use server";
import "server-only";
import { z } from "zod";
import { revalidatePath } from "next/cache";
import { db } from "@/lib/db";
import { requireSession } from "@/lib/auth";

const RenameInput = z.object({
  projectId: z.string().uuid(),
  name: z.string().trim().min(1).max(100),
});

export async function renameProject(input: unknown) {
  const session = await requireSession();                 // 1) authentication
  const { projectId, name } = RenameInput.parse(input);   // 2) validation (never trust the client)

  const project = await db.project.findUnique({
    where: { id: projectId },
    select: { id: true, ownerId: true },
  });
  if (!project || project.ownerId !== session.userId) {   // 3) authorization (ownership)
    return { ok: false as const, error: "Project not found." }; // don't reveal existence
  }

  await db.project.update({ where: { id: projectId }, data: { name } });
  revalidatePath(`/projects/${projectId}`);
  return { ok: true as const };                           // 4) minimal response (no internal fields)
}
```

```ts
// lib/dto.ts — a data access layer returning safe DTOs
import "server-only";
import { db } from "./db";

export type PublicUser = { id: string; displayName: string; avatarUrl: string | null };

export async function getPublicUser(id: string): Promise<PublicUser | null> {
  const user = await db.user.findUnique({
    where: { id },
    select: { id: true, displayName: true, avatarUrl: true }, // never select passwordHash, email, etc.
  });
  return user;
}
```

### Code Explanation

- **`SafeHtml`** sanitizes untrusted HTML with DOMPurify before using `dangerouslySetInnerHTML`, and forbids risky tags and attributes.
- **`SafeLink`** blocks dangerous protocols (`javascript:`, `data:`, `vbscript:`), and adds `rel="noopener noreferrer"` for external links opened in new tabs (preventing reverse tabnabbing).
- **`renameProject`** treats the Server Function as a public endpoint: it authenticates, validates input with Zod (`unknown` input type forces validation), checks **ownership**, returns a generic error to avoid leaking existence, and returns minimal data.
- **`import "server-only"`** makes the build fail if these modules are imported into client code.
- **`getPublicUser`** selects only safe fields, so Server Components can't accidentally pass sensitive data to Client Components.

### Visual Diagram

```mermaid
flowchart TD
    Attacker["Attacker input<br/>HTML, URLs, forged requests"] --> Client["React client"]
    Client --> E1{"Rendered as JSX text?"}
    E1 -->|"Yes"| Safe1["Escaped by React"]
    E1 -->|"dangerouslySetInnerHTML"| San["DOMPurify sanitize"]
    E1 -->|"href / src"| Url["Protocol allowlist"]
    Client --> CSP["CSP with nonces + Trusted Types<br/>(blocks injected scripts)"]
    Attacker -->|"direct call"| SF["Server Function / API"]
    SF --> Auth["Authenticate"]
    Auth --> Val["Validate input (schema)"]
    Val --> Authz["Authorize (ownership, roles)"]
    Authz --> DTO["Return minimal DTO"]
    Cookie["HttpOnly Secure SameSite cookies"] --> SF
```

**Explanation:** on the client, React's escaping covers text; dangerous sinks need sanitization and URL validation; CSP and Trusted Types provide a safety net if something slips through. On the server, every Server Function or API endpoint authenticates, validates, authorizes and returns minimal data, and session cookies are protected from JavaScript access and cross-site use.

### Real-World Example

A community forum allowed Markdown posts rendered with a library that allowed raw HTML. An attacker posted `<img src=x onerror=...>` that stole JWTs stored in `localStorage`, taking over moderator accounts. Remediation: sanitize rendered HTML with DOMPurify, move sessions to HttpOnly `SameSite=Lax` cookies, add a nonce-based CSP, and add server-side authorization checks on moderation endpoints that had relied on hidden UI buttons.

### Best Practices

- Never render unsanitized HTML; avoid `dangerouslySetInnerHTML` when possible.
- Validate URL protocols for user-provided links and sources.
- Store sessions in HttpOnly, Secure, SameSite cookies; protect against CSRF.
- Treat Server Functions and APIs as public: authenticate, validate, authorize.
- Send minimal DTOs from server to client; use `server-only`.
- Deploy a strict CSP and security headers.
- Keep React, frameworks and dependencies updated; audit continuously.

### Common Mistakes

- Assuming React makes apps immune to XSS.
- Storing tokens in `localStorage`.
- Relying on hidden UI for authorization.
- Putting secrets in public environment variables.
- Passing full database records to Client Components.
- Ignoring dependency advisories.

### Interview Tip

Start with **what React protects** (escaping) and **what it doesn't** (HTML sinks, URLs, server endpoints, data exposure, storage). Cover **client** (sanitization, CSP), **transport/session** (cookies, CSRF) and **server** (Server Functions validation/authorization, DTOs). Mentioning **CSP nonces**, **Trusted Types**, **`server-only`** and **taint APIs** shows deep, modern awareness.

## Key Takeaways

- React escapes JSX text, but HTML sinks and URL attributes remain dangerous.
- Sanitize HTML, validate URLs, and enforce CSP and Trusted Types.
- Use HttpOnly cookies and CSRF protections for sessions.
- Server Functions are public endpoints: authenticate, validate and authorize every call.
- Prevent data leaks with DTOs, `server-only` and taint APIs; keep dependencies updated.

## References

- [React – dangerouslySetInnerHTML](https://react.dev/reference/react-dom/components/common#dangerously-setting-the-inner-html)
- [React – Server Functions: Security considerations](https://react.dev/reference/rsc/server-functions)
- [React – experimental_taintObjectReference](https://react.dev/reference/react/experimental_taintObjectReference)
- [React Blog – Critical Security Vulnerability in React Server Components](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)
- [OWASP – Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP – Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [MDN – Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
- [DOMPurify](https://github.com/cure53/DOMPurify)
