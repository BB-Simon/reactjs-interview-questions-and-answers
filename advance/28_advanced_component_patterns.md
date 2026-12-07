# Question 28: Explain Advanced React Component Patterns

**Level:** Advanced

**Category:** Design Patterns

**Difficulty:** Senior

## Question

Explain advanced component patterns: the **state reducer** pattern, **headless components/Hooks**, **prop getters**, **polymorphic components** (`as` prop / `asChild`), the **provider** pattern, **slots**, and **component factories**. When would you use each, and how do modern React and TypeScript affect them?

## Answer

These patterns give library and design-system authors **flexibility without losing control**, by separating **behavior** from **presentation** and giving consumers well-defined extension points.

| Pattern | What it does | Typical use |
|---|---|---|
| **Headless component / Hook** | Provides **behavior, state and accessibility** with no markup or styles | Comboboxes, tables, menus (TanStack Table, Downshift, React Aria, Radix) |
| **Prop getters** | Functions like `getToggleProps(userProps)` that return **all props an element needs** (ARIA, handlers), **merging** user props safely | Headless Hooks where consumers render their own elements |
| **State reducer** | Lets consumers **intercept and override state transitions** via a `stateReducer(state, action)` prop | Customizing behavior without forking (e.g. "don't close the menu when selecting") |
| **Control props** | Component supports controlled (`value`/`onChange`) and uncontrolled (`defaultValue`) usage | Every reusable input-like component |
| **Compound components** | Parent shares implicit state with children via Context (`<Tabs><Tabs.List/>…`) | Flexible, declarative composite UIs (see Question 29) |
| **Polymorphic (`as`) / `asChild`** | Render the same component as a different element/component, keeping behavior and styles | `<Button as="a">`, `<Text as="h2">`, `<Dialog.Trigger asChild>` |
| **Slots** | Named regions passed as props (`icon`, `actions`, `footer`) or children | Layout components, cards, list items |
| **Provider** | Context provides configuration/services to a subtree | Theme, i18n, design-system config, dependency injection |
| **Component factory** | A function that **creates configured components** at module level | Typed form fields, styled variants, table column renderers |

Modern React notes:
- Prefer **Hooks over HOCs/render props** for behavior reuse (they still exist but are less common).
- **`ref` is a regular prop** in React 19, which simplifies polymorphic and wrapper components (`forwardRef` is no longer needed for function components).
- `cloneElement` and `Children` APIs are considered **legacy**; `asChild` via a Slot uses them carefully, but Context-based or render-function APIs are often clearer.
- Never create components **during render** (factories must run at module level).

### Detailed Explanation

#### Prop getters

```tsx
const { getToggleProps, getPanelProps, isOpen } = useCollapse();
<button {...getToggleProps({ onClick: () => track("toggle") })}>Details</button>
<div {...getPanelProps()}>...</div>
```

A prop getter **composes** the consumer's handlers with internal ones (calling both), and sets `aria-expanded`, `aria-controls`, `id`, etc. Consumers can't forget accessibility attributes.

#### State reducer

```tsx
function useToggle({ reducer = toggleReducer } = {}) {
  const [{ on }, dispatch] = useReducer(reducer, { on: false });
  ...
}

// Consumer: limit to 4 toggles
const [clicks, setClicks] = useState(0);
useToggle({
  reducer: (state, action) => {
    const changes = toggleReducer(state, action);
    if (action.type === "toggle" && clicks >= 4) return state; // override
    return changes;
  },
});
```

The library defines **action types** as a public contract; consumers modify outcomes without touching internals. (Popularized by Downshift.)

#### Polymorphic components with TypeScript

```tsx
type PolymorphicProps<E extends React.ElementType, P = object> = P & {
  as?: E;
} & Omit<React.ComponentPropsWithRef<E>, keyof P | "as">;

function Text<E extends React.ElementType = "span">({ as, ...props }: PolymorphicProps<E, { tone?: "muted" | "default" }>) {
  const Component = as ?? "span";
  return <Component {...props} />;
}

<Text as="label" htmlFor="email">Email</Text>  // htmlFor is type-checked for <label>
<Text as="a" href="/docs">Docs</Text>
```

**`asChild`** (Radix-style) is the alternative: the component **merges its props onto its single child** instead of rendering its own element: `<Button asChild><Link to="/">Home</Link></Button>`. It avoids complex polymorphic generics and supports any component.

#### Slots

```tsx
<ListItem icon={<FileIcon />} title="report.pdf" description="2 MB" actions={<IconButton …/>} />
```

Clear, typed extension points for layout components. For many optional parts, compound components may scale better.

#### Component factory

```tsx
// Module level: create typed field components bound to a form schema
function createField<TValues>() {
  return function Field<K extends keyof TValues & string>({ name, label }: { name: K; label: string }) { ... };
}
export const ProfileField = createField<ProfileValues>();
```

Runs **once** at module level, so component identity is stable.

#### Choosing

- Building a **design system** → headless Hooks/primitives + compound components + `asChild` + slots.
- Need **customizable behavior** → state reducer or control props.
- Need **consumers to render their own markup** with correct ARIA → prop getters.
- Cross-cutting **configuration** → provider.

### How It Works Behind the Scenes

1. Headless Hooks keep state on the consuming component's fiber. Prop getters are plain functions called during render that return props objects.
2. A state reducer is just the reducer function passed to `useReducer`: React calls it for every action, so overriding it changes every transition.
3. `asChild` implementations clone the single child element and merge props onto it, so no extra DOM element is created.
4. Polymorphic `as` props change the element `type` React creates, which changes the rendered DOM tag or component.

### Code Example

A headless `useDisclosure` Hook with **prop getters**, **state reducer** and **control props**, consumed by two different UIs:

```tsx
import { useCallback, useId, useReducer, type MouseEvent } from "react";

// ---- Public contract ----
export type DisclosureState = { isOpen: boolean };
export type DisclosureAction =
  | { type: "toggle" }
  | { type: "open" }
  | { type: "close" };

export function disclosureReducer(state: DisclosureState, action: DisclosureAction): DisclosureState {
  switch (action.type) {
    case "toggle": return { isOpen: !state.isOpen };
    case "open":   return { isOpen: true };
    case "close":  return { isOpen: false };
  }
}

type Options = {
  defaultOpen?: boolean;
  isOpen?: boolean;                                   // control prop
  onOpenChange?: (isOpen: boolean) => void;
  stateReducer?: (state: DisclosureState, action: DisclosureAction) => DisclosureState;
};

// Calls all handlers in order unless one calls event.preventDefault()
function callAll<E extends { defaultPrevented: boolean }>(...fns: Array<((event: E) => void) | undefined>) {
  return (event: E) => {
    for (const fn of fns) {
      if (event.defaultPrevented) break;
      fn?.(event);
    }
  };
}

export function useDisclosure({
  defaultOpen = false,
  isOpen: controlledOpen,
  onOpenChange,
  stateReducer = disclosureReducer,
}: Options = {}) {
  const [internalState, dispatchInternal] = useReducer(stateReducer, { isOpen: defaultOpen });
  const isControlled = controlledOpen !== undefined;
  const state = isControlled ? { isOpen: controlledOpen } : internalState;
  const panelId = useId();

  const dispatch = useCallback(
    (action: DisclosureAction) => {
      const next = stateReducer(state, action);    // consumer can override the transition
      if (next.isOpen === state.isOpen) return;
      if (!isControlled) dispatchInternal(action);
      onOpenChange?.(next.isOpen);
    },
    [state, stateReducer, isControlled, onOpenChange]
  );

  const getToggleProps = ({ onClick, ...rest }: { onClick?: (e: MouseEvent<HTMLButtonElement>) => void } & Record<string, unknown> = {}) => ({
    type: "button" as const,
    "aria-expanded": state.isOpen,
    "aria-controls": panelId,
    onClick: callAll<MouseEvent<HTMLButtonElement>>(onClick, () => dispatch({ type: "toggle" })),
    ...rest,
  });

  const getPanelProps = (rest: Record<string, unknown> = {}) => ({
    id: panelId,
    hidden: !state.isOpen,
    ...rest,
  });

  return {
    isOpen: state.isOpen,
    open: () => dispatch({ type: "open" }),
    close: () => dispatch({ type: "close" }),
    getToggleProps,
    getPanelProps,
  };
}
```

```tsx
// Consumer 1: an FAQ item with its own markup and analytics
export function FaqItem({ question, answer }: { question: string; answer: string }) {
  const { getToggleProps, getPanelProps, isOpen } = useDisclosure();
  return (
    <div className="faq">
      <button {...getToggleProps({ onClick: () => console.log("faq_toggle", question) })}>
        {isOpen ? "−" : "+"} {question}
      </button>
      <div {...getPanelProps({ className: "faq__answer" })}>{answer}</div>
    </div>
  );
}

// Consumer 2: a "terms" panel that can't be closed once opened (state reducer override)
export function TermsPanel() {
  const { getToggleProps, getPanelProps } = useDisclosure({
    stateReducer: (state, action) => {
      const next = disclosureReducer(state, action);
      return state.isOpen && !next.isOpen ? state : next; // block closing
    },
  });
  return (
    <section>
      <button {...getToggleProps()}>Read the terms</button>
      <div {...getPanelProps()}>…terms text…</div>
    </section>
  );
}
```

### Code Explanation

- **Headless:** `useDisclosure` provides state, actions and accessibility; it renders nothing. Each consumer chooses its own markup and styles.
- **Prop getters:** `getToggleProps` returns `type`, `aria-expanded`, `aria-controls` and an `onClick` that **calls the consumer's handler first**, then toggles, unless the consumer called `event.preventDefault()`. `getPanelProps` wires the matching `id` and `hidden`.
- **State reducer:** every transition passes through `stateReducer`. `TermsPanel` overrides it to **block closing**, without any special-case option in the Hook.
- **Control props:** passing `isOpen` + `onOpenChange` makes the disclosure controlled by the parent (for example, to sync with the URL).
- `disclosureReducer` and the action types are exported as the **public contract**, so consumer reducers can call the default and adjust the result.

### Visual Diagram

```mermaid
flowchart TD
    subgraph Headless["useDisclosure (behavior only)"]
        State["state: isOpen<br/>(internal or controlled)"]
        Reducer["stateReducer(state, action)<br/>default or consumer override"]
        Getters["prop getters<br/>getToggleProps, getPanelProps"]
    end
    Click["User clicks toggle"] --> Getters
    Getters -->|"consumer onClick first, then dispatch toggle"| Reducer
    Reducer --> State
    State --> Getters
    Getters --> UI1["FaqItem markup"]
    Getters --> UI2["TermsPanel markup"]
    Parent["Parent (controlled mode)<br/>isOpen + onOpenChange"] -.-> State
```

**Explanation:** the headless Hook owns state and accessibility. Events from the consumer's markup flow through prop getters, which merge handlers and dispatch actions. Every action passes through a state reducer the consumer can override. The resulting state feeds back into the prop getters, so any markup built with them stays correct. A parent can also control the state entirely.

### Real-World Example

Downshift popularized prop getters and state reducers for accessible comboboxes. Radix and React Aria provide headless, accessible primitives with `asChild` and compound APIs. Companies build their design systems on top: the library handles keyboard navigation, focus and ARIA; the company adds styling and brand. This combination lets one team maintain accessibility while many teams customize appearance and behavior.

### Best Practices

- Separate **behavior** (headless Hooks/primitives) from **presentation**.
- Expose **prop getters** that merge, not overwrite, consumer props and handlers.
- Make state transitions overridable with a **state reducer** and documented action types.
- Support **controlled and uncontrolled** modes.
- Prefer **`asChild`** or well-typed polymorphism; use `ref` as a prop in React 19.
- Create factories and components **at module level**.

### Common Mistakes

- Prop getters that overwrite consumer `onClick` or `className`.
- Too many patterns in one component (complex API).
- Undocumented action types, so state reducers break on updates.
- Polymorphic types that lose prop checking (`any`).
- Using HOCs/render props for new code where a Hook is simpler.

### Interview Tip

For each pattern, give **the problem it solves**, a **short example** and **trade-offs**. Showing a headless Hook with prop getters and a state reducer, and mentioning `asChild`, `ref` as a prop and real libraries (Downshift, Radix, React Aria, TanStack Table), demonstrates design-system-level expertise.

## Key Takeaways

- Headless components/Hooks separate behavior and accessibility from markup.
- Prop getters provide complete, mergeable props for consumer-rendered elements.
- State reducers let consumers override transitions; control props allow external state.
- Polymorphic `as`/`asChild` and slots provide flexible rendering.
- Providers and factories handle configuration; create components at module level.

## References

- [React – Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [React – Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [React – Legacy React APIs (cloneElement, Children)](https://react.dev/reference/react/legacy)
- [Kent C. Dodds – The State Reducer Pattern with React Hooks](https://kentcdodds.com/blog/the-state-reducer-pattern-with-react-hooks)
- [Downshift – useCombobox (prop getters)](https://www.downshift-js.com/use-combobox)
- [Radix – Composition (asChild)](https://www.radix-ui.com/primitives/docs/guides/composition)
