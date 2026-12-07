# Question 33: What Are the Rules of Hooks?

**Level:** Basic

**Category:** Hooks

**Difficulty:** Beginner

## Question

What are the Rules of Hooks, why do they exist, and what happens if you break them?

## Answer

There are two Rules of Hooks:

1. **Only call Hooks at the top level.** Don't call Hooks inside conditions, loops, nested functions, `try/catch/finally` blocks or after an early `return`. Call them in the same order on every render.
2. **Only call Hooks from React functions.** Call them from **function components** or **custom Hooks**, never from regular JavaScript functions, class components or event handlers.

They exist because React **identifies each Hook by its call order**. React stores Hook state in an ordered list on the component. On every render, the first `useState` call gets slot 1, the second gets slot 2, and so on. If the order changes between renders (for example, because a Hook is skipped by an `if`), React gives the wrong state to the wrong Hook. That leads to bugs or the error *"Rendered fewer hooks than expected."*

The exception is the React 19 **`use`** API, which *can* be called conditionally and inside loops (but still only in components or Hooks).

The **`eslint-plugin-react-hooks`** plugin enforces these rules automatically.

### Detailed Explanation

#### Why call order matters

```tsx
function Form() {
  const [name, setName] = useState("Mary");          // Hook 1
  useEffect(() => { localStorage.setItem("name", name); }); // Hook 2
  const [surname, setSurname] = useState("Poppins"); // Hook 3
  useEffect(() => { document.title = name + " " + surname; }); // Hook 4
  // ...
}
```

React's internal list after the first render:

```text
1. state: "Mary"
2. effect: persist name
3. state: "Poppins"
4. effect: update title
```

Now suppose we break the rule:

```tsx
if (name !== "") {
  useEffect(() => { localStorage.setItem("name", name); }); // ❌ conditional Hook
}
```

If `name` becomes `""`, Hook 2 is skipped, so on that render:

```text
Call 1 useState       → slot 1 ("Mary") ✅
Call 2 useState       → slot 2 (expects an effect!) ❌ mismatch
Call 3 useEffect      → slot 3 ...
```

Every Hook after the skipped one reads the wrong slot. React throws an error or behaves incorrectly.

#### How to fix conditional logic

Move the condition **inside** the Hook:

```tsx
useEffect(() => {
  if (name !== "") {
    localStorage.setItem("name", name);
  }
}, [name]);
```

#### Early returns

```tsx
function Profile({ userId }: { userId?: string }) {
  if (!userId) return null;            // ❌ early return before a Hook
  const [tab, setTab] = useState("posts");
  // ...
}
```

```tsx
function Profile({ userId }: { userId?: string }) {
  const [tab, setTab] = useState("posts"); // ✅ Hooks first
  if (!userId) return null;                // then conditional returns
  // ...
}
```

#### Loops

Don't call a Hook for each item in a loop. Extract a component instead. Each component instance has its own Hook list:

```tsx
// ❌
items.map((item) => {
  const [open, setOpen] = useState(false);
  return <li>{item.name}</li>;
});

// ✅
function Item({ item }: { item: Item }) {
  const [open, setOpen] = useState(false);
  return <li>{item.name}</li>;
}
items.map((item) => <Item key={item.id} item={item} />);
```

#### Only from React functions

```tsx
// ❌ A regular utility function
function getUserName() {
  const user = useContext(UserContext);
  return user.name;
}

// ✅ Make it a custom Hook (name starts with "use")
function useUserName() {
  const user = useContext(UserContext);
  return user.name;
}
```

The `use` prefix is a **convention that the linter relies on**. It tells React tooling (and readers) that the function may call Hooks and must follow the rules.

#### The `use` API exception (React 19)

```tsx
import { use } from "react";

function Message({ show }: { show: boolean }) {
  if (show) {
    const theme = use(ThemeContext); // ✅ allowed: `use` can be conditional
    return <p className={theme}>Hello</p>;
  }
  return null;
}
```

`use` is not identified by call order in the same way, so it is allowed in conditions and loops.

#### Related purity rules

The React docs group the Rules of Hooks with other **Rules of React**:
- Components and Hooks must be **pure** (no side effects during render).
- Never call component functions directly (`{MyComponent()}`). Render them with JSX.
- Never pass Hooks around as regular values or call them dynamically.
- Props, state and Hook return values are **immutable**.

The **React Compiler** depends on these rules to optimize your code safely.

### How It Works Behind the Scenes

1. React identifies Hooks by **call order**, not by name. The first `useState` call always maps to slot 1, the second to slot 2, and so on.
2. If a Hook is skipped conditionally, every later Hook reads the wrong slot, so state gets mixed up or React throws "Rendered fewer hooks than expected."
3. Hooks only work while React is rendering a component, because only then is there a current fiber to attach data to.
4. The `eslint-plugin-react-hooks` rules check these constraints statically. The React Compiler relies on them too.

### Code Example

A component with a common violation, and its fix:

```tsx
import { useEffect, useState } from "react";

// ❌ Broken: Hook inside a condition and after an early return
function SearchResultsBroken({ query }: { query: string }) {
  if (query.length === 0) {
    return <p>Type to search</p>;
  }
  const [results, setResults] = useState<string[]>([]);
  useEffect(() => {
    // fetch results...
  }, [query]);
  return <ul>{results.map((r) => <li key={r}>{r}</li>)}</ul>;
}

// ✅ Fixed: all Hooks at the top level, conditions inside or after them
function SearchResults({ query }: { query: string }) {
  const [results, setResults] = useState<string[]>([]);

  useEffect(() => {
    if (query.length === 0) {
      setResults([]);
      return;
    }
    const controller = new AbortController();
    fetch(`/api/search?q=${encodeURIComponent(query)}`, { signal: controller.signal })
      .then((response) => response.json())
      .then((data: string[]) => setResults(data))
      .catch(() => {});
    return () => controller.abort();
  }, [query]);

  if (query.length === 0) return <p>Type to search</p>;
  return <ul>{results.map((result) => <li key={result}>{result}</li>)}</ul>;
}

export { SearchResults, SearchResultsBroken };
```

### Code Explanation

- **Broken version:** when `query` changes from `"re"` to `""`, the component returns **before** calling `useState` and `useEffect`. React sees fewer Hooks than in the previous render and throws *"Rendered fewer hooks than expected."*
- **Fixed version:** `useState` and `useEffect` are **always** called, in the same order. The condition moved **inside** the effect (to skip fetching) and the early return moved **after** all Hooks.
- The effect also aborts outdated requests in its cleanup.

### Visual Diagram

```mermaid
flowchart LR
    subgraph R1["Render 1 (query = 're')"]
        A1["useState → slot 1"] --> A2["useEffect → slot 2"]
    end
    subgraph R2Bad["Render 2 broken (query = '')"]
        B1["early return<br/>0 Hooks called"]
    end
    subgraph R2Good["Render 2 fixed (query = '')"]
        C1["useState → slot 1"] --> C2["useEffect → slot 2"]
    end
    R1 -->|"Hook count changes: error"| R2Bad
    R1 -->|"Same order: works"| R2Good
```

**Explanation:** React matches Hooks to stored state by position. In the broken version, the number and order of Hook calls change between renders, so React can't match them. In the fixed version, every render calls the same Hooks in the same order, and only the *logic inside* them changes.

### Real-World Example

Rules of Hooks violations often appear during refactors, for example when someone adds an early "loading" return at the top of a component that already has Hooks below it. Teams prevent this with `eslint-plugin-react-hooks` in CI, and frameworks such as Next.js and Vite templates include it by default.

### Best Practices

- Put all Hook calls at the **top** of the component, before any conditional returns.
- Move conditions **inside** effects and callbacks.
- Extract components to use Hooks per list item.
- Name custom Hooks with the `use` prefix.
- Enable `eslint-plugin-react-hooks` (`rules-of-hooks` and `exhaustive-deps`) and treat violations as errors.

### Common Mistakes

- Early returns before Hooks.
- Hooks inside `if`, `for`, `switch` or event handlers.
- Calling Hooks from utility functions that don't start with `use`.
- Calling a component as a function (`Avatar()`), which attaches its Hooks to the parent.

### Interview Tip

State both rules, then explain **why**: Hooks are stored in an **ordered list** and matched by **call order**. A concrete example of how skipping one Hook shifts all the others is very convincing. Mention the linter, and the React 19 `use` exception.

## Key Takeaways

- Call Hooks only at the top level, in the same order every render.
- Call Hooks only from function components and custom Hooks.
- React identifies Hooks by call order. Breaking the rules mixes up state.
- Put conditions inside Hooks, not around them.
- `use` is the only Hook-like API that can be called conditionally.

## References

- [React – Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [React – Rules of React](https://react.dev/reference/rules)
- [React – State: A Component's Memory (how React knows which state to return)](https://react.dev/learn/state-a-components-memory#how-does-react-know-which-state-to-return)
- [React – use](https://react.dev/reference/react/use)
- [eslint-plugin-react-hooks](https://www.npmjs.com/package/eslint-plugin-react-hooks)
