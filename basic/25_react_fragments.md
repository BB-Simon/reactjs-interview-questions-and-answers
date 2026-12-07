# Question 25: What Is a React Fragment?

**Level:** Basic

**Category:** JSX / Components

**Difficulty:** Beginner

## Question

What is a React Fragment, why do we need it, and what is the difference between `<Fragment>` and the short syntax `<>...</>`?

## Answer

A **Fragment** lets a component return **multiple elements without adding an extra DOM node**. JSX requires a single root element, and Fragments satisfy that rule without wrapping everything in an unnecessary `<div>`.

```tsx
function Columns() {
  return (
    <>
      <td>Name</td>
      <td>Email</td>
    </>
  );
}
```

There are two syntaxes:

- **Short syntax `<>...</>`:** the most common. It cannot take any attributes.
- **`<Fragment>...</Fragment>`** (imported from `react`): needed when you must pass a **`key`**, for example when rendering a Fragment inside a list.

Fragments render nothing to the DOM. Only their children appear.

### Detailed Explanation

#### Why we need Fragments

A component returns one value. Before Fragments (React 16.2), developers wrapped siblings in a `<div>`:

```tsx
function Columns() {
  return (
    <div>        {/* ❌ invalid inside <tr> */}
      <td>Name</td>
      <td>Email</td>
    </div>
  );
}
```

Extra wrappers cause real problems:

1. **Invalid HTML:** a `<div>` inside `<tr>`, `<ul>`, `<dl>` or `<select>` breaks the structure and can cause hydration errors.
2. **Broken layouts:** CSS Grid and Flexbox apply to **direct children**. A wrapper `<div>` breaks the layout.
3. **Accessibility:** extra elements can confuse screen readers when semantics matter (lists, tables).
4. **DOM size:** many unnecessary nodes make the page heavier.

#### Fragments with keys

When mapping data to multiple sibling elements, you need a key on the outer element, so use the full syntax:

```tsx
import { Fragment } from "react";

type Term = { id: string; word: string; definition: string };

function Glossary({ terms }: { terms: Term[] }) {
  return (
    <dl>
      {terms.map((term) => (
        <Fragment key={term.id}>
          <dt>{term.word}</dt>
          <dd>{term.definition}</dd>
        </Fragment>
      ))}
    </dl>
  );
}
```

`<>` cannot accept `key`, so `<key={...}>` is not valid syntax.

#### Fragments and state

A Fragment is a node in React's internal tree, even though it produces no DOM. Replacing a Fragment with a `<div>` (or the reverse) changes the element type at that position, so React remounts the children and their state is reset. React does make one exception, as the docs describe: going from `<><Child /></>` to `<Child />` (or to `[<Child />]`) and back **one level deep** keeps `Child`'s state. Going two levels deep, from `<><><Child /></></>` to `<Child />`, resets it. Most code never runs into this, but it explains occasional surprising state resets.

### How It Works Behind the Scenes

1. `<>...</>` compiles to `jsx(Fragment, { children })`. `Fragment` is a special React type.
2. React creates a fiber for the Fragment but no DOM node, so its children are inserted directly into the parent DOM element.
3. A keyed Fragment (`<Fragment key={id}>`) participates in list reconciliation like any keyed child.
4. Because Fragments add a level to the React tree, wrapping or unwrapping children can change element identity in some cases.

### Code Example

A table where each row is built by a component that returns several cells:

```tsx
import { Fragment } from "react";

type Employee = { id: number; name: string; email: string; department: string };

function EmployeeCells({ employee }: { employee: Employee }) {
  return (
    <>
      <td>{employee.name}</td>
      <td>{employee.email}</td>
      <td>{employee.department}</td>
    </>
  );
}

type Group = { department: string; employees: Employee[] };

export function EmployeeTable({ groups }: { groups: Group[] }) {
  return (
    <table>
      <thead>
        <tr>
          <th scope="col">Name</th>
          <th scope="col">Email</th>
          <th scope="col">Department</th>
        </tr>
      </thead>
      <tbody>
        {groups.map((group) => (
          <Fragment key={group.department}>
            <tr className="group-header">
              <th colSpan={3} scope="colgroup">{group.department}</th>
            </tr>
            {group.employees.map((employee) => (
              <tr key={employee.id}>
                <EmployeeCells employee={employee} />
              </tr>
            ))}
          </Fragment>
        ))}
      </tbody>
    </table>
  );
}
```

### Code Explanation

- **`EmployeeCells`** returns three `<td>` elements inside `<>`. If it used a `<div>`, the HTML would be invalid (`<tr><div><td>`), and browsers would move or drop elements.
- **`<Fragment key={group.department}>`** groups a header row and the employee rows for each department without adding a wrapper element inside `<tbody>`. The key is required because it is the outer element of a `map`.
- **Inner rows** have their own keys (`employee.id`). Keys only need to be unique among siblings.
- **Resulting DOM:** clean `<tbody><tr>...</tr><tr>...</tr></tbody>` with no extra wrappers.

### Visual Diagram

```mermaid
flowchart LR
    subgraph ReactTree["React tree"]
        TR["tr"] --> FR["Fragment"]
        FR --> TD1["td Name"]
        FR --> TD2["td Email"]
        FR --> TD3["td Department"]
    end
    subgraph DOMTree["Resulting DOM"]
        TR2["tr"] --> D1["td Name"]
        TR2 --> D2["td Email"]
        TR2 --> D3["td Department"]
    end
    ReactTree -->|"Fragment produces no DOM node"| DOMTree
```

**Explanation:** in React's tree, the Fragment is a parent node that groups the three cells. When React commits to the DOM, the Fragment disappears and its children are attached directly to `<tr>`, which keeps the HTML valid.

### Real-World Example

- Table rows and cells built from smaller components.
- Description lists (`<dt>`/`<dd>` pairs).
- Components that return a heading plus a paragraph inside a CSS Grid.
- Returning sibling elements from a conditional branch: `{isOpen && (<><Backdrop /><Panel /></>)}`.

### Best Practices

- Use `<>...</>` by default when you need to group siblings.
- Use `<Fragment key>` in lists.
- Use a real element (`<div>`, `<section>`) only when you need styling, a ref, event handlers or semantics.

### Common Mistakes

- Adding wrapper `<div>`s that break table, list or grid structures.
- Trying to pass `key` or `className` to `<>`. Fragments accept only `key` (and only in the full syntax).
- Forgetting the key when a Fragment is the outer element in a `map`.

### Interview Tip

Explain the **single root requirement**, the **problems with wrapper divs** (invalid HTML, layout, DOM size) and the **`key` difference** between the two syntaxes. Mentioning tables or definition lists as concrete examples shows practical experience.

## Key Takeaways

- Fragments group elements without adding DOM nodes.
- `<>...</>` is the short syntax. `<Fragment key>` is needed in lists.
- They prevent invalid HTML and broken CSS layouts.
- Fragments exist in React's tree but not in the DOM.

## References

- [React – Fragment](https://react.dev/reference/react/Fragment)
- [React – Writing Markup with JSX (return a single root element)](https://react.dev/learn/writing-markup-with-jsx#1-return-a-single-root-element)
- [React – Rendering Lists (keys on Fragments)](https://react.dev/learn/rendering-lists#displaying-several-dom-nodes-for-each-list-item)
