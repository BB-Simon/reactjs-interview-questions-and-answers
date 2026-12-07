# Question 33: How Do You Build Complex Forms in React?

**Level:** Intermediate

**Category:** Forms

**Difficulty:** Intermediate

## Question

For large forms with many fields, dynamic field arrays, schema validation and server errors, how do you choose between controlled and uncontrolled inputs? How do libraries like React Hook Form and React 19 Actions help?

## Answer

In complex forms, the controlled vs uncontrolled choice mostly becomes a **performance and architecture** decision:

- **Fully controlled forms** (every field in `useState`) re-render the form on **every keystroke**. That is fine for small forms, but can lag with dozens of fields, heavy components or derived calculations.
- **Uncontrolled-first forms** let the **DOM hold values** and read them through refs or `FormData`. Only the fields that need it re-render, which keeps typing fast.

Modern approaches:

1. **React Hook Form (RHF):** mostly **uncontrolled** (registers inputs with refs), with **isolated re-renders**, built-in validation, **schema resolvers** (Zod, Yup, Valibot), **field arrays**, and `Controller` for controlled third-party inputs.
2. **React 19 Actions:** `<form action={fn}>` with `useActionState`, `useFormStatus` and `useOptimistic`. They submit `FormData` (on the client or through **Server Functions**), track pending state, return server validation errors and reset uncontrolled fields after success.
3. **Schema-based validation** (for example Zod), **shared between client and server**, so the rules are defined once.

Key design principles: **one source of truth for field values**, **validation as a pure schema**, **separate client UX validation from server validation**, **accessible error messages** and **minimal re-renders**.

### Detailed Explanation

#### When fully controlled is right

- The UI must react to every keystroke (live previews, dependent fields, input masks).
- There are few fields.
- Values drive other complex state.

#### When an uncontrolled-first approach is right

- Large forms (registration, settings, insurance applications).
- Performance-sensitive pages.
- Progressive enhancement (forms that work before JavaScript loads, with Server Actions).

#### React Hook Form essentials

```tsx
const { register, handleSubmit, formState: { errors, isSubmitting }, control, reset, setError } =
  useForm<FormValues>({ resolver: zodResolver(schema), defaultValues });
```

- `register("email")` connects an input (name, ref, onChange, onBlur). There is no React state per keystroke.
- `formState` is a **proxy**: the component re-renders only for the parts of form state you actually read.
- `useFieldArray` adds, removes and reorders dynamic rows with stable ids.
- `Controller` wraps **controlled** components (date pickers, custom selects).
- `useWatch` subscribes to specific fields **without re-rendering the whole form**.
- `setError("root.server", { message })` shows server-side errors.

#### React 19 Actions essentials

```tsx
const [state, formAction, isPending] = useActionState(saveAction, initialState);
<form action={formAction}>...</form>
```

- The action receives `(previousState, formData)` and returns the new state (for example field errors).
- `useFormStatus()` inside the form gives `pending` for submit buttons.
- With frameworks, the action can be a **Server Function** (`"use server"`), which supports progressive enhancement.
- After a successful action, React **resets uncontrolled form fields** automatically.

#### Validation layers

| Layer | Purpose |
|---|---|
| Native HTML (`required`, `type="email"`, `minLength`) | Cheap, accessible baseline |
| Client schema (Zod) | Instant feedback, consistent rules |
| Server validation (same schema plus business rules) | Security and data integrity |

#### Accessibility in complex forms

- A `<label>` for every input, `<fieldset>`/`<legend>` for groups.
- `aria-invalid` and `aria-describedby` linking to error text.
- After a failed submit, **move focus to the first invalid field** (RHF does this with `shouldFocusError`).
- Announce form-level errors with `role="alert"`.

### How It Works Behind the Scenes

1. Controlled inputs store values in React state, so every keystroke re-renders the component that owns the state.
2. React Hook Form registers inputs with refs and stores values in its own store **outside** React. Typing updates the DOM and the store, not React state.
3. Components subscribe to specific fields or form state (`useWatch`, the `formState` proxy), so only those components re-render.
4. On submit, values are collected and validated against the schema before your handler runs.

### Code Example

A dynamic invoice form with React Hook Form, Zod and a field array:

```tsx
import { useFieldArray, useForm, useWatch, type Control } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const lineItemSchema = z.object({
  description: z.string().min(1, "Description is required"),
  quantity: z.number().int().positive("Must be at least 1"),
  unitPrice: z.number().nonnegative("Cannot be negative"),
});

const invoiceSchema = z.object({
  customerEmail: z.string().email("Enter a valid email"),
  items: z.array(lineItemSchema).min(1, "Add at least one item"),
});

type InvoiceForm = z.infer<typeof invoiceSchema>;

function InvoiceTotal({ control }: { control: Control<InvoiceForm> }) {
  // Re-renders ONLY when items change, not on every keystroke elsewhere
  const items = useWatch({ control, name: "items" });
  const total = (items ?? []).reduce((sum, item) => sum + (item.quantity || 0) * (item.unitPrice || 0), 0);
  return <p aria-live="polite">Total: ${total.toFixed(2)}</p>;
}

export function InvoiceEditor() {
  const {
    register,
    control,
    handleSubmit,
    setError,
    formState: { errors, isSubmitting },
  } = useForm<InvoiceForm>({
    resolver: zodResolver(invoiceSchema),
    defaultValues: { customerEmail: "", items: [{ description: "", quantity: 1, unitPrice: 0 }] },
  });

  const { fields, append, remove } = useFieldArray({ control, name: "items" });

  async function onSubmit(values: InvoiceForm) {
    const response = await fetch("/api/invoices", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(values),
    });
    if (!response.ok) {
      setError("root.server", { message: "The server rejected the invoice. Please try again." });
    }
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <label htmlFor="customerEmail">Customer email</label>
      <input
        id="customerEmail"
        type="email"
        {...register("customerEmail")}
        aria-invalid={!!errors.customerEmail}
        aria-describedby="customerEmail-error"
      />
      <p id="customerEmail-error" className="error">{errors.customerEmail?.message}</p>

      <fieldset>
        <legend>Line items</legend>
        {fields.map((field, index) => (
          <div key={field.id} className="line-item">
            <input placeholder="Description" aria-label={`Item ${index + 1} description`}
              {...register(`items.${index}.description`)} />
            <input type="number" aria-label={`Item ${index + 1} quantity`}
              {...register(`items.${index}.quantity`, { valueAsNumber: true })} />
            <input type="number" step="0.01" aria-label={`Item ${index + 1} unit price`}
              {...register(`items.${index}.unitPrice`, { valueAsNumber: true })} />
            <button type="button" onClick={() => remove(index)} disabled={fields.length === 1}>
              Remove
            </button>
            <p className="error">
              {errors.items?.[index]?.description?.message ??
                errors.items?.[index]?.quantity?.message ??
                errors.items?.[index]?.unitPrice?.message}
            </p>
          </div>
        ))}
        <button type="button" onClick={() => append({ description: "", quantity: 1, unitPrice: 0 })}>
          Add item
        </button>
        <p className="error">{errors.items?.root?.message ?? errors.items?.message}</p>
      </fieldset>

      <InvoiceTotal control={control} />

      {errors.root?.server && <p role="alert">{errors.root.server.message}</p>}
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Saving…" : "Save invoice"}
      </button>
    </form>
  );
}
```

### Code Explanation

- **`invoiceSchema`** (Zod) defines all the rules **once**. `z.infer` derives the TypeScript type, and the same schema can validate on the server.
- **`register(...)`** connects inputs **without per-keystroke React state**. Typing doesn't re-render the whole form.
- **`valueAsNumber`** converts number inputs, so the schema receives numbers, not strings.
- **`useFieldArray`** manages dynamic rows. `field.id` is a stable key generated by RHF, **not the index**, so removing a middle row keeps the other rows' values attached correctly.
- **`InvoiceTotal` + `useWatch`** subscribes only to `items`, so only that small component re-renders as prices change.
- **`setError("root.server")`** displays server failures. `isSubmitting` disables the button while saving.
- **Accessibility:** labels and `aria-label`s, a `fieldset`/`legend`, `aria-invalid` and `aria-describedby`, and an alert for server errors. RHF focuses the first invalid field on submit by default.

### Visual Diagram

```mermaid
flowchart TD
    User["User types"] --> DOM["Input DOM value<br/>(uncontrolled, registered)"]
    DOM -->|"onChange / onBlur (configurable)"| RHF["React Hook Form store<br/>(outside React state)"]
    RHF -->|"subscribed fields only"| Watch["useWatch: InvoiceTotal re-renders"]
    Submit["Submit"] --> RHF
    RHF --> Schema["Zod schema validation"]
    Schema -->|"invalid"| Errors["formState.errors<br/>focus first invalid field"]
    Schema -->|"valid"| API["onSubmit: POST /api/invoices"]
    API -->|"server error"| RootErr["setError root.server"]
    API -->|"same schema + business rules"| Server[("Server validation")]
```

**Explanation:** inputs keep their values in the DOM, and React Hook Form tracks them in its own store, so typing doesn't re-render the form. Components subscribe only to the fields they need (`useWatch`). On submit, the schema validates everything. Errors go to `formState`, and valid data goes to the server, which re-validates with the same rules.

### Real-World Example

Insurance quote forms, checkout flows, admin "create product" forms with variants (field arrays), multi-step onboarding wizards and settings pages. Teams typically standardize on **React Hook Form + Zod** for client-heavy SPAs, or **Actions + Server Functions + Zod** in Next.js or React Router framework apps.

### Best Practices

- Define validation **once** as a schema, and reuse it on the server.
- Prefer uncontrolled registration for large forms. Use `Controller` for controlled widgets.
- Use stable ids for dynamic rows (field arrays), not indexes.
- Subscribe narrowly (`useWatch`, reading `formState` fields selectively).
- Show server errors and keep the user's input on failure.
- Make forms accessible and focus the first error after submit.
- Consider React 19 Actions for progressive enhancement and server mutations.

### Common Mistakes

- Putting every field of a 50-field form into one `useState` object updated on each keystroke.
- Using index keys for dynamic rows.
- Validating only on the client.
- Forgetting `valueAsNumber` or other conversions, so the schema receives strings.
- Watching the entire form (`watch()`) at the top level, which re-renders everything.

### Interview Tip

Show that you understand the **performance implications** of controlled forms at scale, how **React Hook Form** avoids them (uncontrolled registration and subscriptions), how **schemas** unify validation, and how **React 19 Actions** fit in. Mentioning accessibility (focus management, `aria-describedby`) sets your answer apart.

## Key Takeaways

- Fully controlled forms re-render on every keystroke, which is fine when small but costly at scale.
- React Hook Form uses uncontrolled inputs plus subscriptions for performance.
- Use schema validation (Zod) shared between client and server.
- React 19 Actions handle pending state, server errors and progressive enhancement.
- Use stable keys for field arrays, and make errors accessible.

## References

- [React – `<form>` and Actions](https://react.dev/reference/react-dom/components/form)
- [React – useActionState](https://react.dev/reference/react/useActionState)
- [React – useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)
- [React Hook Form – Get Started](https://react-hook-form.com/get-started)
- [React Hook Form – useFieldArray](https://react-hook-form.com/docs/usefieldarray)
- [Zod – Documentation](https://zod.dev/)
