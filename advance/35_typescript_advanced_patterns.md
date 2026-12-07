# Question 35: What Advanced TypeScript Patterns Do You Use in React?

**Level:** Advanced

**Category:** TypeScript

**Difficulty:** Senior

## Question

Beyond typing props, which advanced TypeScript patterns are useful in React codebases? Cover generic components, discriminated unions for props and state, polymorphic components, extending native element props, typing Hooks and context, `satisfies`, template literal types, and type-safe API layers.

## Answer

Key patterns:

1. **Generic components** — components whose props depend on a type parameter, e.g. `<Select<T>>` or `<DataTable<Row>>`, so callbacks and render functions are fully typed.
2. **Discriminated unions** — model **mutually exclusive props** (`variant: "link"` requires `href`) and **state machines** (`status: "loading" | "success" | "error"`), making invalid states unrepresentable.
3. **Extending native props** — `ComponentProps<"button">` / `ComponentPropsWithoutRef<"input">` and `Omit` to build wrappers that accept all native attributes. In React 19, `ref` is a normal prop, so `ComponentProps<"button">` already includes it for function components.
4. **Polymorphic components** — `as` prop typed with generics so the props of the rendered element are checked.
5. **Typed context** — `createContext<T | null>(null)` + a Hook that throws if missing, so consumers get `T` (non-null).
6. **Typed Hooks** — generics with inference, `as const` tuples, overloads for different call signatures.
7. **`satisfies`** — validate that an object matches a type **without widening** it (keep literal types for config, routes, theme tokens).
8. **Template literal & mapped types** — derive event names, CSS variable names, route params from strings.
9. **Type-safe data layers** — infer types from schemas (`z.infer`), OpenAPI generators, typed query keys and `queryOptions`.
10. **Strictness** — `strict: true`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` where practical, and avoiding `any` (use `unknown` + narrowing).

Note on `React.FC`: it's acceptable but not needed; most codebases type props directly (`function Button(props: ButtonProps)`). `React.FC` no longer adds implicit `children` (since React 18 types).

### Detailed Explanation

#### Generic components

```tsx
type ListProps<T> = {
  items: T[];
  getKey: (item: T) => string;
  renderItem: (item: T) => React.ReactNode;
};

function List<T>({ items, getKey, renderItem }: ListProps<T>) {
  return <ul>{items.map((item) => <li key={getKey(item)}>{renderItem(item)}</li>)}</ul>;
}

<List items={users} getKey={(u) => u.id} renderItem={(u) => u.name} />  // T inferred as User
```

In `.tsx` files, arrow generics need a trailing comma or constraint: `const List = <T,>(props: ListProps<T>) => ...`.

#### Discriminated union props

```tsx
type ButtonAsButton = { as?: "button"; onClick: () => void } & Omit<React.ComponentProps<"button">, "onClick">;
type ButtonAsLink = { as: "link"; href: string } & Omit<React.ComponentProps<"a">, "href">;
type ActionProps = ButtonAsButton | ButtonAsLink;

function Action(props: ActionProps) {
  if (props.as === "link") {
    const { as, ...rest } = props;
    return <a {...rest} />;            // props narrowed to link variant
  }
  const { as, ...rest } = props;
  return <button type="button" {...rest} />;
}
```

#### State machines with unions

```ts
type FetchState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: Error };
```

No `data` without success; no `error` without failure. Exhaustiveness checks with `never`:

```ts
function assertNever(x: never): never { throw new Error(`Unhandled: ${JSON.stringify(x)}`); }
```

#### `satisfies`

```ts
const routes = {
  home: "/",
  product: "/products/:id",
  order: "/orders/:orderId/items/:itemId",
} satisfies Record<string, `/${string}`>;
// routes.product keeps its literal type "/products/:id"
```

#### Template literal types: extracting route params

```ts
type Params<Path extends string> =
  Path extends `${string}:${infer Param}/${infer Rest}`
    ? { [K in Param | keyof Params<`/${Rest}`>]: string }
    : Path extends `${string}:${infer Param}`
      ? { [K in Param]: string }
      : {};

type OrderParams = Params<"/orders/:orderId/items/:itemId">; // { orderId: string; itemId: string }
```

#### Typing events and refs

```tsx
function onChange(e: React.ChangeEvent<HTMLInputElement>) { e.target.value; }
const inputRef = useRef<HTMLInputElement>(null);       // RefObject<HTMLInputElement | null>
```

In React 19 types, `useRef` requires an argument, and `useRef<T>(null)` returns `RefObject<T | null>`.

#### Typed context with a safe Hook

```tsx
const AuthContext = createContext<AuthValue | null>(null);
export function useAuth(): AuthValue {
  const value = use(AuthContext);
  if (!value) throw new Error("useAuth must be used within <AuthProvider>");
  return value;
}
```

#### Schema-driven types

```ts
const User = z.object({ id: z.string(), email: z.string().email(), role: z.enum(["admin", "member"]) });
type User = z.infer<typeof User>;               // one source of truth for runtime validation + types
const user = User.parse(await res.json());      // runtime-validated API response
```

### How It Works Behind the Scenes

1. TypeScript checks JSX by looking up the component's props type (or `JSX.IntrinsicElements` for host tags) and checking attributes against it.
2. Generic components infer type parameters from the props passed at the call site, just like generic functions.
3. Discriminated unions narrow on a literal property inside `if`/`switch`, giving access to variant-specific fields.
4. All types are erased at compile time: runtime safety at API boundaries requires schema validation (for example Zod).

### Code Example

A generic, type-safe `DataTable` with typed columns, discriminated-union cell rendering, and inference:

```tsx
import type { ReactNode } from "react";

// Column definitions: either a plain accessor key, or a custom render function
type AccessorColumn<T, K extends keyof T = keyof T> = {
  kind: "accessor";
  key: K;
  header: string;
  format?: (value: T[K]) => string;
};

type DisplayColumn<T> = {
  kind: "display";
  id: string;
  header: string;
  cell: (row: T) => ReactNode;
};

export type Column<T> = { [K in keyof T]: AccessorColumn<T, K> }[keyof T] | DisplayColumn<T>;

type DataTableProps<T> = {
  rows: readonly T[];
  columns: readonly Column<T>[];
  getRowId: (row: T) => string;
  caption: string;
  emptyMessage?: string;
};

export function DataTable<T>({ rows, columns, getRowId, caption, emptyMessage = "No data" }: DataTableProps<T>) {
  return (
    <table>
      <caption>{caption}</caption>
      <thead>
        <tr>
          {columns.map((col) => (
            <th key={col.kind === "accessor" ? String(col.key) : col.id} scope="col">
              {col.header}
            </th>
          ))}
        </tr>
      </thead>
      <tbody>
        {rows.length === 0 ? (
          <tr><td colSpan={columns.length}>{emptyMessage}</td></tr>
        ) : (
          rows.map((row) => (
            <tr key={getRowId(row)}>
              {columns.map((col) => {
                if (col.kind === "display") {
                  return <td key={col.id}>{col.cell(row)}</td>;
                }
                const value = row[col.key];
                return <td key={String(col.key)}>{col.format ? col.format(value) : String(value)}</td>;
              })}
            </tr>
          ))
        )}
      </tbody>
    </table>
  );
}

// ---- Helper that preserves literal keys and checks shapes with `satisfies` ----
type Invoice = { id: string; customer: string; amountCents: number; dueDate: Date; status: "paid" | "open" };

const invoiceColumns = [
  { kind: "accessor", key: "customer", header: "Customer" },
  {
    kind: "accessor",
    key: "amountCents",
    header: "Amount",
    format: (cents) => (cents / 100).toLocaleString("en-US", { style: "currency", currency: "USD" }),
  },
  { kind: "accessor", key: "dueDate", header: "Due", format: (d) => d.toLocaleDateString("en-US") },
  {
    kind: "display",
    id: "actions",
    header: "Actions",
    cell: (invoice) => (invoice.status === "open" ? <button>Send reminder</button> : "—"),
  },
] satisfies Column<Invoice>[];

export function InvoiceTable({ invoices }: { invoices: Invoice[] }) {
  return <DataTable rows={invoices} columns={invoiceColumns} getRowId={(i) => i.id} caption="Invoices" />;
}

// ❌ Type errors caught at compile time:
// { kind: "accessor", key: "total", header: "Total" }                 → "total" is not a key of Invoice
// { kind: "accessor", key: "amountCents", format: (d) => d.toDateString() } → d is number, not Date
```

### Code Explanation

- **`DataTable<T>`** is generic: `T` is inferred from `rows`, so `getRowId`, `cell` and `format` receive correctly typed arguments.
- **`Column<T>`** is a **discriminated union** (`kind: "accessor" | "display"`). The mapped type `{ [K in keyof T]: AccessorColumn<T, K> }[keyof T]` creates one accessor variant **per key**, so `format` receives exactly `T[K]` (a `number` for `amountCents`, a `Date` for `dueDate`).
- **Narrowing** on `col.kind` inside the component gives safe access to `col.key` or `col.cell`.
- **`satisfies Column<Invoice>[]`** checks the column array against the type while letting TypeScript infer contextual parameter types for `format` and `cell`; mistakes like unknown keys or wrong formatter types fail at compile time.
- **Accessibility:** a `caption`, `scope="col"` headers and an empty-state row are built into the generic component.

### Visual Diagram

```mermaid
flowchart LR
    Data["Invoice[] rows"] -->|"infers T = Invoice"| Table["DataTable of T"]
    Cols["columns satisfies Column of Invoice array"] --> Table
    Cols --> Acc["accessor variant per key K<br/>format: (value: T[K]) => string"]
    Cols --> Disp["display variant<br/>cell: (row: T) => ReactNode"]
    Table -->|"narrow on kind"| Render["Typed cell rendering"]
    Errors["Wrong key or formatter type"] -.->|"compile error"| Cols
```

**Explanation:** the rows determine the generic type, and the columns are checked against that type. Each accessor column is tied to a specific key, so its formatter receives that key's exact type. Inside the component, narrowing on the discriminant selects the correct rendering path. Mistakes are caught by the compiler instead of at runtime.

### Real-World Example

A data-heavy admin app had dozens of tables typed with `any`, and renaming a field in the API broke cells silently in production. After introducing OpenAPI-generated types, Zod validation at the API boundary and a generic `DataTable` with typed columns, a field rename produced compile errors in every affected column, caught in CI before release.

### Best Practices

- Use **generics** for reusable components and Hooks; let inference do the work.
- Model variants and async state with **discriminated unions**; check exhaustiveness.
- Extend native props with `ComponentProps<...>`; remember `ref` is a prop in React 19.
- Use **`satisfies`** for configuration objects.
- Derive types from **schemas** or API specs; validate at runtime boundaries.
- Enable strict compiler options; avoid `any`.

### Common Mistakes

- Optional-prop soup instead of unions (`href?` + `onClick?` + `as?`).
- Casting with `as` to silence errors.
- `any` in shared components, spreading unsafety everywhere.
- Overly clever types that nobody can maintain (keep types readable).
- Trusting API responses without runtime validation.

### Interview Tip

Show **generic components**, **discriminated unions** (props and state), **native prop extension**, **typed context**, **`satisfies`** and **schema-derived types**. Explaining *why* (invalid states unrepresentable, inference, single source of truth) matters as much as syntax.

## Key Takeaways

- Generic components and Hooks provide type-safe reuse with inference.
- Discriminated unions make invalid prop combinations and states impossible.
- `ComponentProps<...>` extends native elements; `ref` is a regular prop in React 19.
- `satisfies` validates shapes while preserving literal types.
- Schema-derived types plus runtime validation secure API boundaries.

## References

- [React – Using TypeScript](https://react.dev/learn/typescript)
- [TypeScript Handbook – Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [TypeScript Handbook – Narrowing (discriminated unions)](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions)
- [TypeScript 4.9 – The satisfies Operator](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html#the-satisfies-operator)
- [TypeScript Handbook – Template Literal Types](https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html)
- [React TypeScript Cheatsheets](https://react-typescript-cheatsheet.netlify.app/)
- [Zod – Documentation](https://zod.dev/)
