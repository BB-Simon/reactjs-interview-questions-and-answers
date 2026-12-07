# Question 07: What Are React Components?

**Level:** Basic

**Category:** Components

**Difficulty:** Beginner

## Question

What is a React component? How do components form a component tree, and how do parents and children communicate?

## Answer

A **component** is a reusable, self-contained piece of UI. In modern React, a component is a **JavaScript function that returns JSX**. It can accept inputs (**props**), keep its own data (**state**) and respond to user events.

Components are the building blocks of every React application. You build small components (`Button`, `Avatar`), combine them into bigger ones (`UserCard`, `Header`), and combine those into pages and whole applications. The result is a **component tree** with one root component (usually `App`) at the top.

### Detailed Explanation

#### A component in its simplest form

```tsx
function Welcome() {
  return <h1>Welcome to our store</h1>;
}
```

Requirements:

1. **The name starts with a capital letter** (`Welcome`, not `welcome`).
2. **It returns something renderable**: JSX, a string, a number, `null` (render nothing) or an array.
3. **It is pure during rendering**: given the same props, state and context, it returns the same JSX, and it does not change outside variables or the DOM while rendering.

#### Thinking in components

React's documentation suggests breaking a UI mock-up into a hierarchy. Each component should ideally do **one thing**. If it grows too much, split it into smaller sub-components.

For a product page:

```text
App
├── Header
│   ├── Logo
│   └── CartButton
├── ProductPage
│   ├── ProductGallery
│   ├── ProductInfo
│   │   ├── Price
│   │   └── AddToCartButton
│   └── ReviewList
│       └── ReviewItem (repeated)
└── Footer
```

#### How components communicate

| Direction | Mechanism |
|---|---|
| Parent → child | **Props** (`<Price amount={19.99} />`) |
| Child → parent | Parent passes a **callback prop**. The child calls it (`onAddToCart(id)`). |
| Siblings | **Lift state up** to the closest common parent, which passes data and callbacks down |
| Deep or far-away components | **Context**, or an external store (Zustand, Redux) |

React data flow is **one-way (top-down)**. A child cannot directly change a parent's data. It can only ask the parent to change it through a callback.

#### Types of components (vocabulary you will hear)

- **Function components:** the modern standard.
- **Class components:** the legacy style. They are still supported but not recommended for new code.
- **Presentational ("dumb") components:** only render UI from props.
- **Container ("smart") components:** handle data and logic.
- **Server Components / Client Components:** in frameworks that support React Server Components (covered in the advanced section).

### How It Works Behind the Scenes

1. A component is a function that React calls during rendering. It returns React elements describing a piece of UI.
2. When React sees `<Button />`, it creates an element whose `type` is the `Button` function, and later calls that function with the props.
3. For each rendered component, React keeps an internal **fiber** that stores its state, Hooks and position in the tree.
4. On updates, React calls the component again and compares the new output with the previous one to update the DOM.

### Code Example

```tsx
// Avatar.tsx – a small, reusable component
type AvatarProps = { imageUrl: string; name: string; size?: number };

export function Avatar({ imageUrl, name, size = 48 }: AvatarProps) {
  return (
    <img
      src={imageUrl}
      alt={name}
      width={size}
      height={size}
      style={{ borderRadius: "50%" }}
    />
  );
}
```

```tsx
// UserCard.tsx – composes Avatar and adds behavior
import { Avatar } from "./Avatar";

type User = { id: string; name: string; avatarUrl: string; role: string };

type UserCardProps = {
  user: User;
  onFollow: (userId: string) => void;
};

export function UserCard({ user, onFollow }: UserCardProps) {
  return (
    <article className="user-card">
      <Avatar imageUrl={user.avatarUrl} name={user.name} />
      <h3>{user.name}</h3>
      <p>{user.role}</p>
      <button onClick={() => onFollow(user.id)}>Follow</button>
    </article>
  );
}
```

```tsx
// TeamPage.tsx – the parent owns the state
import { useState } from "react";
import { UserCard } from "./UserCard";

const team = [
  { id: "u1", name: "Ada Lovelace", avatarUrl: "/ada.png", role: "Engineer" },
  { id: "u2", name: "Grace Hopper", avatarUrl: "/grace.png", role: "Architect" },
];

export function TeamPage() {
  const [followedIds, setFollowedIds] = useState<string[]>([]);

  function handleFollow(userId: string) {
    setFollowedIds((previous) =>
      previous.includes(userId) ? previous : [...previous, userId]
    );
  }

  return (
    <main>
      <p>You follow {followedIds.length} people.</p>
      {team.map((user) => (
        <UserCard key={user.id} user={user} onFollow={handleFollow} />
      ))}
    </main>
  );
}
```

### Code Explanation

- **`Avatar`** is a presentational component. It only receives props and renders an image. `size = 48` is a default value set with destructuring.
- **`UserCard`** composes `Avatar` with extra markup. It receives an `onFollow` **callback prop**. When the button is clicked, it calls `onFollow(user.id)`. This is how a child talks to its parent.
- **`TeamPage`** owns the state (`followedIds`). It renders one `UserCard` per user and passes `handleFollow` down.
- **Flow on click:** the button click → `onFollow("u1")` → `handleFollow` in `TeamPage` → `setFollowedIds` → React re-renders `TeamPage` → the paragraph shows "You follow 1 people."
- The `key={user.id}` lets React track each card in the list.

### Visual Diagram

```mermaid
flowchart TD
    App["App"] --> Header["Header"]
    App --> Team["TeamPage<br/>state: followedIds"]
    Team -->|"props: user, onFollow"| Card1["UserCard (Ada)"]
    Team -->|"props: user, onFollow"| Card2["UserCard (Grace)"]
    Card1 -->|"props: imageUrl, name"| Av1["Avatar"]
    Card2 -->|"props: imageUrl, name"| Av2["Avatar"]
    Card1 -. "onFollow('u1') callback" .-> Team
```

**Explanation:** the diagram shows the **component tree** and the **parent-child relationships**. Solid arrows are props flowing **down**. The dotted arrow is a callback that lets a child **ask** its parent to update state. The state lives in `TeamPage`, the component that owns the data, and changes flow back down as new props.

### Real-World Example

Design systems such as Material UI, Chakra UI and shadcn/ui are collections of components (`Button`, `Dialog`, `Tabs`). Product teams compose them into feature components (`CheckoutForm`, `InvoiceTable`) and then into pages. The same `Button` can appear in hundreds of places with a consistent look and accessibility behavior.

### Best Practices

- Keep components **small and focused** on one responsibility.
- Name components after **what they are**, not how they look (`PriceTag`, not `RedText`).
- Define components at the **top level** of a module, never inside another component. Nested definitions create a new component type on every render, which resets state.
- Keep components pure: no side effects during render. Put side effects in event handlers or effects.
- Type props with TypeScript to document the component's API.

### Common Mistakes

- Defining a component inside another component:

  ```tsx
  function Parent() {
    function Child() { return <input />; } // ❌ Recreated every render: input state resets
    return <Child />;
  }
  ```

- Making giant "god components" that fetch data, manage forms, and render dozens of elements.
- Lowercase component names.
- Mutating props inside a child component.

### Interview Tip

Explain components as **functions of props and state that return UI**. Describe the **component tree**, **one-way data flow** (props down, callbacks up) and **composition**. Mentioning purity and "never define components inside components" shows practical experience.

## Key Takeaways

- A component is a function that returns JSX and can accept props and hold state.
- Components compose into a tree with a single root.
- Data flows down via props. Children communicate up via callback props.
- Keep components small, pure and defined at the top level.

## References

- [React – Your First Component](https://react.dev/learn/your-first-component)
- [React – Importing and Exporting Components](https://react.dev/learn/importing-and-exporting-components)
- [React – Thinking in React](https://react.dev/learn/thinking-in-react)
- [React – Understanding Your UI as a Tree](https://react.dev/learn/understanding-your-ui-as-a-tree)
- [React – Keeping Components Pure](https://react.dev/learn/keeping-components-pure)
