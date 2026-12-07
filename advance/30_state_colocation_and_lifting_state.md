# Question 30: When Should You Colocate State and When Should You Lift It?

**Level:** Advanced

**Category:** State Architecture / Performance

**Difficulty:** Senior

## Question

Explain state colocation and lifting state up as architectural tools. How do you decide where state should live, how does placement affect performance and maintainability, and what techniques avoid both prop drilling and global-state sprawl?

## Answer

**State colocation** means keeping state **as close as possible to where it's used**. **Lifting state up** means moving state to the **closest common ancestor** of the components that need to share it. They're two directions of the same rule:

> **State should live in the lowest component that contains every component that reads or writes it.**

Why placement matters:
- **Performance:** when state changes, its owner and its subtree re-render. State placed too high causes **wide re-renders** (every keystroke re-rendering the page).
- **Maintainability:** colocated state is easy to find, change and delete. Global state for local concerns creates hidden coupling.
- **Correctness:** duplicated state (lifted copies + local copies) gets out of sync.

Decision process:
1. Start **local** (`useState` in the component that uses it).
2. When a sibling or parent needs it → **lift** to the closest common ancestor.
3. If lifting causes **prop drilling** through many layers → use **composition** (`children`/slots) first, then **Context** (scoped provider), then a **store** if updates are frequent or widespread.
4. If the state should survive navigation or be shareable → move it to the **URL**.
5. If it's **server data** → a server-state cache, not component state.
6. When usage **shrinks**, **push state back down** (colocate again).

### Detailed Explanation

#### Example: state too high

```tsx
function App() {
  const [search, setSearch] = useState("");      // only SearchBox and Results use it
  return (
    <>
      <Header />                                  {/* re-renders on every keystroke */}
      <Sidebar />                                 {/* re-renders on every keystroke */}
      <SearchBox value={search} onChange={setSearch} />
      <Results query={search} />
      <Footer />                                  {/* re-renders on every keystroke */}
    </>
  );
}
```

Fix: extract `SearchSection` that owns `search` and renders `SearchBox` + `Results`. Header, Sidebar and Footer no longer re-render.

#### Example: lifting when needed

Two components that must stay in sync (a filter panel and a results count) need the state in their common parent. Lifting creates a **single source of truth**.

#### Composition to avoid drilling

```tsx
// ❌ Layout receives `user` only to pass it down
<Layout user={user}><Page user={user} /></Layout>

// ✅ The parent composes; Layout just renders slots
<Layout header={<UserMenu user={user} />}>
  <Page user={user} />
</Layout>
```

#### Moving state down vs "lifting content up"

When a stateful wrapper must contain expensive static content, pass that content as `children`. The wrapper's state changes don't re-render `children`, because the elements were created by the parent:

```tsx
function ScrollTracker({ children }: { children: ReactNode }) {
  const [y, setY] = useState(0);
  // ... scroll listener updates y
  return <div data-y={y}>{children}</div>; // children don't re-render when y changes
}
```

#### Derived state, not duplicated state

```tsx
// ❌ Duplicated: selectedItem can become stale when items change
const [selectedItem, setSelectedItem] = useState<Item | null>(null);

// ✅ Store the id, derive the item
const [selectedId, setSelectedId] = useState<string | null>(null);
const selectedItem = items.find((i) => i.id === selectedId) ?? null;
```

#### Where state should live — summary

| State | Default location |
|---|---|
| Input text, toggles, hover | The component itself |
| Shared by siblings | Closest common parent |
| Needed deep in a subtree (rarely changes) | Context provider at the subtree root |
| Needed widely, changes often | Store with selectors (Zustand/Redux/Jotai) |
| Shareable / survives refresh | URL |
| Server data | Query cache / server components |
| Persist across sessions | Storage-backed store |

#### Re-evaluating over time

Requirements change: a filter once used by one page may become global (lift), or a global modal state may now be used only by one feature (push down). Refactoring state placement is normal, and easy when state is colocated.

### How It Works Behind the Scenes

1. A state update schedules work on the owning fiber. React re-renders that component and, by default, its whole subtree.
2. Components outside that subtree aren't visited (they keep their previous output), so lower state means less render work.
3. Elements passed as `children` were created by an ancestor, so they're identical objects when only the wrapper's state changes, and React bails out on them.
4. Derived values are recomputed during render from the source state, so they can't drift out of sync.

### Code Example

Refactoring a slow, drilled dashboard into colocated, composed state:

```tsx
// ❌ BEFORE: all state at the top; everything re-renders; props drilled
import { useState, type ReactNode } from "react";

type Row = { id: string; name: string; region: string };

function DashboardBefore({ rows }: { rows: Row[] }) {
  const [search, setSearch] = useState("");
  const [isHelpOpen, setHelpOpen] = useState(false);
  const [selectedId, setSelectedId] = useState<string | null>(null);

  return (
    <Shell isHelpOpen={isHelpOpen} setHelpOpen={setHelpOpen}>
      <ExpensiveChart rows={rows} />  {/* re-renders on every keystroke */}
      <input value={search} onChange={(e) => setSearch(e.target.value)} aria-label="Search" />
      <Table rows={rows} search={search} selectedId={selectedId} onSelect={setSelectedId} />
      <DetailsPanel row={rows.find((r) => r.id === selectedId) ?? null} />
    </Shell>
  );
}
```

```tsx
// ✅ AFTER: each piece of state lives where it's used; static content passed as children

function Dashboard({ rows }: { rows: Row[] }) {
  return (
    <Shell help={<HelpButton />}>
      <ExpensiveChart rows={rows} />          {/* no longer affected by search or selection */}
      <RowExplorer rows={rows} />
    </Shell>
  );
}

// Help state colocated in the only component that uses it
function HelpButton() {
  const [isOpen, setOpen] = useState(false);
  return (
    <>
      <button onClick={() => setOpen(true)}>Help</button>
      {isOpen && (
        <div role="dialog" aria-label="Help">
          <p>Use the search box to filter rows.</p>
          <button onClick={() => setOpen(false)}>Close</button>
        </div>
      )}
    </>
  );
}

// Search and selection are shared by Table and DetailsPanel → lifted to their common parent only
function RowExplorer({ rows }: { rows: Row[] }) {
  const [search, setSearch] = useState("");
  const [selectedId, setSelectedId] = useState<string | null>(null);

  const visibleRows = rows.filter((r) => r.name.toLowerCase().includes(search.toLowerCase()));
  const selected = rows.find((r) => r.id === selectedId) ?? null; // derived, not duplicated

  return (
    <section>
      <input value={search} onChange={(e) => setSearch(e.target.value)} aria-label="Search rows" />
      <Table rows={visibleRows} selectedId={selectedId} onSelect={setSelectedId} />
      <DetailsPanel row={selected} />
    </section>
  );
}

function Shell({ help, children }: { help: ReactNode; children: ReactNode }) {
  return (
    <div className="shell">
      <header>Dashboard {help}</header>
      <main>{children}</main>
    </div>
  );
}

function ExpensiveChart({ rows }: { rows: Row[] }) {
  return <div aria-label="Chart">{rows.length} rows charted</div>;
}

function Table({ rows, selectedId, onSelect }: { rows: Row[]; selectedId: string | null; onSelect: (id: string) => void }) {
  return (
    <ul>
      {rows.map((r) => (
        <li key={r.id}>
          <button aria-pressed={r.id === selectedId} onClick={() => onSelect(r.id)}>{r.name}</button>
        </li>
      ))}
    </ul>
  );
}

function DetailsPanel({ row }: { row: Row | null }) {
  return <aside>{row ? `${row.name} (${row.region})` : "Select a row"}</aside>;
}
```

### Code Explanation

- **Before:** three unrelated pieces of state in the top component. Typing in search re-rendered `ExpensiveChart` and the `Shell`; help state was drilled into `Shell`; `DetailsPanel` received a derived value computed at the top.
- **After:**
  - **Help state** is colocated inside `HelpButton` and passed into `Shell` as a **slot** (`help` prop), so `Shell` doesn't know about it.
  - **Search and selection** are lifted only to `RowExplorer`, the **closest common parent** of `Table` and `DetailsPanel`.
  - **`ExpensiveChart`** is outside `RowExplorer`, so search and selection changes don't re-render it, with no `memo` needed.
  - The **selected row is derived** from `selectedId`, so it can never be stale.
- This kind of restructuring often gives bigger wins than memoization, and it's still valuable with the React Compiler, because it also improves readability and ownership.

### Visual Diagram

```mermaid
flowchart TD
    subgraph Before["Before: state at the top"]
        D1["Dashboard<br/>search, help, selection"] --> S1["Shell (re-renders)"]
        D1 --> C1["ExpensiveChart (re-renders)"]
        D1 --> T1["Table"]
        D1 --> P1["DetailsPanel"]
    end
    subgraph After["After: colocated"]
        D2["Dashboard (no state)"] --> S2["Shell"]
        S2 --> H2["HelpButton<br/>help state"]
        D2 --> C2["ExpensiveChart (unaffected)"]
        D2 --> R2["RowExplorer<br/>search, selection"]
        R2 --> T2["Table"]
        R2 --> P2["DetailsPanel"]
    end
```

**Explanation:** in the "before" tree, every state change at the top re-renders the whole dashboard. In the "after" tree, each piece of state lives in the lowest component that needs it, so updates affect only small subtrees, and unrelated expensive components stay untouched.

### Real-World Example

A CMS editor stored the entire document, toolbar state, sidebar tab and hover state in a top-level `EditorPage` component. Hovering over blocks re-rendered the whole editor. Colocating hover state into each block, toolbar state into the toolbar, and keeping only the document at the top (in a store with selectors) eliminated most re-renders and made the codebase easier for new developers to navigate.

### Best Practices

- Start with local state; lift only when sharing is required.
- Lift to the **closest** common ancestor, not to the root.
- Use composition (`children`, slots) before Context to avoid drilling.
- Derive values instead of duplicating state.
- Use the URL for shareable state and a cache for server data.
- Periodically push state back down when usage narrows.

### Common Mistakes

- "Everything in global state" by default.
- Lifting state to the root "just in case."
- Duplicating props into state and syncing with effects.
- Using Context for frequently changing values high in the tree.
- Using `memo` to hide problems caused by poor state placement.

### Interview Tip

State the **rule** (lowest common owner), show a **refactor** (before/after), explain the **performance and maintainability** effects, and list the **escalation path** (local → lift → composition → Context → store / URL / server cache). Mention that good placement often beats memoization.

## Key Takeaways

- State belongs in the lowest component that contains all its readers and writers.
- Colocation limits re-renders and keeps code easy to change.
- Lift state only as far as needed to share it.
- Use composition and Context before global stores; use the URL and caches for their categories.
- Derive values instead of duplicating state.

## References

- [React – Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
- [React – Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
- [React – Passing Data Deeply with Context: Before you use context](https://react.dev/learn/passing-data-deeply-with-context#before-you-use-context)
- [Kent C. Dodds – State Colocation will make your React app faster](https://kentcdodds.com/blog/state-colocation-will-make-your-react-app-faster)
- [Dan Abramov – Before You memo()](https://overreacted.io/before-you-memo/)
