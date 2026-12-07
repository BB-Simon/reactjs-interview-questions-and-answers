# Question 16: How Does Event Handling Work in React?

**Level:** Basic

**Category:** Events

**Difficulty:** Beginner

## Question

How do you handle events in React? What are synthetic events, how do you pass arguments to handlers, and how do you prevent default browser behavior?

## Answer

In React you attach event handlers with **camelCase props** that receive a **function**, not a string:

```tsx
<button onClick={handleClick}>Save</button>
```

React passes your handler a **synthetic event** (`SyntheticEvent`), a cross-browser wrapper around the native browser event with the same interface (`target`, `preventDefault()`, `stopPropagation()`, ...). Under the hood, React does **not** attach a listener to every element. It uses **event delegation**: one listener per event type on the **root container**, which dispatches to the right handlers in your component tree.

Key rules:

- Pass a function reference: `onClick={handleClick}`, **not** `onClick={handleClick()}`.
- To pass arguments, wrap the call in an arrow function: `onClick={() => removeItem(item.id)}`.
- To stop default behavior (like form submission reloading the page), call `event.preventDefault()`. Returning `false` does **not** work in React.

### Detailed Explanation

#### HTML vs React

```html
<!-- HTML -->
<button onclick="handleClick()">Click</button>
```

```tsx
// React
<button onClick={handleClick}>Click</button>
```

Differences: camelCase names, a function instead of a string, and no automatic `return false` behavior.

#### Defining handlers

Handlers are usually defined **inside** the component so they can read props and state:

```tsx
function SaveButton({ documentId }: { documentId: string }) {
  function handleClick() {
    console.log("Saving", documentId);
  }
  return <button onClick={handleClick}>Save</button>;
}
```

Naming convention: props are `onSomething` (`onClick`, `onSave`), and handler functions are `handleSomething` (`handleClick`, `handleSave`).

#### Event objects and TypeScript types

```tsx
function Form() {
  function handleChange(event: React.ChangeEvent<HTMLInputElement>) {
    console.log(event.target.value);
  }

  function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault(); // stop the browser from reloading the page
  }

  function handleKeyDown(event: React.KeyboardEvent<HTMLInputElement>) {
    if (event.key === "Escape") event.currentTarget.blur();
  }

  return (
    <form onSubmit={handleSubmit}>
      <input onChange={handleChange} onKeyDown={handleKeyDown} />
    </form>
  );
}
```

Common event types: `React.MouseEvent`, `React.ChangeEvent`, `React.FormEvent`, `React.KeyboardEvent`, `React.FocusEvent`.

#### Propagation (bubbling)

Events bubble up from the target element to its ancestors. This matches the DOM, and it also follows the **React tree**, including through portals.

```tsx
<div onClick={() => console.log("div clicked")}>
  <button
    onClick={(event) => {
      event.stopPropagation(); // the div's handler will NOT run
      console.log("button clicked");
    }}
  >
    Click me
  </button>
</div>
```

- `event.stopPropagation()` stops the event from reaching parent handlers.
- `event.preventDefault()` stops the browser's default action (following a link, submitting a form).
- Use `onClickCapture` (and other `...Capture` props) to handle an event in the **capture** phase, before child handlers run.
- `onScroll` is the exception: it does not bubble in React.

#### How React's event system works (delegation)

Since React 17, React attaches listeners to the **root container** (the element you pass to `createRoot`), not to `document`. When a native event fires:

1. It bubbles up to the root.
2. React finds the Fiber that matches the target DOM node.
3. React builds a list of handlers along the path (capture and bubble).
4. It creates a `SyntheticEvent` and calls the handlers in order.
5. Any state updates from handlers are **batched** into one re-render.

Benefits: fewer listeners, consistent behavior across browsers, and support for multiple React roots or versions on one page.

### How It Works Behind the Scenes

1. React doesn't attach a listener to every element. It uses **event delegation**: listeners for all supported events are attached once to the **root container**.
2. When an event fires, React finds the target's fiber, collects matching handlers along the React tree path, and calls them (capture then bubble).
3. Handlers receive a **SyntheticEvent** wrapper with a consistent cross-browser API and access to `nativeEvent`.
4. State updates inside handlers are batched and get priority based on the event type (discrete events like clicks are urgent).

### Code Example

A list where each item can be removed, with a confirmation step and keyboard support:

```tsx
import { useState } from "react";

type Task = { id: number; title: string };

export function TaskList() {
  const [tasks, setTasks] = useState<Task[]>([
    { id: 1, title: "Write tests" },
    { id: 2, title: "Review pull request" },
  ]);
  const [newTitle, setNewTitle] = useState("");

  function handleRemove(id: number) {
    setTasks((previous) => previous.filter((task) => task.id !== id));
  }

  function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const title = newTitle.trim();
    if (!title) return;
    setTasks((previous) => [...previous, { id: Date.now(), title }]);
    setNewTitle("");
  }

  return (
    <div>
      <form onSubmit={handleSubmit}>
        <input
          value={newTitle}
          onChange={(event) => setNewTitle(event.target.value)}
          aria-label="Task title"
        />
        <button type="submit">Add task</button>
      </form>

      <ul>
        {tasks.map((task) => (
          <li key={task.id}>
            {task.title}{" "}
            <button onClick={() => handleRemove(task.id)} aria-label={`Remove ${task.title}`}>
              Remove
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Code Explanation

- **`onSubmit={handleSubmit}`** on the form handles both clicking "Add task" and pressing Enter in the input. `event.preventDefault()` stops the page reload.
- **`onChange={(event) => setNewTitle(event.target.value)}`** updates state on each keystroke (a controlled input).
- **`onClick={() => handleRemove(task.id)}`** uses an arrow function to pass the task's id. Writing `onClick={handleRemove(task.id)}` would call `handleRemove` **during render** and delete every task immediately.
- **`aria-label`** gives each "Remove" button a unique, accessible name.
- `Date.now()` is fine for a demo id. Real apps get ids from the server or use `crypto.randomUUID()`.

### Visual Diagram

```mermaid
flowchart TD
    U["User clicks Remove button"] --> N["Native click event fires<br/>on the button DOM node"]
    N --> B["Event bubbles up the DOM"]
    B --> R["React root listener<br/>(single delegated listener)"]
    R --> F["React finds matching Fiber<br/>and collects handlers on the path"]
    F --> S["Creates SyntheticEvent<br/>calls onClick handlers"]
    S --> H["handleRemove(id) calls setTasks"]
    H --> Q["Updates batched,<br/>one re-render scheduled"]
```

**Explanation:** React does not attach a listener to every button. A single listener at the root catches the bubbling native event. React maps the DOM target back to its component tree, runs your handler with a synthetic event, and batches any state updates into one render.

### Real-World Example

- **Forms:** `onSubmit` with `preventDefault()`, then validation and an API call.
- **Dropdown menus:** `onKeyDown` to support arrow keys and Escape for accessibility.
- **Cards that are clickable** but contain a "like" button: use `stopPropagation()` on the inner button so liking does not also open the card.
- **Drag and drop:** `onDragStart`, `onDragOver`, `onDrop`.

### Best Practices

- Use semantic elements (`<button>`, `<a>`, `<form>`) so keyboard and screen-reader support works automatically.
- Put side effects (API calls, analytics) in event handlers, not in effects, when they are caused by a user action.
- Name handlers `handleX` and callback props `onX`.
- Use `type="button"` on buttons inside forms that should not submit the form.

### Common Mistakes

- Calling the function instead of passing it: `onClick={doSomething()}`.
- Using `return false` to prevent default behavior.
- Adding `onClick` to a `<div>` instead of using a `<button>`. This breaks keyboard and screen-reader access.
- Overusing `stopPropagation()`, which can break analytics or outside-click detection higher up the tree.
- Adding native listeners with `addEventListener` without removing them in effect cleanup.

### Interview Tip

Mention **synthetic events**, **camelCase function props**, **passing arguments with arrow functions**, **`preventDefault` instead of `return false`**, and **event delegation at the root container (React 17+)**. Explaining how propagation follows the React tree (including portals) is a strong bonus.

## Key Takeaways

- React handlers are camelCase props that receive functions.
- Handlers receive a `SyntheticEvent` with the standard DOM event API.
- Use arrow functions to pass arguments. Never call the handler during render.
- Use `preventDefault()` and `stopPropagation()` explicitly.
- React delegates events to the root container and batches state updates.

## References

- [React – Responding to Events](https://react.dev/learn/responding-to-events)
- [React – Common components: event handler props](https://react.dev/reference/react-dom/components/common#react-event-object)
- [React – createPortal (event propagation)](https://react.dev/reference/react-dom/createPortal)
