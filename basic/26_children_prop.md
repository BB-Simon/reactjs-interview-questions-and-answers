# Question 26: What Is the `children` Prop?

**Level:** Basic

**Category:** Props / Composition

**Difficulty:** Beginner

## Question

What is the `children` prop in React, how do you type it in TypeScript, and what can you pass as children?

## Answer

`children` is a **special prop** that holds whatever you put **between a component's opening and closing tags**:

```tsx
<Card>
  <h2>Title</h2>
  <p>Body text</p>
</Card>
```

Inside `Card`, `props.children` contains those two elements. The component decides **where** to render them:

```tsx
function Card({ children }: { children: React.ReactNode }) {
  return <div className="card">{children}</div>;
}
```

`children` makes **wrapper**, **layout** and **container** components possible. It is the foundation of composition in React. In TypeScript, the usual type is **`React.ReactNode`**, which accepts anything React can render: elements, strings, numbers, arrays, Fragments, `null`, `undefined` and booleans.

### Detailed Explanation

#### `children` is just a prop

These two are equivalent:

```tsx
<Card><p>Hello</p></Card>
<Card children={<p>Hello</p>} />
```

JSX nesting is the readable, preferred form.

#### What `children` can be

| You write | `children` value |
|---|---|
| `<Card>Hello</Card>` | `"Hello"` (string) |
| `<Card>{42}</Card>` | `42` |
| `<Card><p /></Card>` | A single React element |
| `<Card><p /><p /></Card>` | An array of elements |
| `<Card />` | `undefined` |
| `<Card>{isOpen && <p />}</Card>` | `false` or an element |
| `<Card>{(user) => <p>{user.name}</p>}</Card>` | A function (render-prop style, the component must call it) |

Because `children` can be many shapes, **treat it as opaque**: render it, and don't inspect or modify its structure.

#### Typing `children`

```tsx
import type { ReactNode, PropsWithChildren } from "react";

// Option 1: explicit
type PanelProps = { title: string; children: ReactNode };

// Option 2: helper type
type PanelProps2 = PropsWithChildren<{ title: string }>; // children is optional here

// Function-as-children (render prop)
type DataLoaderProps<T> = { data: T; children: (data: T) => ReactNode };
```

- `ReactNode` is the right type for "anything renderable."
- `ReactElement` (or `JSX.Element`) is narrower: only an element, not strings or `null`. Use it only when you really need a single element.

#### Children are created by the parent, not the wrapper

This is a subtle but important point:

```tsx
function App() {
  const [count, setCount] = useState(0);
  return (
    <Wrapper>
      <ExpensiveTree />
    </Wrapper>
  );
}
```

The `<ExpensiveTree />` element is created when **`App`** renders. If `Wrapper` has internal state that changes, `Wrapper` re-renders, but `children` is still the **same element object** from `App`'s last render, so React can skip re-rendering `ExpensiveTree`. This is a cheap, effective performance pattern.

#### Rendering children conditionally or multiple times

A component can render `children` zero, one or many times, and in any position:

```tsx
function Collapsible({ title, children }: { title: string; children: ReactNode }) {
  const [open, setOpen] = useState(false);
  return (
    <section>
      <button aria-expanded={open} onClick={() => setOpen(!open)}>{title}</button>
      {open && <div>{children}</div>}
    </section>
  );
}
```

When `open` is `false`, the children are **not rendered at all**. Their component functions do not run.

#### The legacy `Children` API

React provides `Children.map`, `Children.count`, `Children.toArray` and `cloneElement` to inspect and modify children. The docs list these as **legacy APIs** because they are fragile: they break when children are wrapped in Fragments or other components. Prefer composition, Context, or explicit props (like an `items` array) instead.

### How It Works Behind the Scenes

1. JSX between a component's opening and closing tags is compiled into the `children` prop (a single element, an array, a string or a function).
2. The component decides where to render `props.children`. React treats it like any other returned element.
3. The parent created these elements, so a wrapper's own state changes don't recreate them.
4. `Children` and `cloneElement` APIs can inspect or modify children, but they are legacy APIs. Prefer explicit props or Context.

### Code Example

A layout component with a main `children` area plus named slots:

```tsx
import type { ReactNode } from "react";

type PageLayoutProps = {
  title: string;
  actions?: ReactNode;
  sidebar?: ReactNode;
  children: ReactNode;
};

export function PageLayout({ title, actions, sidebar, children }: PageLayoutProps) {
  return (
    <div className="page">
      <header className="page-header">
        <h1>{title}</h1>
        {actions && <div className="page-actions">{actions}</div>}
      </header>
      <div className="page-body">
        {sidebar && <aside>{sidebar}</aside>}
        <main>{children}</main>
      </div>
    </div>
  );
}
```

```tsx
// Usage
<PageLayout
  title="Invoices"
  actions={<button>New invoice</button>}
  sidebar={<InvoiceFilters />}
>
  <InvoiceTable />
  <Pagination />
</PageLayout>
```

### Code Explanation

- `children` (here `<InvoiceTable />` and `<Pagination />`) goes into `<main>`.
- `actions` and `sidebar` are additional **slots**, also of type `ReactNode`. They are optional, so they are rendered only if provided.
- `PageLayout` controls the **structure and styling**. The page that uses it controls the **content**. The same layout can be reused for invoices, customers and reports.

### Visual Diagram

```mermaid
flowchart TD
    Parent["InvoicesPage renders:<br/>PageLayout with nested content"] -->|"props.title"| Layout["PageLayout"]
    Parent -->|"props.actions"| Layout
    Parent -->|"props.sidebar"| Layout
    Parent -->|"props.children<br/>(InvoiceTable, Pagination)"| Layout
    Layout --> H["header: h1 + actions"]
    Layout --> A["aside: sidebar"]
    Layout --> M["main: children"]
```

**Explanation:** everything nested between `<PageLayout>` and `</PageLayout>` arrives as `props.children`. Other slots arrive as named props. `PageLayout` decides where each one appears. The parent creates all the content elements, so ownership of the data and state stays with the parent.

### Real-World Example

- **Providers:** `<QueryClientProvider client={qc}>{children}</QueryClientProvider>`.
- **Layouts:** `app/layout.tsx` in Next.js receives the page as `children`.
- **UI primitives:** `<Button>Save</Button>`, `<Tooltip content="...">{trigger}</Tooltip>`.
- **Guards:** `<RequireAuth><Dashboard /></RequireAuth>` renders its children only if the user is logged in.

### Best Practices

- Type `children` as `ReactNode` unless you need something more specific.
- Treat `children` as opaque. Render it and don't manipulate it.
- Use named slot props when a component has several content areas.
- Use the "children created by the parent" behavior to avoid unnecessary re-renders.

### Common Mistakes

- Typing `children` as `JSX.Element`, which rejects strings, arrays and `null`.
- Forgetting to render `{children}`, so nested content silently disappears.
- Using `Children.map` and `cloneElement` to inject props. Prefer Context or explicit props.
- Passing a function as children but rendering it with `{children}` instead of calling `{children(data)}`.

### Interview Tip

Explain that `children` is **just a prop** filled by JSX nesting, show how it enables **composition and layouts**, and mention the **`ReactNode`** type. The performance detail (children elements are created by the parent, so a wrapper's state changes don't re-render them) is a strong extra point.

## Key Takeaways

- `children` holds the content nested between a component's tags.
- It enables wrapper, layout and provider components.
- Type it as `ReactNode` in TypeScript.
- Children are created by the parent, which can prevent unnecessary re-renders.
- Prefer composition over the legacy `Children`/`cloneElement` APIs.

## References

- [React – Passing JSX as children](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)
- [React – Children (Legacy API)](https://react.dev/reference/react/Children)
- [React – cloneElement (Legacy API)](https://react.dev/reference/react/cloneElement)
- [React – Using TypeScript: typing children](https://react.dev/learn/typescript#typing-children)
