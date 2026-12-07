# Question 21: How Do You Handle Forms in React?

**Level:** Basic

**Category:** Forms

**Difficulty:** Beginner

## Question

How do you build and handle forms in React, including multiple fields, validation, submission and loading or error states? What do React 19 form Actions add?

## Answer

A typical React form:

1. Stores field values (either **controlled** with state or **uncontrolled** with `FormData`).
2. Handles `onSubmit` on the `<form>` and calls `event.preventDefault()` to stop the page reload.
3. **Validates** the values (on change, on blur or on submit).
4. Sends the data (an API call), tracking **submitting**, **success** and **error** states.
5. Gives accessible feedback: labels, error messages and a disabled button while submitting.

For many fields, a common approach is **one state object** plus **one generic change handler** that uses the input's `name`.

**React 19** adds **form Actions**: you can pass a function to `<form action={fn}>`. React calls it with the `FormData`, tracks pending state (`useFormStatus`, `useActionState`) and resets uncontrolled fields after a successful submission. For larger forms, libraries like **React Hook Form** (often with a **Zod** schema) are common.

### Detailed Explanation

#### One state object for many fields

```tsx
const [values, setValues] = useState({ name: "", email: "", message: "" });

function handleChange(
  event: React.ChangeEvent<HTMLInputElement | HTMLTextAreaElement | HTMLSelectElement>
) {
  const { name, value } = event.target;
  setValues((previous) => ({ ...previous, [name]: value })); // computed property name
}
```

Every input has a `name` that matches a key in the state object. One handler updates the right field.

#### Different input types

| Element | Controlled prop | Read from event |
|---|---|---|
| `<input type="text">`, `<textarea>` | `value` | `event.target.value` |
| `<input type="checkbox">` | `checked` | `event.target.checked` |
| `<input type="radio">` | `checked={value === option}` | `event.target.value` |
| `<select>` | `value` on the `<select>` (not `selected` on options) | `event.target.value` |
| `<input type="file">` | ❌ always uncontrolled | `event.target.files` |

In React, `<textarea>` uses a `value` prop instead of children, and `<select>` uses `value` instead of the `selected` attribute.

#### When to validate

- **On submit:** simplest. Show all errors after the first submit.
- **On blur:** validate a field when the user leaves it. This is a good balance.
- **On change:** live feedback. It can feel aggressive if errors show before the user finishes typing.

Always validate on the **server** as well. Client validation is for user experience, not security.

#### React 19 form Actions (modern approach)

```tsx
import { useActionState } from "react";

type State = { error: string | null; success: boolean };

async function subscribe(previousState: State, formData: FormData): Promise<State> {
  const email = formData.get("email") as string;
  if (!email.includes("@")) return { error: "Invalid email", success: false };
  await fetch("/api/subscribe", { method: "POST", body: formData });
  return { error: null, success: true };
}

export function Newsletter() {
  const [state, formAction, isPending] = useActionState(subscribe, { error: null, success: false });

  return (
    <form action={formAction}>
      <input name="email" type="email" required aria-label="Email" />
      <button disabled={isPending}>{isPending ? "Subscribing..." : "Subscribe"}</button>
      {state.error && <p role="alert">{state.error}</p>}
      {state.success && <p>Thanks for subscribing!</p>}
    </form>
  );
}
```

- `useActionState(action, initialState)` returns `[state, formAction, isPending]`.
- React calls the action with the **previous state** and the **FormData**.
- `isPending` is `true` while the action runs. No manual `isSubmitting` state is needed.
- The return value becomes the new `state`.
- In frameworks with Server Functions, the action can run on the server.

### How It Works Behind the Scenes

1. A `submit` event bubbles to the `<form>`. Without `preventDefault()`, the browser performs a full-page navigation.
2. `new FormData(form)` reads the current values of all named fields directly from the DOM.
3. With React 19 `<form action={fn}>`, React intercepts the submit, builds `FormData`, and calls `fn` inside a **transition** (tracking pending state).
4. After a successful Action, React resets uncontrolled fields. Controlled fields keep their React state.

### Code Example

A complete controlled contact form with validation, submission and status handling:

```tsx
import { useState } from "react";

type FormValues = { name: string; email: string; topic: string; message: string; agree: boolean };
type FormErrors = Partial<Record<keyof FormValues, string>>;
type Status = "idle" | "submitting" | "success" | "error";

const initialValues: FormValues = { name: "", email: "", topic: "support", message: "", agree: false };

function validate(values: FormValues): FormErrors {
  const errors: FormErrors = {};
  if (!values.name.trim()) errors.name = "Name is required.";
  if (!/^\S+@\S+\.\S+$/.test(values.email)) errors.email = "Enter a valid email.";
  if (values.message.trim().length < 10) errors.message = "Message must be at least 10 characters.";
  if (!values.agree) errors.agree = "You must accept the privacy policy.";
  return errors;
}

export function ContactForm() {
  const [values, setValues] = useState(initialValues);
  const [errors, setErrors] = useState<FormErrors>({});
  const [status, setStatus] = useState<Status>("idle");

  function handleChange(
    event: React.ChangeEvent<HTMLInputElement | HTMLTextAreaElement | HTMLSelectElement>
  ) {
    const target = event.target;
    const value =
      target instanceof HTMLInputElement && target.type === "checkbox" ? target.checked : target.value;
    setValues((previous) => ({ ...previous, [target.name]: value }));
  }

  async function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const validationErrors = validate(values);
    setErrors(validationErrors);
    if (Object.keys(validationErrors).length > 0) return;

    setStatus("submitting");
    try {
      const response = await fetch("/api/contact", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(values),
      });
      if (!response.ok) throw new Error(`Request failed: ${response.status}`);
      setStatus("success");
      setValues(initialValues);
    } catch {
      setStatus("error");
    }
  }

  if (status === "success") return <p role="status">Thanks! We will reply soon.</p>;

  return (
    <form onSubmit={handleSubmit} noValidate>
      <label htmlFor="name">Name</label>
      <input id="name" name="name" value={values.name} onChange={handleChange}
        aria-invalid={!!errors.name} aria-describedby="name-error" />
      {errors.name && <p id="name-error" className="error">{errors.name}</p>}

      <label htmlFor="email">Email</label>
      <input id="email" name="email" type="email" value={values.email} onChange={handleChange}
        aria-invalid={!!errors.email} aria-describedby="email-error" />
      {errors.email && <p id="email-error" className="error">{errors.email}</p>}

      <label htmlFor="topic">Topic</label>
      <select id="topic" name="topic" value={values.topic} onChange={handleChange}>
        <option value="support">Support</option>
        <option value="sales">Sales</option>
      </select>

      <label htmlFor="message">Message</label>
      <textarea id="message" name="message" value={values.message} onChange={handleChange}
        aria-invalid={!!errors.message} aria-describedby="message-error" />
      {errors.message && <p id="message-error" className="error">{errors.message}</p>}

      <label>
        <input type="checkbox" name="agree" checked={values.agree} onChange={handleChange} />
        I accept the privacy policy
      </label>
      {errors.agree && <p className="error">{errors.agree}</p>}

      <button type="submit" disabled={status === "submitting"}>
        {status === "submitting" ? "Sending..." : "Send"}
      </button>
      {status === "error" && <p role="alert">Something went wrong. Please try again.</p>}
    </form>
  );
}
```

### Code Explanation

- **`values`** stores every field in one object. **`errors`** stores validation messages. **`status`** is a small state machine (`idle → submitting → success/error`). One status value is better than several booleans like `isLoading` and `isError`, which can end up in contradictory combinations.
- **`handleChange`** is generic: it reads `name` and uses `checked` for checkboxes and `value` for everything else.
- **`validate`** is a pure function, so it is easy to unit test.
- **`handleSubmit`** prevents the page reload, validates, stops if there are errors, sends the request, then updates `status`. On success it resets the form.
- **Accessibility:** every input has a `<label>`. Invalid fields have `aria-invalid` and point to their error message with `aria-describedby`. Errors use `role="alert"`, and the success message uses `role="status"`, so screen readers announce them.
- **The button is disabled while submitting**, which prevents double submission.

### Visual Diagram

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Idle: user types (onChange updates values)
    Idle --> Idle: submit with validation errors
    Idle --> Submitting: submit with valid values
    Submitting --> Success: response ok
    Submitting --> Error: network or server error
    Error --> Submitting: user submits again
    Success --> [*]
```

**Explanation:** the form behaves like a small **state machine**. While idle, typing updates values, and an invalid submit stays idle with errors shown. A valid submit moves to `submitting` (the button is disabled), then to `success` or `error`. From `error`, the user can try again. Modeling status this way prevents impossible states like "loading and error at the same time."

### Real-World Example

Login and sign-up forms, checkout flows, settings pages, multi-step onboarding wizards and admin "create/edit record" forms. Large forms with dozens of fields and complex validation usually use **React Hook Form + Zod**, which share the validation schema between the client and the server.

### Best Practices

- Always use a `<form>` element with `onSubmit` (or `action`), so pressing Enter submits the form.
- Use labels and `aria-*` attributes for accessible errors.
- Prevent double submission (disable the button or rely on `isPending`).
- Model submission status explicitly (`idle`, `submitting`, `success`, `error`).
- Validate on the server too.
- Consider React 19 Actions or React Hook Form for complex forms.

### Common Mistakes

- Forgetting `event.preventDefault()`, so the page reloads.
- Using `onClick` on the submit button instead of `onSubmit` on the form (Enter will not work correctly).
- Using `selected` on `<option>` instead of `value` on `<select>`.
- Showing errors before the user has interacted with a field.
- Trusting client-side validation for security.

### Interview Tip

Show a complete flow: **state → change handling → validation → submission → loading/error/success → accessibility**. Mention that modern React (19) supports `<form action>` with `useActionState` and `useFormStatus`, and that React Hook Form is the common choice for complex forms.

## Key Takeaways

- Handle `onSubmit` on the form and call `preventDefault()` (or use `action`).
- Use a generic change handler with `name` attributes for many fields.
- Model submission as a status state machine.
- Make forms accessible with labels, `aria-invalid` and announced errors.
- React 19 Actions (`useActionState`) simplify pending and error handling.

## References

- [React – `<form>`](https://react.dev/reference/react-dom/components/form)
- [React – `<input>`](https://react.dev/reference/react-dom/components/input)
- [React – `<select>`](https://react.dev/reference/react-dom/components/select)
- [React – `<textarea>`](https://react.dev/reference/react-dom/components/textarea)
- [React – useActionState](https://react.dev/reference/react/useActionState)
- [React – useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)
