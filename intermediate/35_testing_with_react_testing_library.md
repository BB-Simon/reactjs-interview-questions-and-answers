# Question 35: How Do You Test React Components with React Testing Library?

**Level:** Intermediate

**Category:** Testing

**Difficulty:** Intermediate

## Question

How do you test React components? What is React Testing Library's philosophy, which queries should you prefer, how do you simulate user interactions, test async behavior and mock APIs?

## Answer

**React Testing Library (RTL)** tests components **the way users use them**: by rendering them into a DOM (jsdom or a real browser), **finding elements by accessible roles, labels and text**, **interacting** with them, and **asserting on visible output**. Its guiding principle:

> "The more your tests resemble the way your software is used, the more confidence they can give you."

So RTL **avoids testing implementation details**: no inspecting component state, no calling instance methods, no relying on CSS class names. Tests survive refactors and catch real bugs, including accessibility problems.

A typical stack:
- **Test runner:** **Vitest** (common with Vite) or **Jest**.
- **Rendering and queries:** `@testing-library/react`.
- **User interactions:** `@testing-library/user-event` (realistic typing, clicking, keyboard).
- **Matchers:** `@testing-library/jest-dom` (`toBeInTheDocument`, `toBeDisabled`...).
- **API mocking:** **MSW (Mock Service Worker)**, which intercepts network requests.

**Query priority** (most to least preferred): `getByRole` → `getByLabelText` → `getByPlaceholderText` → `getByText` → `getByDisplayValue` → `getByAltText` / `getByTitle` → `getByTestId` (last resort).

### Detailed Explanation

#### Query types

| Prefix | Returns | Throws if missing? | Use for |
|---|---|---|---|
| `getBy…` | The element | ✅ Yes | Elements that should be there now |
| `queryBy…` | The element or `null` | ❌ No | Asserting **absence** |
| `findBy…` | A Promise of the element | ✅ Rejects after a timeout | Elements that appear **asynchronously** |
| `…AllBy…` | Arrays | | Multiple elements |

```tsx
screen.getByRole("button", { name: /save/i });
screen.queryByText(/error/i);              // expect(...).not.toBeInTheDocument()
await screen.findByRole("heading", { name: /welcome/i });
```

`getByRole` with `name` doubles as an **accessibility check**: if a button has no accessible name, the test can't find it.

#### User interactions: `userEvent` over `fireEvent`

```tsx
const user = userEvent.setup();
await user.type(screen.getByLabelText(/email/i), "ada@example.com");
await user.click(screen.getByRole("button", { name: /sign up/i }));
await user.keyboard("{Escape}");
```

`userEvent` simulates full interactions (focus, keydown, input, keyup, click sequences). `fireEvent` dispatches single DOM events and is lower level.

#### Async behavior

- `await screen.findBy…` waits for elements to appear.
- `await waitFor(() => expect(...))` retries an assertion until it passes or times out.
- `waitForElementToBeRemoved` waits for loading indicators to disappear.
- RTL wraps renders and events in `act()` for you. Warnings about `act(...)` usually mean you aren't awaiting an async update. (In React 19, `act` is imported from `react`, not `react-dom/test-utils`.)

#### Mocking APIs with MSW

MSW intercepts `fetch` at the network level, so the component's real data-fetching code (including TanStack Query) runs unchanged:

```ts
import { http, HttpResponse } from "msw";
import { setupServer } from "msw/node";

export const server = setupServer(
  http.get("/api/users", () => HttpResponse.json([{ id: 1, name: "Ada" }]))
);
```

#### Testing components that need providers

Create a custom `renderWithProviders` that wraps components in a `QueryClientProvider` (with retries disabled), the router (`MemoryRouter`) and theme or auth providers.

#### Testing custom Hooks

`renderHook` from RTL renders a Hook inside a test component:

```tsx
const { result } = renderHook(() => useCounter(5));
act(() => result.current.increment());
expect(result.current.count).toBe(6);
```

Prefer testing Hooks **through components** when practical.

#### What to test

- ✅ Rendering for given props and data (including loading, error and empty states).
- ✅ User flows: typing, submitting, navigation, keyboard use.
- ✅ Callbacks being called with the correct arguments.
- ✅ Accessibility: roles, names, focus management.
- ❌ Internal state values, Hook call counts, private functions, snapshot dumps of large trees.

### How It Works Behind the Scenes

1. `render` mounts the component with `createRoot` into a container attached to jsdom's `document.body`.
2. Queries search the DOM, using the accessibility tree for `getByRole` (roles and accessible names), like assistive technology does.
3. `userEvent` dispatches realistic sequences of DOM events. RTL wraps updates in `act()`, so React finishes rendering and effects before assertions.
4. `findBy` and `waitFor` poll the DOM until the assertion passes or a timeout is reached, handling async updates.

### Code Example

Component under test:

```tsx
// UserSearch.tsx
import { useState } from "react";
import { useQuery } from "@tanstack/react-query";

type User = { id: number; name: string };

export function UserSearch({ onSelect }: { onSelect: (user: User) => void }) {
  const [query, setQuery] = useState("");
  const { data, isPending, isError } = useQuery({
    queryKey: ["users", query],
    queryFn: async (): Promise<User[]> => {
      const response = await fetch(`/api/users?q=${encodeURIComponent(query)}`);
      if (!response.ok) throw new Error("Request failed");
      return response.json();
    },
    enabled: query.length >= 2,
  });

  return (
    <div>
      <label htmlFor="user-search">Search users</label>
      <input id="user-search" value={query} onChange={(e) => setQuery(e.target.value)} />
      {query.length >= 2 && isPending && <p>Searching…</p>}
      {isError && <p role="alert">Could not load users.</p>}
      <ul>
        {data?.map((user) => (
          <li key={user.id}>
            <button onClick={() => onSelect(user)}>{user.name}</button>
          </li>
        ))}
      </ul>
      {data?.length === 0 && <p>No users found.</p>}
    </div>
  );
}
```

Tests:

```tsx
// UserSearch.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { http, HttpResponse } from "msw";
import { setupServer } from "msw/node";
import { afterAll, afterEach, beforeAll, describe, expect, it, vi } from "vitest";
import { UserSearch } from "./UserSearch";

const server = setupServer(
  http.get("/api/users", ({ request }) => {
    const q = new URL(request.url).searchParams.get("q") ?? "";
    const users = [{ id: 1, name: "Ada Lovelace" }, { id: 2, name: "Alan Turing" }];
    return HttpResponse.json(users.filter((u) => u.name.toLowerCase().includes(q.toLowerCase())));
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

function renderWithClient(ui: React.ReactElement) {
  const client = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(<QueryClientProvider client={client}>{ui}</QueryClientProvider>);
}

describe("UserSearch", () => {
  it("shows matching users and calls onSelect when one is clicked", async () => {
    const user = userEvent.setup();
    const onSelect = vi.fn();
    renderWithClient(<UserSearch onSelect={onSelect} />);

    await user.type(screen.getByLabelText(/search users/i), "ada");

    const result = await screen.findByRole("button", { name: "Ada Lovelace" });
    expect(screen.queryByRole("button", { name: "Alan Turing" })).not.toBeInTheDocument();

    await user.click(result);
    expect(onSelect).toHaveBeenCalledWith({ id: 1, name: "Ada Lovelace" });
  });

  it("shows an empty state when nothing matches", async () => {
    const user = userEvent.setup();
    renderWithClient(<UserSearch onSelect={vi.fn()} />);

    await user.type(screen.getByLabelText(/search users/i), "zz");

    expect(await screen.findByText(/no users found/i)).toBeInTheDocument();
  });

  it("shows an error message when the request fails", async () => {
    server.use(http.get("/api/users", () => new HttpResponse(null, { status: 500 })));
    const user = userEvent.setup();
    renderWithClient(<UserSearch onSelect={vi.fn()} />);

    await user.type(screen.getByLabelText(/search users/i), "ad");

    expect(await screen.findByRole("alert")).toHaveTextContent(/could not load users/i);
  });
});
```

### Code Explanation

- **MSW server:** a realistic API handler that filters users by `q`. `server.use(...)` overrides it for the error test. `resetHandlers` restores the defaults after each test.
- **`renderWithClient`:** a fresh `QueryClient` per test (no shared cache between tests), with **retries disabled** so error tests fail fast.
- **Test 1:** types like a real user, waits for the result with `findByRole`, asserts that the other user is **absent** with `queryByRole`, clicks and checks the callback arguments.
- **Test 2:** covers the empty state.
- **Test 3:** covers the error state through the accessible `role="alert"`.
- No test reads component state or mocks `useQuery`. They exercise the real component, the real data library and a simulated network.
- `toBeInTheDocument` and `toHaveTextContent` come from `@testing-library/jest-dom` (set up in the test setup file).

### Visual Diagram

```mermaid
sequenceDiagram
    participant T as Test (Vitest)
    participant U as userEvent
    participant C as UserSearch (rendered in jsdom)
    participant Q as TanStack Query
    participant M as MSW (mock network)

    T->>C: render with QueryClientProvider
    T->>U: type "ada" into labelled input
    U->>C: keyboard and input events
    C->>Q: useQuery with key users, ada
    Q->>M: fetch /api/users?q=ada
    M-->>Q: JSON with Ada Lovelace
    Q-->>C: data, re-render list
    T->>C: findByRole button "Ada Lovelace"
    T->>U: click result
    C->>T: onSelect called with Ada
```

**Explanation:** the test drives the component through realistic user events. The component runs its real logic, including the data library, while MSW answers network requests. The test only checks **what a user could observe** (elements by role and name) and the **public outputs** (callbacks).

### Real-World Example

A team's tests broke every time they refactored component internals, because they used Enzyme to test state and methods. After moving to RTL + MSW, the tests focused on behavior, refactors stopped breaking tests, and several accessibility bugs (buttons without names, unlabeled inputs) were found because `getByRole` couldn't locate the elements.

### Best Practices

- Query by **role and accessible name** first.
- Use **`userEvent`** for interactions, and `await` them.
- Use **`findBy`/`waitFor`** for async UI. Avoid arbitrary `setTimeout` waits.
- Mock the **network** (MSW), not your own modules or Hooks.
- Create custom render helpers for providers, with a fresh `QueryClient` per test.
- Test loading, empty, error and success states.
- Keep tests independent. Reset handlers and state between tests.

### Common Mistakes

- Testing implementation details (state, internal functions, class names).
- Overusing `getByTestId`.
- Forgetting `await` with `userEvent` or `findBy`, which produces `act()` warnings and flaky tests.
- Sharing one `QueryClient` across tests, so cached data leaks between tests.
- Large snapshot tests that nobody reviews.

### Interview Tip

Lead with the **philosophy** (test like a user, avoid implementation details), the **query priority** (`getByRole` first), **`userEvent`**, **async utilities** and **MSW**. Mentioning **custom render with providers** and **disabling retries** shows hands-on experience.

## Key Takeaways

- RTL tests components through the DOM, the way users interact with them.
- Prefer `getByRole` with accessible names. Use `queryBy` for absence and `findBy` for async UI.
- Use `userEvent` for realistic interactions.
- Mock APIs at the network level with MSW.
- Test all UI states and public behavior, not internals.

## References

- [Testing Library – Guiding Principles](https://testing-library.com/docs/guiding-principles)
- [Testing Library – Query Priority](https://testing-library.com/docs/queries/about/#priority)
- [Testing Library – user-event](https://testing-library.com/docs/user-event/intro)
- [React Testing Library – API (render, renderHook)](https://testing-library.com/docs/react-testing-library/api)
- [MSW – Mock Service Worker](https://mswjs.io/docs/)
- [Vitest – Getting Started](https://vitest.dev/guide/)
- [React – act](https://react.dev/reference/react/act)
