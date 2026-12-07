# Question 20: What Are Controlled and Uncontrolled Components?

**Level:** Basic

**Category:** Forms

**Difficulty:** Beginner

## Question

What is the difference between controlled and uncontrolled components in React? When would you use each?

## Answer

The difference is **who owns the input's current value**:

- **Controlled component:** React state is the **single source of truth**. The input's `value` comes from state, and every change goes through an `onChange` handler that updates that state.

  ```tsx
  <input value={name} onChange={(e) => setName(e.target.value)} />
  ```

- **Uncontrolled component:** the **DOM** keeps the value. You set only an initial value with `defaultValue` (or `defaultChecked`), and you read the value when needed, through a **ref** or from the **form data** on submit.

  ```tsx
  <input name="email" defaultValue="" ref={emailRef} />
  ```

Use **controlled** inputs when the UI must react to every change: live validation, conditional fields, formatting, or disabling a button until the form is valid. Use **uncontrolled** inputs for simple forms where you only need the values on submit, for file inputs (which are always uncontrolled), when integrating non-React code, or when using `<form action>` with `FormData` in React 19.

### Detailed Explanation

#### Controlled: how it works

1. The `value` prop is set from state.
2. The user types a character. The browser fires an `input` event, which React exposes as `onChange`.
3. Your handler calls `setName(event.target.value)`.
4. React re-renders, and the input shows the new `value`.

If you **don't** update state in `onChange`, the input appears frozen, because React keeps resetting it to the state value. That is what "controlled" means.

Benefits:
- Instant validation and feedback.
- Transforming input (uppercase, masking phone numbers).
- Enabling or disabling buttons based on values.
- Easy to reset or prefill programmatically.

Costs:
- A re-render on every keystroke (usually fine; can matter for huge forms).
- More code (state and a handler for each field).

#### Uncontrolled: how it works

The DOM owns the value, just like plain HTML. React only sets the initial value.

```tsx
function NewsletterForm() {
  function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const formData = new FormData(event.currentTarget);
    const email = formData.get("email") as string;
    console.log("Subscribe", email);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="email" type="email" defaultValue="" required />
      <button type="submit">Subscribe</button>
    </form>
  );
}
```

Benefits:
- Less code and no re-render per keystroke.
- Works with native browser validation (`required`, `type="email"`).
- Natural fit for React 19 **form Actions** (`<form action={fn}>`), which receive `FormData`.

Costs:
- Harder to react to changes as they happen.
- The value is not in React state, so it is harder to drive other UI from it.

#### Comparison

| | Controlled | Uncontrolled |
|---|---|---|
| Source of truth | React state | DOM |
| Prop for value | `value` / `checked` | `defaultValue` / `defaultChecked` |
| Reading the value | Directly from state | Ref, `FormData` or `event.target` |
| Re-render per change | Yes | No |
| Live validation / formatting | Easy | Harder |
| File inputs | Not possible | ✅ Always uncontrolled |

#### Important warning: switching modes

React warns: *"A component is changing an uncontrolled input to be controlled."* This happens when `value` starts as `undefined` and later becomes a string:

```tsx
const [name, setName] = useState<string>(); // undefined at first ❌
<input value={name} onChange={...} />

const [name, setName] = useState("");       // ✅ always a string
```

Also, providing `value` **without** `onChange` creates a read-only input (React warns unless you add `readOnly`).

#### The same idea applies to your own components

A custom component can be "controlled" (the parent passes `value` and `onChange`) or "uncontrolled" (it manages its own state, optionally with a `defaultValue`). Good component libraries often support **both**, like native inputs do.

### How It Works Behind the Scenes

1. **Controlled:** React sets the DOM `value` from state on every render. Typing fires `onChange`, you update state, React re-renders, and the DOM value is set to the new state.
2. If state isn't updated, React restores the DOM value after the event, so the input appears "locked."
3. **Uncontrolled:** React sets `defaultValue` only on mount. The browser keeps the current value in the DOM, and you read it with a ref or `FormData`.
4. React 19 form Actions reset uncontrolled fields automatically after a successful submission.

### Code Example

Controlled sign-up form with live validation:

```tsx
import { useState } from "react";

export function SignupForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const isEmailValid = /^\S+@\S+\.\S+$/.test(email);
  const isPasswordValid = password.length >= 8;
  const canSubmit = isEmailValid && isPasswordValid;

  function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();
    if (!canSubmit) return;
    console.log("Creating account for", email);
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <label htmlFor="email">Email</label>
      <input
        id="email"
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value.trim())}
        aria-invalid={email !== "" && !isEmailValid}
        aria-describedby="email-error"
      />
      {email !== "" && !isEmailValid && (
        <p id="email-error" role="alert">Please enter a valid email.</p>
      )}

      <label htmlFor="password">Password</label>
      <input
        id="password"
        type="password"
        value={password}
        onChange={(event) => setPassword(event.target.value)}
      />
      <p>{password.length}/8 characters minimum</p>

      <button type="submit" disabled={!canSubmit}>
        Create account
      </button>
    </form>
  );
}
```

Uncontrolled version using a ref (for comparison):

```tsx
import { useRef } from "react";

export function SearchBox({ onSearch }: { onSearch: (query: string) => void }) {
  const inputRef = useRef<HTMLInputElement>(null);

  function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();
    onSearch(inputRef.current?.value ?? "");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={inputRef} defaultValue="" aria-label="Search" />
      <button type="submit">Search</button>
    </form>
  );
}
```

### Code Explanation

- **Controlled form:** each input's `value` is tied to state, so the component always knows the current values. `isEmailValid`, `isPasswordValid` and `canSubmit` are **derived** on each render. The submit button is disabled until both fields are valid. `.trim()` in `onChange` shows how controlled inputs can **transform** input. The error message appears only after the user has typed something.
- **Uncontrolled search box:** the DOM holds the text. `defaultValue` sets the starting value. On submit, the ref reads the current DOM value. There are no re-renders while typing.

### Visual Diagram

```mermaid
flowchart LR
    subgraph Controlled
        S1["React state: email"] -->|"value prop"| I1["input element"]
        I1 -->|"onChange event"| H1["setEmail(newValue)"]
        H1 --> S1
    end
    subgraph Uncontrolled
        I2["input element<br/>(DOM holds value)"] -->|"read on submit<br/>ref or FormData"| H2["submit handler"]
        D2["defaultValue"] -->|"initial value only"| I2
    end
```

**Explanation:** in a controlled component, data goes in a loop: state → input → change event → state. React is the single source of truth. In an uncontrolled component, the DOM keeps the value. React provides only the starting value and reads the result when needed.

### Real-World Example

- **Controlled:** a checkout form that formats the credit-card number as you type, a search field with live suggestions, a settings page where "Save" is enabled only after changes.
- **Uncontrolled:** a simple contact form, a file upload input, a form using React Hook Form (which is mostly uncontrolled for performance), or a React 19 `<form action={submitAction}>`.

### Best Practices

- Default to controlled inputs when the UI depends on the value. Use uncontrolled inputs for simple submit-only forms.
- Initialize controlled values with an empty string, never `undefined`.
- Always pair `value` with `onChange` (or use `readOnly`).
- Use `<label htmlFor>` and `aria-*` attributes for accessible forms.
- For large or complex forms, consider React Hook Form or Actions instead of a `useState` per field.

### Common Mistakes

- Switching between controlled and uncontrolled (`value={undefined}` then a string).
- Using `value` without `onChange`, which makes the input read-only.
- Trying to control `<input type="file">`. Its value cannot be set by code for security reasons.
- Setting both `value` and `defaultValue` on the same input.

### Interview Tip

Explain the **source of truth** (React state vs DOM), list **use cases for each**, and mention the **controlled-to-uncontrolled warning**. A modern bonus: React 19 Actions and libraries like React Hook Form make **uncontrolled** forms popular again for performance and simplicity.

## Key Takeaways

- Controlled: React state owns the value (`value` + `onChange`).
- Uncontrolled: the DOM owns the value (`defaultValue` + ref or `FormData`).
- Controlled inputs make live validation and formatting easy. Uncontrolled inputs are simpler and cheaper.
- File inputs are always uncontrolled.
- Never switch an input between controlled and uncontrolled.

## References

- [React – `<input>` (controlled inputs)](https://react.dev/reference/react-dom/components/input)
- [React – Reacting to Input with State](https://react.dev/learn/reacting-to-input-with-state)
- [React – Sharing State Between Components (controlled and uncontrolled components)](https://react.dev/learn/sharing-state-between-components#controlled-and-uncontrolled-components)
- [React – `<form>`](https://react.dev/reference/react-dom/components/form)
