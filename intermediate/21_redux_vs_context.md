# Question 21: Redux vs Context API: What Are the Differences, and When Should You Use Each?

**Level:** Intermediate

**Category:** State Management

**Difficulty:** Intermediate

## Question

Is the Context API a replacement for Redux? What are the technical and practical differences between them, and how do you choose?

## Answer

Context and Redux solve **different problems**, so Context is **not a direct replacement** for Redux.

- **Context** is a **dependency-injection mechanism**: it passes a value down the tree without props. It does not "manage" anything. The state usually comes from `useState` or `useReducer` in a provider. When the value changes, **all consumers re-render**, and there are **no selectors**.
- **Redux** is a **state management library**: a centralized store with a strict update pattern (actions → reducers), **selector-based subscriptions** (components re-render only when their selected slice changes), **middleware** for side effects, and **powerful DevTools**.

| | Context (+ useState/useReducer) | Redux Toolkit |
|---|---|---|
| Purpose | Make a value available deep in the tree | Manage global state with predictable updates |
| Re-render granularity | Every consumer of that context | Only components whose selected value changed |
| Update logic | Whatever you write in the provider | Reducers (slices) and actions |
| Side effects / async | Manual (effects, handlers) | Thunks, listener middleware, RTK Query |
| DevTools | React DevTools | Redux DevTools: action log, diff, time travel |
| Boilerplate | Very low | Low to medium (with RTK) |
| Dependencies | Built into React | `@reduxjs/toolkit`, `react-redux` |
| Best for | Theme, locale, auth session, feature flags, DI, compound components | Large, complex, frequently updated shared client state |

**Rule of thumb:** use **Context** for **low-frequency, widely needed values**. Use **Redux Toolkit** (or Zustand or Jotai) when shared client state is **complex, updated often, read by many components**, or needs **traceability and middleware**. For **server data**, use neither: use TanStack Query or RTK Query.

### Detailed Explanation

#### Re-render behavior, concretely

With Context:

```tsx
const StoreContext = createContext<{ user: User; cart: Cart; settings: Settings } | null>(null);

function CartBadge() {
  const { cart } = useContext(StoreContext)!; // re-renders when user OR settings change too
  return <span>{cart.items.length}</span>;
}
```

With Redux:

```tsx
function CartBadge() {
  const count = useSelector((state: RootState) => state.cart.items.length); // re-renders only when count changes
  return <span>{count}</span>;
}
```

React-Redux subscribes each component to the store and compares the **selector result** (`===`) after every action, so components re-render only when **their** data changes.

#### Can you make Context behave like Redux?

Partially:
- Split contexts by concern.
- Separate state and dispatch contexts.
- Memoize values.

But there is still no per-component selector. Libraries like `use-context-selector` exist, but at that point a store library (Zustand, Redux) is usually simpler and more robust.

#### What Redux adds beyond re-render performance

- **Traceability:** every change is a named action, visible in DevTools with before/after diffs.
- **Time-travel debugging:** step backward and forward through state changes.
- **Middleware:** logging, analytics, async workflows and reacting to actions (listener middleware).
- **Conventions for big teams:** feature slices, typed actions, testable reducers.
- **RTK Query:** integrated server-data caching.

#### What Context offers that Redux doesn't

- **Scoping:** different providers for different subtrees (each modal, form or compound component gets its own value).
- **No external dependency.**
- **Simple dependency injection** of services, configuration and test mocks.

#### Common anti-patterns

- Using Redux only for theme or auth (overkill).
- Using one giant Context as a Redux replacement for a complex, high-frequency state (performance problems).
- Using either one as a **server cache**.

### How It Works Behind the Scenes

1. Context is a **propagation** mechanism: a value change re-renders every consumer of that context.
2. Redux is a **store** outside React: components subscribe with selectors and re-render only when their selected value changes.
3. Context has no middleware, actions log or DevTools. Redux routes every change through dispatched actions and reducers.
4. Both can coexist: Context for dependency injection and rarely changing values, Redux for frequently updated shared state.

### Code Example

The same "selected product + cart" feature with Context and with Redux Toolkit:

```tsx
// --- Context version ---
import { createContext, useContext, useMemo, useState, type ReactNode } from "react";

type CartContextValue = { items: string[]; add: (id: string) => void };
const CartContext = createContext<CartContextValue | null>(null);

export function CartProvider({ children }: { children: ReactNode }) {
  const [items, setItems] = useState<string[]>([]);
  const value = useMemo(
    () => ({ items, add: (id: string) => setItems((previous) => [...previous, id]) }),
    [items]
  );
  return <CartContext value={value}>{children}</CartContext>;
}

function useCart() {
  const context = useContext(CartContext);
  if (!context) throw new Error("useCart must be used within CartProvider");
  return context;
}

export function AddButtonContext({ id }: { id: string }) {
  const { add } = useCart(); // ⚠️ re-renders whenever `items` changes (value object changes)
  return <button onClick={() => add(id)}>Add</button>;
}
```

```tsx
// --- Redux Toolkit version ---
import { configureStore, createSlice, type PayloadAction } from "@reduxjs/toolkit";
import { useDispatch, useSelector } from "react-redux";

const cartSlice = createSlice({
  name: "cart",
  initialState: { items: [] as string[] },
  reducers: {
    itemAdded(state, action: PayloadAction<string>) {
      state.items.push(action.payload);
    },
  },
});

export const store = configureStore({ reducer: { cart: cartSlice.reducer } });
type RootState = ReturnType<typeof store.getState>;

export function AddButtonRedux({ id }: { id: string }) {
  const dispatch = useDispatch(); // stable: no re-render when items change
  return <button onClick={() => dispatch(cartSlice.actions.itemAdded(id))}>Add</button>;
}

export function CartCount() {
  const count = useSelector((state: RootState) => state.cart.items.length); // only re-renders when the count changes
  return <span>{count}</span>;
}
```

### Code Explanation

- **Context:** `AddButtonContext` only needs `add`, but it reads the whole context value. Each time `items` changes, the memoized value changes, so **every** add button on the page re-renders. You could fix this by splitting state and actions into two contexts, but that adds more structure.
- **Redux:** `AddButtonRedux` only uses `dispatch`, which is stable, so it never re-renders because of cart changes. `CartCount` selects a **number** and re-renders only when that number changes.
- For a small app, the Context version is perfectly fine. For a product catalog with hundreds of "Add" buttons and frequent updates, Redux (or Zustand) scales better.

### Visual Diagram

```mermaid
flowchart TB
    subgraph CtxModel["Context: value change re-renders all consumers"]
        CP["Provider value changes"] --> C1["Consumer A (uses items)"]
        CP --> C2["Consumer B (uses only add)"]
        CP --> C3["Consumer C (uses only add)"]
    end
    subgraph ReduxModel["Redux: selectors decide per component"]
        ST["Store state changes"] --> S1{"A's selector result changed?"}
        ST --> S2{"B's selector result changed?"}
        S1 -->|"yes"| RA["A re-renders"]
        S2 -->|"no"| RB["B skips"]
    end
```

**Explanation:** with Context, the unit of change is the **whole provided value**, so every consumer re-renders. With Redux, every subscribed component runs its **own selector**, and only those whose result changed re-render. This difference matters for large, frequently updated state.

### Real-World Example

- **Context:** a design system's `ThemeProvider`, the authentication session, i18n and feature flags.
- **Redux Toolkit:** a complex workflow app (insurance claims, trading) with many interdependent client-side state transitions, audit needs and large teams.
- **Neither:** product lists, user profiles and dashboards whose data comes from APIs. Use TanStack Query or RTK Query.

### Best Practices

- Use Context for DI and low-frequency global values.
- Choose a store with selectors (Redux Toolkit, Zustand) for complex or high-frequency shared state.
- Keep server state in a server-state library.
- If you use Context for shared state, split it and memoize.

### Common Mistakes

- Saying "Context replaced Redux" without nuance.
- Re-implementing Redux with a giant Context + `useReducer` and then fighting performance problems.
- Adding Redux to a small app that only needs a theme and auth.
- Selecting too much data in `useSelector`, which defeats Redux's granularity.

### Interview Tip

State clearly: **Context is transport (DI), Redux is state management.** Explain the **re-render granularity difference** (selectors), and list Redux's extras (DevTools, middleware, conventions). A balanced answer that also mentions **Zustand** and **server-state libraries** shows that you choose tools by problem, not habit.

## Key Takeaways

- Context passes values. Redux manages state with actions, reducers and selectors.
- Context re-renders all consumers. Redux re-renders only components whose selected data changed.
- Redux adds DevTools, middleware and team conventions.
- Use Context for theme, auth, locale and DI. Use Redux or another store for complex shared client state.
- Use server-state libraries for API data.

## References

- [React – Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [React – useContext](https://react.dev/reference/react/useContext)
- [Redux – FAQ: When should I use Redux?](https://redux.js.org/faq/general#when-should-i-use-redux)
- [React Redux – useSelector](https://react-redux.js.org/api/hooks#useselector)
