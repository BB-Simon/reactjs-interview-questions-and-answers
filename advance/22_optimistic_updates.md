# Question 22: How Do You Implement Optimistic Updates Correctly?

**Level:** Advanced

**Category:** Server State / UX

**Difficulty:** Senior

## Question

What are optimistic updates? How do you implement them with TanStack Query (cache-based and UI-based approaches), RTK Query and React 19's `useOptimistic`, and how do you handle rollback, concurrent mutations, race conditions and server reconciliation?

## Answer

An **optimistic update** changes the UI **immediately**, assuming the server request will succeed, then **reconciles** with the server's response: confirming the change on success or **rolling back** on failure. It makes apps feel instant, at the cost of temporarily showing state the server hasn't confirmed.

Approaches:

| Approach | How | Rollback |
|---|---|---|
| **TanStack Query – via the UI** | Render `mutation.variables` while `isPending` (or `useMutationState` elsewhere) | Automatic (variables disappear when the mutation settles) |
| **TanStack Query – via the cache** | `onMutate`: cancel queries, snapshot, `setQueryData`; `onError`: restore snapshot; `onSettled`: invalidate | Manual snapshot restore |
| **RTK Query** | `onQueryStarted`: `updateQueryData` returns a patch; `patchResult.undo()` on failure | `undo()` |
| **React 19 `useOptimistic`** | Optimistic state derived from real state during an Action | Automatic when the Action finishes |

Correctness rules:
1. **Cancel in-flight refetches** for affected queries before writing optimistic data (otherwise an older response may overwrite it).
2. **Snapshot** previous data for rollback.
3. **Always reconcile** with the server: invalidate or replace with the server response on settle.
4. Handle **concurrent mutations** (don't invalidate while other related mutations are still running, or the UI flickers).
5. **Tell the user** when a rollback happens.
6. Use optimistic updates only when **success is highly likely** and the action is **reversible** (likes, toggles, reordering, renaming). Avoid them for payments or irreversible operations.

### Detailed Explanation

#### Approach 1: optimistic UI from mutation variables (simplest)

```tsx
const addTodo = useMutation({
  mutationFn: (text: string) => api.addTodo(text),
  onSettled: () => queryClient.invalidateQueries({ queryKey: ["todos"] }),
});

<ul>
  {todos.map((t) => <li key={t.id}>{t.text}</li>)}
  {addTodo.isPending && <li style={{ opacity: 0.5 }}>{addTodo.variables}</li>}
  {addTodo.isError && <li role="alert">Failed: <button onClick={() => addTodo.mutate(addTodo.variables!)}>Retry</button></li>}
</ul>
```

No cache manipulation, automatic "rollback," easy retry. Works when the optimistic UI lives near the mutation (or use `useMutationState` with a `mutationKey` to read pending variables from other components).

#### Approach 2: cache-based

```ts
useMutation({
  mutationFn: updateTodo,
  onMutate: async (newTodo) => {
    await queryClient.cancelQueries({ queryKey: ["todos"] });          // 1) avoid overwrite by refetch
    const previous = queryClient.getQueryData<Todo[]>(["todos"]);       // 2) snapshot
    queryClient.setQueryData<Todo[]>(["todos"], (old = []) =>          // 3) optimistic write
      old.map((t) => (t.id === newTodo.id ? { ...t, ...newTodo } : t))
    );
    return { previous };                                                // 4) passed to onError/onSettled
  },
  onError: (_err, _vars, ctx) => {
    if (ctx?.previous) queryClient.setQueryData(["todos"], ctx.previous); // rollback
  },
  onSettled: () => queryClient.invalidateQueries({ queryKey: ["todos"] }), // reconcile
});
```

Use this when **many components** read the affected data and should all show the optimistic change.

#### Concurrent mutations and flicker

If the user toggles three items quickly, mutation A's `onSettled` invalidation refetches while B and C are still pending; the refetch returns server state **without** B and C, briefly undoing them. Fix: only invalidate when no other related mutation is running:

```ts
onSettled: () => {
  if (queryClient.isMutating({ mutationKey: ["todos", "toggle"] }) === 1) {
    return queryClient.invalidateQueries({ queryKey: ["todos"] });
  }
}
```

#### Rollback snapshot pitfall

Restoring a full snapshot can **undo other successful changes** made after the snapshot. For lists with concurrent edits, prefer **targeted inverse updates** (revert only the item this mutation changed) or rely on invalidation after error.

#### Temporary IDs for creates

New items need a **temporary id** (for example `crypto.randomUUID()` or `temp-…`) for keys. On success, replace the temp item with the server's item (real id). Avoid letting users perform actions on temp items (or queue them).

#### `useOptimistic` (React 19)

```tsx
const [optimisticLikes, addLike] = useOptimistic(likes, (current, delta: number) => current + delta);
startTransition(async () => {
  addLike(1);
  await likePost(id);   // real state updates (props/revalidation) replace the optimistic value
});
```

Best with Actions and Server Functions, where the real state comes back through props or revalidation.

#### RTK Query

```ts
async onQueryStarted({ id, ...patch }, { dispatch, queryFulfilled }) {
  const patchResult = dispatch(api.util.updateQueryData("getPost", id, (draft) => { Object.assign(draft, patch); }));
  try { await queryFulfilled; } catch { patchResult.undo(); }
}
```

### How It Works Behind the Scenes

1. `useMutation` creates a `MutationObserver`. On `mutate`, the mutation runs `onMutate` before calling `mutationFn`, and stores its return value as context.
2. `setQueryData` writes to the cache entry and notifies its observers immediately, so every subscribed component shows the optimistic value.
3. `cancelQueries` aborts in-flight fetches for those keys (using their `AbortSignal`), so older responses can't overwrite the optimistic write.
4. `useOptimistic` renders optimistic state only while its transition is pending, then falls back to the real state automatically.

### Code Example

A Kanban "move card" mutation with cache-based optimistic updates, targeted rollback, concurrency handling and user feedback:

```tsx
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";

type Card = { id: string; title: string; columnId: string };
const boardKey = (boardId: string) => ["boards", boardId, "cards"] as const;

async function moveCardRequest(input: { cardId: string; toColumnId: string }): Promise<Card> {
  const res = await fetch(`/api/cards/${input.cardId}/move`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ columnId: input.toColumnId }),
  });
  if (!res.ok) throw new Error("Move failed");
  return res.json();
}

export function useMoveCard(boardId: string, notify: (message: string) => void) {
  const queryClient = useQueryClient();
  const key = boardKey(boardId);

  return useMutation({
    mutationKey: ["moveCard", boardId],
    mutationFn: moveCardRequest,

    onMutate: async ({ cardId, toColumnId }) => {
      await queryClient.cancelQueries({ queryKey: key });
      const previousColumnId = queryClient
        .getQueryData<Card[]>(key)
        ?.find((c) => c.id === cardId)?.columnId;

      queryClient.setQueryData<Card[]>(key, (cards = []) =>
        cards.map((c) => (c.id === cardId ? { ...c, columnId: toColumnId } : c))
      );
      return { cardId, previousColumnId };
    },

    onError: (_error, _vars, context) => {
      // Targeted rollback: revert ONLY this card, keep other optimistic moves intact
      if (context?.previousColumnId) {
        queryClient.setQueryData<Card[]>(key, (cards = []) =>
          cards.map((c) => (c.id === context.cardId ? { ...c, columnId: context.previousColumnId! } : c))
        );
      }
      notify("Couldn't move the card. It was returned to its original column.");
    },

    onSuccess: (serverCard) => {
      // Reconcile this card with the server's version (it may include changed fields)
      queryClient.setQueryData<Card[]>(key, (cards = []) =>
        cards.map((c) => (c.id === serverCard.id ? serverCard : c))
      );
    },

    onSettled: () => {
      // Only refetch when this is the last running move, to avoid flicker
      if (queryClient.isMutating({ mutationKey: ["moveCard", boardId] }) === 1) {
        return queryClient.invalidateQueries({ queryKey: key });
      }
    },
  });
}

export function Board({ boardId }: { boardId: string }) {
  const { data: cards = [] } = useQuery({
    queryKey: boardKey(boardId),
    queryFn: () => fetch(`/api/boards/${boardId}/cards`).then((r) => r.json() as Promise<Card[]>),
  });
  const moveCard = useMoveCard(boardId, (message) => alertLive(message));

  return (
    <div className="board">
      {["todo", "doing", "done"].map((columnId) => (
        <section key={columnId} aria-label={columnId}>
          <h2>{columnId}</h2>
          {cards.filter((c) => c.columnId === columnId).map((card) => (
            <article key={card.id}>
              {card.title}
              {columnId !== "done" && (
                <button onClick={() => moveCard.mutate({ cardId: card.id, toColumnId: "done" })}>
                  Mark done
                </button>
              )}
            </article>
          ))}
        </section>
      ))}
    </div>
  );
}

function alertLive(message: string) {
  const region = document.getElementById("live-region");
  if (region) region.textContent = message; // an aria-live="polite" element in the layout
}
```

### Code Explanation

- **`cancelQueries`** stops in-flight board refetches, so an older response can't overwrite the optimistic move.
- **`onMutate`** records only what is needed to revert **this** card (its previous column), then moves it in the cache. Every component reading the board updates instantly.
- **`onError`** performs a **targeted rollback** for the single card, so other cards moved concurrently stay where they are, and informs the user through an **ARIA live region** (not a blocking `alert()`).
- **`onSuccess`** replaces the card with the server's version (it may include fields like `updatedAt` or a position).
- **`onSettled`** invalidates only when this is the **last running move** (`isMutating(...) === 1` because the current mutation is still counted), preventing flicker while several moves are in flight.

### Visual Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant C as Query cache
    participant UI as Board UI
    participant S as Server

    U->>C: moveCard (onMutate)
    C->>C: cancel refetches, record previous column
    C->>UI: card shown in Done instantly
    C->>S: POST /cards/:id/move
    alt success
        S-->>C: updated card
        C->>UI: replace with server card
    else failure
        S-->>C: error
        C->>UI: revert only this card, announce message
    end
    C->>S: last running move settles, invalidate and refetch board
    S-->>C: authoritative board state
```

**Explanation:** the cache is updated before the request completes, so the UI responds instantly. The server's answer either confirms (and refines) the change or triggers a targeted rollback with user feedback. Once no more related mutations are running, a refetch reconciles the whole board with the server's truth.

### Real-World Example

A team chat app shows sent messages instantly with a "sending" indicator, using a temporary id. On success, the temp message is replaced with the server message (real id, timestamp). On failure, it's marked "Not sent – Retry" rather than silently disappearing, because silently removing user content is worse than showing the failure. Reactions (likes) use plain optimistic updates with rollback, because they're trivially reversible.

### Best Practices

- Use optimistic updates for **likely-to-succeed, reversible** actions.
- Start with the **UI-variables approach**; use cache-based updates when many components need the change.
- **Cancel queries** before writing optimistic data.
- Prefer **targeted rollbacks**, and reconcile with the server on settle.
- Handle **concurrent mutations** to avoid flicker.
- Use **temporary ids** for created items and swap them on success.
- Communicate failures clearly and offer retry.

### Common Mistakes

- Not cancelling queries, so stale refetches overwrite the optimistic state.
- Restoring a full snapshot that undoes other users' or other mutations' changes.
- Never reconciling with the server (optimistic state drifts from reality).
- Silent rollbacks with no user feedback.
- Using optimistic updates for payments or irreversible actions.

### Interview Tip

Describe the **four steps** (cancel, snapshot, update, rollback/reconcile), compare **UI-based vs cache-based** approaches, and discuss **concurrency, temporary ids and targeted rollback**. Mentioning **`useOptimistic`** and **RTK Query's `updateQueryData` / `undo()`** shows breadth across tools.

## Key Takeaways

- Optimistic updates show the expected result immediately, then reconcile with the server.
- Cancel related queries, snapshot or record what to revert, update, then roll back or reconcile.
- The UI-variables approach is simplest; cache-based updates reach all consumers.
- Handle concurrent mutations, temporary ids and user feedback.
- React 19's `useOptimistic` gives automatic rollback inside Actions.

## References

- [TanStack Query – Optimistic Updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates)
- [TanStack Query – useMutationState](https://tanstack.com/query/latest/docs/framework/react/reference/useMutationState)
- [React – useOptimistic](https://react.dev/reference/react/useOptimistic)
- [Redux Toolkit – RTK Query Optimistic Updates](https://redux-toolkit.js.org/rtk-query/usage/manual-cache-updates#optimistic-updates)
- [TkDodo – Concurrent Optimistic Updates in React Query](https://tkdodo.eu/blog/concurrent-optimistic-updates-in-react-query)
