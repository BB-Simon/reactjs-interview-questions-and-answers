# Question 17: How Does Conditional Rendering Work in React?

**Level:** Basic

**Category:** Rendering

**Difficulty:** Beginner

## Question

What are the different ways to render content conditionally in React, and what pitfalls should you avoid?

## Answer

Conditional rendering means **showing different UI depending on conditions** (state, props, data). Because JSX is JavaScript, you use normal JavaScript tools:

1. **`if` / early `return`** before the JSX.
2. **Ternary operator** `condition ? <A /> : <B />` inside JSX.
3. **Logical AND** `condition && <A />` to render something or nothing.
4. **Returning `null`** to render nothing.
5. **Object or map lookups** for many options (for example, by status).

Main pitfall: with `&&`, if the left side is a **number `0`**, React renders `0` on the screen. Use a real boolean: `items.length > 0 && ...`.

### Detailed Explanation

#### 1. `if` statements and early returns

Best for whole-component variations such as loading, error and empty states:

```tsx
function UserList({ users, isLoading, error }: Props) {
  if (isLoading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;
  if (users.length === 0) return <p>No users found.</p>;

  return (
    <ul>
      {users.map((user) => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}
```

#### 2. Ternary operator

Best for choosing between two pieces of JSX inline:

```tsx
<button>{isFollowing ? "Unfollow" : "Follow"}</button>
{isLoggedIn ? <Dashboard /> : <LoginForm />}
```

Avoid nesting ternaries. They become hard to read quickly.

#### 3. Logical AND (`&&`)

Best for "render this or nothing":

```tsx
{hasUnreadMessages && <Badge>New</Badge>}
```

How it works: `a && b` returns `a` if `a` is falsy, otherwise `b`. React renders nothing for `false`, `null`, `undefined` and `true`, but **renders `0` and `NaN`** as text.

```tsx
// ❌ Shows "0" when there are no notifications
{notifications.length && <NotificationList items={notifications} />}

// ✅ Compare to get a boolean
{notifications.length > 0 && <NotificationList items={notifications} />}
```

#### 4. Returning `null`

A component can render nothing:

```tsx
function WarningBanner({ warning }: { warning?: string }) {
  if (!warning) return null;
  return <div role="alert">{warning}</div>;
}
```

The component still **exists** in the tree (its Hooks still run). It just produces no DOM.

#### 5. Lookup objects for many cases

```tsx
type Status = "idle" | "loading" | "success" | "error";

const statusMessages: Record<Status, string> = {
  idle: "Waiting to start",
  loading: "Loading...",
  success: "Done!",
  error: "Something went wrong",
};

function StatusText({ status }: { status: Status }) {
  return <p>{statusMessages[status]}</p>;
}
```

Cleaner than a chain of ternaries, and TypeScript forces you to handle every status.

#### Conditional rendering and state

Where and how you conditionally render affects **state preservation**. React keeps state when the **same component type appears at the same position** in the tree:

```tsx
{isEditing ? <Input value={a} /> : <Input value={b} />}
// Same type, same position: React reuses the same Input instance (its internal state is kept)

{isEditing ? <Input /> : <Text />}
// Different types: the old one unmounts (its state is lost) and the new one mounts
```

To force a reset, give the elements different `key`s.

### How It Works Behind the Scenes

1. Conditions run in plain JavaScript during render. React only sees the **resulting elements**.
2. `null`, `undefined`, `true` and `false` render nothing, but they still occupy a child **position** in the tree.
3. If a condition switches between different element types at the same position, React unmounts the old subtree and mounts the new one (state is lost).
4. Keeping the same type at the same position lets React update in place and preserve state.

### Code Example

A component that handles every state of an order:

```tsx
type Order = {
  id: string;
  status: "pending" | "shipped" | "delivered" | "cancelled";
  trackingNumber?: string;
  items: { name: string; quantity: number }[];
};

type OrderSummaryProps = { order: Order | null; isLoading: boolean };

export function OrderSummary({ order, isLoading }: OrderSummaryProps) {
  // 1. Early returns for whole-component states
  if (isLoading) return <p aria-busy="true">Loading order...</p>;
  if (!order) return <p>Order not found.</p>;

  const isCancelled = order.status === "cancelled";

  return (
    <article>
      <h2>
        Order #{order.id}{" "}
        {/* 2. Ternary for two alternatives */}
        <span className={isCancelled ? "badge-danger" : "badge-info"}>{order.status}</span>
      </h2>

      {/* 3. && with a real boolean */}
      {order.status === "shipped" && order.trackingNumber && (
        <p>Tracking number: {order.trackingNumber}</p>
      )}

      {order.items.length > 0 ? (
        <ul>
          {order.items.map((item) => (
            <li key={item.name}>
              {item.name} × {item.quantity}
            </li>
          ))}
        </ul>
      ) : (
        <p>This order has no items.</p>
      )}

      {!isCancelled && <button>Cancel order</button>}
    </article>
  );
}
```

### Code Explanation

- **Early returns** handle loading and "not found" before the main JSX, so the main return can assume `order` exists. TypeScript narrows `order` from `Order | null` to `Order` after the check.
- **The ternary** picks a CSS class based on the status.
- **The `&&` chain** shows tracking info only when the order is shipped **and** has a tracking number. `order.trackingNumber` is a string, and an empty string `""` renders nothing, which is safe. Watch out for numbers.
- **`items.length > 0 ? ... : ...`** shows the list or an empty-state message.
- **`!isCancelled && <button>`** hides the cancel button for cancelled orders.

### Visual Diagram

```mermaid
flowchart TD
    Start["Render OrderSummary"] --> L{"isLoading?"}
    L -->|"yes"| LoadingUI["return Loading..."]
    L -->|"no"| O{"order exists?"}
    O -->|"no"| NotFound["return Order not found"]
    O -->|"yes"| Main["Render order details"]
    Main --> S{"status === shipped<br/>and trackingNumber?"}
    S -->|"yes"| Track["Show tracking number"]
    S -->|"no"| NoTrack["Render nothing"]
    Main --> I{"items.length > 0?"}
    I -->|"yes"| List["Render item list"]
    I -->|"no"| Empty["Show empty message"]
```

**Explanation:** each render walks through these decisions from top to bottom. Early returns cut off the render for whole-component states. Inside the main JSX, each condition independently decides which parts appear. This is the same decision tree you would write in plain JavaScript, because JSX is JavaScript.

### Real-World Example

- Showing **"Log in" vs a user avatar** in a navigation bar.
- Showing **loading skeletons, error messages and empty states** for data tables.
- **Feature flags:** `{flags.newCheckout ? <NewCheckout /> : <LegacyCheckout />}`.
- **Permissions:** `{user.role === "admin" && <DeleteButton />}`. Always enforce permissions on the server too.

### Best Practices

- Use early returns for loading, error and empty states.
- Use `&&` only with real booleans (`> 0`, `!!value`, `Boolean(value)`).
- Avoid deeply nested ternaries. Extract a variable, a helper function or a sub-component.
- Use lookup maps or `switch` for multi-way choices.
- Always design for loading, error and empty states, not just the "happy path."

### Common Mistakes

- Rendering `0` by accident with `count && <X />`.
- Calling Hooks after an early return. All Hooks must run before any conditional `return`, so put them at the top of the component.
- Using CSS `display: none` when you actually want to unmount (or the other way around). Hidden components keep their state and effects. Unmounted components lose them.
- Hiding UI on the client as the only "security." Hidden buttons are not authorization.

### Interview Tip

Show all the techniques and **explain when to use each**. The classic follow-up is the `0 &&` bug. Mention that conditional rendering affects **state preservation** (same type at the same position keeps state). Also mention that Hooks must not be called after an early return.

## Key Takeaways

- Use `if`/early return, ternaries, `&&`, `null` and lookup maps for conditional UI.
- `&&` with a number can render `0`. Use real booleans.
- Hooks must be called before any early return.
- Same component type at the same position keeps its state. Different types reset it.
- Always handle loading, error and empty states.

## References

- [React – Conditional Rendering](https://react.dev/learn/conditional-rendering)
- [React – Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [React – Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
