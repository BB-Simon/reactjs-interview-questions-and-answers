# Question 22: What Is Component Composition?

**Level:** Basic

**Category:** Components / Design Patterns

**Difficulty:** Beginner

## Question

What is component composition in React? Why does React recommend composition over inheritance, and what composition techniques are commonly used?

## Answer

**Composition** means building complex components by **combining simpler components**, usually by passing components or JSX **into** other components through `children` or other props. Instead of a component knowing every detail of what it renders, it provides a **structure** with "slots" that the parent fills.

```tsx
<Card>
  <Card.Title>Revenue</Card.Title>
  <RevenueChart />
</Card>
```

React recommends **composition over inheritance**. In practice you never need to make one component class extend another to share UI or behavior. Composition (and custom Hooks for logic) is more flexible, easier to understand and avoids deep, fragile inheritance hierarchies.

### Detailed Explanation

#### Composition techniques

**1. Containment with `children`.** A component does not know its content in advance:

```tsx
function Card({ children }: { children: React.ReactNode }) {
  return <div className="card">{children}</div>;
}

<Card>
  <h2>Welcome</h2>
  <p>Any content can go here.</p>
</Card>
```

**2. Multiple slots with named props.** Pass JSX through several props:

```tsx
type LayoutProps = { header: React.ReactNode; sidebar: React.ReactNode; children: React.ReactNode };

function PageLayout({ header, sidebar, children }: LayoutProps) {
  return (
    <div className="layout">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </div>
  );
}

<PageLayout header={<NavBar />} sidebar={<FilterPanel />}>
  <ProductGrid />
</PageLayout>
```

**3. Specialization.** A specific component renders a more generic one with some props fixed:

```tsx
function Dialog({ title, message, children }: { title: string; message: string; children?: React.ReactNode }) {
  return (
    <div role="dialog" aria-labelledby="dialog-title">
      <h2 id="dialog-title">{title}</h2>
      <p>{message}</p>
      {children}
    </div>
  );
}

function DeleteConfirmDialog({ onConfirm }: { onConfirm: () => void }) {
  return (
    <Dialog title="Delete item?" message="This action cannot be undone.">
      <button onClick={onConfirm}>Delete</button>
    </Dialog>
  );
}
```

This is what inheritance is often used for in object-oriented code. In React it is just a component rendering another component.

**4. Composition to avoid prop drilling.** Instead of passing data through layers that don't use it, pass the **already-built element**:

```tsx
// ❌ Layout must accept `user` only to pass it on
<Layout user={user} />

// ✅ Layout just renders what it receives
<Layout header={<UserMenu user={user} />} />
```

**5. Composition for performance.** Content passed as `children` from a parent is created by that **parent**. When a wrapper component's own state changes, React re-renders the wrapper, but the `children` element objects are the **same** as before, so React can skip re-rendering them:

```tsx
function ScrollTracker({ children }: { children: React.ReactNode }) {
  const [scrollY, setScrollY] = useState(0);
  // ... updates scrollY on scroll
  return <div>{children}</div>; // children were created by the parent, so they are not re-rendered on scroll
}
```

#### Why not inheritance?

- **Tight coupling:** subclasses depend on parent implementation details.
- **Fragility:** changing the base class can break many subclasses.
- **Inflexibility:** you cannot "inherit" from two components at once. You *can* compose any number.
- React's own guidance: Meta has thousands of components and found no use cases where inheritance hierarchies were recommended.

To share **non-visual logic**, extract a **custom Hook**. To share **UI**, compose components.

### How It Works Behind the Scenes

1. JSX nested inside a component becomes its `children` prop: a value (element or array) passed like any other prop.
2. The parent **creates** those child elements during its own render. The wrapper only decides where to place them.
3. If the wrapper re-renders because of its own state, the `children` elements it received are the same objects, so React can skip re-rendering them.
4. That's why composition both decouples components and limits unnecessary re-renders.

### Code Example

A reusable `Modal` built entirely with composition:

```tsx
import { type ReactNode } from "react";

type ModalProps = {
  isOpen: boolean;
  onClose: () => void;
  title: ReactNode;
  footer?: ReactNode;
  children: ReactNode;
};

export function Modal({ isOpen, onClose, title, footer, children }: ModalProps) {
  if (!isOpen) return null;

  return (
    <div className="modal-backdrop" onClick={onClose}>
      <div
        className="modal"
        role="dialog"
        aria-modal="true"
        aria-labelledby="modal-title"
        onClick={(event) => event.stopPropagation()}
      >
        <header>
          <h2 id="modal-title">{title}</h2>
          <button onClick={onClose} aria-label="Close">×</button>
        </header>
        <div className="modal-body">{children}</div>
        {footer && <footer>{footer}</footer>}
      </div>
    </div>
  );
}
```

```tsx
// Usage: the same Modal composes very different content
import { useState } from "react";
import { Modal } from "./Modal";

export function InvoicePage() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <button onClick={() => setIsOpen(true)}>Send invoice</button>
      <Modal
        isOpen={isOpen}
        onClose={() => setIsOpen(false)}
        title="Send invoice #1024"
        footer={
          <>
            <button onClick={() => setIsOpen(false)}>Cancel</button>
            <button onClick={() => { /* send */ setIsOpen(false); }}>Send</button>
          </>
        }
      >
        <p>The invoice will be emailed to billing@acme.com.</p>
      </Modal>
    </>
  );
}
```

### Code Explanation

- `Modal` provides **structure and behavior**: a backdrop, close-on-click-outside, a close button and ARIA attributes. It does not know what the content is.
- Three **slots**: `title`, `children` (body) and an optional `footer`. Each accepts any JSX.
- `event.stopPropagation()` on the inner dialog stops clicks inside it from reaching the backdrop's `onClick`, so clicking inside the dialog does not close it.
- `InvoicePage` fills the slots with its own content and buttons. Another page could reuse `Modal` for a login form, an image preview or a confirmation, with no changes to `Modal`.

A production modal would also trap focus, close on Escape and render through a portal (or use the native `<dialog>` element). Those details are covered in later questions.

### Visual Diagram

```mermaid
flowchart TD
    Page["InvoicePage (owner of content and state)"] -->|"title, footer, children (JSX)"| Modal["Modal (structure and behavior)"]
    Modal --> Header["header slot: title + close button"]
    Modal --> Body["body slot: children"]
    Modal --> Footer["footer slot: footer prop"]
    Page -.->|"creates"| Content["p: The invoice will be emailed..."]
    Content -.->|"rendered inside"| Body
```

**Explanation:** the page **creates** the content and passes it into the modal's slots. The modal decides **where** each slot appears and handles shared behavior. Content and container are decoupled: the modal can be reused with any content, and the content does not depend on how the modal is implemented.

### Real-World Example

Layouts (`AppShell` with header, sidebar and main), cards, modals, tabs, dropdown menus, data tables with custom cell renderers and form field wrappers (`<FormField label="Email" error={...}><Input /></FormField>`) are all built with composition. Design systems like Radix UI and shadcn/ui rely heavily on it.

### Best Practices

- Use `children` for the main content and named props for extra slots.
- Pass elements down instead of passing data through many layers.
- Share UI with composition and share logic with custom Hooks. Never use inheritance between components.
- Keep generic components unaware of specific business content.

### Common Mistakes

- Building one huge component with many boolean props (`showHeader`, `showFooter`, `isCompact`, `hasIcon`...) instead of composable slots.
- Creating class hierarchies like `BaseButton → PrimaryButton → IconPrimaryButton`.
- Passing data through components that only forward it (prop drilling) when composition could avoid it.

### Interview Tip

Name the patterns: **containment (`children`)**, **slots (named props)**, **specialization** and **composition to avoid prop drilling**. Mention "composition over inheritance" and that **custom Hooks** replace inheritance for logic reuse. The performance benefit of passing `children` is a strong extra point.

## Key Takeaways

- Composition builds complex UIs by combining components through `children` and props.
- React favors composition over inheritance.
- Slots (named props) allow flexible layouts.
- Passing elements down can avoid prop drilling and unnecessary re-renders.
- Use custom Hooks to share logic and composition to share UI.

## References

- [React – Passing JSX as children](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)
- [React – Passing Data Deeply with Context (try composition first)](https://react.dev/learn/passing-data-deeply-with-context#before-you-use-context)
- [React – Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
