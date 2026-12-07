# Question 02: Why Do We Use React?

**Level:** Basic

**Category:** React Fundamentals

**Difficulty:** Beginner

## Question

Why do teams choose React to build user interfaces? What concrete benefits does it give over writing plain JavaScript that changes the DOM directly?

## Answer

Teams use React because it makes complex, interactive UIs **easier to build, reason about and maintain**. The main reasons are:

1. **Declarative UI:** you describe the UI for a given state, and React keeps the DOM in sync.
2. **Reusable components:** you build the UI once from small pieces and reuse them everywhere.
3. **Predictable data flow:** data flows one way, from parent to child, so it is easier to trace where a value comes from.
4. **Efficient updates:** React compares UI descriptions and changes only the parts of the DOM that changed.
5. **Ecosystem and community:** mature tools exist for routing, state management, forms, testing and server rendering.
6. **Cross-platform:** the same mental model works for the web (React DOM) and for native mobile (React Native).

### Detailed Explanation

#### 1. The problem with imperative DOM code

Imagine a shopping cart built with plain JavaScript:

```js
// Imperative: you must remember every place that depends on the cart
function addItem(item) {
  cart.push(item);
  document.querySelector("#cart-count").textContent = cart.length;
  document.querySelector("#cart-total").textContent = calculateTotal(cart);
  const li = document.createElement("li");
  li.textContent = item.name;
  document.querySelector("#cart-list").appendChild(li);
  if (cart.length > 0) {
    document.querySelector("#empty-message").style.display = "none";
  }
}
```

Every new feature adds another manual DOM update, and it is easy to forget one. The **data** (`cart`) and the **UI** can drift apart.

#### 2. The React approach

```tsx
type CartItem = { id: string; name: string; price: number };

function Cart({ items }: { items: CartItem[] }) {
  const total = items.reduce((sum, item) => sum + item.price, 0);

  if (items.length === 0) {
    return <p>Your cart is empty.</p>;
  }

  return (
    <section>
      <h2>Cart ({items.length})</h2>
      <ul>
        {items.map((item) => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
      <p>Total: ${total.toFixed(2)}</p>
    </section>
  );
}
```

You describe the UI **once** as a function of `items`. When `items` changes, the count, list, total and empty message are always correct, because they are all derived from the same data on every render.

#### 3. Components scale with the team

Components are units of ownership. One developer can work on `ProductCard` while another works on `CheckoutForm`. A design system can provide `Button`, `Modal` and `Input` components that the whole company shares. This is one of the biggest reasons large organizations adopt React.

#### 4. Performance by default (mostly)

React does not re-create the whole DOM on each change. It compares the new UI description with the previous one (this is called **reconciliation**) and changes only what is different. For most apps this is fast enough without any manual optimization. When it is not, there are tools for that: `memo`, `useMemo`, transitions and the **React Compiler**.

#### 5. The ecosystem

| Need | Common choice |
|---|---|
| Full-stack framework | Next.js, React Router (framework mode) |
| Routing | React Router, TanStack Router |
| Server data | TanStack Query, RTK Query, SWR |
| Client state | `useState`/`useReducer`, Context, Zustand, Redux Toolkit |
| Forms | React Hook Form, native React 19 form actions |
| Testing | Vitest/Jest + React Testing Library, Playwright |
| Mobile | React Native / Expo |

### How It Works Behind the Scenes

1. You write components that return a **description** of the UI (React elements) for the current data, instead of DOM instructions.
2. When data changes, React calls the affected components again to get a new description.
3. The reconciler compares the new description with the previous one and computes the minimal DOM changes.
4. The renderer (`react-dom`) applies those changes in one commit, so the DOM always matches your latest state.
5. This loop (state → render → diff → commit) is why React code stays predictable as apps grow.

### Visual Diagram

```mermaid
flowchart TB
    subgraph Imperative["Imperative approach (plain DOM)"]
        D1["Data changes"] --> M1["Update count element"]
        D1 --> M2["Update total element"]
        D1 --> M3["Append list item"]
        D1 --> M4["Hide empty message"]
    end
    subgraph Declarative["Declarative approach (React)"]
        D2["Data changes"] --> F["Component re-renders<br/>UI = f(data)"]
        F --> R["React computes the differences"]
        R --> U["Minimal DOM updates"]
    end
```

**Explanation:** in the imperative approach, every change to the data needs a hand-written DOM update for each place that depends on it. That grows quickly and breaks easily. In the declarative approach, you update the data only. React re-runs the component, works out the differences and performs the DOM updates for you.

### Real-World Example

An admin dashboard shows a user table, filters, a search box and a notification badge. When an admin deletes a user:

- Without React, you remove the table row, update the "total users" label, update pagination and maybe show a toast, all by hand.
- With React, you remove the user from state. The table, the counters, the pagination and the empty state all re-render correctly from that single source of truth.

### When React Might Not Be the Best Choice

A good engineer knows the trade-offs:

- **Mostly static content sites** (blogs, marketing pages) may not need client-side React. Static site generators, or React frameworks that send little or no JavaScript (using Server Components or static generation), can be better.
- **Very small widgets** might be simpler in plain JavaScript.
- **Teams with no JavaScript tooling experience** will face a learning curve (JSX, bundlers, the ecosystem).

### Best Practices

- Choose React for interactive, stateful UIs that will grow over time.
- Use a framework (Next.js, React Router) when you need routing, server rendering or data loading. Use Vite for client-only apps.
- Keep a single source of truth for each piece of data, and derive everything else during render.

### Common Mistakes

- Using React and still changing the DOM directly with jQuery or `document.querySelector` for normal UI updates. That fights React's model.
- Choosing React only because it is popular, without thinking about the type of application.
- Thinking React is fast for everything. A bad state structure can still cause slow re-renders.

### Interview Tip

Interviewers want to hear **reasons tied to real problems**: keeping UI and data in sync, reusability, maintainability in large teams and a strong ecosystem. Show balance by mentioning when React is *not* necessary. This shows engineering judgment, not just enthusiasm for a tool.

## Key Takeaways

- React removes the need to manually sync the DOM with your data.
- Components give you reuse and clear ownership in large codebases.
- One-way data flow makes behavior predictable.
- React updates only what changed, which gives good performance by default.
- A rich ecosystem covers routing, state, forms, testing and server rendering.

## References

- [React – Thinking in React](https://react.dev/learn/thinking-in-react)
- [React – Describing the UI](https://react.dev/learn/describing-the-ui)
- [React – Creating a React App](https://react.dev/learn/creating-a-react-app)
