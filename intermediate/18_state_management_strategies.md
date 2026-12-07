# Question 18: What State Management Strategies Exist in React, and How Do You Choose One?

**Level:** Intermediate

**Category:** State Management

**Difficulty:** Intermediate

## Question

What are the main approaches to managing state in React (local state, lifting, Context, Redux Toolkit, Zustand, Jotai, Recoil, TanStack Query, URL state)? How do you decide which to use?

## Answer

There is no single "best" state management solution. The right choice depends on **what kind of state** you have. Start by **classifying the state**:

| State type | Examples | Recommended tool |
|---|---|---|
| **Local UI state** | Is the dropdown open? Input text | `useState`, `useReducer` |
| **Shared UI state (nearby components)** | Selected tab shared by siblings | **Lift state up** to the common parent |
| **Global, rarely changing** | Theme, locale, session, feature flags | **Context** |
| **Global, complex or frequently changing client state** | Cart, editor state, multi-step workflows, real-time UI | **Zustand**, **Redux Toolkit**, **Jotai** |
| **Server state** (remote data) | Users, products, orders | **TanStack Query**, **RTK Query**, SWR, framework loaders, Server Components |
| **URL state** | Filters, pagination, selected item | Router search params / path params |
| **Form state** | Field values, validation | Local state, **React Hook Form**, React 19 Actions |

Guiding principles:
1. **Keep state as local as possible** (colocation). Lift it only when needed.
2. **Don't store derived data.** Compute it.
3. **Separate server state from client state.** Server data belongs in a cache, not in a global client store.
4. **Add libraries only when built-in tools become painful.**

### Detailed Explanation

#### Built-in tools

- **`useState` / `useReducer`:** the default for component-owned state.
- **Lifting state up:** share state between siblings through their closest common parent.
- **Context:** inject values deep into the tree. All consumers re-render on change, with no selectors.

#### Redux Toolkit (RTK)

- A **single centralized store** with **actions → reducers → new state**.
- `createSlice` (reducers with Immer), `configureStore` (DevTools and middleware included), `createAsyncThunk`, **RTK Query** for server data.
- `useSelector` gives **fine-grained subscriptions**: components re-render only if their selected value changes.
- **Strengths:** predictability, excellent DevTools (time travel, action log), middleware, strong conventions for big teams.
- **Costs:** more concepts and boilerplate than lighter stores.
- **Use when:** large apps with complex, shared client state, many contributors, or a need for auditable state transitions.

#### Zustand

```tsx
import { create } from "zustand";

type CartStore = {
  items: { id: string; qty: number }[];
  add: (id: string) => void;
  clear: () => void;
};

export const useCartStore = create<CartStore>()((set) => ({
  items: [],
  add: (id) =>
    set((state) => {
      const existing = state.items.find((item) => item.id === id);
      return {
        items: existing
          ? state.items.map((item) => (item.id === id ? { ...item, qty: item.qty + 1 } : item))
          : [...state.items, { id, qty: 1 }],
      };
    }),
  clear: () => set({ items: [] }),
}));

// Component subscribes to a slice only
const count = useCartStore((state) => state.items.length);
```

- A **minimal store** built on Hooks, with **no provider required**, selectors and very little boilerplate.
- Supports middleware (`persist`, `devtools`, `immer`).
- Use `useShallow` when selecting multiple values into an object or array.
- **Use when:** you need global client state with selectors but not Redux's ceremony. It is very popular in modern apps.

#### Jotai

```tsx
import { atom, useAtom, useAtomValue } from "jotai";

const priceAtom = atom(10);
const quantityAtom = atom(2);
const totalAtom = atom((get) => get(priceAtom) * get(quantityAtom)); // derived atom

function Total() {
  const total = useAtomValue(totalAtom); // re-renders only when total changes
  return <p>{total}</p>;
}
```

- **Atomic** state: small independent pieces ("atoms") composed into derived atoms.
- Bottom-up and fine-grained, which is good for highly interactive UIs with many independent pieces of state.
- **Use when:** state is naturally granular (editors, canvases, complex forms), or you want `useState`-like ergonomics but shared.

#### Recoil (historical context)

- Meta's experimental atomic state library (2020) introduced atoms and selectors to many React developers.
- It was **never released as 1.0**, development stalled, and the GitHub repository was **archived in January 2025**. It doesn't officially support React 19.
- **Don't choose it for new projects.** Jotai is the closest actively maintained alternative.

#### Server-state libraries

TanStack Query, RTK Query and SWR handle **caching, deduplication, background refetching, invalidation, retries and pagination**. This removes most of the "global state" that apps used to keep in Redux. See the dedicated questions in this section.

#### Comparison

| | Context | Redux Toolkit | Zustand | Jotai | TanStack Query |
|---|---|---|---|---|---|
| Kind | DI mechanism | Centralized store | Lightweight store | Atomic store | Server-state cache |
| Provider needed | Yes | Yes | No | Optional | Yes (QueryClient) |
| Selectors / fine-grained updates | ❌ | ✅ | ✅ | ✅ (per atom) | ✅ (per query, plus `select`) |
| Boilerplate | Low | Medium | Very low | Low | Low |
| DevTools | React DevTools | Excellent | Redux DevTools via middleware | Jotai DevTools | Query DevTools |
| Async / server data | Manual | Thunks / RTK Query | Manual | Async atoms | ✅ Purpose-built |
| Best for | Theme, auth, DI | Large, complex client state | Most global client state | Granular derived state | All server data |

### How It Works Behind the Scenes

1. Built-in state (`useState`, `useReducer`) lives on fibers and re-renders the owning subtree.
2. Context propagates a value to consumers and re-renders all of them when the value changes.
3. External stores (Redux, Zustand, Jotai) keep state **outside** React and connect through `useSyncExternalStore`, letting each component subscribe to a selected slice.
4. Server-state libraries keep a cache keyed by query keys and notify only observers of entries that changed.

### Visual Diagram

```mermaid
flowchart TD
    Q0["New piece of state"] --> Q1{"Comes from the server?"}
    Q1 -->|"Yes"| SRV["TanStack Query / RTK Query /<br/>framework loaders / Server Components"]
    Q1 -->|"No"| Q2{"Should it be in the URL?<br/>(shareable, bookmarkable)"}
    Q2 -->|"Yes"| URL["Router search params"]
    Q2 -->|"No"| Q3{"Used by one component?"}
    Q3 -->|"Yes"| LOCAL["useState / useReducer"]
    Q3 -->|"No"| Q4{"Used by nearby components?"}
    Q4 -->|"Yes"| LIFT["Lift state to the common parent"]
    Q4 -->|"No"| Q5{"Changes rarely?<br/>(theme, auth, locale)"}
    Q5 -->|"Yes"| CTX["Context"]
    Q5 -->|"No"| STORE["Zustand / Redux Toolkit / Jotai"]
```

**Explanation:** start by asking where the state comes from and who needs it. Server data goes into a server cache. Shareable view state goes into the URL. Everything else starts local and moves outward (lifting, then Context, then a store) only as more distant components need it and update frequency or complexity grows.

### Real-World Example

A typical modern SaaS stack:
- **TanStack Query** for all API data (projects, users, invoices).
- **URL search params** for table filters and pagination.
- **Context** for the session, theme and feature flags.
- **Zustand** (or Redux Toolkit in larger enterprises) for complex client-only state like a dashboard layout builder.
- **Local state** for everything else (modals, inputs, toggles).

Teams that migrated from "everything in Redux" to this split often delete most of their Redux code, because most of it was server cache.

### Best Practices

- Classify state before choosing a tool.
- Default to local state, and lift or globalize only when needed.
- Never duplicate server data into a client store "for convenience."
- Use selectors to subscribe to minimal slices.
- Keep one primary tool per category to avoid fragmentation.

### Common Mistakes

- Putting all state in Redux or Context by default.
- Storing server responses in Zustand or Redux and manually re-implementing caching.
- Choosing Recoil for new projects.
- Using Context for high-frequency updates.
- Mixing several global stores for the same kind of state.

### Interview Tip

Interviewers want **reasoning, not brand loyalty**. Classify state types, map each to a tool, explain the trade-offs (selectors, boilerplate, DevTools, providers), and mention the **server vs client state** split. Knowing Recoil's archived status shows that you follow the ecosystem.

## Key Takeaways

- Classify state: local, shared, global client, server, URL, form.
- Start local, then lift, then Context, then a store, only as needed.
- Use server-state libraries for remote data.
- Redux Toolkit suits large, complex apps. Zustand is a lightweight alternative. Jotai is atomic.
- Recoil is archived. Prefer Jotai or Zustand.

## References

- [React – Managing State](https://react.dev/learn/managing-state)
- [React – Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
- [Redux Toolkit – Getting Started](https://redux-toolkit.js.org/introduction/getting-started)
- [Zustand – Introduction](https://zustand.docs.pmnd.rs/getting-started/introduction)
- [Jotai – Documentation](https://jotai.org/docs/introduction)
- [TanStack Query – Overview](https://tanstack.com/query/latest/docs/framework/react/overview)
- [Recoil (archived repository)](https://github.com/facebookexperimental/Recoil)
