# Question 23: How Do You Make React Components Reusable?

**Level:** Basic

**Category:** Components / Best Practices

**Difficulty:** Beginner

## Question

What makes a React component reusable? How do you design a component API (props) so it can be used in many places without becoming too complex?

## Answer

A reusable component **does one job well**, is **configured through props** instead of hard-coded values, **does not depend on specific business data or global state**, and **exposes a small, predictable API**. You get reusability by:

1. **Separating presentation from data:** the component receives data through props instead of fetching it itself.
2. **Using composition:** `children` and slot props let callers customize content.
3. **Accepting standard HTML props:** forward `className`, `aria-*`, `onClick` and similar props to the underlying element.
4. **Providing sensible defaults** for optional props.
5. **Extracting shared logic into custom Hooks**, so behavior can be reused even when the markup differs.
6. **Typing the API** with TypeScript so usage is clear and safe.

Reusability is a balance. A component that tries to handle every case with dozens of props becomes hard to use and maintain. Follow the rule of three: **extract a reusable component when a pattern appears several times**, not before.

### Detailed Explanation

#### Signs of a non-reusable component

```tsx
// ❌ Hard-coded data, styling and behavior
function UserBadge() {
  const user = useCurrentUser();                   // tied to global state
  return (
    <span style={{ color: "blue" }}>               // fixed style
      {user.firstName} {user.lastName} (Admin)     // fixed format and role
    </span>
  );
}
```

It works in exactly one place.

#### A reusable version

```tsx
type BadgeProps = {
  label: string;
  tone?: "neutral" | "info" | "success" | "danger";
  icon?: React.ReactNode;
} & React.ComponentProps<"span">;

function Badge({ label, tone = "neutral", icon, className = "", ...rest }: BadgeProps) {
  return (
    <span className={`badge badge-${tone} ${className}`} {...rest}>
      {icon}
      {label}
    </span>
  );
}

// Usage in many places
<Badge label="Admin" tone="info" />
<Badge label="Overdue" tone="danger" icon={<AlertIcon />} />
<Badge label={`${user.firstName} ${user.lastName}`} aria-label="Current user" />
```

- Data comes from props.
- Variants are limited by a **union type** (`tone`).
- `...rest` forwards any other `<span>` attributes (like `aria-label`, `data-testid`, `id`).
- `className` is merged, so callers can add layout styles.

#### Variants vs boolean props

```tsx
// ❌ Boolean explosion: what does <Button primary danger small large /> mean?
<Button primary small />

// ✅ Explicit variants
<Button variant="primary" size="sm" />
```

Union types make impossible combinations impossible.

#### Reusing logic separately from UI

Sometimes the **behavior** is the reusable part:

```tsx
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn((value) => !value), []);
  return [on, toggle, setOn] as const;
}

// Different UIs, same logic
const [isMenuOpen, toggleMenu] = useToggle();
const [isDarkMode, toggleDarkMode] = useToggle(true);
```

#### Levels of reuse

| Level | Example | Where it lives |
|---|---|---|
| Design system primitives | `Button`, `Input`, `Modal` | `components/ui/` or a shared package |
| Shared feature components | `UserAvatar`, `PriceTag` | `components/` or `features/shared/` |
| Feature-specific | `CheckoutSummary` | Inside the feature folder, not reused elsewhere |

Not every component should be reusable. Feature-specific components can (and should) know about business logic.

### How It Works Behind the Scenes

1. A reusable component is a function of its props. Every usage is a separate fiber with its own state.
2. Spreading `...rest` props forwards native attributes (`aria-*`, `onClick`) to the underlying DOM element.
3. `children` and slot props let callers inject content without the component knowing about it.
4. Typed props (TypeScript) turn the component's contract into compile-time checks for every caller.

### Code Example

A reusable, accessible `Button` with variants, loading state and HTML prop forwarding:

```tsx
import { type ComponentProps, type ReactNode } from "react";

type ButtonProps = {
  variant?: "primary" | "secondary" | "danger";
  size?: "sm" | "md" | "lg";
  isLoading?: boolean;
  leftIcon?: ReactNode;
} & ComponentProps<"button">;

export function Button({
  variant = "primary",
  size = "md",
  isLoading = false,
  leftIcon,
  disabled,
  children,
  className = "",
  type = "button",
  ...rest
}: ButtonProps) {
  return (
    <button
      type={type}
      className={`btn btn-${variant} btn-${size} ${className}`.trim()}
      disabled={disabled || isLoading}
      aria-busy={isLoading || undefined}
      {...rest}
    >
      {isLoading ? <span className="spinner" aria-hidden="true" /> : leftIcon}
      <span>{children}</span>
    </button>
  );
}
```

```tsx
// Usage
<Button onClick={save}>Save</Button>
<Button variant="danger" size="sm" onClick={remove}>Delete</Button>
<Button type="submit" isLoading={isSubmitting}>Create account</Button>
<Button variant="secondary" leftIcon={<DownloadIcon />} data-testid="export">Export CSV</Button>
```

### Code Explanation

- **`ComponentProps<"button">`** includes every native button prop (`onClick`, `form`, `aria-*` and so on), so the component works anywhere a `<button>` would.
- **Defaults** (`variant = "primary"`, `type = "button"`) make the simplest usage short. Defaulting `type` to `"button"` prevents accidental form submits. Native buttons default to `"submit"` inside forms.
- **`isLoading`** disables the button, shows a spinner and sets `aria-busy` for assistive technology.
- **`...rest`** forwards anything else, such as `data-testid` and `aria-label`.
- **`className` merging** lets callers add margins or layout without overriding the variant styles.
- In React 19, `ref` is a regular prop for function components, so `ComponentProps<"button">` also lets callers pass a `ref`, which reaches the `<button>` through `...rest`. In React 18 you would wrap the component in `forwardRef`.

### Visual Diagram

```mermaid
flowchart TD
    subgraph Reusable["Reusable Button"]
        API["Props API<br/>variant, size, isLoading, leftIcon,<br/>+ all native button props"] --> Impl["Implementation<br/>(styles, a11y, loading logic)"]
    end
    Checkout["CheckoutForm"] -->|"type=submit, isLoading"| API
    Toolbar["Toolbar"] -->|"variant=secondary, leftIcon"| API
    Dialog["ConfirmDialog"] -->|"variant=danger, onClick"| API
```

**Explanation:** many features use the same component through its **props API**. The implementation (styles, accessibility, loading behavior) is written once. Callers customize it only through props, so improvements, such as better focus styles, reach every usage automatically.

### Real-World Example

Companies build **design systems** (for example Shopify Polaris, Atlassian Design System and GitHub Primer) out of reusable components. Product teams then build features faster and more consistently, and accessibility fixes in one component improve the whole product.

### Best Practices

- Keep reusable components **presentational**. Let callers provide data and callbacks.
- Use **union types** for variants instead of many booleans.
- Forward native props and merge `className`.
- Provide good **defaults**.
- Document components (for example with Storybook) and test them.
- Avoid premature abstraction. Extract after you see real repetition.

### Common Mistakes

- Over-generalizing: one `<Table>` with 40 props that tries to cover every possible case.
- Fetching data or reading global stores inside "reusable" UI components.
- Hard-coding text, colors or sizes that callers need to change.
- Swallowing native props, for example not allowing `aria-label` or `type`.

### Interview Tip

Talk about **API design**: clear props, variants as unions, defaults, native prop forwarding, composition through `children`, and separating logic into Hooks. Also mention the **trade-off**: too much flexibility makes components hard to use, so abstract only when there is a real need.

## Key Takeaways

- Reusable components are configured through props and composition, not hard-coded values.
- Keep them presentational and independent of business data and global state.
- Use union types, defaults and native prop forwarding for a clean API.
- Extract reusable logic into custom Hooks.
- Avoid premature or excessive abstraction.

## References

- [React – Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [React – Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [React – Using TypeScript](https://react.dev/learn/typescript)
- [React – Thinking in React](https://react.dev/learn/thinking-in-react)
