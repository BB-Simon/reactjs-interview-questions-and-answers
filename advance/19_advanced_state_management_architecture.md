# Question 19: How Do You Design State Management Architecture for a Large React Application?

**Level:** Advanced

**Category:** State Management / Architecture

**Difficulty:** Senior

## Question

How do you choose and combine state management approaches in a large application? Compare Redux Toolkit, Zustand, Jotai, Context, TanStack Query and the (now archived) Recoil, and explain how to avoid over-engineering while keeping performance and maintainability.

## Answer

Start by **classifying state**, then pick the simplest tool per category:

| Category | Examples | Recommended tools |
|---|---|---|
| **Server state** (cached remote data) | Products, users, orders | **TanStack Query**, **RTK Query**, SWR, or framework loaders / RSC |
| **URL state** | Filters, pagination, selected tab, search query | Router search params (React Router, Next.js, nuqs) |
| **Form state** | Field values, validation, dirty state | React Hook Form, Actions (`useActionState`) |
| **Local UI state** | Open/closed, hover, input text | `useState`, `useReducer` (colocated) |
| **Shared client state** | Auth session, theme, cart (if client-owned), editor/document state, wizard state | Context (low-frequency), **Zustand**, **Jotai**, **Redux Toolkit** |
| **Persistent state** | Preferences, drafts | Store + persistence middleware, `localStorage`, IndexedDB |

Most "state management problems" disappear once **server state** moves into a dedicated cache library and **URL state** lives in the URL. What's left is usually small.

Library comparison for **shared client state**:

| | Redux Toolkit | Zustand | Jotai | Context |
|---|---|---|---|---|
| Model | Single store, slices, actions, reducers | Store(s) with actions, Hook selectors | Atoms (bottom-up), derived atoms | Value propagated down the tree |
| Boilerplate | Medium (much less than legacy Redux) | Very low | Very low | Low |
| Re-render control | Selectors (`useSelector`) | Selectors (+ `useShallow`) | Per-atom subscription | All consumers re-render on value change |
| DevTools / time travel | Excellent | Via middleware | Via devtools | No |
| Middleware/side effects | Thunks, listener middleware, RTK Query | Middleware (persist, immer, devtools) | Effects via atoms/utilities | N/A |
| Best for | Large teams, complex event-driven logic, strict conventions | Simple to medium global state, pragmatic teams | Fine-grained, derived/interdependent state (editors, canvases) | Dependency injection, low-frequency values (theme, locale, user) |

**Recoil** pioneered atoms and selectors, but its repository was **archived in January 2025**. It is no longer maintained; migrate to **Jotai** (closest model) or another library.

### Detailed Explanation

#### Principles

1. **Colocate state** as low as possible; lift only when needed.
2. **Derive, don't duplicate:** compute values from source state instead of syncing copies.
3. **Single source of truth per piece of data:** never store server data in both a query cache and a client store.
4. **Normalize** relational client data (by id), or rely on the query cache per resource.
5. **Subscribe narrowly:** selectors or atoms, so components re-render only for what they use.
6. **Keep business logic testable:** reducers, store actions or pure functions outside components.
7. **Be consistent:** one primary client-state library per app, with documented conventions.

#### Common combinations

- **TanStack Query + URL state + Zustand (small)**: very common for SPAs.
- **RTK + RTK Query**: one ecosystem, strong conventions, great DevTools; good for large teams.
- **RSC / framework loaders + Actions + minimal client state**: in Next.js App Router or React Router framework apps, most data lives on the server.
- **Jotai** for apps with lots of fine-grained interdependent state (design tools, spreadsheets, editors).

#### Avoiding over-engineering

Red flags:
- A global store holding API responses with manual `isLoading` flags (use a server-state library).
- Context for high-frequency values (re-renders all consumers).
- Several overlapping client-state libraries without a clear reason.
- Global state for things only one screen uses.

#### Performance patterns

- **Redux:** memoized selectors (`createSelector`), `useSelector` returning primitives or stable references.
- **Zustand:** select slices (`useStore((s) => s.count)`), `useShallow` for multi-value selections.
- **Jotai:** split atoms; use `selectAtom` or derived atoms; `atomFamily` for per-id state.
- **Context:** split contexts, memoize values, separate state from dispatch.

### How It Works Behind the Scenes

1. External stores (Redux, Zustand, Jotai) live outside React and expose `subscribe` and `getSnapshot`. React connects them through `useSyncExternalStore`.
2. Each selector-based subscription re-runs its selector after a store change and re-renders only if the selected value changed.
3. Jotai tracks a dependency graph between atoms, so a change recomputes only dependent derived atoms and re-renders only their subscribers.
4. Context propagates a single value and re-renders every consumer of it, which is why it's unsuited to high-frequency updates.

### Code Example

The same "cart" client state with Redux Toolkit, Zustand and Jotai, plus server state with TanStack Query:

```ts
// --- Redux Toolkit (2.x) ---
import { configureStore, createSlice, type PayloadAction } from "@reduxjs/toolkit";
import { useDispatch, useSelector } from "react-redux";

type CartItem = { id: string; qty: number; priceCents: number };

const cartSlice = createSlice({
  name: "cart",
  initialState: { items: [] as CartItem[] },
  reducers: {
    added(state, action: PayloadAction<Omit<CartItem, "qty">>) {
      const existing = state.items.find((i) => i.id === action.payload.id);
      if (existing) existing.qty += 1;               // Immer: "mutating" is safe here
      else state.items.push({ ...action.payload, qty: 1 });
    },
    removed(state, action: PayloadAction<string>) {
      state.items = state.items.filter((i) => i.id !== action.payload);
    },
  },
  selectors: {
    selectTotalCents: (state) => state.items.reduce((sum, i) => sum + i.qty * i.priceCents, 0),
  },
});

export const store = configureStore({ reducer: { cart: cartSlice.reducer } });
export type RootState = ReturnType<typeof store.getState>;
export const useAppDispatch = useDispatch.withTypes<typeof store.dispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();
export const { added, removed } = cartSlice.actions;
export const { selectTotalCents } = cartSlice.selectors;
```

```ts
// --- Zustand ---
import { create } from "zustand";
import { persist } from "zustand/middleware";

type CartState = {
  items: CartItem[];
  add: (item: Omit<CartItem, "qty">) => void;
  remove: (id: string) => void;
};

export const useCartStore = create<CartState>()(
  persist(
    (set) => ({
      items: [],
      add: (item) =>
        set((state) => {
          const existing = state.items.find((i) => i.id === item.id);
          return {
            items: existing
              ? state.items.map((i) => (i.id === item.id ? { ...i, qty: i.qty + 1 } : i))
              : [...state.items, { ...item, qty: 1 }],
          };
        }),
      remove: (id) => set((state) => ({ items: state.items.filter((i) => i.id !== id) })),
    }),
    { name: "cart" } // persisted to localStorage
  )
);

// Narrow subscription: re-renders only when the total changes
export const useCartTotal = () =>
  useCartStore((s) => s.items.reduce((sum, i) => sum + i.qty * i.priceCents, 0));
```

```ts
// --- Jotai ---
import { atom } from "jotai";

export const cartItemsAtom = atom<CartItem[]>([]);
export const cartTotalAtom = atom((get) =>
  get(cartItemsAtom).reduce((sum, i) => sum + i.qty * i.priceCents, 0)
); // derived, read-only
export const addToCartAtom = atom(null, (get, set, item: Omit<CartItem, "qty">) => {
  const items = get(cartItemsAtom);
  const existing = items.find((i) => i.id === item.id);
  set(
    cartItemsAtom,
    existing ? items.map((i) => (i.id === item.id ? { ...i, qty: i.qty + 1 } : i)) : [...items, { ...item, qty: 1 }]
  );
}); // write-only action atom
```

```tsx
// --- Server state stays in TanStack Query, not in any of the stores above ---
import { useQuery } from "@tanstack/react-query";

export function useProduct(id: string) {
  return useQuery({
    queryKey: ["products", id],
    queryFn: ({ signal }) => fetch(`/api/products/${id}`, { signal }).then((r) => r.json()),
    staleTime: 60_000,
  });
}
```

### Code Explanation

- **RTK:** `createSlice` generates actions and an Immer-powered reducer. Slice `selectors` and `withTypes` give typed Hooks without boilerplate. Best when you want **strict conventions, DevTools and middleware**.
- **Zustand:** a Hook-based store with actions inside it. `persist` middleware saves to `localStorage`. Selecting a derived primitive (`useCartTotal`) keeps re-renders narrow. **Minimal ceremony.**
- **Jotai:** state is composed from **atoms**. `cartTotalAtom` is **derived** and recomputes only when `cartItemsAtom` changes. `addToCartAtom` is an action atom. Ideal for **fine-grained, interdependent** state.
- **TanStack Query** owns server data (products). The cart stores only **ids, quantities and prices captured at add time**, not full product objects copied from the server.
- In a real app, you'd choose **one** of the three client-state approaches.

### Visual Diagram

```mermaid
flowchart TD
    Q["Where does this state belong?"] --> Server{"Comes from the server?"}
    Server -->|"Yes"| SQ["TanStack Query / RTK Query /<br/>RSC + loaders"]
    Server -->|"No"| URL{"Should it survive reload or be shareable via link?"}
    URL -->|"Yes"| Router["URL search params"]
    URL -->|"No"| Form{"Is it form input?"}
    Form -->|"Yes"| F["React Hook Form / Actions"]
    Form -->|"No"| Shared{"Needed by distant components?"}
    Shared -->|"No"| Local["useState / useReducer (colocate)"]
    Shared -->|"Yes"| Freq{"Changes often or complex logic?"}
    Freq -->|"Rarely changes"| Ctx["Context"]
    Freq -->|"Simple to medium"| Z["Zustand"]
    Freq -->|"Fine-grained, derived graph"| J["Jotai"]
    Freq -->|"Large team, event-driven, strict conventions"| RTK["Redux Toolkit"]
```

**Explanation:** classify state first. Server data goes to a cache library, shareable state goes in the URL, forms use form tools, and local state stays local. Only genuinely shared client state needs a store, and the choice among Context, Zustand, Jotai and Redux Toolkit depends on update frequency, the shape of the state and team needs.

### Real-World Example

A SaaS app used Redux for everything: API data, form inputs, modal visibility. The store had 140 reducers, and every new endpoint needed actions, reducers and loading flags. Migrating API data to RTK Query (staying in the Redux ecosystem), moving filters to the URL, and moving modal and form state into components shrank the hand-written Redux code by about 80%. The remaining global state (session, feature flags, a complex editor) stayed in RTK slices.

### Best Practices

- Classify state before choosing tools.
- Put server state in a dedicated cache library.
- Use the URL for shareable UI state.
- Keep one primary client-state solution with documented conventions.
- Subscribe narrowly; derive instead of duplicating.
- Migrate off Recoil (archived) to Jotai or similar.

### Common Mistakes

- Storing server data in Redux/Zustand and hand-managing caching.
- Using Context for frequently changing values.
- Duplicating state (copying props into state, storing derived values).
- Introducing multiple overlapping state libraries.
- Choosing Redux "because it's enterprise" without needing its features.

### Interview Tip

Lead with **state categories**, then compare libraries by **model, re-render control, tooling and fit**. Mention **Recoil's archival** and that most apps need far less global state once server and URL state are handled properly. This shows current, pragmatic expertise.

## Key Takeaways

- Classify state: server, URL, form, local and shared client state.
- Server state belongs in TanStack Query, RTK Query or server-side data APIs.
- Redux Toolkit for conventions and tooling, Zustand for simplicity, Jotai for fine-grained atoms, Context for low-frequency values.
- Recoil is archived; don't start new projects with it.
- Colocate, derive and subscribe narrowly.

## References

- [React – Managing State](https://react.dev/learn/managing-state)
- [Redux Toolkit – Usage with TypeScript](https://redux-toolkit.js.org/usage/usage-with-typescript)
- [Redux – Style Guide](https://redux.js.org/style-guide/)
- [Zustand – Documentation](https://zustand.docs.pmnd.rs/)
- [Jotai – Documentation](https://jotai.org/docs/introduction)
- [TanStack Query – Overview](https://tanstack.com/query/latest/docs/framework/react/overview)
- [Recoil – GitHub (archived)](https://github.com/facebookexperimental/Recoil)
