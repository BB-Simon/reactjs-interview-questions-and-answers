# Question 01: What is React.js?

**Level:** Basic

**Category:** React Fundamentals

**Difficulty:** Beginner

## Question

What is React.js, and what problem does it solve?

## Answer

React is an open-source **JavaScript library for building user interfaces**. It was created at Meta (Facebook) and is now maintained by the React team together with the community. With React you describe **what the UI should look like for a given state**. When that state changes, React works out what changed and updates the browser DOM for you.

React is built around three main ideas:

1. **Components:** the UI is split into small, reusable pieces. Each piece is a JavaScript function that returns markup.
2. **Declarative rendering:** you describe the result (`<p>You have {count} items</p>`). You do not write the steps that change the DOM (`element.textContent = ...`).
3. **One-way data flow:** data flows down from parent components to child components through props. That makes the app easier to reason about.

### Detailed Explanation

Before libraries like React, a typical interactive page was built by **imperatively** changing the DOM. You found an element, changed its text, added or removed classes, attached event listeners and kept everything in sync by hand. As the app grew, it became very hard to know which code changed which part of the page. Bugs where "the counter says 3 but the list shows 4 items" were common, because the same data lived in many places in the DOM.

React changes the mental model:

```text
UI = f(state)
```

Your component is a function. You give it data (props and state) and it returns a description of the UI. When the data changes, React calls your function again, gets a new description and updates only the parts of the real DOM that are different.

Key characteristics:

| Characteristic | What it means |
|---|---|
| Library, not a full framework | React focuses on the view layer. Routing, data fetching and global state come from other libraries or from a React framework such as Next.js or React Router (framework mode). |
| Component-based | The UI is a tree of components. Each one owns its own markup, logic and (optionally) state. |
| Declarative | You describe *what* to render. React decides *how* to update the DOM. |
| Learn once, write anywhere | The same component model works on the web (`react-dom`), on mobile (React Native) and in other environments. |
| JSX | An HTML-like syntax extension to JavaScript that makes component markup easy to read. |
| Huge ecosystem | Routing, state management, forms, testing, UI kits and frameworks are all mature and widely used. |

### How It Works Behind the Scenes

At a high level, React is split into two parts:

- **`react`**: the core package. It defines components, Hooks, elements (`createElement`/JSX) and the rules for describing UI. It does not know anything about browsers.
- **A renderer**, such as **`react-dom`** for browsers or **React Native** for mobile. The renderer takes React's description of the UI and applies it to a real platform.

When something changes:

1. A state update is scheduled (for example `setCount(1)`).
2. React **renders**: it calls the affected component functions to get a new tree of React elements.
3. React **reconciles**: it compares the new tree with the previous one to find the differences.
4. React **commits**: it applies the minimal set of changes to the real DOM.
5. The browser paints the updated screen.

You will learn each of these steps in detail in the intermediate and advanced sections.

### Code Example

A small but complete React application:

```tsx
// main.tsx – the entry point of the application
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

```tsx
// App.tsx
import { useState } from "react";

function App() {
  const [likes, setLikes] = useState(0);

  return (
    <main>
      <h1>My first React app</h1>
      <p>This post has {likes} likes.</p>
      <button onClick={() => setLikes((previous) => previous + 1)}>Like</button>
    </main>
  );
}

export default App;
```

### Code Explanation

- `createRoot(document.getElementById("root")!)` creates a **React root** inside an existing HTML element (usually `<div id="root"></div>` in `index.html`). Everything React renders will live inside this element. The `!` is the TypeScript non-null assertion: we promise the element exists.
- `.render(<App />)` tells React to render the `App` component into that root.
- `StrictMode` is a development-only helper. It runs extra checks, such as rendering components twice, to find impure code and missing effect cleanups. It has no effect in production.
- `App` is a **function component**. It returns JSX that describes the UI.
- `useState(0)` gives the component a piece of **state** with an initial value of `0`. It returns the current value (`likes`) and a function to update it (`setLikes`).
- When the button is clicked, `setLikes((previous) => previous + 1)` asks React to update the state. React calls `App` again, gets a new description where the paragraph says `1 likes`, and updates **only that text node** in the DOM. The heading and the button stay as they are.

**Expected behavior:** the page shows a heading, a paragraph and a button. Each click increases the like count by one.

### Visual Diagram

```mermaid
flowchart LR
    S["State and props<br/>(data)"] --> C["Component function<br/>UI = f(state)"]
    C --> E["React elements<br/>(description of UI)"]
    E --> R["React DOM renderer<br/>compares and updates"]
    R --> D["Browser DOM<br/>(what the user sees)"]
    D -- "user clicks, types" --> H["Event handler"]
    H -- "setState" --> S
```

**Explanation:** data (state and props) goes into a component. The component returns React elements, which are a lightweight description of the UI. The renderer (`react-dom`) compares that description with the previous one and updates the browser DOM. When the user interacts with the page, an event handler updates the state, and the cycle starts again. You never touch the DOM directly for normal UI updates. You only change data.

### Real-World Example

Large products such as Facebook, Instagram, WhatsApp Web, Netflix's web UI, Airbnb, Shopify admin and many SaaS dashboards use React. A typical use case is a dashboard with many independent widgets (charts, tables, filters, notifications). Each widget is a component with its own state, and widgets can be reused across pages.

### Advantages and Trade-offs

**Advantages**

- A predictable mental model (`UI = f(state)`).
- Reusable components reduce duplication.
- A huge ecosystem and a large talent pool.
- Strong tooling: React DevTools, TypeScript support, testing libraries and the React Compiler.
- Works for small widgets and for very large applications.

**Trade-offs**

- It is "only" a UI library, so you must choose (or adopt a framework for) routing, data fetching and other concerns.
- JSX and a build step add some initial complexity.
- The ecosystem moves quickly. Some tutorials teach outdated patterns, such as class components or Create React App, which is now deprecated.
- Poorly structured state can cause unnecessary re-renders and performance problems.

### Best Practices

- Start new projects with a React framework (for example Next.js or React Router) or a build tool such as Vite. Do not use Create React App, which was deprecated in February 2025.
- Write function components and use Hooks.
- Think in components: split the UI into small pieces with clear responsibilities.
- Keep components pure: the same inputs should always produce the same output.

### Common Mistakes

- Calling React a "framework" without saying that it is mainly the view layer.
- Changing the DOM directly with `document.querySelector` instead of updating state.
- Thinking that React updates the whole page on every change. It updates only what is different.

### Interview Tip

A strong answer covers more than "React is a JavaScript library by Facebook." Mention the **declarative**, **component-based** model, the idea of `UI = f(state)`, **one-way data flow**, and the separation between `react` and renderers such as `react-dom`. If you can briefly describe the render → reconcile → commit cycle, you show that you understand the concept, not just the definition.

## Key Takeaways

- React is a declarative, component-based library for building user interfaces.
- You describe the UI for a given state, and React keeps the DOM in sync.
- Data flows one way: from parent to child through props.
- `react` defines components. Renderers such as `react-dom` apply them to a platform.
- Modern React uses function components, Hooks and a framework or Vite for new projects.

## References

- [React – Quick Start](https://react.dev/learn)
- [React – Thinking in React](https://react.dev/learn/thinking-in-react)
- [React – Creating a React App](https://react.dev/learn/creating-a-react-app)
- [React – createRoot](https://react.dev/reference/react-dom/client/createRoot)
- [React Blog – Sunsetting Create React App](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)
