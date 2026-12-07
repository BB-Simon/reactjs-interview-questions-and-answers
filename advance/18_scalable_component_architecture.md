# Question 18: How Do You Design a Scalable Component Architecture?

**Level:** Advanced

**Category:** Architecture / Design Systems

**Difficulty:** Senior

## Question

How do you design components that scale across a large codebase and many teams? Compare feature-based and type-based folder structures, explain atomic design and its limits, and describe how to layer design-system primitives, domain components and pages.

## Answer

A scalable component architecture separates components into **layers with different responsibilities and rules**:

| Layer | Examples | Knows about | Rules |
|---|---|---|---|
| **Design system primitives** | `Button`, `Input`, `Dialog`, `Stack`, `Text` | Styling tokens, accessibility | No business logic, no data fetching, stable API |
| **Composite/pattern components** | `DataTable`, `Combobox`, `FormField`, `EmptyState` | Primitives | Generic, configurable via props/slots/compound APIs |
| **Domain (feature) components** | `ProductCard`, `CartSummary`, `InvoiceRow` | Domain types, feature hooks | Live inside their feature; may fetch/use state |
| **Pages/routes (composition)** | `ProductPage`, `CheckoutRoute` | Features, layout | Compose features, own route-level data and boundaries |

**Feature-based vs type-based folders:**
- **Type-based** (`components/`, `hooks/`, `utils/`) is fine for small apps, but at scale it scatters related code and creates hidden coupling.
- **Feature-based** (`features/cart/{components,hooks,api}`) keeps related code together, supports ownership and deletion of whole features, and scales better. A shared `ui/` folder (or package) holds the design system.

**Atomic design** (atoms → molecules → organisms → templates → pages) is a useful **vocabulary** for design systems, but strict adherence often leads to debates about classification. Most teams use a simplified version: **primitives / patterns / domain / pages**.

Design principles for scalable components:
1. **Single responsibility** and clear naming.
2. **Composition over configuration** (`children`, slots, compound components instead of 30 boolean props).
3. **Controlled + uncontrolled support** for interactive components.
4. **Accessible by default** (correct roles, keyboard support, focus management).
5. **Typed, minimal, stable public APIs** (and `ref` as a prop in React 19).
6. **Style through tokens**, not hard-coded values.
7. **Document and test** in isolation (Storybook, interaction tests, visual regression).

### Detailed Explanation

#### Feature-based structure

```text
src/
├── shared/ui/            # design system (or packages/ui in a monorepo)
│   ├── button/
│   │   ├── Button.tsx
│   │   ├── Button.stories.tsx
│   │   └── Button.test.tsx
│   └── dialog/
├── shared/patterns/      # DataTable, FormField, EmptyState...
├── features/
│   ├── catalog/components/ProductCard.tsx
│   └── cart/components/CartSummary.tsx
└── app/routes/           # pages
```

**Colocation:** keep tests, stories and styles next to the component.

#### Composition over configuration

```tsx
// ❌ Configuration explosion
<Card title="..." subtitle="..." showAvatar avatarUrl="..." showFooter footerAlign="right" primaryAction={...} secondaryAction={...} />

// ✅ Composition
<Card>
  <Card.Header>
    <Avatar src={url} />
    <Card.Title>Ada Lovelace</Card.Title>
  </Card.Header>
  <Card.Body>...</Card.Body>
  <Card.Footer align="end">
    <Button variant="secondary">Cancel</Button>
    <Button>Save</Button>
  </Card.Footer>
</Card>
```

#### Variants with typed APIs

Use a variant system (for example `class-variance-authority`, Tailwind Variants, or CSS modules + data attributes) to make visual variants explicit and type-safe:

```tsx
type ButtonProps = React.ComponentProps<"button"> & {
  variant?: "primary" | "secondary" | "danger";
  size?: "sm" | "md" | "lg";
};
```

#### Headless components

Separate **behavior** (state, keyboard, ARIA) from **presentation**. Headless libraries (Radix Primitives, React Aria, Headless UI, TanStack Table) provide accessible behavior; your design system adds styling. This is the most scalable way to get accessibility right.

#### Polymorphism and `asChild`

Let primitives render as different elements without wrapper divs:

```tsx
<Button asChild><a href="/pricing">See pricing</a></Button>
```

(`asChild` via a `Slot` component merges props onto the child.)

#### Atomic design mapping

| Atomic level | Practical equivalent |
|---|---|
| Atoms | Primitives (`Button`, `Input`) |
| Molecules | Patterns (`FormField` = label + input + error) |
| Organisms | Domain components (`ProductCard`, `Header`) |
| Templates | Layouts |
| Pages | Routes |

#### Governance

- A **design-system team** (or guild) owns primitives and patterns; feature teams own domain components.
- **Contribution model:** promote a domain component to shared only after it's needed by 2–3 features ("rule of three").
- **Versioning and changelogs** for the design system package; codemods for breaking changes.
- **Lint rules:** ban raw `<button>` in features if the design system has one, ban deep imports.

### How It Works Behind the Scenes

1. Design tokens are usually compiled into CSS variables, so themes switch by changing variables rather than re-rendering components.
2. Headless primitives keep behavior (state, keyboard, ARIA) in Hooks or Context, while the styled layer only renders markup.
3. Composition (`children`, slots, compound components) means parents create the elements, which keeps wrappers simple and limits re-renders.
4. Package boundaries and versioned releases let teams upgrade the design system independently of feature code.

### Code Example

A design-system `Button` primitive and a `FormField` pattern, used by a domain component:

```tsx
// shared/ui/button/Button.tsx — primitive
import type { ComponentProps } from "react";

type Variant = "primary" | "secondary" | "danger";
type Size = "sm" | "md";

export type ButtonProps = ComponentProps<"button"> & {
  variant?: Variant;
  size?: Size;
  loading?: boolean;
};

export function Button({
  variant = "primary",
  size = "md",
  loading = false,
  disabled,
  children,
  className,
  ref,              // React 19: ref is a regular prop for function components
  ...rest
}: ButtonProps) {
  return (
    <button
      ref={ref}
      type="button"
      {...rest}
      className={["btn", `btn--${variant}`, `btn--${size}`, className].filter(Boolean).join(" ")}
      disabled={disabled || loading}
      aria-busy={loading || undefined}
      data-variant={variant}
    >
      {loading ? <span className="btn__spinner" aria-hidden="true" /> : null}
      {children}
    </button>
  );
}
```

```tsx
// shared/patterns/form-field/FormField.tsx — pattern (molecule)
import { cloneElement, useId, type ReactElement } from "react";

type FieldControlProps = {
  id?: string;
  "aria-invalid"?: boolean;
  "aria-describedby"?: string;
};

export function FormField({
  label,
  hint,
  error,
  children,
}: {
  label: string;
  hint?: string;
  error?: string;
  children: ReactElement<FieldControlProps>;
}) {
  const id = useId();
  const hintId = hint ? `${id}-hint` : undefined;
  const errorId = error ? `${id}-error` : undefined;
  const describedBy = [hintId, errorId].filter(Boolean).join(" ") || undefined;

  return (
    <div className="field">
      <label htmlFor={id}>{label}</label>
      {cloneElement(children, { id, "aria-invalid": !!error, "aria-describedby": describedBy })}
      {hint && <p id={hintId} className="field__hint">{hint}</p>}
      {error && <p id={errorId} className="field__error" role="alert">{error}</p>}
    </div>
  );
}
```

```tsx
// features/account/components/ChangeEmailForm.tsx — domain component
import { useActionState } from "react";
import { Button } from "@/shared/ui/button/Button";
import { FormField } from "@/shared/patterns/form-field/FormField";
import { changeEmail } from "../api/account-actions";

export function ChangeEmailForm({ currentEmail }: { currentEmail: string }) {
  const [state, formAction, isPending] = useActionState(changeEmail, { error: undefined as string | undefined });

  return (
    <form action={formAction}>
      <FormField label="New email" hint={`Current: ${currentEmail}`} error={state.error}>
        <input name="email" type="email" required />
      </FormField>
      <Button type="submit" loading={isPending}>Update email</Button>
    </form>
  );
}
```

### Code Explanation

- **`Button`** is a primitive: no business logic, typed variants, native button props via `ComponentProps<"button">`, accessible loading state (`aria-busy`, disabled), and **`ref` as a regular prop** (React 19; `forwardRef` is no longer needed).
- **`FormField`** is a pattern that wires up accessibility (label `htmlFor`, `aria-describedby`, `aria-invalid`, error alert) with `useId` and `cloneElement`. Every form in the app gets correct labelling for free. (`cloneElement` is a legacy-listed API; a context-based or render-prop API is an alternative for more complex cases.)
- **`ChangeEmailForm`** is a domain component: it lives in the `account` feature, uses an Action, and composes shared building blocks. It contains the business-specific parts only.
- `type="button"` is a safe default (it prevents accidental form submits). Because `{...rest}` is spread **after** it, a caller's `type="submit"` overrides the default.

### Visual Diagram

```mermaid
flowchart BT
    Tokens["Design tokens<br/>(color, spacing, typography)"] --> Prim["Primitives<br/>Button, Input, Dialog"]
    Prim --> Pattern["Patterns<br/>FormField, DataTable, EmptyState"]
    Prim --> Domain["Domain components<br/>ChangeEmailForm, ProductCard"]
    Pattern --> Domain
    Domain --> Pages["Pages / routes<br/>compose features, own boundaries"]
    Headless["Headless behavior<br/>(Radix, React Aria)"] --> Prim
```

**Explanation:** each layer builds on the layers below it. Tokens feed primitives, primitives (often built on headless behavior libraries) feed patterns, and both are composed into domain components inside features. Pages compose domain components. Lower layers never depend on higher ones, which keeps the design system reusable and stable.

### Real-World Example

A company with five product teams had five different date pickers, three modal implementations and inconsistent accessibility. Creating a layered design system (tokens → headless-based primitives → patterns) with Storybook, visual regression tests and a "rule of three" contribution process consolidated them. Accessibility audit issues dropped by 70%, and new features were built faster because teams composed existing patterns instead of building from scratch.

### Best Practices

- Layer components: primitives → patterns → domain → pages.
- Organize application code by feature; keep the design system separate.
- Prefer composition (children, slots, compound components) over boolean props.
- Build on headless, accessible behavior libraries.
- Type public APIs strictly and keep them stable.
- Document and test components in isolation.

### Common Mistakes

- Business logic or data fetching inside design-system primitives.
- Prop explosion (`showX`, `hideY`, `isZ`...).
- Premature generalization: making every domain component "reusable."
- Strict atomic-design classification debates that slow teams down.
- Ignoring accessibility in shared components (the bug spreads everywhere).

### Interview Tip

Present the **layer model**, compare **feature vs type folders**, place **atomic design** in context, and show principles (composition, headless, typed APIs, `ref` as a prop). Mention **governance** (rule of three, versioning, lint rules) to show you've scaled component libraries in practice.

## Key Takeaways

- Separate primitives, patterns, domain components and pages with one-way dependencies.
- Feature-based structure scales better than type-based structure.
- Atomic design is useful vocabulary; use a simplified, practical version.
- Favor composition, headless behavior and accessible, typed APIs.
- Govern the design system with ownership, versioning and contribution rules.

## References

- [React – Thinking in React](https://react.dev/learn/thinking-in-react)
- [React – Passing Props to a Component (children)](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)
- [React Blog – React 19: ref as a prop](https://react.dev/blog/2024/12/05/react-19#ref-as-a-prop)
- [Brad Frost – Atomic Design](https://atomicdesign.bradfrost.com/)
- [Radix Primitives](https://www.radix-ui.com/primitives)
- [React Aria](https://react-spectrum.adobe.com/react-aria/)
- [Storybook – Documentation](https://storybook.js.org/docs)
