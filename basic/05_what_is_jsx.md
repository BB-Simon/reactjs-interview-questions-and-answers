# Question 05: What Is JSX?

**Level:** Basic

**Category:** JSX

**Difficulty:** Beginner

## Question

What is JSX, why does React use it, and what are its main rules?

## Answer

**JSX (JavaScript XML)** is a syntax extension for JavaScript that lets you write HTML-like markup inside JavaScript code. It is not HTML and it is not a string. A compiler (such as Babel, SWC, esbuild or TypeScript) turns JSX into regular JavaScript function calls that create **React elements**, which are plain objects that describe what should appear on the screen.

```tsx
const element = <h1 className="title">Hello, world</h1>;
```

React does not *require* JSX, but almost every React codebase uses it. It keeps the rendering logic and the markup together in one readable place.

### Detailed Explanation

#### Why JSX exists

UIs need both **logic** (conditions, loops, data) and **markup** (structure). Traditional approaches separated them into different files (HTML templates and JS controllers), even though they change together. React's philosophy is to separate by **component** (concern), not by **technology**. JSX makes this readable:

```tsx
function Greeting({ name, isLoggedIn }: { name: string; isLoggedIn: boolean }) {
  return isLoggedIn ? <h1>Welcome back, {name}!</h1> : <h1>Please sign in.</h1>;
}
```

#### The rules of JSX

1. **Return a single root element.** A component must return one element. Wrap siblings in a `<div>` or a **Fragment** (`<>...</>`).

   ```tsx
   // ✅ Correct
   return (
     <>
       <h1>Title</h1>
       <p>Text</p>
     </>
   );
   ```

   Why: JSX compiles to function calls, and a function can return only one value.

2. **Close all tags.** Self-closing tags need a slash: `<img />`, `<input />`, `<br />`.

3. **Use camelCase for most attributes.** JSX attributes become JavaScript object keys, so reserved words and dashes are changed:
   - `class` → `className`
   - `for` → `htmlFor`
   - `onclick` → `onClick`
   - `tabindex` → `tabIndex`
   - Exceptions: `aria-*` and `data-*` attributes keep their dashes.

4. **Use curly braces `{}` for JavaScript expressions.** Anything inside `{}` is evaluated as JavaScript: variables, function calls, ternaries, `.map()`. Statements such as `if`, `for` or `const` cannot go inside `{}`.

5. **The `style` attribute takes an object.** `style={{ color: "red", fontSize: 16 }}`. The outer braces mean "JavaScript expression" and the inner braces are the object literal.

6. **Components start with a capital letter.** `<button>` is a built-in HTML element. `<Button>` is your component. The compiler uses the case to decide which one you mean.

7. **Comments go in braces:** `{/* comment */}`.

#### JSX is safe by default

Values inside `{}` are **escaped** before being inserted into the DOM:

```tsx
const userInput = "<img src=x onerror=alert('hacked') />";
return <p>{userInput}</p>; // Shows the text literally. The script does not run.
```

This protects against most cross-site scripting (XSS) attacks. The escape hatch `dangerouslySetInnerHTML` turns this protection off, so use it only with sanitized HTML.

#### What can be rendered

| Value | Rendered as |
|---|---|
| String, number | Text |
| JSX element | Element |
| Array of elements | Each element (needs `key`s) |
| `null`, `undefined`, `true`, `false` | Nothing |
| Object (plain) | ❌ Error: "Objects are not valid as a React child" |

### How It Works Behind the Scenes

1. Browsers can't run JSX. A compiler (Babel, SWC, esbuild, TypeScript) transforms it at build time.
2. With the modern **automatic JSX runtime**, `<h1 className="x">Hi</h1>` becomes `jsx("h1", { className: "x", children: "Hi" })`, imported from `react/jsx-runtime`.
3. Calling that function returns a plain **React element** object (`{ type, key, props, ... }`) that describes the UI.
4. React later uses these objects to create or update real DOM nodes.

### Code Example

```tsx
type Product = { id: number; name: string; price: number; inStock: boolean };

const products: Product[] = [
  { id: 1, name: "Keyboard", price: 49.99, inStock: true },
  { id: 2, name: "Mouse", price: 19.99, inStock: false },
];

function ProductList() {
  const title = "Our products";

  return (
    <section className="product-list">
      {/* Expression: a variable */}
      <h2>{title.toUpperCase()}</h2>

      <ul>
        {products.map((product) => (
          <li key={product.id} style={{ opacity: product.inStock ? 1 : 0.5 }}>
            {product.name}: ${product.price.toFixed(2)}
            {!product.inStock && <span aria-label="out of stock"> (sold out)</span>}
          </li>
        ))}
      </ul>

      <label htmlFor="search">Search</label>
      <input id="search" type="text" placeholder="Find a product" />
    </section>
  );
}

export default ProductList;
```

### Code Explanation

- `className="product-list"` uses `className` instead of `class`, because `class` is a reserved word in JavaScript.
- `{title.toUpperCase()}` shows that any JavaScript expression can be placed in braces. It renders `OUR PRODUCTS`.
- `{products.map(...)}` turns an array of data into an array of `<li>` elements. Each one needs a stable `key` (here, `product.id`) so React can track it between renders.
- `style={{ opacity: ... }}` passes a JavaScript object. CSS properties are camelCased (`fontSize`, not `font-size`).
- `{!product.inStock && <span>...</span>}` is conditional rendering. If the expression on the left is `false`, nothing is rendered.
- `htmlFor` replaces `for`, which is also a reserved word.
- `<input ... />` must be self-closed.

**Expected output:** a heading "OUR PRODUCTS", a list of two items where "Mouse" is faded and labeled "(sold out)", and a labeled search input.

### Visual Diagram

```mermaid
flowchart LR
    A["JSX source code<br/>h1 className='title'"] --> B["Compiler<br/>(Babel / SWC / esbuild / TypeScript)"]
    B --> C["JavaScript function call<br/>jsx('h1', props)"]
    C --> D["React element<br/>(plain object)"]
    D --> E["React DOM renders<br/>a real h1 DOM node"]
```

**Explanation:** JSX never reaches the browser as-is. At build time the compiler converts it into function calls. At runtime those calls return React elements, which are lightweight objects. React DOM reads these objects and creates or updates real DOM nodes. The next question explains this transformation in detail.

### Real-World Example

Every React UI is written in JSX: forms, tables, modals, dashboards. In a design system you might write:

```tsx
<Card>
  <Card.Header title="Monthly revenue" />
  <Card.Body>
    <RevenueChart data={revenue} />
  </Card.Body>
</Card>
```

This reads like a document structure, while still being plain JavaScript you can type-check, refactor and test.

### Best Practices

- Wrap multi-line JSX in parentheses after `return` to avoid automatic semicolon insertion bugs.
- Keep complex logic out of JSX. Compute values in variables before the `return`.
- Use Fragments instead of extra `<div>` wrappers when you do not need a DOM element.
- Use `.tsx` files with TypeScript to get type checking for props and JSX.

### Common Mistakes

- Using `class` or `for` instead of `className` and `htmlFor`.
- Returning two sibling elements without a wrapper.
- Writing `if` statements inside `{}`. Use ternaries, `&&` or compute the value before `return`.
- Rendering a plain object (`{user}`) instead of one of its properties (`{user.name}`).
- Writing `{count && <p>...</p>}` when `count` can be `0`. React renders `0` on the screen. Use `{count > 0 && ...}`.

### Interview Tip

Interviewers expect you to say that JSX is **syntactic sugar that compiles to JavaScript**, not HTML in JS. Bonus points for explaining *why* (`className`, single root element), that JSX escapes values by default (XSS protection), and that JSX produces **React elements, not DOM nodes**.

## Key Takeaways

- JSX is an HTML-like syntax extension that compiles to JavaScript function calls.
- It produces React elements, which are plain objects that describe UI.
- Rules: one root element, close all tags, camelCase attributes, expressions in `{}`.
- JSX escapes values by default, which helps prevent XSS.
- Components must start with a capital letter.

## References

- [React – Writing Markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
- [React – JavaScript in JSX with Curly Braces](https://react.dev/learn/javascript-in-jsx-with-curly-braces)
- [React – Common components (props like className, style)](https://react.dev/reference/react-dom/components/common)
