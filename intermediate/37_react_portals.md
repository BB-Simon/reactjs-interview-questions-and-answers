# Question 37: What Are React Portals?

**Level:** Intermediate

**Category:** Rendering / DOM

**Difficulty:** Intermediate

## Question

What are portals in React, why are they needed for modals, tooltips and dropdowns, and how do events and context behave for components rendered through a portal?

## Answer

A **portal** renders children into a **different DOM node** than their parent component's DOM node, while keeping them in the **same place in the React tree**:

```tsx
import { createPortal } from "react-dom";

return createPortal(<Modal />, document.body);
```

Why it's needed: UI like **modals, toasts, tooltips, popovers and dropdown menus** must visually escape their container. Parent styles such as `overflow: hidden`, `z-index` stacking contexts and `transform` can **clip or hide** them. A portal moves the DOM output to a top-level node (like `document.body` or `#modal-root`) where it can sit above everything.

Important behaviors (because the portal is still part of the **React tree**):
- **Context works:** portal children read context from their React ancestors, not from their DOM location.
- **Events bubble through the React tree:** a click inside a portal **bubbles to React ancestors** (for example, the parent's `onClick`), even though the DOM node lives elsewhere.
- **State and lifecycle** belong to the component that renders the portal.

### Detailed Explanation

#### The problem portals solve

```tsx
<div style={{ overflow: "hidden", position: "relative", height: 100 }}>
  <Dropdown /> {/* menu gets clipped by overflow: hidden */}
</div>
```

Even with `position: absolute` and a high `z-index`, the menu can't escape:
- `overflow: hidden` / `auto` on an ancestor.
- A new **stacking context** (created by `transform`, `filter`, `opacity < 1`, `position` + `z-index`), which traps the `z-index`.

Rendering the menu through a portal into `document.body` avoids these ancestor constraints.

#### API

```tsx
createPortal(children, domNode, key?)
```

- `children`: anything React can render.
- `domNode`: an **existing** DOM element (it must exist when rendering).
- Returns a React node that you return from your component.

#### Event bubbling follows the React tree

```tsx
function Parent() {
  return (
    <div onClick={() => console.log("Parent saw the click")}>
      {createPortal(<button>Inside portal</button>, document.body)}
    </div>
  );
}
```

Clicking the button logs "Parent saw the click", even though in the DOM the button isn't inside the `<div>`. This lets parents handle events from their portal children consistently. It can also surprise you, for example with "click outside to close" logic. Use `event.stopPropagation()` where needed, or check whether the target is inside the portal's DOM node.

#### Accessibility responsibilities for modals

Portals solve **visual** placement only. An accessible modal also needs:
- `role="dialog"` + `aria-modal="true"` + an accessible name (`aria-labelledby`).
- **Focus moved into** the dialog on open, **trapped** inside while open, and **restored** to the trigger on close.
- **Escape** closes the dialog.
- The background made **inert** (the `inert` attribute) so screen readers and keyboard users can't reach it.

The native **`<dialog>` element** with `showModal()` provides much of this (top layer, focus handling, Escape, `::backdrop`) and avoids clipping without a portal, because it renders in the browser's **top layer**. The HTML **Popover API** (`popover` attribute) similarly handles many popover cases. Libraries like Radix UI and React Aria combine portals with full accessibility.

#### SSR considerations

`document.body` doesn't exist on the server. Render portals only on the client (for example after mount), or use a framework or library pattern that handles this.

### How It Works Behind the Scenes

1. `createPortal(children, domNode)` returns a special portal element. React creates a `HostPortal` fiber for it.
2. In the **fiber tree**, the portal stays a child of the component that rendered it, so context, state and error boundaries work normally.
3. In the **commit phase**, React inserts the portal's DOM nodes into `domNode` instead of the parent's DOM element.
4. Because React dispatches events through the fiber tree, events inside a portal bubble to React ancestors, not DOM ancestors.

### Code Example

An accessible modal using a portal, focus management and Escape handling:

```tsx
import { useEffect, useId, useRef, type ReactNode } from "react";
import { createPortal } from "react-dom";

type ModalProps = {
  isOpen: boolean;
  onClose: () => void;
  title: string;
  children: ReactNode;
};

export function Modal({ isOpen, onClose, title, children }: ModalProps) {
  const dialogRef = useRef<HTMLDivElement>(null);
  const titleId = useId();

  useEffect(() => {
    if (!isOpen) return;

    const previouslyFocused = document.activeElement as HTMLElement | null;
    dialogRef.current?.focus(); // move focus into the dialog

    const appRoot = document.getElementById("root");
    appRoot?.setAttribute("inert", ""); // make the background unreachable

    function onKeyDown(event: KeyboardEvent) {
      if (event.key === "Escape") onClose();
    }
    document.addEventListener("keydown", onKeyDown);

    return () => {
      document.removeEventListener("keydown", onKeyDown);
      appRoot?.removeAttribute("inert");
      previouslyFocused?.focus(); // restore focus to the trigger
    };
  }, [isOpen, onClose]);

  if (!isOpen) return null;

  return createPortal(
    <div className="modal-backdrop" onClick={onClose}>
      <div
        ref={dialogRef}
        role="dialog"
        aria-modal="true"
        aria-labelledby={titleId}
        tabIndex={-1}
        className="modal"
        onClick={(event) => event.stopPropagation()} // clicks inside don't reach the backdrop
      >
        <h2 id={titleId}>{title}</h2>
        {children}
        <button onClick={onClose}>Close</button>
      </div>
    </div>,
    document.body
  );
}
```

```tsx
// Usage inside a clipped container
import { useState } from "react";
import { Modal } from "./Modal";

export function ProjectCard() {
  const [open, setOpen] = useState(false);
  return (
    <div style={{ overflow: "hidden", borderRadius: 8 }}>
      <button onClick={() => setOpen(true)}>Delete project</button>
      <Modal isOpen={open} onClose={() => setOpen(false)} title="Delete project?">
        <p>This cannot be undone.</p>
        <button onClick={() => { /* delete */ setOpen(false); }}>Delete</button>
      </Modal>
    </div>
  );
}
```

### Code Explanation

- **`createPortal(..., document.body)`** places the modal's DOM at the end of `body`, so the card's `overflow: hidden` can't clip it.
- **Focus management:** on open, focus moves to the dialog (`tabIndex={-1}` makes it focusable). On close, the cleanup restores focus to whatever was focused before, usually the trigger button.
- **`inert`** on the app root (`#root`) blocks keyboard and screen-reader access to the background. The portal content lives **outside** `#root`, so it stays interactive.
- **Escape** closes the modal through a document listener, which is removed in the cleanup.
- **`stopPropagation`** on the dialog prevents inner clicks from reaching the backdrop's `onClick`. Remember that React events would also bubble to `ProjectCard`'s React ancestors.
- `onClose` is in the effect's dependencies. Callers should pass a stable function (`useCallback`), or the focus logic will re-run on each parent render. The React Compiler or `useEffectEvent` can handle this automatically.

### Visual Diagram

```mermaid
flowchart LR
    subgraph ReactTree["React tree (logical)"]
        App["App"] --> Card["ProjectCard<br/>(overflow hidden)"]
        Card --> ModalC["Modal (portal)"]
        ModalC --> Dialog["dialog content"]
    end
    subgraph DOMTree["DOM tree (physical)"]
        Body["body"] --> Root["div#root"]
        Root --> CardDom["div.card"]
        Body --> Portal["div.modal-backdrop (portal output)"]
        Portal --> DialogDom["div role=dialog"]
    end
    Dialog -. "events bubble to Card in React tree" .-> Card
    Dialog -. "DOM node lives here" .-> DialogDom
```

**Explanation:** in React's logical tree, the modal is a child of `ProjectCard`, so it gets the card's context and its React events bubble to the card. In the physical DOM, the modal is attached directly to `body`, outside the clipping container. Portals separate **logical ownership** from **physical placement**.

### Real-World Example

- Design-system **Dialog**, **Popover**, **Tooltip**, **DropdownMenu** and **Toast** components (Radix UI, MUI and Chakra all use portals).
- **Full-screen image viewers** opened from cards inside scrollable grids.
- **Embedding React into non-React pages**: rendering widgets into specific containers.

### Best Practices

- Use portals for overlays that must escape clipping and stacking contexts.
- Implement full modal accessibility: role, name, focus trap and restore, Escape, an inert background.
- Consider the native `<dialog>` element and the Popover API, or proven libraries.
- Handle SSR (render portals only on the client).
- Be deliberate about React event bubbling from portals.

### Common Mistakes

- Thinking portals change the React tree. Context and events still follow the React parent.
- Forgetting focus management and keyboard handling.
- Rendering into a DOM node that doesn't exist yet.
- "Click outside" logic that breaks because portal clicks bubble through React ancestors.
- Using `z-index: 99999` hacks instead of fixing the stacking context or using a portal or the top layer.

### Interview Tip

Explain **why** portals exist (overflow and stacking contexts), the **API**, and the key subtlety: **context and event bubbling follow the React tree, not the DOM tree**. Bonus points for **accessibility requirements** and modern native alternatives (`<dialog>`, the Popover API).

## Key Takeaways

- `createPortal` renders children into a different DOM node.
- Portals solve clipping and z-index problems for overlays.
- Context and React events follow the React tree, not the DOM tree.
- Accessible modals need focus management, Escape handling and an inert background.
- Consider native `<dialog>`, the Popover API or accessible libraries.

## References

- [React – createPortal](https://react.dev/reference/react-dom/createPortal)
- [MDN – The Dialog element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog)
- [MDN – inert](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/inert)
- [MDN – Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API)
- [WAI-ARIA Authoring Practices – Dialog (Modal) Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)
