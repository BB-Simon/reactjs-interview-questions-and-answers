# Question 18: How Do You Render Lists in React?

**Level:** Basic

**Category:** Rendering

**Difficulty:** Beginner

## Question

How do you render a list of items in React? How do you filter, sort and render nested lists correctly?

## Answer

You render lists by **transforming an array of data into an array of JSX elements**, usually with JavaScript's **`Array.prototype.map()`**. Every element in the list needs a unique and stable **`key`** prop so React can identify items between renders.

```tsx
<ul>
  {products.map((product) => (
    <li key={product.id}>{product.name}</li>
  ))}
</ul>
```

To filter or sort, use the normal array methods (`filter`, `toSorted`/`sort` on a copy, `slice`) **before** or **chained with** `map`, and derive the result during render instead of storing it in state.

### Detailed Explanation

#### Why `map` works

JSX can render **arrays** of elements. `map` returns a new array, so:

```tsx
const names = ["Ada", "Grace", "Linus"];
const items = names.map((name) => <li key={name}>{name}</li>);
// items is an array of 3 React elements
return <ul>{items}</ul>;
```

`forEach` does not work inside JSX because it returns `undefined`.

#### Filtering and sorting

```tsx
type Person = { id: number; name: string; profession: string; age: number };

function ChemistList({ people }: { people: Person[] }) {
  const chemists = people
    .filter((person) => person.profession === "chemist")
    .toSorted((a, b) => a.name.localeCompare(b.name)); // non-mutating sort (ES2023)

  return (
    <ul>
      {chemists.map((person) => (
        <li key={person.id}>{person.name}</li>
      ))}
    </ul>
  );
}
```

**Important:** `Array.prototype.sort()` **mutates** the array in place. Sorting a prop or state array directly mutates data you don't own. Use `toSorted()` or copy first: `[...people].sort(...)`.

#### Extracting list items into components

When each item has meaningful structure or behavior, extract a component. The `key` goes on the **component element in the `map`**, not inside the child:

```tsx
function ProductItem({ product }: { product: Product }) {
  return <li>{product.name}</li>; // ❌ no key needed here
}

{products.map((product) => (
  <ProductItem key={product.id} product={product} /> // ✅ key here
))}
```

#### Keys and Fragments

If each item renders several elements without a wrapper, use `<Fragment key={...}>`. The short `<>...</>` syntax cannot take a key:

```tsx
import { Fragment } from "react";

{glossary.map((entry) => (
  <Fragment key={entry.id}>
    <dt>{entry.term}</dt>
    <dd>{entry.description}</dd>
  </Fragment>
))}
```

#### Nested lists

Each level of the list needs its own keys. Keys only have to be unique **among siblings**, not across the whole app:

```tsx
{categories.map((category) => (
  <section key={category.id}>
    <h3>{category.name}</h3>
    <ul>
      {category.items.map((item) => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  </section>
))}
```

#### Large lists

Rendering thousands of rows creates thousands of DOM nodes and can be slow. Solutions:

- **Pagination** or **infinite loading**.
- **Virtualization** (windowing) with libraries like TanStack Virtual or `react-window`, which render only the rows that are visible.

### How It Works Behind the Scenes

1. `array.map` produces an array of elements. React treats an array as a list of sibling children.
2. For each child, React uses the `key` to match it with a child from the previous render.
3. Matched children are updated in place, new keys are mounted, and missing keys are unmounted.
4. Without keys React falls back to the index, which can mismatch items when the list is reordered or filtered.

### Code Example

A searchable, sortable contacts list:

```tsx
import { useState } from "react";

type Contact = { id: string; name: string; email: string; favorite: boolean };

const initialContacts: Contact[] = [
  { id: "c1", name: "Taylor", email: "taylor@example.com", favorite: true },
  { id: "c2", name: "Alice", email: "alice@example.com", favorite: false },
  { id: "c3", name: "Bob", email: "bob@example.com", favorite: true },
];

export function ContactList() {
  const [contacts] = useState(initialContacts);
  const [query, setQuery] = useState("");
  const [onlyFavorites, setOnlyFavorites] = useState(false);

  // Derived during render: no extra state, always in sync
  const visibleContacts = contacts
    .filter((contact) => contact.name.toLowerCase().includes(query.toLowerCase()))
    .filter((contact) => !onlyFavorites || contact.favorite)
    .toSorted((a, b) => a.name.localeCompare(b.name));

  return (
    <div>
      <input
        type="search"
        value={query}
        onChange={(event) => setQuery(event.target.value)}
        placeholder="Search contacts"
        aria-label="Search contacts"
      />
      <label>
        <input
          type="checkbox"
          checked={onlyFavorites}
          onChange={(event) => setOnlyFavorites(event.target.checked)}
        />
        Favorites only
      </label>

      {visibleContacts.length === 0 ? (
        <p>No contacts match your search.</p>
      ) : (
        <ul>
          {visibleContacts.map((contact) => (
            <li key={contact.id}>
              {contact.favorite && <span aria-label="favorite">★ </span>}
              <strong>{contact.name}</strong> – {contact.email}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

### Code Explanation

- **`contacts`** is the source data. In a real app it would come from an API.
- **`query`** and **`onlyFavorites`** are UI state for the filters.
- **`visibleContacts`** is **derived** on each render: filter by name, filter by favorites, then sort without mutating. Storing it in state would duplicate data and risk it getting out of sync.
- **`key={contact.id}`** uses the stable id from the data. If the list is filtered or reordered, React can still match each `<li>` to the right contact.
- **The empty state** is shown when nothing matches.

**Expected behavior:** typing "a" shows Alice and Taylor in alphabetical order. Checking "Favorites only" narrows it to Taylor.

### Visual Diagram

```mermaid
flowchart LR
    A["Source array<br/>contacts (state or props)"] --> B["filter by query"]
    B --> C["filter by favorites"]
    C --> D["toSorted by name<br/>(no mutation)"]
    D --> E["map to JSX<br/>li key=contact.id"]
    E --> F["React reconciles items<br/>by key"]
    F --> G["DOM list"]
```

**Explanation:** list rendering is a **data pipeline** that runs during render. Raw data is filtered and sorted into a new array, then mapped to elements, each with a stable key. React uses those keys to match items with the previous render, so it can move, insert or remove only the DOM nodes that changed.

### Real-World Example

Product grids, search results, chat messages, notification feeds, comment threads (nested lists), data tables and dropdown options are all list rendering. Large feeds (like a Slack channel or a Twitter/X timeline) use **virtualization** to stay fast.

### Best Practices

- Use `map` and give every item a **stable, unique key** from your data.
- Derive filtered and sorted lists during render. Use `useMemo` only if profiling shows it is expensive (or let the React Compiler handle it).
- Never mutate arrays from props or state. Use `toSorted`, `toReversed`, spread or `slice`.
- Extract list items into components when they have their own logic.
- Show an empty state when the list is empty.
- Virtualize very long lists.

### Common Mistakes

- Forgetting the `key` prop (React warns in the console).
- Using `Math.random()` or `crypto.randomUUID()` *during render* as a key. A new key on every render forces React to recreate every item.
- Using `sort()` directly on props or state.
- Putting the `key` on the wrong element (inside the child component instead of on the element returned by `map`).
- Using `forEach` instead of `map` inside JSX.

### Interview Tip

Interviewers often combine this with the **keys** question. Show that you derive filtered data instead of duplicating it in state, that you avoid mutating sorts, and that you know about **virtualization** for long lists.

## Key Takeaways

- Render lists by mapping data arrays to JSX arrays.
- Every list item needs a stable, unique `key` among its siblings.
- Filter and sort during render with non-mutating methods.
- Use `<Fragment key>` when an item renders multiple elements without a wrapper.
- Virtualize or paginate very large lists.

## References

- [React – Rendering Lists](https://react.dev/learn/rendering-lists)
- [React – Fragment](https://react.dev/reference/react/Fragment)
- [React – Updating Arrays in State](https://react.dev/learn/updating-arrays-in-state)
- [TanStack Virtual](https://tanstack.com/virtual/latest)
