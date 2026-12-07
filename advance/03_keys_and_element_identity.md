# Question 03: How Do Keys and Element Identity Determine State Preservation in React?

**Level:** Advanced

**Category:** Reconciliation / State Architecture

**Difficulty:** Senior

## Question

React's state is tied to a component's identity. What exactly defines that identity? How can you use keys deliberately to reset, preserve or transfer state, and what subtle bugs come from identity mistakes?

## Answer

In React, **state belongs to a position in the render tree, not to the component function or the JSX variable**. A component instance (a fiber) keeps its state across renders as long as React considers it **the same element**, which requires all three of:

1. **The same parent path** (the same position in the tree).
2. **The same element type** (the same component function or class, or the same host tag).
3. **The same key** (or both without a key at the same index among siblings).

If any of these change, React **unmounts** the old instance (destroying its state, DOM and effects) and **mounts** a new one.

This makes keys a **state-management tool**, not just a list optimization:
- **Reset state:** change the key (`<Form key={userId} />`).
- **Preserve state across conditional branches:** render the same type at the same position (or give both branches the same key).
- **Keep separate state per entity:** use one key per entity.
- **Keep state when hidden:** render with CSS `display: none` or `<Activity mode="hidden">` instead of unmounting.

Common identity bugs: **components defined inside components** (a new type every render), **wrapper type changes**, **moving components between parents**, **index keys in dynamic lists**, **unstable keys** and **state "leaking"** between entities that reuse the same position.

### Detailed Explanation

#### What "same position" means

React compares the tree **returned by render**, not the JSX source code:

```tsx
// Both branches produce <Counter> as the first child of <div>.
// Same position + same type → state is PRESERVED when `isFancy` toggles.
<div>{isFancy ? <Counter isFancy /> : <Counter />}</div>
```

```tsx
// Here the positions differ: one branch has an extra <p> before the Counter.
<div>
  {showHint && <p>Hint</p>}
  <Counter />
</div>
```

The second example is a trick question. `{showHint && <p/>}` always occupies **slot 0** (as `false` or `<p>`), and `<Counter />` is always in **slot 1**. React reserves a slot for every expression position, so **the counter's state is preserved**. JSX children are positional by their expression index, not by how many visible elements came before.

#### Reset with keys

```tsx
function Messenger({ contact }: { contact: Contact }) {
  return <Chat key={contact.id} contact={contact} />;
}
```

Switching contacts gives `Chat` a new key → a fresh draft text, scroll position and local state. This replaces fragile `useEffect(() => setDraft(""), [contact.id])` code, which also causes an extra render with stale state.

#### Preserve state per entity (keeping drafts per contact)

To **keep** each contact's draft while switching:
- Lift drafts into a parent `Record<contactId, string>` (or a store), or
- Render all chats and hide the inactive ones (`<Activity mode="hidden">` or CSS), which preserves component state per key, or
- Persist drafts to storage.

#### Partial reset: adjusting state when a prop changes

If only **part** of the state should reset, keying the whole subtree is too blunt. Options:
- Store derived information and compute it during render (often the cleanest).
- The "adjust state during render" pattern: compare with a stored previous prop and call `setState` during render. React re-renders immediately without committing the intermediate result. Use it sparingly.

```tsx
function List({ items }: { items: Item[] }) {
  const [selection, setSelection] = useState<Item | null>(null);
  const [prevItems, setPrevItems] = useState(items);
  if (items !== prevItems) {
    setPrevItems(items);
    setSelection(null); // adjust state while rendering
  }
  // ...
}
```

Better still: store `selectedId` and derive `selection = items.find(i => i.id === selectedId) ?? null`.

#### Identity bugs in depth

1. **Nested component definitions:**

   ```tsx
   function Table({ rows }: { rows: Row[] }) {
     const Cell = ({ value }: { value: string }) => <td><input defaultValue={value} /></td>; // new type each render
     return <tr>{rows.map((r) => <Cell key={r.id} value={r.value} />)}</tr>;
   }
   ```

   Every render of `Table` creates a new `Cell` function. React sees a **different type**, remounts every cell, and inputs lose focus and typed text.

2. **HOCs applied during render:** `const Enhanced = withX(Component)` inside render. The same problem.

3. **Conditional wrappers:**

   ```tsx
   return isMobile ? <Drawer><Nav /></Drawer> : <Sidebar><Nav /></Sidebar>;
   ```

   Different parent types mean `Nav` is remounted when crossing the breakpoint, losing its open sub-menu state. Fix: keep `Nav` in a stable position and change styling only, or lift its state.

4. **Same position, different meaning:** a `<ProfileEditor />` at the same position for user A, then user B, keeps A's typed draft when viewing B. Fix: `key={userId}`.

5. **Keys must be unique among siblings, not globally:** reusing the same key in different lists is fine. Duplicates within one list cause undefined behavior.

6. **Key on the wrong element:** putting `key` inside the child component instead of on the element in the parent's array has no effect on identity.

#### Keys and Suspense

```tsx
<Suspense key={query} fallback={<Spinner />}>
  <Results query={query} />
</Suspense>
```

A new key forces a new boundary, so React shows the fallback instead of keeping stale results visible. Use this when stale content would be misleading. Use a transition when keeping old content is preferable.

#### Keys and `<Activity>` (React 19.2)

`<Activity mode="hidden">` keeps a subtree **mounted** (state and DOM preserved) but hidden, unmounts its effects, and renders updates at low priority. It is a declarative alternative to "render everything and hide with CSS" for tabs, back navigation and pre-rendering likely next screens.

### How It Works Behind the Scenes

1. During reconciliation, React matches each new element against existing child fibers using `(key, type)` within the same parent.
2. A match → `useFiber` clones the existing fiber (`alternate`), carrying over `memoizedState` (Hooks) and `stateNode` (DOM).
3. No match → a fresh fiber is created (new state), and the old one is scheduled for deletion, running its effect cleanups.
4. Because matching is only among siblings under the same parent fiber, moving an element to a different parent always creates a new instance.

### Code Example

Demonstrating reset, preserve and per-entity state:

```tsx
import { Activity, useState } from "react";

type Contact = { id: string; name: string };
const contacts: Contact[] = [
  { id: "taylor", name: "Taylor" },
  { id: "alice", name: "Alice" },
  { id: "bob", name: "Bob" },
];

function Chat({ contact }: { contact: Contact }) {
  const [draft, setDraft] = useState("");
  return (
    <section>
      <textarea
        value={draft}
        onChange={(event) => setDraft(event.target.value)}
        placeholder={`Message ${contact.name}`}
        aria-label={`Message to ${contact.name}`}
      />
    </section>
  );
}

export function Messenger() {
  const [selectedId, setSelectedId] = useState(contacts[0].id);
  const selected = contacts.find((c) => c.id === selectedId)!;

  return (
    <div>
      <nav>
        {contacts.map((contact) => (
          <button key={contact.id} onClick={() => setSelectedId(contact.id)} aria-pressed={contact.id === selectedId}>
            {contact.name}
          </button>
        ))}
      </nav>

      <h3>A) No key: draft leaks between contacts (bug)</h3>
      <Chat contact={selected} />

      <h3>B) key={selectedId}: draft resets on switch</h3>
      <Chat key={selectedId} contact={selected} />

      <h3>C) One Chat per contact, hidden with Activity: drafts preserved per contact</h3>
      {contacts.map((contact) => (
        <Activity key={contact.id} mode={contact.id === selectedId ? "visible" : "hidden"}>
          <Chat contact={contact} />
        </Activity>
      ))}
    </div>
  );
}
```

### Code Explanation

- **A) No key:** the same `Chat` type at the same position, so React reuses the instance. Typing "Hi Taylor" and switching to Alice still shows "Hi Taylor". **State leaked across entities.**
- **B) `key={selectedId}`:** each contact has a different identity. Switching unmounts the old `Chat` and mounts a fresh one, so the draft is empty.
- **C) `<Activity>` per contact:** every contact's `Chat` stays mounted with its own key. Hidden ones are visually hidden and deprioritized, so each contact **keeps its own draft** when switching back and forth. (For many entities, lifting drafts into a keyed map is more memory-efficient.)
- This shows that the choice between **leak, reset and preserve-per-entity** is entirely about **identity**.

### Visual Diagram

```mermaid
flowchart TD
    R["Next render: element at a tree position"] --> P{"Same parent path?"}
    P -->|"No"| NEW["New instance: mount (fresh state)"]
    P -->|"Yes"| T{"Same type?<br/>(same function reference)"}
    T -->|"No"| NEW
    T -->|"Yes"| K{"Same key?"}
    K -->|"No"| NEW
    K -->|"Yes"| KEEP["Same instance: update props, keep state"]
    NEW --> OLD["Old instance unmounted:<br/>effects cleaned up, state destroyed"]
    subgraph Pitfalls
        X1["Component defined inside render: new type each time"]
        X2["Wrapper type changes: new parent path"]
        X3["Index keys after insert or reorder: wrong match"]
    end
    X1 -.-> T
    X2 -.-> P
    X3 -.-> K
```

**Explanation:** state survives only if the parent path, type and key all match. Each common pitfall breaks one of these checks: nested component definitions break **type** identity, conditional wrappers break the **parent path**, and index keys break **key** matching after reordering.

### Real-World Example

An email client had a bug where replying to one thread, then opening another thread, kept the half-written reply. The reply editor was rendered at the same position for every thread. Adding `key={threadId}` fixed the leak. Product then asked for **per-thread drafts**, so the team lifted drafts into a store keyed by thread id (persisted to IndexedDB), and kept `key={threadId}` so the editor reinitializes from the right draft.

### Best Practices

- Think of keys as **identity declarations**: "this is the same thing as before" or "this is a new thing."
- Use `key` to **reset** state on entity changes, instead of effects that clear state.
- Keep component definitions and HOC applications at **module level**.
- Keep stateful components in **stable positions** across layouts, or lift their state.
- Use `<Activity>` or lifted state when you need **per-entity persistence**.

### Common Mistakes

- Resetting state with `useEffect` when a prop changes (an extra render and stale flash).
- Defining components inside components.
- Index or random keys in dynamic lists.
- Expecting state to move when a component is rendered under a different parent.
- Over-keying: putting `key={Math.random()}` or a changing value on large subtrees, which remounts them constantly.

### Interview Tip

Explain identity as **(parent path, type, key)**, show how keys **reset vs preserve** state, and walk through subtle examples (ternary at the same position, `{cond && <X/>}` slot reservation, components inside components). Mentioning `<Activity>` for preserving hidden state and the "adjust state during render" pattern signals senior-level fluency.

## Key Takeaways

- State is tied to a tree position plus type plus key, not to the component function or variable.
- Changing any of these remounts the component and resets its state.
- Use keys deliberately to reset state for new entities.
- Avoid identity bugs: nested definitions, conditional wrappers, index or unstable keys.
- Preserve hidden state with `<Activity>` or by lifting state.

## References

- [React – Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [React – You Might Not Need an Effect: Resetting all state when a prop changes](https://react.dev/learn/you-might-not-need-an-effect#resetting-all-state-when-a-prop-changes)
- [React – You Might Not Need an Effect: Adjusting some state when a prop changes](https://react.dev/learn/you-might-not-need-an-effect#adjusting-some-state-when-a-prop-changes)
- [React – Activity](https://react.dev/reference/react/Activity)
- [React – Rendering Lists](https://react.dev/learn/rendering-lists)
