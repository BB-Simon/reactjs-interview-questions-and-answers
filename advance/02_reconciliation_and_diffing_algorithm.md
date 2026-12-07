# Question 02: How Does React's Reconciliation and Diffing Algorithm Work Internally?

**Level:** Advanced

**Category:** React Internals / Reconciliation

**Difficulty:** Senior

## Question

Explain in detail how React reconciles children, especially arrays of keyed children. Why is it O(n)? How does React decide which items to move, and what are the performance implications of different list update patterns?

## Answer

Reconciliation compares the **new elements returned by a component** with the **existing child fibers** and produces a new child fiber list plus **effect flags** (Placement, Update, ChildDeletion). React avoids the O(n³) general tree-edit problem with two heuristics:

1. **Different element types → different subtrees.** React never tries to match a `<div>` subtree to a `<section>` subtree. It deletes and recreates.
2. **Keys identify children within the same parent.** Matching happens **only among siblings**, never across levels or parents.

These make the algorithm **O(n)** in the number of children.

For **arrays**, `reconcileChildrenArray` uses a **two-pass strategy**:

- **Pass 1 (fast path):** walk old and new children **in parallel by index** while keys match. Matching fibers are updated in place. This handles the common cases (appending, updating in place) cheaply.
- If the new list ends first → **delete** the remaining old children. If the old list ends first → **insert** the remaining new children.
- **Pass 2 (slow path):** put the remaining old fibers in a **Map keyed by key (or index)**. For each remaining new element, look up an old fiber to reuse. Decide whether it must **move** using a **`lastPlacedIndex`** heuristic: if the reused fiber's old index is **less than** `lastPlacedIndex`, mark it as **moved (Placement)**. Otherwise it stays and `lastPlacedIndex` = old index. Unused old fibers are **deleted**.

Consequence: React's move detection is **not a minimal edit script**. Moving the **last item to the front** marks **every other item** as moved (n−1 DOM moves), while moving the **first item to the end** moves only **one** item.

### Detailed Explanation

#### Single-child reconciliation

For a single new element, React looks through the existing children for a fiber with the **same key**:
- Same key and same type → **reuse** (clone the fiber with new props) and **delete** the other siblings.
- Same key but a different type → delete all old children and create a new fiber.
- Key not found → create new.

Text children and `null` / boolean children are handled similarly with specialized paths.

#### Array reconciliation step by step

```text
old: A(0) B(1) C(2) D(3)      new: A B D C
```

**Pass 1:** compare index by index:
- i=0: A vs A → same key → update. `lastPlacedIndex = 0`.
- i=1: B vs B → update. `lastPlacedIndex = 1`.
- i=2: C vs D → **key mismatch → break**.

**Pass 2:** map of the remaining old fibers: `{C: oldIndex 2, D: oldIndex 3}`.
- New D: found, `oldIndex 3 >= lastPlacedIndex 1` → **stays**. `lastPlacedIndex = 3`.
- New C: found, `oldIndex 2 < lastPlacedIndex 3` → **mark C as moved** (Placement).

Result: **one** DOM move (C after D).

#### The worst case for this heuristic

```text
old: A B C D       new: D A B C   (last item moved to the front)
```

- Pass 1 breaks immediately (A vs D).
- Map: {A:0, B:1, C:2, D:3}.
- D: oldIndex 3 ≥ 0 → stays, `lastPlacedIndex = 3`.
- A: 0 < 3 → move. B: 1 < 3 → move. C: 2 < 3 → move.

**Three DOM moves**, although one would suffice. In contrast:

```text
old: A B C D       new: B C D A   (first item moved to the end)
```

- B (1) stays, lastPlacedIndex = 1. C (2) stays → 2. D (3) stays → 3. A (0) < 3 → move.

**One DOM move.** React's algorithm assumes items tend to move **toward the end**. A single left-to-right scan with a map is O(n), and computing the minimal moves (via a longest increasing subsequence, as Vue 3 and Inferno do) costs O(n log n). React chose simplicity, and in practice the DOM moves are rarely the bottleneck.

#### Why keys must be stable and unique

- Missing keys → React uses the **index**, so items match by position, which breaks state on insertion or reordering (see Question 03).
- Duplicate keys → ambiguous matches. React warns, and behavior is undefined (items may be duplicated or dropped).
- Unstable keys (`Math.random()`) → no matches, so everything is deleted and recreated (state loss, expensive DOM work, lost focus).

#### Type changes at the same position

```tsx
{isEditing ? <input value={v} /> : <span>{v}</span>}
```

A different type means a **delete + insert**: React unmounts the `span`'s fiber and DOM node and mounts a new `input`. That is cheap for leaf nodes and expensive for big subtrees. It also **resets state** for components inside.

#### What reconciliation doesn't do

- It doesn't compare subtrees **across parents** (moving a component to another parent always remounts it).
- It doesn't diff component **implementations**: two different component functions that render identical DOM are still different types.
- It doesn't skip rendering children by itself. Bail-outs come from `memo`, identical element references, or lanes and context checks in `beginWork`.

#### Performance implications for lists

| Update pattern | Cost with good keys |
|---|---|
| Append at end | O(new items) inserts |
| Prepend at start | Inserts only (pass 2 keeps others in place, since their old indexes increase) |
| Remove from middle | One deletion |
| Move last → first | n−1 moves (worst case) |
| Sort / shuffle | Many moves, but only moves (no recreation) |
| Change every key | Delete all + create all (very expensive) |

For very large lists, **virtualization** matters more than diff details: fewer fibers and DOM nodes mean less work overall.

### How It Works Behind the Scenes

1. `reconcileChildFibers` dispatches on the type of new children: single element, text, array/iterable, or portal.
2. For arrays, `reconcileChildrenArray` runs the in-order pass, then builds a `Map` of the remaining old fibers (`mapRemainingChildren`) for keyed lookups.
3. `placeChild` compares each reused fiber's old index with `lastPlacedIndex` to decide between keeping it in place and flagging `Placement` (a move).
4. Remaining old fibers are added to the parent's `deletions` list and flagged `ChildDeletion`, then removed in the commit phase.

### Code Example

A simplified implementation of React's keyed array reconciliation, to illustrate the algorithm:

```ts
type OldChild = { key: string; index: number };
type Op =
  | { type: "update"; key: string }
  | { type: "move"; key: string }
  | { type: "insert"; key: string }
  | { type: "delete"; key: string };

export function reconcileKeyedArray(oldKeys: string[], newKeys: string[]): Op[] {
  const ops: Op[] = [];
  let lastPlacedIndex = 0;
  let i = 0;

  // Pass 1: walk both lists while keys match in order
  for (; i < oldKeys.length && i < newKeys.length; i++) {
    if (oldKeys[i] !== newKeys[i]) break;
    ops.push({ type: "update", key: newKeys[i] });
    lastPlacedIndex = i;
  }

  if (i === newKeys.length) {
    // New list finished: delete the remaining old children
    for (let j = i; j < oldKeys.length; j++) ops.push({ type: "delete", key: oldKeys[j] });
    return ops;
  }

  if (i === oldKeys.length) {
    // Old list finished: insert the remaining new children
    for (let j = i; j < newKeys.length; j++) ops.push({ type: "insert", key: newKeys[j] });
    return ops;
  }

  // Pass 2: map the remaining old children by key
  const existing = new Map<string, OldChild>();
  for (let j = i; j < oldKeys.length; j++) existing.set(oldKeys[j], { key: oldKeys[j], index: j });

  for (let j = i; j < newKeys.length; j++) {
    const key = newKeys[j];
    const match = existing.get(key);
    if (!match) {
      ops.push({ type: "insert", key });
      continue;
    }
    existing.delete(key);
    if (match.index < lastPlacedIndex) {
      ops.push({ type: "move", key });          // needs to move right
    } else {
      ops.push({ type: "update", key });        // stays in place
      lastPlacedIndex = match.index;
    }
  }

  existing.forEach((child) => ops.push({ type: "delete", key: child.key }));
  return ops;
}

console.log(reconcileKeyedArray(["A", "B", "C", "D"], ["D", "A", "B", "C"]));
// D update, A move, B move, C move  → 3 moves

console.log(reconcileKeyedArray(["A", "B", "C", "D"], ["B", "C", "D", "A"]));
// B update, C update, D update, A move → 1 move
```

### Code Explanation

- **Pass 1** handles the common "nothing reordered" prefix in O(k).
- **Early exits** handle pure appends and pure truncations without a map.
- **Pass 2** builds a `Map` of the leftover old children (O(n)) and scans the new children once (O(n)).
- **`lastPlacedIndex`** tracks the rightmost old position that has been kept in place so far. Any reused child whose old position is to the **left** of it must move.
- Leftover map entries are **deleted**.
- The two logs show the asymmetry: moving the last item to the front costs three moves, while moving the first item to the end costs one.
- Real React also checks **type equality** for each match (a different type means delete + insert), handles text and Fragment children, and records the results as flags on fibers instead of returning an operation list.

### Visual Diagram

```mermaid
flowchart TD
    Start["reconcileChildrenArray(old fibers, new elements)"] --> P1["Pass 1: compare by index while keys match<br/>update matched fibers"]
    P1 --> E1{"New list exhausted?"}
    E1 -->|"Yes"| Del["Delete remaining old fibers"]
    E1 -->|"No"| E2{"Old list exhausted?"}
    E2 -->|"Yes"| Ins["Insert remaining new elements"]
    E2 -->|"No"| Map["Pass 2: Map remaining old fibers by key"]
    Map --> Loop["For each remaining new element"]
    Loop --> Found{"Key found in map<br/>and same type?"}
    Found -->|"No"| Create["Create fiber, flag Placement"]
    Found -->|"Yes"| Cmp{"oldIndex < lastPlacedIndex?"}
    Cmp -->|"Yes"| Move["Reuse fiber, flag Placement (move)"]
    Cmp -->|"No"| Stay["Reuse fiber in place<br/>lastPlacedIndex = oldIndex"]
    Create --> Loop
    Move --> Loop
    Stay --> Loop
    Loop -->|"done"| Cleanup["Delete unmatched old fibers"]
```

**Explanation:** React first tries the cheap in-order comparison. Only when keys diverge does it build a key map and run the `lastPlacedIndex` scan, which decides for each reused child whether it can stay or must be moved. Everything is linear in the number of children, at the cost of sometimes performing more DOM moves than strictly necessary.

### Real-World Example

A kanban board lets users drag the **bottom card to the top** of a column with 300 cards. With React's heuristic, that operation marks about 299 cards as "moved," causing many DOM insertions. Profiling showed noticeable jank on low-end devices. Fixes included **virtualizing** the column (only about 20 cards are mounted) and **memoizing cards**, so the moves are cheap and the cards don't re-render. With virtualization, the diff cost became negligible.

### Best Practices

- Always use **stable, unique keys** from data.
- Keep the **element type stable** at a position if you want to keep state and DOM.
- **Virtualize** large lists so the reconciled child count stays small.
- Avoid generating keys during render.
- Use `key` changes intentionally to **reset** subtrees.

### Common Mistakes

- Thinking React computes a minimal edit script.
- Using index keys in reorderable lists.
- Changing wrapper element types conditionally (`div` ↔ `section`), which remounts whole subtrees.
- Moving components between different parents and expecting state to survive. Lift the state, or render the component in a stable position.

### Interview Tip

Explain **both heuristics**, the **O(n) argument**, then the **two-pass array algorithm** with `lastPlacedIndex`, and give the **"last to first" vs "first to last"** asymmetry. Comparing with **Vue 3's longest-increasing-subsequence approach** shows a broad and deep understanding of trade-offs.

## Key Takeaways

- Reconciliation is O(n) because it only compares siblings and treats type changes as replacements.
- Arrays use an in-order fast path, then a key map with the `lastPlacedIndex` move heuristic.
- React doesn't minimize DOM moves. Moving items left is more expensive than moving them right.
- Stable, unique keys are essential. Unstable keys force full recreation.
- For big lists, virtualization matters more than diff details.

## References

- [React – Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [React – Rendering Lists: keys](https://react.dev/learn/rendering-lists#keeping-list-items-in-order-with-key)
- [Legacy React Docs – Reconciliation](https://legacy.reactjs.org/docs/reconciliation.html)
- [React source – ReactChildFiber (reconcileChildrenArray)](https://github.com/facebook/react/blob/main/packages/react-reconciler/src/ReactChildFiber.js)
