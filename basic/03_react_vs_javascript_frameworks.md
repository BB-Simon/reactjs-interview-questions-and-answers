# Question 03: Is React a Library or a Framework? How Does It Compare to Angular, Vue and Svelte?

**Level:** Basic

**Category:** React Fundamentals

**Difficulty:** Beginner

## Question

React is often compared with Angular, Vue and Svelte. Is React a library or a framework, and what are the main differences between React and these other JavaScript UI tools?

## Answer

React calls itself a **library for building user interfaces**. It provides components, Hooks, rendering and reconciliation. It does **not** include a built-in router, HTTP client, form system or dependency injection container. Those come from the ecosystem or from a **React framework** such as Next.js or React Router (framework mode).

**Angular** is a full, opinionated **framework**: routing, forms, HTTP, dependency injection and a CLI are all included. **Vue** sits in the middle. It is a progressive framework with official router and state libraries. **Svelte** is a **compiler-based** framework that moves much of the work to build time.

The core difference is **how much is decided for you**. React gives you flexibility and composability. Full frameworks give you conventions and an integrated toolset.

### Detailed Explanation

#### Library vs framework

A common definition is about **inversion of control**:

- With a **library**, *your* code calls the library when you need it.
- With a **framework**, the *framework* calls your code and controls the structure of the app.

React is a bit of both. You write components, but React decides **when** to call them (rendering is controlled by React). That is why React is sometimes described as a "UI runtime." In interviews, the safe and accurate answer is: *"React is a UI library. For full applications, the React team recommends using it through a framework."*

#### Comparison table

| Aspect | React | Angular | Vue | Svelte |
|---|---|---|---|---|
| Type | UI library (used via frameworks for full apps) | Full framework | Progressive framework | Compiler and framework |
| Language | JavaScript/TypeScript + JSX | TypeScript (required) | JavaScript/TypeScript + templates (JSX optional) | JavaScript/TypeScript + `.svelte` files |
| Templates | JSX (JavaScript expressions) | HTML templates with directives | HTML templates with directives | HTML-like templates |
| Reactivity model | Re-render component on state change, then reconcile | Change detection (Zone.js historically, now Signals) | Fine-grained reactive proxies | Compile-time reactivity (runes in Svelte 5) |
| Data binding | One-way (two-way by pattern) | One-way and two-way (`[(ngModel)]`) | One-way and `v-model` | One-way and `bind:` |
| Routing / HTTP / forms | Ecosystem or framework | Built in | Official packages | SvelteKit |
| Learning curve | Moderate (JS-heavy) | Steeper (many concepts) | Gentle | Gentle |
| Mobile | React Native | Ionic, NativeScript | Various | Various |

#### React's distinctive design choices

1. **"It's just JavaScript."** Conditions use `if`/`&&`/ternaries, loops use `.map()`. There is no special template language. This makes React flexible, but also less guided.
2. **Re-render plus reconcile.** When state changes, the component function runs again and React compares the result with the previous output. Fine-grained systems (Vue, Svelte, Solid, Angular Signals) track exactly which values each piece of the DOM depends on. React's model is simpler to reason about, and React offsets the extra rendering work with tools like the **React Compiler**, which memoizes automatically.
3. **Composition over configuration.** Patterns like composition, custom Hooks and context replace framework features like services or directives.
4. **Server-first future.** React Server Components and Actions let frameworks render parts of the tree on the server and send less JavaScript to the client.

### How It Works Behind the Scenes

1. React's core (`react`) only defines components, elements and Hooks. The renderer (`react-dom`, React Native) applies them to a platform.
2. Routing, data loading, bundling and SSR are **not** in React itself. They come from libraries or **frameworks** (Next.js, React Router framework mode) built on top.
3. Angular ships a full framework (DI, router, forms, HTTP) with change detection. Vue and Svelte use compiler-assisted **reactivity** to track dependencies.
4. React re-runs components and diffs their output (with the React Compiler adding automatic memoization), instead of tracking fine-grained reactive dependencies.

### Code Example

The same counter in React and (for comparison) Vue:

```tsx
// React
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Clicked {count} times</button>;
}
```

```vue
<!-- Vue 3 (for comparison) -->
<script setup>
import { ref } from "vue";
const count = ref(0);
</script>

<template>
  <button @click="count++">Clicked {{ count }} times</button>
</template>
```

### Code Explanation

- In React, `count` is a plain value for the current render. To change it, you call `setCount`. React then **re-runs the whole `Counter` function** and compares the output.
- In Vue, `count` is a reactive reference. Changing `count.value` (or `count++` in the template) notifies only the parts of the template that read it.
- Both produce the same UI. The difference is the **update model**: React re-renders and diffs, while Vue tracks dependencies.

### Visual Diagram

```mermaid
flowchart LR
    subgraph ReactEco["React ecosystem (you compose)"]
        R["react + react-dom"] --> RR["Router<br/>(React Router / TanStack Router)"]
        R --> SQ["Server state<br/>(TanStack Query / RTK Query)"]
        R --> ST["Client state<br/>(Context / Zustand / Redux Toolkit)"]
        R --> FW["Frameworks<br/>(Next.js / React Router framework mode)"]
    end
    subgraph Angular["Angular (batteries included)"]
        A["@angular/core"] --- AR["Router"]
        A --- AH["HttpClient"]
        A --- AF["Forms"]
        A --- ADI["Dependency injection"]
    end
```

**Explanation:** React is the core. You (or a framework) add routing, data fetching and state management from separate, swappable libraries. Angular ships these features as one integrated package. React's approach gives flexibility. Angular's approach gives consistency.

### Real-World Example

- A startup building a highly custom product with a small team often picks React with Next.js. They get flexibility and a large hiring pool.
- An enterprise with many teams and strict conventions might pick Angular, because everything is standardized: one router, one HTTP client, one forms system.
- A content-heavy site that wants minimal JavaScript might pick Astro or SvelteKit, or Next.js with Server Components.

### Best Practices

- When comparing tools in an interview, talk about **trade-offs**, not "X is better than Y."
- If you use plain React, make deliberate, documented choices for routing, state and data fetching so that the team stays consistent.
- Prefer a React framework for full applications, as recommended by the React docs.

### Common Mistakes

- Saying "React is a framework" without any nuance, or saying "React is just a library" while ignoring that React controls when your code runs.
- Saying "React uses a Virtual DOM so it is always faster than other frameworks." Fine-grained reactive frameworks can be faster in some benchmarks. React's strength is a predictable model and a strong ecosystem.
- Saying "React has two-way data binding." It does not. Controlled inputs implement a two-way *pattern* with one-way data flow plus event handlers.

### Interview Tip

Interviewers use this question to check whether you understand **architecture trade-offs**. A great answer explains: library vs framework (inversion of control), the re-render-and-reconcile model compared with fine-grained reactivity, React's reliance on the ecosystem and frameworks, and when you might choose another tool.

## Key Takeaways

- React is a UI library. Full applications usually use a React framework.
- Angular is a complete, opinionated framework. Vue is progressive. Svelte is compiler-based.
- React re-renders components and reconciles. Others often use fine-grained reactivity.
- React's flexibility is both a strength (composition, choice) and a cost (more decisions).

## References

- [React – Creating a React App (frameworks)](https://react.dev/learn/creating-a-react-app)
- [React – Thinking in React](https://react.dev/learn/thinking-in-react)
- [React – Render and Commit](https://react.dev/learn/render-and-commit)
