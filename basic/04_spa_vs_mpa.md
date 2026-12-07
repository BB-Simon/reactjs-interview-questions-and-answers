# Question 04: What Is the Difference Between a Single-Page Application (SPA) and a Multi-Page Application (MPA)?

**Level:** Basic

**Category:** React Fundamentals / Architecture

**Difficulty:** Beginner

## Question

What is a Single-Page Application (SPA), how is it different from a traditional Multi-Page Application (MPA), and where does React fit in?

## Answer

- A **Multi-Page Application (MPA)** loads a **new HTML document from the server** every time the user navigates. Each link click causes a full page reload.
- A **Single-Page Application (SPA)** loads **one HTML page once**, then uses JavaScript to update the page and change the URL **without full reloads**. Navigation is handled on the client (client-side routing), and data is usually fetched as JSON from APIs.

React is often used to build SPAs (for example with Vite and React Router). However, modern React frameworks such as Next.js and React Router (framework mode) blur the line. They render HTML on the server for the first load (like an MPA) and then behave like an SPA for later navigations. This is often called a **hybrid** approach.

### Detailed Explanation

#### How an MPA works

1. The user clicks a link to `/products`.
2. The browser sends a request to the server.
3. The server builds a complete HTML page and sends it back.
4. The browser throws away the current page (including JavaScript state) and renders the new one.

**Pros:** fast first load, great SEO by default, simple mental model, works without JavaScript.
**Cons:** full reloads feel slower, state is lost between pages, and rich interactions need extra JavaScript anyway.

#### How an SPA works

1. The browser loads `index.html` (often an almost empty `<div id="root">`) and a JavaScript bundle.
2. React renders the whole UI in the browser.
3. When the user clicks a link, the router intercepts it, updates the URL with the History API and renders a different component. **No new HTML document is requested.**
4. Data is fetched from APIs as JSON.

**Pros:** app-like, smooth navigation, UI state is kept between views, and a clear split between frontend and backend.
**Cons:** slower first load (the JavaScript must download and run before anything appears), SEO and social previews need extra work, large bundles hurt performance on slow devices, and you need to handle routing, focus management and scroll restoration yourself.

#### Comparison table

| Aspect | MPA | SPA | Hybrid (SSR + client navigation) |
|---|---|---|---|
| Initial load | Full HTML from server | Empty shell + JS bundle | Full HTML from server + JS |
| Navigation | Full page reload | Client-side, no reload | Client-side after the first load |
| SEO | Excellent by default | Needs extra work | Excellent |
| Time to first content | Fast | Slower (waits for JS) | Fast |
| Interactivity | Limited without extra JS | High | High |
| Typical React setup | Rarely used alone | Vite + React Router | Next.js, React Router framework mode |

### How It Works Behind the Scenes

1. **MPA:** every navigation is a full HTTP request. The server returns a new HTML document, and the browser tears down and rebuilds the page.
2. **SPA:** the first request loads an HTML shell plus JavaScript. Then a client-side router intercepts link clicks, updates the URL with the History API (`pushState`) and renders the new screen without reloading.
3. Data for new screens is fetched with `fetch`/XHR (often JSON) and rendered by React on the client.
4. Modern frameworks blend both: server-rendered HTML for the first load, then SPA-style navigation (fetching data or RSC payloads instead of full documents).

### Code Example

A minimal SPA with client-side routing using React Router (declarative mode):

```tsx
// main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter, Routes, Route, Link } from "react-router";

function Home() {
  return <h1>Home</h1>;
}

function About() {
  return <h1>About us</h1>;
}

function App() {
  return (
    <>
      <nav>
        <Link to="/">Home</Link> | <Link to="/about">About</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </>
  );
}

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>
);
```

### Code Explanation

- `BrowserRouter` connects React Router to the browser's History API. It listens for URL changes.
- `Link` renders an `<a>` tag, but **intercepts the click**. Instead of letting the browser request a new page, it calls `history.pushState` and tells the router that the location changed.
- `Routes` looks at the current URL and renders the **first matching** `Route`.
- When you click "About", the URL becomes `/about`, `Home` unmounts and `About` mounts. There is no network request for HTML and no full reload. The `nav` stays mounted and keeps any state it has.

**Note:** in React Router v7 the package is `react-router`. Older code imports from `react-router-dom`, which still exists as a re-export for compatibility.

### Visual Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Server

    Note over U,S: Multi-Page Application
    U->>B: Click /about
    B->>S: GET /about
    S-->>B: Full HTML page
    B->>B: Discard old page, render new page

    Note over U,S: Single-Page Application
    U->>B: Click /about
    B->>B: Router intercepts click, pushState
    B->>B: React renders About component
    B->>S: (optional) GET /api/about-data
    S-->>B: JSON
    B->>B: React updates the UI
```

**Explanation:** in an MPA, every navigation goes to the server and returns a new HTML document. In an SPA, navigation happens inside the browser. React swaps components and only fetches **data** (JSON) when needed, never a whole new page.

### Real-World Example

- **Gmail, Figma and Trello** behave like SPAs. You move between views without reloads, and the app keeps a lot of state in memory.
- **News sites and e-commerce product pages** need fast first paint and SEO. They often use server rendering (MPA-style or hybrid) so the HTML is ready immediately.
- **Next.js applications** render on the server for the first request, then hydrate and navigate on the client. They get the benefits of both.

### Best Practices

- For public, SEO-sensitive pages, use server rendering or static generation (a React framework).
- For internal tools and dashboards behind a login, a client-side SPA (Vite + React Router) is often enough.
- In SPAs, split code by route so users download only what they need.
- Handle loading states, 404 routes, scroll restoration and focus management in SPAs.

### Common Mistakes

- Using plain `<a href>` for internal links in an SPA. This causes a full reload and loses state. Use the router's `Link`.
- Assuming SPAs are always faster. The first load is often slower because of large bundles.
- Forgetting server configuration. The server must return `index.html` for all SPA routes, otherwise refreshing `/about` returns a 404.

### Interview Tip

Show that you understand **why** the hybrid model exists: SPAs solved navigation smoothness but hurt first load and SEO, and server rendering frameworks bring those back. Mentioning that modern React frameworks render on the server and then hydrate on the client is a strong signal.

## Key Takeaways

- An MPA reloads the full page for every navigation. An SPA updates the page with JavaScript.
- SPAs give app-like UX but cost first-load performance and SEO.
- React is commonly used for SPAs, but modern React frameworks combine server rendering with client-side navigation.
- Use the router's `Link` for internal navigation in an SPA.

## References

- [React – Creating a React App](https://react.dev/learn/creating-a-react-app)
- [React – Build a React App from Scratch](https://react.dev/learn/build-a-react-app-from-scratch)
- [React Router – Picking a Mode](https://reactrouter.com/start/modes)
