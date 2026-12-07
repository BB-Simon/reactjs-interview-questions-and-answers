# Question 29: How Do You Build a Production-Grade Compound Component with Controlled and Uncontrolled APIs?

**Level:** Advanced

**Category:** Design Patterns / Design Systems

**Difficulty:** Senior

## Question

Design an advanced compound component (for example an Accordion or Select) that supports controlled and uncontrolled modes, multiple selection, keyboard navigation, accessibility, item registration, TypeScript typing and good performance. What are the hard parts?

## Answer

A production-grade compound component needs more than "parent + Context + children":

1. **State ownership:** support **uncontrolled** (`defaultValue`) and **controlled** (`value` + `onValueChange`) modes through a `useControllableState` Hook. Warn if a component switches between them.
2. **Context design:** split **stable actions** from **changing state** (or use selectors) to limit re-renders; give each item its own small context (`AccordionItemContext`) for ids and open state.
3. **Accessibility:** follow the **WAI-ARIA Authoring Practices** pattern (roles, `aria-expanded`, `aria-controls`, `aria-labelledby`, heading levels), and generate ids with `useId`.
4. **Keyboard navigation:** Arrow keys / Home / End between triggers, with **roving focus** among items. This requires knowing the **order of items**, which means **item registration** (or querying the DOM within the root).
5. **Variants:** `type="single" | "multiple"`, `collapsible`, `disabled` items, orientation.
6. **TypeScript:** discriminated unions so `type="single"` takes `string` and `type="multiple"` takes `string[]`.
7. **Errors for misuse:** throw helpful errors when subcomponents are used outside their parent.
8. **Composition with design systems:** `ref` as a prop, `className`/`style` passthrough, `asChild` or render props for custom elements, data attributes (`data-state="open"`) for styling.
9. **Testing:** behavior through RTL (roles, keyboard) + accessibility checks (axe).

The hard parts are **controlled/uncontrolled correctness**, **keyboard order** with dynamic children, **re-render performance**, and **type safety** across variants.

### Detailed Explanation

#### API shape

```tsx
<Accordion type="multiple" defaultValue={["shipping"]}>
  <Accordion.Item value="shipping">
    <Accordion.Trigger>Shipping</Accordion.Trigger>
    <Accordion.Content>Ships in 2–3 days.</Accordion.Content>
  </Accordion.Item>
  <Accordion.Item value="returns" disabled>…</Accordion.Item>
</Accordion>

// Controlled
<Accordion type="single" collapsible value={open} onValueChange={setOpen}>…</Accordion>
```

#### Typing variants with discriminated unions

```ts
type SingleProps = { type: "single"; value?: string; defaultValue?: string; onValueChange?: (v: string) => void; collapsible?: boolean };
type MultipleProps = { type: "multiple"; value?: string[]; defaultValue?: string[]; onValueChange?: (v: string[]) => void };
type AccordionProps = (SingleProps | MultipleProps) & { children: React.ReactNode };
```

Internally, normalize both to `string[]`.

#### Keyboard navigation and item order

Options:
- **DOM query** within the root: on keydown, query `[data-accordion-trigger]:not([disabled])` inside the root element and move focus by index. Simple, always in DOM order, works with dynamic children.
- **Registration** via context: items register refs in an ordered collection (needs ordering logic when items are inserted). Libraries like Radix use a "collection" utility.

The DOM approach is robust and sufficient for most components.

#### Performance

- Memoize the context value.
- Separate actions (stable) from state.
- Each `Item` reads `isOpen` via its own derived value; with the React Compiler or `memo`, unrelated items skip re-rendering.
- For very large lists of items, consider a store with selectors (`useSyncExternalStore`) so items subscribe to their own open state.

#### Controlled/uncontrolled correctness

- Controlled: never store a copy of `value` in state; always read the prop.
- Uncontrolled: internal state initialized from `defaultValue` once.
- Always call `onValueChange` in both modes.
- In development, warn if `value` switches from `undefined` to defined (like React's input warning).

### How It Works Behind the Scenes

1. The root renders a context provider. Items and triggers read it with `useContext`, so the parent's state reaches them without explicit props.
2. In controlled mode, the open values come from props on every render. In uncontrolled mode, they come from internal state initialized once from `defaultValue`.
3. `useId` generates ids that match between server and client, linking triggers and panels with `aria-controls` and `aria-labelledby`.
4. Keyboard handling uses event bubbling: one `onKeyDown` on the root receives key events from any trigger and moves DOM focus.

### Code Example

```tsx
import {
  createContext,
  useCallback,
  useContext,
  useEffect,
  useId,
  useMemo,
  useRef,
  useState,
  type KeyboardEvent,
  type ReactNode,
} from "react";

// ---------- controllable state ----------
function useControllableState<T>(value: T | undefined, defaultValue: T, onChange?: (v: T) => void) {
  const [internal, setInternal] = useState(defaultValue);
  const isControlled = value !== undefined;
  const wasControlled = useRef(isControlled);

  useEffect(() => {
    if (process.env.NODE_ENV !== "production" && wasControlled.current !== isControlled) {
      console.warn("Accordion is changing between controlled and uncontrolled. Pick one for its lifetime.");
    }
    wasControlled.current = isControlled;
  }, [isControlled]);

  const current = isControlled ? value : internal;
  const setValue = useCallback(
    (next: T) => {
      if (!isControlled) setInternal(next);
      onChange?.(next);
    },
    [isControlled, onChange]
  );
  return [current, setValue] as const;
}

// ---------- types ----------
type SingleProps = {
  type: "single";
  value?: string | null;
  defaultValue?: string | null;
  onValueChange?: (value: string | null) => void;
  collapsible?: boolean;
};
type MultipleProps = {
  type: "multiple";
  value?: string[];
  defaultValue?: string[];
  onValueChange?: (value: string[]) => void;
};
type AccordionProps = (SingleProps | MultipleProps) & { children: ReactNode; className?: string };

// ---------- contexts ----------
type RootContextValue = {
  isOpen: (value: string) => boolean;
  toggle: (value: string) => void;
};
const RootContext = createContext<RootContextValue | null>(null);

type ItemContextValue = { value: string; open: boolean; disabled: boolean; triggerId: string; contentId: string };
const ItemContext = createContext<ItemContextValue | null>(null);

function useRequiredContext<T>(context: React.Context<T | null>, name: string) {
  const value = useContext(context);
  if (!value) throw new Error(`${name} must be used inside its Accordion parent.`);
  return value;
}

// ---------- Root ----------
function AccordionRoot(props: AccordionProps) {
  const rootRef = useRef<HTMLDivElement>(null);

  // Normalize both variants to string[]
  const controlled =
    props.value === undefined ? undefined : props.type === "single" ? (props.value ? [props.value] : []) : props.value;
  const initial =
    props.type === "single" ? (props.defaultValue ? [props.defaultValue] : []) : props.defaultValue ?? [];

  const onChange = useCallback(
    (next: string[]) => {
      if (props.type === "single") props.onValueChange?.(next[0] ?? null);
      else props.onValueChange?.(next);
    },
    // eslint-disable-next-line react-hooks/exhaustive-deps
    [props.type, props.onValueChange]
  );

  const [openValues, setOpenValues] = useControllableState<string[]>(controlled, initial, onChange);
  const collapsible = props.type === "multiple" || !!props.collapsible;

  const toggle = useCallback(
    (value: string) => {
      const isOpenNow = openValues.includes(value);
      if (props.type === "multiple") {
        setOpenValues(isOpenNow ? openValues.filter((v) => v !== value) : [...openValues, value]);
      } else if (isOpenNow) {
        if (collapsible) setOpenValues([]);
      } else {
        setOpenValues([value]);
      }
    },
    [openValues, props.type, collapsible, setOpenValues]
  );

  const contextValue = useMemo<RootContextValue>(
    () => ({ isOpen: (v) => openValues.includes(v), toggle }),
    [openValues, toggle]
  );

  // Roving keyboard navigation between triggers (DOM order, skips disabled)
  function onKeyDown(event: KeyboardEvent<HTMLDivElement>) {
    const triggers = Array.from(
      rootRef.current?.querySelectorAll<HTMLButtonElement>("[data-accordion-trigger]:not([disabled])") ?? []
    );
    const index = triggers.indexOf(document.activeElement as HTMLButtonElement);
    if (index === -1) return;
    const keyMap: Record<string, number> = {
      ArrowDown: (index + 1) % triggers.length,
      ArrowUp: (index - 1 + triggers.length) % triggers.length,
      Home: 0,
      End: triggers.length - 1,
    };
    if (event.key in keyMap) {
      event.preventDefault();
      triggers[keyMap[event.key]].focus();
    }
  }

  return (
    <RootContext.Provider value={contextValue}>
      <div ref={rootRef} className={props.className} onKeyDown={onKeyDown}>
        {props.children}
      </div>
    </RootContext.Provider>
  );
}

// ---------- Item ----------
function AccordionItem({ value, disabled = false, children }: { value: string; disabled?: boolean; children: ReactNode }) {
  const root = useRequiredContext(RootContext, "Accordion.Item");
  const id = useId();
  const open = root.isOpen(value);
  const itemValue = useMemo(
    () => ({ value, open, disabled, triggerId: `${id}-trigger`, contentId: `${id}-content` }),
    [value, open, disabled, id]
  );
  return (
    <ItemContext.Provider value={itemValue}>
      <div data-state={open ? "open" : "closed"} data-disabled={disabled || undefined}>
        {children}
      </div>
    </ItemContext.Provider>
  );
}

// ---------- Trigger ----------
function AccordionTrigger({ children, level = 3 }: { children: ReactNode; level?: 2 | 3 | 4 }) {
  const root = useRequiredContext(RootContext, "Accordion.Trigger");
  const item = useRequiredContext(ItemContext, "Accordion.Trigger");
  const Heading = `h${level}` as const;
  return (
    <Heading>
      <button
        type="button"
        id={item.triggerId}
        aria-expanded={item.open}
        aria-controls={item.contentId}
        disabled={item.disabled}
        data-accordion-trigger=""
        data-state={item.open ? "open" : "closed"}
        onClick={() => root.toggle(item.value)}
      >
        {children}
      </button>
    </Heading>
  );
}

// ---------- Content ----------
function AccordionContent({ children }: { children: ReactNode }) {
  const item = useRequiredContext(ItemContext, "Accordion.Content");
  return (
    <div
      role="region"
      id={item.contentId}
      aria-labelledby={item.triggerId}
      hidden={!item.open}
      data-state={item.open ? "open" : "closed"}
    >
      {children}
    </div>
  );
}

export const Accordion = Object.assign(AccordionRoot, {
  Item: AccordionItem,
  Trigger: AccordionTrigger,
  Content: AccordionContent,
});
```

```tsx
// Usage
import { useState } from "react";
import { Accordion } from "./Accordion";

export function FaqPage() {
  const [open, setOpen] = useState<string | null>("shipping"); // controlled single

  return (
    <>
      <Accordion type="single" collapsible value={open} onValueChange={setOpen}>
        <Accordion.Item value="shipping">
          <Accordion.Trigger>Shipping</Accordion.Trigger>
          <Accordion.Content>Orders ship in 2–3 business days.</Accordion.Content>
        </Accordion.Item>
        <Accordion.Item value="returns">
          <Accordion.Trigger>Returns</Accordion.Trigger>
          <Accordion.Content>30-day free returns.</Accordion.Content>
        </Accordion.Item>
        <Accordion.Item value="warranty" disabled>
          <Accordion.Trigger>Warranty (coming soon)</Accordion.Trigger>
          <Accordion.Content>…</Accordion.Content>
        </Accordion.Item>
      </Accordion>

      {/* Uncontrolled multiple */}
      <Accordion type="multiple" defaultValue={["a"]}>
        <Accordion.Item value="a">
          <Accordion.Trigger>Section A</Accordion.Trigger>
          <Accordion.Content>Content A</Accordion.Content>
        </Accordion.Item>
        <Accordion.Item value="b">
          <Accordion.Trigger>Section B</Accordion.Trigger>
          <Accordion.Content>Content B</Accordion.Content>
        </Accordion.Item>
      </Accordion>
    </>
  );
}
```

### Code Explanation

- **`useControllableState`** implements both modes and warns (in development) when a component switches between them.
- **Discriminated union props** make `type="single"` accept `string | null` and `type="multiple"` accept `string[]`; internally both normalize to `string[]`.
- **Two contexts:** `RootContext` (open-check + toggle) and `ItemContext` (per-item ids and state), so triggers and content don't need props wired by consumers.
- **Accessibility** follows the WAI-ARIA Accordion pattern: buttons inside headings, `aria-expanded`, `aria-controls`, content with `role="region"` and `aria-labelledby`, `useId`-based ids, disabled items skipped.
- **Keyboard navigation** queries enabled triggers in DOM order inside the root (robust with dynamic or conditionally rendered items) and supports Arrow/Home/End.
- **Styling hooks:** `data-state` and `data-disabled` attributes let CSS target states without extra props.
- **Misuse errors:** subcomponents throw clear errors outside their parent.

### Visual Diagram

```mermaid
flowchart TD
    Props["Accordion props<br/>type, value or defaultValue, onValueChange"] --> CS["useControllableState<br/>normalized string[]"]
    CS --> RC["RootContext<br/>isOpen(v), toggle(v)"]
    RC --> I1["Item shipping<br/>ItemContext: ids, open"]
    RC --> I2["Item returns<br/>ItemContext: ids, open"]
    I1 --> T1["Trigger (button in heading)<br/>aria-expanded, aria-controls"]
    I1 --> C1["Content (region)<br/>aria-labelledby, hidden"]
    T1 -->|"click: toggle"| RC
    KB["Keyboard: Arrow, Home, End<br/>on root"] -->|"focus next enabled trigger"| T1
    CS -->|"controlled mode"| Parent["Parent state via onValueChange"]
```

**Explanation:** props feed a controllable state Hook that works in both modes. The root context exposes state checks and actions; each item adds its own context with generated ids. Triggers and content read these contexts to wire up accessibility automatically. Keyboard navigation is handled once at the root, moving focus between enabled triggers in DOM order.

### Real-World Example

A design system's first Accordion supported only uncontrolled single mode. Product teams needed "open the section from the URL hash" (controlled), "multiple open sections" (multiple) and "disabled sections," and each team forked the component. Rebuilding it with controllable state, discriminated union props, ARIA-compliant markup and keyboard support (tested with RTL and axe) replaced six forks with one component.

### Best Practices

- Implement controlled/uncontrolled with a shared `useControllableState` Hook.
- Type variants with discriminated unions.
- Follow WAI-ARIA Authoring Practices; generate ids with `useId`.
- Handle keyboard navigation centrally; use DOM order for robustness.
- Expose `data-state` attributes for styling.
- Split contexts and memoize values for performance.
- Test with roles, keyboard interactions and automated accessibility checks.

### Common Mistakes

- Copying a controlled `value` into internal state (gets out of sync).
- Not calling `onValueChange` in uncontrolled mode.
- Missing ARIA relationships or headings.
- Keyboard navigation that breaks with conditional items.
- One big context value that re-renders everything.

### Interview Tip

Go beyond "Context + children": discuss **controllable state**, **typed variants**, **accessibility pattern**, **keyboard navigation and item order**, **performance** and **styling hooks**. These are the hard parts interviewers probe in design-system roles.

## Key Takeaways

- Production compound components need controlled and uncontrolled support.
- Discriminated unions keep variant APIs type-safe.
- Accessibility (ARIA pattern, ids, headings, keyboard) must be built in.
- Keyboard navigation needs item order: DOM queries or registration.
- Split and memoize contexts; expose data attributes for styling.

## References

- [WAI-ARIA Authoring Practices – Accordion Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/accordion/)
- [React – Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [React – Sharing State Between Components (controlled and uncontrolled)](https://react.dev/learn/sharing-state-between-components#controlled-and-uncontrolled-components)
- [React – useId](https://react.dev/reference/react/useId)
- [Radix Primitives – Accordion](https://www.radix-ui.com/primitives/docs/components/accordion)
