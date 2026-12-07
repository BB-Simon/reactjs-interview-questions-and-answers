# Question 11: What Are Props in React?

**Level:** Basic

**Category:** Props and State

**Difficulty:** Beginner

## Question

What are props, how do you pass them, and why are they read-only?

## Answer

**Props** (short for "properties") are the **inputs of a component**. A parent passes them to a child the same way you pass attributes to an HTML element. The child receives them as a single **props object**, the first argument of the component function.

```tsx
<Price amount={19.99} currency="USD" />   // parent passes props

function Price({ amount, currency }: { amount: number; currency: string }) {
  return <span>{amount} {currency}</span>; // child reads props
}
```

Props are **read-only**. A component must never modify its own props. This keeps data flow **one-way and predictable**: the parent owns the data, and the child only displays it or asks the parent to change it through a **callback prop**.

### Detailed Explanation

#### What can be passed as props

Anything that is a JavaScript value:

| Type | Example |
|---|---|
| String | `title="Hello"` |
| Number, boolean | `count={3}` `disabled={true}` (or just `disabled`) |
| Objects and arrays | `user={{ name: "Ada" }}` `items={list}` |
| Functions (callbacks) | `onSave={handleSave}` |
| JSX / elements | `icon={<StarIcon />}` |
| Children | Content between the opening and closing tags, available as `props.children` |
| Components | `as={Link}` (used in polymorphic components) |

#### Destructuring and default values

```tsx
type AlertProps = {
  message: string;
  type?: "info" | "warning" | "error";
  dismissible?: boolean;
};

function Alert({ message, type = "info", dismissible = false }: AlertProps) {
  return (
    <div role="alert" className={`alert alert-${type}`}>
      {message}
      {dismissible && <button aria-label="Dismiss">×</button>}
    </div>
  );
}
```

Defaults in the parameter list are the modern replacement for `defaultProps` (which React 19 removed for function components).

#### Spreading props

You can forward many props at once:

```tsx
type InputProps = React.ComponentProps<"input"> & { label: string };

function TextField({ label, id, ...inputProps }: InputProps) {
  return (
    <>
      <label htmlFor={id}>{label}</label>
      <input id={id} {...inputProps} />
    </>
  );
}
```

`...inputProps` collects every prop except `label` and `id`, and `{...inputProps}` forwards them to the `<input>`. This is useful for wrapper components. Do not overuse it, because it hides which props a component really uses.

#### Why props are immutable

1. **Predictability:** if a child could change its props, the parent's data would change without the parent knowing. Bugs would be very hard to trace.
2. **Rendering model:** React decides what to update by comparing new props with old ones. Mutating props in place breaks that comparison.
3. **Purity:** components should act like pure functions of their inputs.

To change data, the **owner** of the data (the component that holds it in state) updates it, and new props flow down.

#### Props change over time

A component's props can change between renders. That happens when the parent re-renders and passes new values. The child **re-renders** with the new props. Props are not "set once." They are a **snapshot** for each render.

### How It Works Behind the Scenes

1. JSX attributes are collected into a single `props` object when the element is created (`jsx(Type, props)`).
2. `key` (and `ref` for host elements) are handled specially by React and aren't regular props for list identity.
3. When the parent re-renders, it creates new elements with new props objects, and React passes them to the child on its next render.
4. React freezes element props in development to remind you that props are read-only.

### Code Example

A parent that passes data and a callback to a child:

```tsx
import { useState } from "react";

type QuantityPickerProps = {
  value: number;
  min?: number;
  max?: number;
  onChange: (next: number) => void;
};

function QuantityPicker({ value, min = 1, max = 10, onChange }: QuantityPickerProps) {
  return (
    <div className="quantity-picker">
      <button onClick={() => onChange(value - 1)} disabled={value <= min} aria-label="Decrease">
        −
      </button>
      <output aria-live="polite">{value}</output>
      <button onClick={() => onChange(value + 1)} disabled={value >= max} aria-label="Increase">
        +
      </button>
    </div>
  );
}

export function ProductRow() {
  const [quantity, setQuantity] = useState(1);
  const unitPrice = 25;

  return (
    <div>
      <h3>Coffee mug</h3>
      <QuantityPicker value={quantity} max={5} onChange={setQuantity} />
      <p>Subtotal: ${quantity * unitPrice}</p>
    </div>
  );
}
```

### Code Explanation

- `ProductRow` **owns** the `quantity` state.
- It passes `value={quantity}`, `max={5}` and `onChange={setQuantity}` to `QuantityPicker`. `min` is omitted, so the default `1` is used.
- `QuantityPicker` never changes `value` itself. When "+" is clicked, it calls `onChange(value + 1)`. That calls `setQuantity(2)` in the parent.
- React re-renders `ProductRow` with `quantity = 2`, which passes `value={2}` down. The picker shows `2`, and the subtotal shows `$50`.
- The buttons are disabled at the limits, and `aria-label` gives screen-reader users a meaningful name for the "−" and "+" symbols.

This is called a **controlled component** pattern: the parent controls the value, and the child reports changes.

### Visual Diagram

```mermaid
flowchart TD
    P["ProductRow<br/>state: quantity = 1"] -->|"props: value=1, max=5, onChange"| C["QuantityPicker"]
    C -->|"user clicks +<br/>calls onChange(2)"| P
    P -->|"setQuantity(2) triggers re-render"| P2["ProductRow<br/>state: quantity = 2"]
    P2 -->|"props: value=2"| C2["QuantityPicker shows 2"]
```

**Explanation:** props flow **down** from parent to child. The child cannot change them. It calls the `onChange` callback, which runs in the parent and updates the parent's **state**. The parent re-renders and passes **new props** down. This loop is the core of React's one-way data flow.

### Real-World Example

UI libraries are almost entirely props-driven: `<Button variant="primary" size="lg" loading onClick={submit}>`. A product card receives `product`, `onAddToCart` and `isInWishlist` props. The same component works on the home page, in search results and in recommendations, because it depends only on its inputs.

### Best Practices

- Destructure props and set defaults in the function signature.
- Type props with TypeScript to document the component API and catch mistakes.
- Name callback props `onSomething` (`onChange`, `onSelect`) and handler functions `handleSomething`.
- Keep the number of props manageable. Too many props often means the component does too much. Consider composition (`children`).
- Pass the minimal data a component needs.

### Common Mistakes

- Mutating props: `props.user.name = "New"`, or `items.push(...)` on an array prop.
- Copying props into state (`useState(props.value)`) and expecting it to update when the prop changes. The initial value is only used on the first render. This "mirroring" causes stale UI. Use the prop directly, or derive values during render.
- Passing a function call instead of a function: `onClick={handleClick()}` runs immediately during render. Use `onClick={handleClick}`.
- Forgetting that `key` and `ref` (in older React) are special and not available inside the child as normal props. In React 19, `ref` *is* passed as a normal prop to function components.

### Interview Tip

Key phrases interviewers look for: **"inputs to a component," "read-only / immutable," "one-way data flow," "callbacks to communicate upward,"** and **"props are a snapshot per render."** Mention the anti-pattern of copying props into state. It shows practical experience.

## Key Takeaways

- Props are a component's inputs, passed from parent to child.
- They are read-only. Only the data owner changes data, through state.
- Any JavaScript value can be a prop, including functions and JSX.
- Children communicate upward by calling callback props.
- Use destructuring, defaults and TypeScript types for clear component APIs.

## References

- [React – Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [React – Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
- [React – Choosing the State Structure (avoid mirroring props)](https://react.dev/learn/choosing-the-state-structure#don-t-mirror-props-in-state)
