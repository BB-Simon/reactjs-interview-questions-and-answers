# Question 32: How Do You Build Accessibility into a React Application's Architecture?

**Level:** Advanced

**Category:** Accessibility

**Difficulty:** Senior

## Question

How do you make accessibility (a11y) a systematic part of a large React application rather than an afterthought? Cover semantic HTML, ARIA, focus management in SPAs, accessible design-system components, live announcements, testing and team processes.

## Answer

Accessibility at scale is an **architectural concern**: if the building blocks are accessible and the process catches regressions, every feature inherits accessibility. Key layers:

1. **Semantic HTML first:** native elements (`button`, `a`, `label`, `input`, `nav`, `main`, headings, `dialog`, lists, tables) provide roles, keyboard behavior and screen reader support for free. **"No ARIA is better than bad ARIA."**
2. **Accessible design-system primitives:** build or adopt components (Radix, React Aria, Headless UI, Ariakit) that implement **WAI-ARIA Authoring Practices** patterns (dialogs, menus, comboboxes, tabs) with correct roles, states, keyboard interaction and focus management. Feature teams compose these instead of building widgets from `div`s.
3. **SPA-specific concerns:**
   - **Route changes:** update `document.title`, move focus to the main heading or content, and/or announce the new page.
   - **Focus management** for dialogs (trap, restore), deleted items, inline errors and dynamic content.
   - **Live regions** (`aria-live`) to announce async results (search results count, save confirmations, errors).
   - **Loading states** communicated accessibly (`aria-busy`, status messages).
4. **Forms:** labels, error messages linked with `aria-describedby`, `aria-invalid`, focus the first error, don't rely on color alone.
5. **Visual design:** color contrast (WCAG AA: 4.5:1 for text), visible focus indicators (`:focus-visible`), respect `prefers-reduced-motion`, support zoom and text resizing (relative units), target sizes.
6. **Testing:** `eslint-plugin-jsx-a11y`, RTL queries by role (tests fail if roles/names are missing), **axe** in unit/E2E tests (`vitest-axe`/`jest-axe`, `@axe-core/playwright`), Storybook a11y addon, plus **manual** keyboard and screen reader testing (NVDA, JAWS, VoiceOver, TalkBack).
7. **Process:** WCAG 2.2 AA as the target, accessibility acceptance criteria in tickets, design reviews, audits, and ownership (a11y champions). Legal requirements (ADA, European Accessibility Act from June 2025, Section 508) make this a business requirement too.

### Detailed Explanation

#### Semantic HTML vs `div` soup

```tsx
// ❌ Not focusable, no role, no keyboard support, no name for screen readers
<div className="btn" onClick={save}>Save</div>

// ✅ Focusable, Enter/Space work, role "button", accessible name "Save"
<button type="button" onClick={save}>Save</button>
```

#### Accessible names

Every interactive element needs a name: visible text, `<label>`, `aria-label`, or `aria-labelledby`. Icon-only buttons need `aria-label`. Images need `alt` (empty `alt=""` for decorative ones).

#### Route change announcements

Server-rendered multi-page sites get page-load announcements automatically; SPAs don't. Pattern:

```tsx
function RouteAnnouncer() {
  const location = useLocation();
  const headingRef = useRef<HTMLHeadingElement>(null);
  useEffect(() => {
    headingRef.current?.focus();          // focus the page's main heading on navigation
  }, [location.pathname]);
  ...
}
```

Some frameworks (Next.js) include a route announcer. Always set a unique `document.title` per page (React 19 lets you render `<title>` inside components; it's hoisted to `<head>`).

#### Live regions

```tsx
<div role="status" aria-live="polite">{resultsCount} results</div>     // non-urgent
<div role="alert">{errorMessage}</div>                                  // urgent (assertive)
```

The live region element must exist in the DOM **before** its content changes, or announcements may be missed.

#### Focus management rules

- Dialog open → focus inside; Tab cycles inside; Escape closes; focus returns to the trigger.
- Item deleted → move focus to a logical neighbor or the list heading.
- Form submit failed → focus the error summary or first invalid field.
- Content loaded via "Load more" → keep focus position, announce new items.
- Never remove focus outlines without a visible replacement (`:focus-visible`).

#### `inert` and modal backgrounds

The `inert` attribute makes background content unfocusable and hidden from assistive technology while a modal is open (native `<dialog>` with `showModal()` does this automatically).

#### Testing pyramid for a11y

| Level | Tool | Catches |
|---|---|---|
| Lint | `eslint-plugin-jsx-a11y` | Missing alt, invalid ARIA, click handlers on non-interactive elements |
| Unit/integration | RTL `getByRole` + `axe` | Missing names/roles, ARIA misuse in rendered output |
| Component catalog | Storybook a11y addon | Contrast, ARIA issues per component state |
| E2E | Playwright + `@axe-core/playwright`, keyboard flows | Page-level issues, focus traps, navigation |
| Manual | Keyboard-only, screen readers, zoom 200–400% | Real usability (automated tools catch roughly 30–50% of issues) |

### How It Works Behind the Scenes

1. Browsers build an **accessibility tree** from the DOM (roles, names, states). Screen readers read that tree, not your React components.
2. Semantic elements provide roles and keyboard behavior natively. ARIA attributes only change what the accessibility tree reports.
3. Live regions notify assistive technology when their text content changes. That's why the region must exist before the content updates.
4. Focus is a DOM state: React only changes it when you call `.focus()` through refs. Route changes in SPAs don't move focus automatically.

### Code Example

Accessible SPA infrastructure: route focus management, a global announcer, and an automated axe test:

```tsx
// a11y/Announcer.tsx — a global polite live region with a Hook to announce messages
import { createContext, use, useCallback, useState, type ReactNode } from "react";

const AnnouncerContext = createContext<((message: string) => void) | null>(null);

export function AnnouncerProvider({ children }: { children: ReactNode }) {
  const [message, setMessage] = useState("");

  const announce = useCallback((text: string) => {
    setMessage("");                       // clear first so repeated messages are re-announced
    requestAnimationFrame(() => setMessage(text));
  }, []);

  return (
    <AnnouncerContext value={announce}>
      {children}
      {/* Rendered once, always present in the DOM, visually hidden */}
      <div role="status" aria-live="polite" aria-atomic="true" className="visually-hidden">
        {message}
      </div>
    </AnnouncerContext>
  );
}

export function useAnnounce() {
  const announce = use(AnnouncerContext);
  if (!announce) throw new Error("useAnnounce must be used within <AnnouncerProvider>.");
  return announce;
}
```

```tsx
// a11y/PageHeading.tsx — focus the main heading on route change and set the title
import { useEffect, useRef, type ReactNode } from "react";
import { useLocation } from "react-router";

export function PageHeading({ title, children }: { title: string; children?: ReactNode }) {
  const ref = useRef<HTMLHeadingElement>(null);
  const { pathname } = useLocation();

  useEffect(() => {
    ref.current?.focus({ preventScroll: false });
  }, [pathname]);

  return (
    <>
      <title>{`${title} · Acme`}</title> {/* React 19 hoists <title> into <head> */}
      <h1 ref={ref} tabIndex={-1} className="page-heading">
        {children ?? title}
      </h1>
    </>
  );
}
```

```tsx
// features/search/SearchResults.tsx — announcing async results
import { useEffect } from "react";
import { useAnnounce } from "@/a11y/Announcer";
import { PageHeading } from "@/a11y/PageHeading";

export function SearchResults({ query, results, isPending }: { query: string; results: string[]; isPending: boolean }) {
  const announce = useAnnounce();

  useEffect(() => {
    if (!isPending) announce(`${results.length} results for ${query}`);
  }, [isPending, results.length, query, announce]);

  return (
    <main aria-busy={isPending}>
      <PageHeading title={`Search: ${query}`} />
      <ul aria-label="Search results">
        {results.map((r) => <li key={r}>{r}</li>)}
      </ul>
    </main>
  );
}
```

```css
/* Visually hidden but available to screen readers */
.visually-hidden {
  position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px;
  overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; border: 0;
}
.page-heading:focus { outline: none; }               /* programmatic focus target */
.page-heading:focus-visible { outline: 2px solid; }  /* but keyboard users still see it */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
```

```tsx
// SearchResults.a11y.test.tsx — automated checks with axe
import { render } from "@testing-library/react";
import { MemoryRouter } from "react-router";
import { axe } from "vitest-axe";
import { expect, it } from "vitest";
import { AnnouncerProvider } from "@/a11y/Announcer";
import { SearchResults } from "./SearchResults";

it("has no detectable accessibility violations", async () => {
  const { container } = render(
    <MemoryRouter>
      <AnnouncerProvider>
        <SearchResults query="react" results={["React docs", "React Router"]} isPending={false} />
      </AnnouncerProvider>
    </MemoryRouter>
  );
  expect(await axe(container)).toHaveNoViolations();
});
```

### Code Explanation

- **`AnnouncerProvider`** renders **one** persistent polite live region and exposes `announce()`. Clearing then setting the message (in the next frame) ensures repeated identical messages are announced again.
- **`PageHeading`** sets the document title via React 19's `<title>` hoisting and focuses the `h1` on every route change, so screen reader users hear the new page name and keyboard focus starts at the new content (instead of staying on the clicked link). `tabIndex={-1}` allows programmatic focus without adding it to the Tab order.
- **`SearchResults`** announces the result count after loading and marks the region `aria-busy` while pending.
- **CSS:** `.visually-hidden` hides the live region visually; `:focus-visible` keeps visible focus for keyboard users; `prefers-reduced-motion` disables animations for users who request it.
- **The axe test** catches common violations automatically (requires `vitest-axe` matchers set up). Manual testing is still necessary.

### Visual Diagram

```mermaid
flowchart TD
    subgraph Foundation
        Sem["Semantic HTML"]
        DS["Accessible design-system primitives<br/>(ARIA patterns, keyboard, focus)"]
        Tokens["Contrast-safe tokens, focus styles,<br/>reduced motion"]
    end
    subgraph AppInfra["App infrastructure"]
        Route["Route change: title + focus heading"]
        Live["Global live region announcer"]
        Forms["Form errors: describedby, focus first error"]
    end
    subgraph Quality["Quality gates"]
        Lint["eslint-plugin-jsx-a11y"]
        Unit["RTL getByRole + axe"]
        E2E["Playwright + axe, keyboard flows"]
        Manual["Screen reader and keyboard audits"]
    end
    Foundation --> Features["Feature teams compose accessible building blocks"]
    AppInfra --> Features
    Features --> Quality
    Quality -->|"regressions block merge"| Features
```

**Explanation:** accessibility starts with semantic HTML, accessible design-system primitives and accessible visual tokens. App-level infrastructure handles SPA-specific needs like route changes and announcements. Feature teams build on these foundations, and automated and manual quality gates catch regressions before they ship.

### Real-World Example

A government services portal failed an accessibility audit with 300+ issues: custom `div` dropdowns, missing labels, no focus management on route changes. The team replaced custom widgets with React Aria-based design-system components, added a route announcer and focus management, added `jsx-a11y` linting and axe checks in CI, and trained teams. The follow-up audit found fewer than 20 issues, mostly content-related, and new regressions were caught in pull requests.

### Best Practices

- Use semantic HTML first; add ARIA only when needed and correctly.
- Build the design system on proven accessible primitives.
- Manage focus on route changes, dialogs, deletions and errors.
- Announce async changes with live regions.
- Meet contrast requirements, show focus, respect reduced motion.
- Automate checks (lint, axe) and do regular manual testing with assistive technology.
- Include accessibility in definitions of done and design reviews.

### Common Mistakes

- Clickable `div`s and spans.
- Icon buttons without accessible names.
- Removing focus outlines.
- Live regions created at the same time as their content (not announced).
- Relying only on automated tools.
- Adding ARIA roles that contradict native semantics.

### Interview Tip

Frame accessibility as **architecture + process**: semantic foundations, accessible primitives, SPA-specific infrastructure (focus, titles, announcements), quality gates, and team practices. Mention **WCAG 2.2 AA**, specific tools (`jsx-a11y`, axe, screen readers) and **legal context** for a well-rounded senior answer.

## Key Takeaways

- Accessibility scales through accessible building blocks and automated gates.
- Semantic HTML provides most accessibility for free; ARIA fills gaps.
- SPAs must manage route announcements, focus and live updates explicitly.
- Combine linting, role-based tests, axe and manual assistive technology testing.
- Make accessibility part of the definition of done.

## References

- [React – Accessibility (react-dom components)](https://react.dev/reference/react-dom/components#common-props)
- [React – `<title>`](https://react.dev/reference/react-dom/components/title)
- [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [W3C – WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [MDN – ARIA live regions](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Live_Regions)
- [eslint-plugin-jsx-a11y](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y)
- [Deque – axe-core](https://github.com/dequelabs/axe-core)
- [React Aria](https://react-spectrum.adobe.com/react-aria/)
