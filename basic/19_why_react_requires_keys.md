# Question 19: Why Does React Require Keys in Lists?

**Level:** Basic

**Category:** Rendering / Reconciliation

**Difficulty:** Beginner

## Question

Why does React need a `key` prop when rendering lists? What makes a good key, and why is using the array index as a key often a problem?

## Answer

Keys tell React **which item is which** between renders. When a list changes (items are added, removed or reordered), React compares the old list with the new list. Without keys, React can only match items **by position**. With keys, React matches items **by identity**. It can then:

- **Keep** the same component instance (and its **state** and **DOM node**) for an item that moved.
- **Insert** only new items and **remove** only deleted items.
- Avoid re-creating or wrongly reusing DOM elements.

A good key is **unique among siblings** and **stable**: the same item always gets the same key. Usually that is a database ID.

Using the **array index** as a key is fine only if the list is **static**: it is never reordered, filtered or changed in the middle. Otherwise, the index belongs to a *position*, not an *item*. When items shift, React attaches the wrong state to the wrong item. This causes visual bugs (an input showing text typed into a different item) and unnecessary DOM updates.

### Detailed Explanation

#### What React does with keys

During reconciliation, for each list React builds a map of `key → old element/fiber`. For each new child:

- **Same key and same type** → React **updates** the existing component (keeps state and DOM node).
- **New key** → React **mounts** a new component.
- **Old key not present anymore** → React **unmounts** that component.

#### Example: the index-key bug

Each row has an uncontrolled `<input>` (or component state):

```tsx
// ❌ Index as key
{todos.map((todo, index) => (
  <li key={index}>
    {todo.text} <input placeholder="notes" />
  </li>
))}
```

1. The list is `[A (key 0), B (key 1), C (key 2)]`. You type "urgent" into B's input (key 1).
2. You delete A. The new list is `[B (key 0), C (key 1)]`.
3. React sees: key 0 still exists → reuses the old **first** row's DOM and input and updates the text to "B". Key 1 still exists → reuses the old **second** row (which contains "urgent") and updates the text to "C". Key 2 is gone → removes the last row.
4. **Result:** "urgent" now appears next to **C**, not B. The state followed the *position*, not the *item*.

With `key={todo.id}`, React sees that A's key disappeared and removes only that row. B and C keep their DOM nodes and inputs.

#### Rules for keys

1. **Unique among siblings.** Two different lists can reuse the same keys.
2. **Stable.** Do not generate keys during render (`Math.random()`, `crypto.randomUUID()` inside `map`). If you need generated ids, create them **once** when the data is created and store them in the data.
3. **Not passed as a prop.** `key` is reserved by React. The child cannot read `props.key`. Pass the id separately if the child needs it (`<Item key={item.id} id={item.id} />`).

#### Where keys come from

| Data source | Good key |
|---|---|
| Database / API | The record ID (`user.id`) |
| Locally created items | Generate an id when creating the item (`crypto.randomUUID()`), then store it |
| Static, never-changing list | Index is acceptable |
| Composite data | A combined unique value (`${row.date}-${row.accountId}`) |

#### Keys outside lists: resetting state

Keys also work on any element to **force a remount**. When the key changes, React treats it as a different component, so all of its state resets:

```tsx
<ChatInput key={selectedContactId} />
```

Switching contacts gives a fresh, empty chat input. You don't need an effect to clear the field.

### How It Works Behind the Scenes

1. During reconciliation, React builds a map of the previous children by key and looks up each new child's key.
2. Same key and same type: React reuses the fiber, keeping its state and DOM node, and only updates props.
3. A key that disappears means unmount (state destroyed). A new key means mount (fresh state).
4. With index keys, inserting at the start shifts every index, so React pairs the wrong state and DOM with the wrong items.

### Code Example

Seeing the difference between index keys and stable keys:

```tsx
import { useState } from "react";

type Item = { id: string; label: string };

function Row({ label }: { label: string }) {
  const [note, setNote] = useState(""); // local state per row
  return (
    <li>
      {label}{" "}
      <input
        value={note}
        onChange={(event) => setNote(event.target.value)}
        aria-label={`Note for ${label}`}
      />
    </li>
  );
}

export function KeyDemo() {
  const [items, setItems] = useState<Item[]>([
    { id: "a", label: "Apples" },
    { id: "b", label: "Bananas" },
    { id: "c", label: "Cherries" },
  ]);

  const removeFirst = () => setItems((previous) => previous.slice(1));

  return (
    <div>
      <button onClick={removeFirst}>Remove first item</button>

      <h4>❌ Index keys</h4>
      <ul>
        {items.map((item, index) => (
          <Row key={index} label={item.label} />
        ))}
      </ul>

      <h4>✅ Stable id keys</h4>
      <ul>
        {items.map((item) => (
          <Row key={item.id} label={item.label} />
        ))}
      </ul>
    </div>
  );
}
```

### Code Explanation

- Each `Row` has its own `note` state.
- Type "yellow" into the **Bananas** row in both lists, then click "Remove first item".
- **Index keys:** the rows now have keys `0, 1` (positions). React keeps the first two `Row` instances, including their `note` state, and removes the third. The first instance (which had an empty note) now shows "Bananas". The second instance (which held "yellow") now shows "Cherries". **The note moved to the wrong fruit.**
- **Id keys:** React sees that key `"a"` is gone and unmounts that row. The `"b"` instance keeps its "yellow" note, which is correct.

### Visual Diagram

```mermaid
flowchart LR
    subgraph IndexKeys["Index keys after removing Apples"]
        direction TB
        I0["key 0: was Apples row<br/>now labeled Bananas<br/>note: empty"]
        I1["key 1: was Bananas row<br/>now labeled Cherries<br/>note: yellow (wrong)"]
        I2["key 2: removed"]
    end
    subgraph IdKeys["Id keys after removing Apples"]
        direction TB
        Ka["key a: removed"]
        Kb["key b: Bananas row kept<br/>note: yellow (correct)"]
        Kc["key c: Cherries row kept"]
    end
```

**Explanation:** with index keys, identity is tied to the position. Removing the first item shifts everything, so the *component instances* (and their state) stay at their positions while the *labels* move. With id keys, identity is tied to the data item. React removes exactly the deleted item and keeps the others with their correct state and DOM nodes.

### Real-World Example

- A **to-do list with editable items**, where items can be deleted or reordered by drag and drop.
- A **chat message list** where new messages are prepended. Index keys would cause every message to re-render and could break animations.
- **Form rows** (for example, invoice line items) where users can insert rows in the middle.
- **Resetting a form** when switching between records (`<EditUserForm key={user.id} />`).

### Best Practices

- Use IDs from your data as keys.
- Generate ids when data is created, not during render.
- Use index keys only for static lists that never change order or length in the middle.
- Use `key` deliberately to reset component state when the "identity" of what is shown changes.

### Common Mistakes

- Using `Math.random()` as a key. Every render creates new keys, so React remounts every item, loses all state and hurts performance.
- Using non-unique values (like names) that might repeat.
- Thinking keys need to be globally unique. They only need to be unique among siblings.
- Trying to read `props.key` in the child component.

### Interview Tip

Interviewers love this question. Explain **identity vs position**, walk through the **index-key bug** with a concrete example (state moves to the wrong row), and mention that keys also let you **reset state** intentionally. That shows you understand reconciliation, not just a lint warning.

## Key Takeaways

- Keys give list items a stable identity across renders.
- React uses keys to decide whether to update, move, insert or remove components.
- Good keys are unique among siblings and stable over time.
- Index keys break when lists are reordered, filtered or changed in the middle.
- Changing a component's key resets its state.

## References

- [React – Rendering Lists: Keeping list items in order with key](https://react.dev/learn/rendering-lists#keeping-list-items-in-order-with-key)
- [React – Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [React – You Might Not Need an Effect: resetting state with a key](https://react.dev/learn/you-might-not-need-an-effect#resetting-all-state-when-a-prop-changes)
