# Question 06: How Does JSX Work Behind the Scenes?

**Level:** Basic

**Category:** JSX / React Internals

**Difficulty:** Beginner

## Question

What does JSX compile into? What is the difference between `React.createElement` and the modern JSX transform, and what is a React element?

## Answer

Browsers cannot understand JSX. During the build, a compiler turns every JSX tag into a **function call** that creates a **React element**:

- **Classic transform (before React 17):** `<h1 className="title">Hi</h1>` becomes `React.createElement("h1", { className: "title" }, "Hi")`. That is why old code had `import React from "react"` at the top of every file.
- **Automatic (modern) transform (React 17+):** the compiler automatically imports a helper from `react/jsx-runtime` and generates `jsx("h1", { className: "title", children: "Hi" })`. You no longer need to import React just to use JSX.

Both return a **React element**: a small, immutable JavaScript object that *describes* a piece of UI. It contains the element `type`, its `props` and an optional `key`. React elements are **not** DOM nodes and **not** component instances. They are cheap descriptions that React later turns into real DOM.

### Detailed Explanation

#### Step 1: JSX → function calls (build time)

```tsx
// What you write
const element = (
  <div className="card">
    <h2>Hello</h2>
    <Avatar size={40} />
  </div>
);
```

```js
// Classic transform output (React.createElement)
const element = React.createElement(
  "div",
  { className: "card" },
  React.createElement("h2", null, "Hello"),
  React.createElement(Avatar, { size: 40 })
);
```

```js
// Automatic transform output (simplified)
import { jsx as _jsx, jsxs as _jsxs } from "react/jsx-runtime";

const element = _jsxs("div", {
  className: "card",
  children: [_jsx("h2", { children: "Hello" }), _jsx(Avatar, { size: 40 })],
});
```

Notice:

- **Lowercase tags** (`"div"`, `"h2"`) become **strings**. They are host (DOM) elements.
- **Capitalized tags** (`Avatar`) become a **reference to the component function**. That is why components must start with a capital letter. `<avatar />` would become the string `"avatar"` and React would try to create an unknown HTML element.
- **Children** are passed as the `children` prop in the automatic runtime. `jsxs` is used when there are multiple static children.

#### Step 2: function calls → React elements (runtime)

Calling `jsx(...)` returns a plain object, roughly like this:

```js
{
  $$typeof: Symbol.for("react.transitional.element"), // marks it as a React element (React 19)
  type: "div",
  key: null,
  props: {
    className: "card",
    children: [
      { $$typeof: ..., type: "h2", key: null, props: { children: "Hello" } },
      { $$typeof: ..., type: Avatar, key: null, props: { size: 40 } }
    ]
  }
}
```

- `$$typeof` is a Symbol that marks the object as a genuine React element. JSON cannot contain Symbols, so a server that returns JSON cannot trick React into rendering an injected "element". This is a small security feature. React 19 changed the symbol from `react.element` to `react.transitional.element`.
- `type` is a string for DOM elements or a function or class for components.
- In React 19, `ref` is a normal prop for function components, so it lives in `props`.

#### Step 3: React elements → Fiber tree → DOM

React does **not** call `Avatar` when the element is created. It only stores a reference to it. Later, during **rendering**, React:

1. Walks the element tree.
2. Calls component functions (`Avatar(props)`) to get *their* elements.
3. Builds or updates its internal **Fiber tree**, the data structure that tracks component instances, state and effects.
4. **Commits** the changes to the real DOM (for example `document.createElement("div")`).

#### Elements vs components vs instances

| Concept | What it is | Example |
|---|---|---|
| **Component** | A function (or class) that returns elements | `function Avatar(props) { ... }` |
| **Element** | An immutable object that describes what to render | `<Avatar size={40} />` → `{ type: Avatar, props: { size: 40 } }` |
| **Instance / Fiber** | React's internal record of a mounted component, holding state, Hooks and effects | Created by React when `<Avatar />` is rendered at a position in the tree |
| **DOM node** | The real browser object | `HTMLDivElement` |

Elements are like **blueprints**. Every render creates *new* element objects, and React compares them with the previous ones to decide what to change.

### Code Example

You can see this in action without any build tools:

```tsx
import { createElement } from "react";
import { createRoot } from "react-dom/client";

function Greeting({ name }: { name: string }) {
  // Written without JSX on purpose
  return createElement("h1", { className: "greeting" }, `Hello, ${name}!`);
}

const element = createElement(Greeting, { name: "Ada" });

console.log(element.type === Greeting); // true – the element stores the function itself
console.log(element.props); // { name: "Ada" }

createRoot(document.getElementById("root")!).render(element);
```

### Code Explanation

- `createElement(Greeting, { name: "Ada" })` creates an element whose `type` is the `Greeting` function. **`Greeting` has not been called yet.**
- `console.log(element.props)` prints `{ name: "Ada" }`. The element is just data.
- `root.render(element)` starts rendering. Only now does React call `Greeting({ name: "Ada" })`. That returns another element, `{ type: "h1", props: {...} }`, which React turns into a real `<h1 class="greeting">Hello, Ada!</h1>` DOM node.

**Expected output:** an `<h1>` with the text "Hello, Ada!", and two console logs (`true` and `{ name: "Ada" }`).

### Visual Diagram

```mermaid
flowchart TD
    A["JSX: Card title='Hi'"] -->|"Build time: compiler"| B["jsx(Card, props) from react/jsx-runtime"]
    B -->|"Runtime: function call"| C["React element object<br/>type: Card, props: title"]
    C -->|"Render phase: React calls Card(props)"| D["Child elements<br/>type: 'div', type: 'h2'"]
    D -->|"Reconcile into"| E["Fiber tree<br/>(state, hooks, effects)"]
    E -->|"Commit phase"| F["Real DOM nodes<br/>div, h2"]
```

**Explanation:** JSX is compiled into `jsx()` calls at build time. At runtime those calls produce element objects. When React renders, it calls component functions to expand them into more elements, until only host elements (`div`, `h2`, ...) remain. React keeps an internal Fiber tree that matches this structure, and in the commit phase it creates or updates the real DOM nodes.

### Real-World Example

Knowing that JSX is just function calls explains many everyday behaviors:

- **Why you can store JSX in variables, arrays and props:** `const icon = <StarIcon />` is just an object.
- **Why components passed as `children` do not run until they are rendered:** `<Modal><HeavyChart /></Modal>` creates an element for `HeavyChart`, but the function runs only if `Modal` actually renders its `children`.
- **Why `import React from "react"` disappeared** from most files after React 17.

### Best Practices

- Use the automatic JSX runtime. Vite, Next.js and TypeScript (`"jsx": "react-jsx"`) all configure it by default.
- Do not import `React` only for JSX. Import the specific APIs you need (`useState`, `memo`, ...).
- Never call a component as a function (`{Avatar({ size: 40 })}`). Render it as an element (`<Avatar size={40} />`) so React can manage its state and Hooks.

### Common Mistakes

- Thinking JSX creates DOM nodes directly. It creates plain objects.
- Naming a component with a lowercase letter (`function avatar()`), which makes JSX treat it as an HTML tag.
- Calling components directly as functions. Their Hooks then attach to the *parent* component, which breaks the Rules of Hooks and state isolation.
- Mutating `element.props`. Elements are immutable (frozen in development).

### Interview Tip

A great answer covers the full pipeline: **JSX → `jsx()`/`createElement()` → React element object → rendering (calling components) → Fiber → DOM.** Mention the automatic runtime (React 17+), why components are capitalized, and that elements are cheap immutable descriptions, not instances. This shows you understand React's internals beyond its syntax.

## Key Takeaways

- JSX compiles to `jsx()` (modern) or `React.createElement()` (classic) calls.
- These calls return React elements, which are plain immutable objects with `type`, `props` and `key`.
- Lowercase tags become strings (DOM elements). Capitalized tags reference components.
- React calls your components later, during rendering, and finally updates the DOM in the commit phase.
- Elements, components, Fiber instances and DOM nodes are four different things.

## References

- [React – Writing Markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
- [React – createElement](https://react.dev/reference/react/createElement)
- [React Blog – Introducing the New JSX Transform (legacy blog)](https://legacy.reactjs.org/blog/2020/09/22/introducing-the-new-jsx-transform.html)
- [React – Render and Commit](https://react.dev/learn/render-and-commit)
