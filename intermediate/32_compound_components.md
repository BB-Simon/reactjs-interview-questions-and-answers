# Question 32: What Is the Compound Components Pattern?

**Level:** Intermediate

**Category:** Design Patterns

**Difficulty:** Intermediate

## Question

What are compound components? How do you implement them with Context, and why do many UI libraries (Radix UI, Headless UI, Reach UI) use this pattern?

## Answer

**Compound components** are a set of components that **work together to form one UI widget** and **share implicit state**, similar to native HTML `<select>` and `<option>`:

```tsx
<Tabs defaultValue="account">
  <Tabs.List>
    <Tabs.Trigger value="account">Account</Tabs.Trigger>
    <Tabs.Trigger value="password">Password</Tabs.Trigger>
  </Tabs.List>
  <Tabs.Panel value="account">Account settings…</Tabs.Panel>
  <Tabs.Panel value="password">Password settings…</Tabs.Panel>
</Tabs>
```

The parent (`Tabs`) **owns the state** (the active tab) and shares it with its children through **Context**. Each child (`Trigger`, `Panel`) reads what it needs. The user of the component controls **structure, order and markup** through composition, instead of passing a huge configuration object.

Why libraries use it:
- **A flexible, declarative API:** add, reorder or wrap parts freely.
- **No prop explosion:** no `tabs={[{label, content, icon, disabled, ...}]}` config.
- **Separation of concerns:** each sub-component handles its own markup and accessibility role.
- **Implicit state sharing** without prop drilling.

### Detailed Explanation

#### Configuration API vs compound API

```tsx
// Configuration-style: rigid
<Tabs
  tabs={[
    { id: "a", label: "Account", content: <Account />, icon: <UserIcon />, badge: 3 },
    { id: "b", label: "Password", content: <Password />, disabled: true },
  ]}
/>
```

Every new requirement (a badge, a tooltip on one tab, a custom wrapper) needs a new config option.

```tsx
// Compound: flexible
<Tabs defaultValue="a">
  <Tabs.List>
    <Tabs.Trigger value="a"><UserIcon /> Account <Badge>3</Badge></Tabs.Trigger>
    <Tooltip content="Coming soon">
      <Tabs.Trigger value="b" disabled>Password</Tabs.Trigger>
    </Tooltip>
  </Tabs.List>
  <Tabs.Panel value="a"><Account /></Tabs.Panel>
  <Tabs.Panel value="b"><Password /></Tabs.Panel>
</Tabs>
```

#### Implementation approaches

1. **Context (recommended):** the parent provides state, and children consume it. It works at **any depth**, even when children are wrapped in other elements.
2. **`Children.map` + `cloneElement` (legacy):** the parent injects props into its **direct** children. It breaks when children are wrapped in Fragments or other components, and React docs list these as legacy APIs. Avoid it.

#### Attaching sub-components

```tsx
export const Tabs = Object.assign(TabsRoot, { List: TabsList, Trigger: TabsTrigger, Panel: TabsPanel });
```

Or export them separately (`TabsRoot`, `TabsList`, ...). Named exports tree-shake better and are friendlier to React Server Components, where "dot" sub-components on client modules can be problematic.

#### Accessibility responsibilities

Compound widgets must implement WAI-ARIA patterns:
- Tabs: `role="tablist"`, `role="tab"`, `aria-selected`, `aria-controls`, `role="tabpanel"`, `aria-labelledby`, and arrow-key navigation with roving `tabIndex`.
- Libraries like Radix UI and React Aria implement these correctly. Building your own takes care.

#### Controlled and uncontrolled support

Good compound components accept either:
- `defaultValue` (uncontrolled: internal state), or
- `value` + `onValueChange` (controlled: the parent owns the state).

The advanced section covers this "controllable state" design in depth.

### How It Works Behind the Scenes

1. The parent component creates a Context provider holding shared state and actions.
2. Child subcomponents (`Tabs.List`, `Tabs.Tab`, `Tabs.Panel`) read that context, wherever they are in the subtree, instead of receiving props.
3. When the shared state changes, the provider value changes and React re-renders the consuming children.
4. Subcomponents throw a clear error when the context is missing (used outside the parent).

### Code Example

An accessible `Tabs` compound component using Context:

```tsx
// Tabs.tsx
import { createContext, useContext, useId, useState, type KeyboardEvent, type ReactNode } from "react";

type TabsContextValue = {
  activeValue: string;
  setActiveValue: (value: string) => void;
  baseId: string;
};

const TabsContext = createContext<TabsContextValue | null>(null);

function useTabsContext(componentName: string) {
  const context = useContext(TabsContext);
  if (!context) throw new Error(`<${componentName}> must be used inside <Tabs>`);
  return context;
}

type TabsProps = {
  defaultValue: string;
  value?: string;                          // controlled mode
  onValueChange?: (value: string) => void;
  children: ReactNode;
};

function TabsRoot({ defaultValue, value, onValueChange, children }: TabsProps) {
  const [internalValue, setInternalValue] = useState(defaultValue);
  const isControlled = value !== undefined;
  const activeValue = isControlled ? value : internalValue;
  const baseId = useId();

  function setActiveValue(next: string) {
    if (!isControlled) setInternalValue(next);
    onValueChange?.(next);
  }

  return (
    <TabsContext value={{ activeValue, setActiveValue, baseId }}>
      <div className="tabs">{children}</div>
    </TabsContext>
  );
}

function TabsList({ children, label }: { children: ReactNode; label: string }) {
  function handleKeyDown(event: KeyboardEvent<HTMLDivElement>) {
    const tabs = Array.from(event.currentTarget.querySelectorAll<HTMLButtonElement>('[role="tab"]:not([disabled])'));
    const index = tabs.indexOf(document.activeElement as HTMLButtonElement);
    if (index === -1) return;
    let next = index;
    if (event.key === "ArrowRight") next = (index + 1) % tabs.length;
    else if (event.key === "ArrowLeft") next = (index - 1 + tabs.length) % tabs.length;
    else return;
    event.preventDefault();
    tabs[next].focus();
    tabs[next].click(); // automatic activation
  }

  return (
    <div role="tablist" aria-label={label} onKeyDown={handleKeyDown}>
      {children}
    </div>
  );
}

function TabsTrigger({ value, children, disabled }: { value: string; children: ReactNode; disabled?: boolean }) {
  const { activeValue, setActiveValue, baseId } = useTabsContext("Tabs.Trigger");
  const isActive = activeValue === value;

  return (
    <button
      type="button"
      role="tab"
      id={`${baseId}-tab-${value}`}
      aria-selected={isActive}
      aria-controls={`${baseId}-panel-${value}`}
      tabIndex={isActive ? 0 : -1}
      disabled={disabled}
      onClick={() => setActiveValue(value)}
    >
      {children}
    </button>
  );
}

function TabsPanel({ value, children }: { value: string; children: ReactNode }) {
  const { activeValue, baseId } = useTabsContext("Tabs.Panel");
  if (activeValue !== value) return null;

  return (
    <div role="tabpanel" id={`${baseId}-panel-${value}`} aria-labelledby={`${baseId}-tab-${value}`} tabIndex={0}>
      {children}
    </div>
  );
}

export const Tabs = Object.assign(TabsRoot, { List: TabsList, Trigger: TabsTrigger, Panel: TabsPanel });
```

```tsx
// Usage
import { Tabs } from "./Tabs";

export function SettingsPage() {
  return (
    <Tabs defaultValue="profile" onValueChange={(v) => console.log("tab:", v)}>
      <Tabs.List label="Settings sections">
        <Tabs.Trigger value="profile">Profile</Tabs.Trigger>
        <Tabs.Trigger value="security">Security</Tabs.Trigger>
        <Tabs.Trigger value="billing" disabled>Billing</Tabs.Trigger>
      </Tabs.List>
      <Tabs.Panel value="profile">Edit your name and avatar.</Tabs.Panel>
      <Tabs.Panel value="security">Change your password and 2FA.</Tabs.Panel>
      <Tabs.Panel value="billing">Billing is coming soon.</Tabs.Panel>
    </Tabs>
  );
}
```

### Code Explanation

- **`TabsRoot`** owns the active value. It supports **uncontrolled** mode (`defaultValue`) and **controlled** mode (`value` + `onValueChange`). It provides `activeValue`, `setActiveValue` and a `baseId` (from `useId`) through Context.
- **`useTabsContext`** gives a clear error if a sub-component is used outside `<Tabs>`.
- **`TabsTrigger`** reads the context, marks itself selected, and links to its panel through `aria-controls`. **Roving `tabIndex`** puts only the active tab in the Tab order.
- **`TabsList`** implements **arrow-key navigation**, as the WAI-ARIA Tabs pattern recommends.
- **`TabsPanel`** renders only when active and is labelled by its tab.
- The consumer controls the **structure**. Triggers and panels can be wrapped, reordered or extended without changing `Tabs`.

### Visual Diagram

```mermaid
flowchart TD
    Root["Tabs (root)<br/>state: activeValue<br/>provides TabsContext"] --> List["Tabs.List<br/>role=tablist, arrow keys"]
    Root --> P1["Tabs.Panel profile"]
    Root --> P2["Tabs.Panel security"]
    List --> T1["Tabs.Trigger profile"]
    List --> T2["Tabs.Trigger security"]
    Root -. "context: activeValue, setActiveValue, baseId" .-> T1
    Root -. "context" .-> T2
    Root -. "context" .-> P1
    Root -. "context" .-> P2
    T2 -->|"onClick: setActiveValue('security')"| Root
```

**Explanation:** the root owns the shared state and exposes it through Context. Sub-components at any depth read the context (dotted arrows) to decide whether they are active and which ARIA ids to use. Clicking a trigger updates the root's state, and every connected part updates together, like a single widget.

### Real-World Example

- **Radix UI / shadcn/ui:** `<Dialog.Root>`, `<Dialog.Trigger>`, `<Dialog.Content>`; `<Select.Root>`, `<Select.Item>`.
- **Headless UI:** `<Menu>`, `<Menu.Button>`, `<Menu.Items>`.
- **React Aria Components:** `<Tabs>`, `<TabList>`, `<Tab>`, `<TabPanel>`.
- Internal design systems: `Accordion`, `Card`, `Stepper`, `Table` with `Table.Header`, `Table.Row` and `Table.Cell`.

### Best Practices

- Share state with **Context**, not `cloneElement`.
- Throw helpful errors when sub-components are used outside the root.
- Support **controlled and uncontrolled** usage.
- Implement **WAI-ARIA** roles, ids and keyboard interaction, or build on a headless library.
- Keep the context value small, and memoize it if the root re-renders often.
- Consider named exports for tree-shaking and Server Component compatibility.

### Common Mistakes

- Using `Children.map`/`cloneElement`, which breaks when children are wrapped.
- Forgetting keyboard and ARIA support.
- Exposing too much internal state through context, which couples consumers to internals.
- Making only the uncontrolled mode available, so parents can't sync the widget with the URL or other state.

### Interview Tip

Describe compound components as **"a parent that owns state, with children that share it implicitly through Context,"** contrast them with **configuration-prop APIs**, and mention **accessibility** and **controlled/uncontrolled** support. Naming real libraries (Radix, Headless UI, React Aria) shows practical knowledge.

## Key Takeaways

- Compound components are cooperating components that share implicit state, like `<select>`/`<option>`.
- Implement them with Context, not `cloneElement`.
- They give flexible, declarative APIs without prop explosion.
- Accessibility (roles, ids, keyboard) is part of the job.
- Support controlled and uncontrolled modes for flexibility.

## References

- [React – Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [React – cloneElement alternatives (Legacy API)](https://react.dev/reference/react/cloneElement#alternatives)
- [WAI-ARIA Authoring Practices – Tabs Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/)
- [Radix UI – Tabs](https://www.radix-ui.com/primitives/docs/components/tabs)
