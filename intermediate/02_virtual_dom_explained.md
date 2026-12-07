# Question 02: What Is the Virtual DOM, and How Does It Compare to the Real DOM?

**Level:** Intermediate

**Category:** Virtual DOM / React Internals

**Difficulty:** Intermediate

## Question

What is the Virtual DOM? How is it different from the real DOM, how does React use it to update the UI, and is the Virtual DOM really "faster" than the DOM?

## Answer

The **Virtual DOM** is a programming concept: an **in-memory, lightweight JavaScript representation of the UI**. In React, it consists of **React elements** (plain objects returned by your components) and React's internal **Fiber tree**, which tracks those elements together with state and effects.

When state changes, React:

1. Creates a **new** tree of React elements by rendering components.
2. **Compares (diffs)** it with the previous tree. This is **reconciliation**.
3. Calculates the **minimal set of real DOM operations** needed.
4. Applies them in a single **commit**.

The **real DOM** is the browser's live object model of the page. Changing it can trigger style recalculation, layout and repaint, so React tries to touch it **as little as possible**.

**Is the Virtual DOM faster than the DOM?** Not by itself. Diffing is extra work on top of the DOM updates. Its value is that it lets you write **declarative** code ("here is the whole UI for this state") while React efficiently works out the **minimal updates**. That is usually much faster than naive approaches like re-creating the DOM or touching many nodes by hand, and it is "fast enough" for most apps. Hand-written, targeted DOM code can be faster, but it is much harder to maintain.

### Detailed Explanation

#### Real DOM vs Virtual DOM

| | Real DOM | Virtual DOM (React's representation) |
|---|---|---|
| What it is | The browser's tree of `Node` objects | Plain JS objects (elements) plus React's Fiber tree |
| Cost to create | Heavy (many properties, connected to the layout engine) | Cheap (small objects) |
| Cost to change | Can trigger layout and paint | Just JavaScript memory |
| Who updates it | The browser API (`appendChild`, `textContent` ...) | React, during rendering |
| Rendered on screen? | Yes | No, it is only a description |

#### The Virtual DOM is not a full copy of the DOM

A common misconception is that React keeps a complete mirror of the browser DOM. It doesn't:

- React elements describe **what you rendered**: types, props, children. They don't include computed styles, layout information or all DOM properties.
- They include **components** (`<UserCard />`) that don't exist in the real DOM at all.
- React's **Fiber tree** is richer than "a virtual DOM". It also stores state, Hooks, effects, priorities and links to real DOM nodes.

The React team today prefers terms like "React elements," "the React tree," "rendering" and "reconciliation" over "Virtual DOM." The concept is still useful and commonly asked about in interviews.

#### What a React element tree looks like

```tsx
<div className="profile">
  <h2>Ada</h2>
  <Avatar url="/ada.png" />
</div>
```

```js
{
  type: "div",
  props: {
    className: "profile",
    children: [
      { type: "h2", props: { children: "Ada" } },
      { type: Avatar, props: { url: "/ada.png" } }   // a component, not a DOM tag
    ]
  }
}
```

#### An update example

State changes the name from "Ada" to "Grace":

```text
Previous:  div.profile → h2 "Ada"   → Avatar(url=/ada.png)
Next:      div.profile → h2 "Grace" → Avatar(url=/grace.png)
```

The diff finds:
- `div`: same type, same `className` → no change.
- `h2`: same type, text changed → **one** `textContent` update.
- `Avatar`: same component type → re-render `Avatar` with new props → its `<img>` gets **one** `src` update.

The result: **two** small DOM operations, even though you "re-rendered the whole profile."

#### Why minimizing DOM work matters

Writing to the DOM and then reading layout values (like `offsetHeight`) can force the browser to recalculate layout **synchronously** ("layout thrashing"). React groups all writes into the commit phase, which avoids interleaved reads and writes.

#### Alternatives to the Virtual DOM

Frameworks like **Svelte**, **Solid** and **Vue Vapor mode** use **fine-grained reactivity** or compilation. They know at build time or through subscriptions exactly which DOM node depends on which value, so they skip the diff. React chose the Virtual DOM model for its simplicity and its "UI as a function of state" mental model. React now reduces wasted render work through tools like the **React Compiler** (automatic memoization).

### How It Works Behind the Scenes

1. The "virtual DOM" is the tree of plain React element objects returned by components, plus the fiber tree React keeps between renders.
2. On update, React builds new elements and compares them with the current fibers (reconciliation). It never diffs the real DOM.
3. The comparison yields a list of flagged fibers (insert, update attributes, delete).
4. Only the commit phase touches the real DOM, applying just those changes in a single batch.

### Code Example

A tiny "virtual DOM" implementation, to understand the concept (not how React is actually written):

```ts
type VNode = { type: string; props: Record<string, string>; children: (VNode | string)[] };

function h(type: string, props: Record<string, string>, ...children: (VNode | string)[]): VNode {
  return { type, props, children };
}

function createDom(node: VNode | string): Node {
  if (typeof node === "string") return document.createTextNode(node);
  const element = document.createElement(node.type);
  Object.entries(node.props).forEach(([key, value]) => element.setAttribute(key, value));
  node.children.forEach((child) => element.appendChild(createDom(child)));
  return element;
}

function patch(parent: Node, oldNode: VNode | string, newNode: VNode | string, index = 0) {
  const domNode = parent.childNodes[index];

  // Different text or different element type → replace
  if (typeof oldNode === "string" || typeof newNode === "string") {
    if (oldNode !== newNode) parent.replaceChild(createDom(newNode), domNode);
    return;
  }
  if (oldNode.type !== newNode.type) {
    parent.replaceChild(createDom(newNode), domNode);
    return;
  }

  // Same type → update changed attributes only
  const element = domNode as HTMLElement;
  Object.entries(newNode.props).forEach(([key, value]) => {
    if (oldNode.props[key] !== value) element.setAttribute(key, value);
  });

  // Recurse into children (simplified: no keys, no removals)
  newNode.children.forEach((child, i) => patch(element, oldNode.children[i], child, i));
}

// Usage
const root = document.getElementById("app")!;
const v1 = h("div", { class: "box" }, h("h2", {}, "Ada"));
root.appendChild(createDom(v1));

const v2 = h("div", { class: "box" }, h("h2", {}, "Grace"));
patch(root, v1, v2); // only the text node "Ada" → "Grace" is replaced
```

### Code Explanation

- **`h()`** creates virtual nodes, which are plain objects, like `jsx()` creates React elements.
- **`createDom()`** turns a virtual tree into real DOM nodes (the initial mount).
- **`patch()`** compares the old and new virtual nodes:
  - Different element types → replace the whole subtree.
  - Same type → update only the attributes that changed, then recurse into children.
  - Different text → replace the text node.
- In the usage example, only **one** DOM operation happens (replacing the text "Ada" with "Grace").
- React's real implementation is much more advanced: keys for lists, components, Fiber scheduling, priorities, batching and event handling. The core idea is the same.

### Visual Diagram

```mermaid
flowchart TD
    S["State change: name = Grace"] --> R["Render: components return<br/>a NEW element tree"]
    O["Previous element / Fiber tree"] --> D{"Diff (reconciliation)"}
    R --> D
    D -->|"div: same type, same props"| N1["No DOM work"]
    D -->|"h2: text changed"| U1["Update text node"]
    D -->|"Avatar: same type, new props"| U2["Re-render Avatar<br/>update img src"]
    U1 --> C["Commit: apply 2 DOM operations"]
    U2 --> C
    C --> B["Browser recalculates layout and paints"]
```

**Explanation:** after a state change, React produces a new element tree and compares it with the previous one. Unchanged nodes cost nothing in the DOM. Changed nodes produce specific, minimal operations. All operations are applied together in the commit, and then the browser paints once.

### Real-World Example

In a live sports dashboard, scores update every few seconds. The component tree re-renders with new data, but React updates only the few text nodes showing changed scores, not the whole table. Developers simply write `<td>{match.score}</td>` and don't track which cells changed.

### Best Practices

- Write declarative components. Let React work out DOM updates.
- Avoid manual DOM manipulation of React-managed elements (it causes inconsistent state).
- Reduce **render** work (component calls) for large trees. The diff is cheap per node, but it adds up across thousands of nodes.
- Use stable keys so the diff can match list items correctly.

### Common Mistakes

- Saying "the Virtual DOM is a copy of the real DOM."
- Saying "the Virtual DOM makes React faster than vanilla JavaScript." It makes React *efficient enough* while staying declarative.
- Thinking React re-creates the DOM on every render.
- Mixing jQuery-style DOM changes with React-managed nodes.

### Interview Tip

A strong answer explains the **concept** (an in-memory description of the UI), the **process** (render → diff → minimal commit), **corrects misconceptions** (not a full DOM copy, not inherently faster than the DOM), and mentions that React's actual implementation is **elements plus the Fiber tree**. Comparing it with fine-grained reactivity (Svelte, Solid) shows breadth.

## Key Takeaways

- The Virtual DOM is a lightweight, in-memory description of the UI (React elements plus Fibers).
- React diffs new and old trees and applies minimal DOM changes in one commit.
- It is not a full copy of the real DOM, and not inherently faster than direct DOM manipulation.
- Its main benefit is declarative code with efficient updates.
- Large render trees can still be slow. Optimize render work, not just DOM work.

## References

- [React – Render and Commit](https://react.dev/learn/render-and-commit)
- [React – Preserving and Resetting State (UI tree)](https://react.dev/learn/preserving-and-resetting-state)
- [React – Understanding Your UI as a Tree](https://react.dev/learn/understanding-your-ui-as-a-tree)
- [Legacy React Docs – Reconciliation](https://legacy.reactjs.org/docs/reconciliation.html)
