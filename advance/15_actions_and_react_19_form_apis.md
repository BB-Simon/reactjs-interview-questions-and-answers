# Question 15: What Are Actions in React 19, and How Do `useActionState`, `useFormStatus` and `useOptimistic` Work Together?

**Level:** Advanced

**Category:** React 19 / Mutations

**Difficulty:** Senior

## Question

React 19 introduced "Actions." What is an Action, how do `<form action>`, `useActionState`, `useFormStatus` and `useOptimistic` work, how do they relate to transitions and Server Functions, and what are the edge cases (ordering, errors, resetting forms, progressive enhancement)?

## Answer

An **Action** is a function (usually async) that **performs a mutation and is run inside a transition**. React manages its **pending state**, **errors**, **optimistic updates** and **form resets** for you.

The pieces:

| API | Purpose |
|---|---|
| `startTransition(async () => ...)` | Run any async function as an Action. `isPending` from `useTransition` stays `true` until it finishes |
| `<form action={fn}>` | Submitting the form calls `fn(formData)` as an Action. After success, **uncontrolled fields are reset** |
| `<button formAction={fn}>` | Per-button action within a form |
| `useActionState(action, initialState, permalink?)` | Wraps an action to **track its returned state** (for example validation errors) and `isPending`. Calls are **queued sequentially** |
| `useFormStatus()` | Read `pending`, `data`, `method`, `action` of the **parent `<form>`** from a child component (like a submit button) |
| `useOptimistic(state, updateFn)` | Show a temporary optimistic state **while an Action is pending**. It automatically reverts to the real state when the Action finishes |
| `requestFormReset(form)` | Manually reset a form within a transition |

With **Server Functions** (`"use server"`) in RSC frameworks, `<form action={serverFn}>` works **before JavaScript loads** (progressive enhancement), and `useActionState`'s `permalink` lets the response render on the right page without JS.

Errors thrown inside Actions propagate to the nearest **error boundary**. For expected validation errors, **return** them as state from `useActionState` instead of throwing.

### Detailed Explanation

#### Before React 19

```tsx
const [isPending, setIsPending] = useState(false);
const [error, setError] = useState<string | null>(null);
async function handleSubmit(e: FormEvent) {
  e.preventDefault();
  setIsPending(true);
  try { await save(new FormData(e.currentTarget)); } catch (err) { setError(String(err)); }
  finally { setIsPending(false); }
}
```

Manual pending flags, error handling, race conditions and form resets.

#### With Actions

```tsx
const [state, formAction, isPending] = useActionState(saveAction, { error: null });
return <form action={formAction}>...</form>;
```

#### `useActionState` signature

```ts
const [state, dispatchAction, isPending] = useActionState(
  async (previousState: State, payload: FormData) => newState,
  initialState,
  permalink? // optional URL for progressive enhancement with Server Functions
);
```

- The action receives the **previous state** first, then the form data (or whatever you dispatch).
- Calls are **queued**: if the user submits twice, the second call receives the state returned by the first. This prevents out-of-order results.
- You can call `dispatchAction` manually, but it must run inside a transition (`startTransition(() => dispatchAction(payload))`) if not used as a form action.

#### `useFormStatus`

Must be called from a component **rendered inside** the `<form>`. It doesn't read the status of a form in the same component.

```tsx
function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Saving…" : "Save"}</button>;
}
```

This is ideal for design-system buttons that don't need props wired through.

#### `useOptimistic`

```tsx
const [optimisticTodos, addOptimisticTodo] = useOptimistic(
  todos,                                   // real state (for example from props or server)
  (current, newTodo: Todo) => [...current, { ...newTodo, pending: true }]
);
```

- Call `addOptimisticTodo(...)` **inside an Action / transition**.
- While the Action is pending, `optimisticTodos` includes the optimistic item.
- When the Action finishes and `todos` updates (or doesn't, on failure), React **re-renders from the real state**. Optimistic values are discarded automatically, so failures roll back without extra code.

#### Form reset semantics

- After a **successful** `<form action>` submission, React resets **uncontrolled** fields (like `form.reset()`).
- **Controlled** fields keep their React state, so manage them yourself.
- To keep user input after a validation error, return the submitted values in the state and use them as `defaultValue`, or use controlled fields.

#### Progressive enhancement (RSC frameworks)

```tsx
// Works without JS: the browser performs a normal POST to the server function endpoint
<form action={createPostServerFunction}>...</form>
```

After JavaScript loads, React intercepts the submit and runs the Action without a full page reload.

#### Errors

- **Thrown** errors → nearest error boundary (use for unexpected failures).
- **Expected** errors (validation, conflicts) → **return** them in the state.
- Never trust client validation alone; Server Functions must validate and authorize.

### How It Works Behind the Scenes

1. When a form with `action={fn}` is submitted, React prevents the default submission, builds `FormData` and calls `fn` inside `startTransition`.
2. `useFormStatus` reads the pending state that React tracks for that `<form>` element's current submission.
3. `useActionState` keeps a queue of dispatched payloads and runs them sequentially, passing each result as the previous state to the next call.
4. `useOptimistic` layers optimistic updates on top of the base state while the surrounding transition is pending. When it completes, React renders with the base state only.

### Code Example

A comments section with server validation, a reusable submit button and an optimistic list:

```tsx
"use client";
import { useActionState, useOptimistic, useRef } from "react";
import { useFormStatus } from "react-dom";
import { addComment } from "./actions"; // Server Function (or any async client function)

type Comment = { id: string; text: string; pending?: boolean };
type FormState = { error: string | null; text: string };

function SubmitButton() {
  const { pending } = useFormStatus(); // status of the parent <form>
  return (
    <button type="submit" disabled={pending}>
      {pending ? "Posting…" : "Post comment"}
    </button>
  );
}

export function Comments({ postId, comments }: { postId: string; comments: Comment[] }) {
  const formRef = useRef<HTMLFormElement>(null);

  const [optimisticComments, addOptimisticComment] = useOptimistic(
    comments,
    (current: Comment[], text: string) => [...current, { id: `temp-${current.length}`, text, pending: true }]
  );

  const [state, formAction] = useActionState<FormState, FormData>(
    async (_previous, formData) => {
      const text = String(formData.get("text") ?? "").trim();
      if (text.length < 3) {
        return { error: "Comments must be at least 3 characters.", text }; // keep input
      }
      addOptimisticComment(text);                 // instant feedback while pending
      const result = await addComment(postId, text);
      if (!result.ok) return { error: result.message, text };
      return { error: null, text: "" };           // success: form fields reset
    },
    { error: null, text: "" }
  );

  return (
    <section>
      <ul>
        {optimisticComments.map((comment) => (
          <li key={comment.id} style={{ opacity: comment.pending ? 0.5 : 1 }}>
            {comment.text} {comment.pending && <small>(sending…)</small>}
          </li>
        ))}
      </ul>

      <form ref={formRef} action={formAction}>
        <label htmlFor="comment-text">Your comment</label>
        <textarea
          id="comment-text"
          name="text"
          defaultValue={state.text}
          key={state.text} // re-apply defaultValue when the returned text changes
          aria-invalid={!!state.error}
          aria-describedby="comment-error"
        />
        <p id="comment-error" role="alert">{state.error}</p>
        <SubmitButton />
      </form>
    </section>
  );
}
```

```ts
// actions.ts
"use server";
import { revalidatePath } from "next/cache";
import { getSession } from "@/lib/auth";
import { db } from "@/lib/db";

export async function addComment(postId: string, text: string) {
  const session = await getSession();
  if (!session) return { ok: false as const, message: "Please sign in to comment." };
  if (text.length < 3 || text.length > 2000) return { ok: false as const, message: "Invalid comment length." };
  await db.comment.create({ data: { postId, text, authorId: session.userId } });
  revalidatePath(`/posts/${postId}`); // fresh comments flow back as props
  return { ok: true as const };
}
```

### Code Explanation

- **`useActionState`** wraps the submit logic. It returns validation errors **as state** (not thrown), keeping the typed text in `state.text` so it's restored with `defaultValue`.
- **`addOptimisticComment(text)`** is called inside the action (which runs in a transition), so the comment appears instantly at 50% opacity.
- **On success**, the server function revalidates the page, the `comments` prop updates with the real comment, and React discards the optimistic one. **On failure**, the action returns an error and the optimistic comment **disappears automatically** (rollback for free).
- **`SubmitButton`** uses **`useFormStatus`** to read the parent form's pending state, so no props are needed.
- The **server function** re-validates the text and checks the session. Client checks are only UX.
- `key={state.text}` re-mounts the textarea when the returned text changes, so `defaultValue` applies (uncontrolled fields only read `defaultValue` on mount).

### Visual Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant F as form action (useActionState)
    participant O as useOptimistic
    participant S as Server Function
    participant UI as Screen

    U->>F: submit form (FormData)
    F->>F: runs inside a transition, pending = true
    F->>O: addOptimisticComment(text)
    O->>UI: show comment at 50% opacity
    F->>S: addComment(postId, text)
    alt success
        S->>S: validate, authorize, write, revalidate
        S-->>F: ok
        F->>UI: new props with real comment, optimistic one dropped, form reset
    else failure
        S-->>F: error message
        F->>UI: optimistic comment reverts, error shown, input kept
    end
```

**Explanation:** submitting runs the action in a transition. The optimistic update shows immediately. The server function validates and writes. On success, real data replaces optimistic data and uncontrolled fields reset. On failure, the optimistic state disappears automatically and the returned error is shown with the user's input preserved.

### Real-World Example

A project management app replaced dozens of hand-written `isSubmitting`/`error` state pairs with `useActionState` and a shared `SubmitButton` using `useFormStatus`. Task creation uses `useOptimistic` so tasks appear instantly, even on slow connections. Because the forms use Server Functions, they work before hydration completes, which mattered for users on slow mobile networks.

### Best Practices

- Use **`useActionState`** for mutations with results (errors, messages).
- Use **`useFormStatus`** in reusable submit buttons.
- Use **`useOptimistic`** for instant feedback where failures are rare and rollback is acceptable.
- **Return** expected errors; **throw** unexpected ones (to error boundaries).
- Validate and authorize in Server Functions.
- Preserve user input on errors.

### Common Mistakes

- Calling `useFormStatus` in the same component that renders the `<form>` (it reads the parent form only).
- Calling `dispatchAction` outside a transition when not used as a form action.
- Throwing validation errors, which triggers error boundaries instead of inline messages.
- Expecting controlled inputs to reset automatically.
- Calling the optimistic setter outside an Action (React warns, and it reverts immediately).

### Interview Tip

Define an **Action** (an async function in a transition), then show how **`useActionState`** (state + queueing), **`useFormStatus`** (parent form status) and **`useOptimistic`** (temporary state with automatic rollback) combine. Mention **progressive enhancement with Server Functions** and the **return vs throw** rule for errors.

## Key Takeaways

- Actions are async functions run in transitions, with managed pending and error state.
- `<form action>` passes `FormData` to the action and resets uncontrolled fields on success.
- `useActionState` tracks returned state and queues calls in order.
- `useFormStatus` reads the parent form's status. `useOptimistic` gives instant, auto-reverting feedback.
- Server Functions enable progressive enhancement but must validate and authorize.

## References

- [React Blog – React 19: Actions](https://react.dev/blog/2024/12/05/react-19#actions)
- [React – useActionState](https://react.dev/reference/react/useActionState)
- [React – useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)
- [React – useOptimistic](https://react.dev/reference/react/useOptimistic)
- [React – `<form>`](https://react.dev/reference/react-dom/components/form)
- [React – Server Functions](https://react.dev/reference/rsc/server-functions)
