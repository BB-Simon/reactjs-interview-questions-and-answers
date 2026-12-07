# React.js Interview Questions & Answers

**A complete interview preparation library, from junior fundamentals to senior and staff-level React architecture.**

![Questions](https://img.shields.io/badge/questions-111-blue) ![React](https://img.shields.io/badge/React-19.x-61dafb) ![TypeScript](https://img.shields.io/badge/TypeScript-examples-3178c6) ![Diagrams](https://img.shields.io/badge/diagrams-Mermaid-ff3670)

---

## Introduction

This repository contains **111 in-depth React interview questions**, each in its own Markdown file. Each answer explains **what** a concept is, **why** it exists, **how it works behind the scenes**, and **how it is used in real production applications**.

Every question follows the same structure:

1. **Question**: the question as an interviewer would ask it
2. **Answer**: a concise answer you could say out loud
3. **Detailed Explanation**: the full picture, with tables and comparisons
4. **How It Works Behind the Scenes**: the internal mechanics, step by step
5. **Code Example**: modern React 19 + TypeScript code
6. **Code Explanation**: a walkthrough of the code
7. **Visual Diagram**: a Mermaid diagram (rendered by GitHub) plus an explanation
8. **Real-World Example**: how the concept shows up in production apps
9. **Best Practices** and **Common Mistakes**
10. **Interview Tip**: what interviewers are really checking
11. **Key Takeaways** and **References** to official documentation

All content targets **modern React (19.x)**: function components, Hooks, TypeScript, Server Components, Actions, the React Compiler and current ecosystem libraries. Legacy and deprecated APIs (class lifecycles, `forwardRef`, `ReactDOM.render`, Create React App, Recoil and others) are covered where interviews still ask about them, and are clearly marked as legacy, deprecated or removed.

## Purpose

- **Prepare for React interviews** at every level: junior, mid, senior and staff.
- **Understand React deeply**: rendering, reconciliation, Fiber, concurrency, Suspense, hydration and Server Components, not just APIs.
- **Learn production patterns**: state management, data fetching, performance, testing, accessibility, security and architecture.
- **Serve as a reference** for engineers and interviewers. The questions also work as an interview question bank.

## Folder Structure

```text
react-interview-questions-and-answers/
├── README.md                 ← you are here
├── basic/                    ← 35 questions: fundamentals
│   ├── 01_what_is_react.md
│   ├── ...
│   └── 35_react_best_practices_for_beginners.md
├── intermediate/             ← 37 questions: internals, Hooks in depth, patterns, ecosystem
│   ├── 01_how_react_rendering_works.md
│   ├── ...
│   └── 37_react_portals.md
└── advance/                  ← 39 questions: architecture, concurrency, server rendering, scale
    ├── 01_react_fiber_architecture_in_depth.md
    ├── ...
    └── 39_architecture_tradeoffs_production.md
```

## Question Counts

| Level | Folder | Questions | Focus |
|---|---|---|---|
| Basic | [`basic/`](basic/) | **35** | JSX, components, props, state, Hooks basics, events, lists, forms, routing, context |
| Intermediate | [`intermediate/`](intermediate/) | **37** | Rendering internals, memoization, effects, custom Hooks, Context, Redux Toolkit, TanStack Query, Suspense, patterns, testing |
| Advanced | [`advance/`](advance/) | **39** | Fiber and lanes, concurrent rendering, Server Components, streaming, hydration, architecture, caching, security, the React Compiler, system design |
| **Total** | | **111** | |

## Learning Roadmap

```mermaid
flowchart LR
    subgraph B["Basic"]
        B1["JSX and components"] --> B2["Props and state"]
        B2 --> B3["Events, lists, keys, forms"]
        B3 --> B4["useState, useEffect, rules of Hooks"]
        B4 --> B5["Context, routing, data fetching"]
    end
    subgraph I["Intermediate"]
        I1["Rendering, Virtual DOM, reconciliation, Fiber"] --> I2["Effects, memoization, refs, custom Hooks"]
        I2 --> I3["State management: Context, Redux Toolkit"]
        I3 --> I4["Server state: TanStack Query"]
        I4 --> I5["Suspense, error boundaries, code splitting"]
        I5 --> I6["Patterns, forms, routing, testing, performance"]
    end
    subgraph A["Advanced"]
        A1["Fiber in depth, concurrent rendering, transitions"] --> A2["Suspense architecture, streaming"]
        A2 --> A3["Server Components, hydration, rendering strategies"]
        A3 --> A4["State and caching architecture"]
        A4 --> A5["Performance, memory, races"]
        A5 --> A6["Patterns, a11y, security, testing, TypeScript"]
        A6 --> A7["Large-scale architecture and system design"]
    end
    B5 --> I1
    I6 --> A1
```

The roadmap moves from **using React** (Basic), to **understanding how React works and using its ecosystem well** (Intermediate), to **designing and scaling React systems** (Advanced).

## How to Study

1. **Go level by level.** Even experienced developers should skim the Basic level: interviewers often probe fundamentals deeply ("what exactly happens when state updates?").
2. **Answer first, then read.** Read only the question, answer it out loud or in writing, then compare with the **Answer** section.
3. **Run the code.** Paste examples into a Vite + React + TypeScript project (`npm create vite@latest`) and experiment: break things on purpose, then fix them.
4. **Redraw the diagrams.** If you can sketch the diagram from memory, you understand the concept.
5. **Use the Interview Tip sections** to learn what a strong answer includes, and practice explaining trade-offs.
6. **Follow the references.** The official React docs ([react.dev](https://react.dev)) are the source of truth.
7. **Revisit with spaced repetition.** Return to the Key Takeaways of each file after a few days.
8. **For senior and staff interviews,** practice the Advanced architecture questions as **system design** exercises: clarify requirements, propose an architecture, discuss trade-offs.

## Recommended Study Order

| Week | Focus | Files |
|---|---|---|
| 1 | Fundamentals | `basic/01`–`basic/19` |
| 2 | Forms, composition, Hooks, context, routing | `basic/20`–`basic/35` |
| 3 | Rendering internals and Hooks in depth | `intermediate/01`–`intermediate/16` |
| 4 | State management and data fetching | `intermediate/17`–`intermediate/25` |
| 5 | Suspense, patterns, forms, routing, testing, performance | `intermediate/26`–`intermediate/37` |
| 6 | Internals and concurrency | `advance/01`–`advance/07` |
| 7 | Server rendering and Server Components | `advance/08`–`advance/15` |
| 8 | Architecture, state and caching | `advance/16`–`advance/23` |
| 9 | Performance, reliability, patterns | `advance/24`–`advance/31` |
| 10 | Accessibility, security, testing, TypeScript, tooling, system design | `advance/32`–`advance/39` |

**Short on time?** Interview in a few days? Prioritize: `basic/14`, `basic/15`, `basic/19`, `basic/33`, `intermediate/01`, `intermediate/05`, `intermediate/09`–`intermediate/13`, `intermediate/22`, `intermediate/23`, `intermediate/28`, `advance/04`, `advance/05`, `advance/09`, `advance/19`, `advance/39`.

## All Questions

### Basic (35 questions)

_Junior / fundamentals_

| # | Question | Category |
|---|---|---|
| 01 | [What is React.js?](basic/01_what_is_react.md) | React Fundamentals |
| 02 | [Why Do We Use React?](basic/02_why_use_react.md) | React Fundamentals |
| 03 | [Is React a Library or a Framework? How Does It Compare to Angular, Vue and Svelte?](basic/03_react_vs_javascript_frameworks.md) | React Fundamentals |
| 04 | [What Is the Difference Between a Single-Page Application (SPA) and a Multi-Page Application (MPA)?](basic/04_spa_vs_mpa.md) | React Fundamentals / Architecture |
| 05 | [What Is JSX?](basic/05_what_is_jsx.md) | JSX |
| 06 | [How Does JSX Work Behind the Scenes?](basic/06_how_jsx_works_behind_the_scenes.md) | JSX / React Internals |
| 07 | [What Are React Components?](basic/07_what_are_components.md) | Components |
| 08 | [What Are Function Components?](basic/08_functional_components.md) | Components |
| 09 | [What Are Class Components?](basic/09_class_components.md) | Components / Legacy APIs |
| 10 | [What Are the Differences Between Function and Class Components?](basic/10_functional_vs_class_components.md) | Components |
| 11 | [What Are Props in React?](basic/11_what_are_props.md) | Props and State |
| 12 | [What Is State in React?](basic/12_what_is_state.md) | Props and State |
| 13 | [What Is the Difference Between Props and State?](basic/13_props_vs_state.md) | Props and State |
| 14 | [How Does `useState` Work?](basic/14_how_usestate_works.md) | Hooks |
| 15 | [How Does `useEffect` Work?](basic/15_how_useeffect_works.md) | Hooks / Lifecycle |
| 16 | [How Does Event Handling Work in React?](basic/16_event_handling.md) | Events |
| 17 | [How Does Conditional Rendering Work in React?](basic/17_conditional_rendering.md) | Rendering |
| 18 | [How Do You Render Lists in React?](basic/18_rendering_lists.md) | Rendering |
| 19 | [Why Does React Require Keys in Lists?](basic/19_why_react_requires_keys.md) | Rendering / Reconciliation |
| 20 | [What Are Controlled and Uncontrolled Components?](basic/20_controlled_vs_uncontrolled_components.md) | Forms |
| 21 | [How Do You Handle Forms in React?](basic/21_handling_forms.md) | Forms |
| 22 | [What Is Component Composition?](basic/22_component_composition.md) | Components / Design Patterns |
| 23 | [How Do You Make React Components Reusable?](basic/23_component_reusability.md) | Components / Best Practices |
| 24 | [What Is Prop Drilling and How Do You Avoid It?](basic/24_what_is_prop_drilling.md) | Props and State |
| 25 | [What Is a React Fragment?](basic/25_react_fragments.md) | JSX / Components |
| 26 | [What Is the `children` Prop?](basic/26_children_prop.md) | Props / Composition |
| 27 | [What Is the React Component Lifecycle?](basic/27_component_lifecycle_basics.md) | Lifecycle |
| 28 | [What Is React Router?](basic/28_what_is_react_router.md) | Routing |
| 29 | [How Do You Fetch API Data in React?](basic/29_fetching_api_data.md) | Data Fetching |
| 30 | [How Do You Handle Errors in a React Application?](basic/30_basic_error_handling.md) | Error Handling |
| 31 | [What Is React Context?](basic/31_what_is_react_context.md) | State Management / Context |
| 32 | [What Are React Hooks?](basic/32_what_are_react_hooks.md) | Hooks |
| 33 | [What Are the Rules of Hooks?](basic/33_rules_of_hooks.md) | Hooks |
| 34 | [How Should You Organize a React Project?](basic/34_folder_structure_and_project_organization.md) | Architecture / Project Organization |
| 35 | [What Are the Most Important React Best Practices for Beginners?](basic/35_react_best_practices_for_beginners.md) | Best Practices |

### Intermediate (37 questions)

_Mid-level / internals, patterns, ecosystem_

| # | Question | Category |
|---|---|---|
| 01 | [How Does React Rendering Work?](intermediate/01_how_react_rendering_works.md) | Rendering / React Internals |
| 02 | [What Is the Virtual DOM, and How Does It Compare to the Real DOM?](intermediate/02_virtual_dom_explained.md) | Virtual DOM / React Internals |
| 03 | [What Is Reconciliation in React?](intermediate/03_reconciliation_and_diffing_basics.md) | Reconciliation / React Internals |
| 04 | [What Is React Fiber?](intermediate/04_react_fiber_introduction.md) | React Fiber / React Internals |
| 05 | [How Does React Decide When a Component Re-renders?](intermediate/05_why_components_rerender.md) | Rendering / Performance |
| 06 | [What Is the Difference Between the Render Phase and the Commit Phase?](intermediate/06_render_phase_vs_commit_phase.md) | React Internals / Rendering |
| 07 | [How Does React Batch State Updates?](intermediate/07_state_updates_and_batching.md) | State / Rendering |
| 08 | [What Is the Difference Between `useEffect` and `useLayoutEffect`?](intermediate/08_useeffect_vs_uselayouteffect.md) | Hooks / Rendering |
| 09 | [What Are `useMemo` and `useCallback`?](intermediate/09_usememo_and_usecallback.md) | Hooks / Performance |
| 10 | [What Is `React.memo`?](intermediate/10_react_memo.md) | Performance |
| 11 | [When Is Memoization Useful, and When Is It Unnecessary?](intermediate/11_when_memoization_is_useful.md) | Performance |
| 12 | [What Are Stale Closures in React?](intermediate/12_stale_closures.md) | Hooks / JavaScript Closures |
| 13 | [How Do Dependency Arrays Work, and Why Does `useEffect` Run Twice in Development?](intermediate/13_dependency_arrays_and_strict_mode.md) | Hooks / Effects |
| 14 | [What Are Custom Hooks and How Do You Design Them?](intermediate/14_custom_hooks.md) | Hooks / Design Patterns |
| 15 | [What Is `useReducer`, and When Should You Use It Instead of `useState`?](intermediate/15_usereducer.md) | Hooks / State Management |
| 16 | [How Do `useRef` and Refs Work in React?](intermediate/16_useref_and_dom_refs.md) | Hooks / Refs |
| 17 | [How Do You Use the Context API Effectively in Complex Applications?](intermediate/17_context_api_in_complex_apps.md) | State Management / Context |
| 18 | [What State Management Strategies Exist in React, and How Do You Choose One?](intermediate/18_state_management_strategies.md) | State Management |
| 19 | [What Is Redux, and How Does Its Architecture Work?](intermediate/19_redux_architecture.md) | State Management / Redux |
| 20 | [What Is Redux Toolkit, and How Do You Use It?](intermediate/20_redux_toolkit.md) | State Management / Redux |
| 21 | [Redux vs Context API: What Are the Differences, and When Should You Use Each?](intermediate/21_redux_vs_context.md) | State Management |
| 22 | [What Is the Difference Between Server State and Client State?](intermediate/22_server_state_vs_client_state.md) | State Management / Data Fetching |
| 23 | [What Is TanStack Query (React Query), and How Does It Work?](intermediate/23_tanstack_query.md) | Data Fetching / TanStack Query |
| 24 | [Redux vs TanStack Query: Which Should You Use?](intermediate/24_redux_vs_tanstack_query.md) | State Management / Data Fetching |
| 25 | [How Do You Handle Loading, Success, Empty and Error States for Async Data?](intermediate/25_handling_async_data_states.md) | Data Fetching / UX Architecture |
| 26 | [How Do Error Boundaries Work in Depth?](intermediate/26_error_boundaries.md) | Error Handling |
| 27 | [What Are Lazy Loading and Code Splitting in React?](intermediate/27_lazy_loading_and_code_splitting.md) | Performance / Bundling |
| 28 | [What Is React Suspense, and How Does It Work?](intermediate/28_suspense_fundamentals.md) | Suspense / Concurrent React |
| 29 | [What Is the Container and Presentational Components Pattern?](intermediate/29_container_and_presentational_components.md) | Design Patterns |
| 30 | [What Are Higher-Order Components (HOCs)?](intermediate/30_higher_order_components.md) | Design Patterns |
| 31 | [What Is the Render Props Pattern?](intermediate/31_render_props.md) | Design Patterns |
| 32 | [What Is the Compound Components Pattern?](intermediate/32_compound_components.md) | Design Patterns |
| 33 | [How Do You Build Complex Forms in React?](intermediate/33_complex_forms.md) | Forms |
| 34 | [How Do You Implement Nested Routes and Protected Routes with React Router?](intermediate/34_react_router_nested_and_protected_routes.md) | Routing |
| 35 | [How Do You Test React Components with React Testing Library?](intermediate/35_testing_with_react_testing_library.md) | Testing |
| 36 | [What Performance Optimization Techniques Do You Use in React?](intermediate/36_performance_optimization_techniques.md) | Performance |
| 37 | [What Are React Portals?](intermediate/37_react_portals.md) | Rendering / DOM |

### Advanced (39 questions)

_Senior & staff / architecture, concurrency, server rendering_

| # | Question | Category |
|---|---|---|
| 01 | [Explain React Fiber Architecture in Depth](advance/01_react_fiber_architecture_in_depth.md) | React Internals / Fiber |
| 02 | [How Does React's Reconciliation and Diffing Algorithm Work Internally?](advance/02_reconciliation_and_diffing_algorithm.md) | React Internals / Reconciliation |
| 03 | [How Do Keys and Element Identity Determine State Preservation in React?](advance/03_keys_and_element_identity.md) | Reconciliation / State Architecture |
| 04 | [What Is Concurrent Rendering in React?](advance/04_concurrent_rendering.md) | Concurrent React |
| 05 | [How Do Transitions and `useTransition` Work?](advance/05_transitions_and_usetransition.md) | Concurrent React |
| 06 | [How Does `useDeferredValue` Work, and When Should You Use It Instead of `useTransition` or Debouncing?](advance/06_usedeferredvalue.md) | Concurrent React / Performance |
| 07 | [Explain the Architecture of Suspense](advance/07_suspense_architecture.md) | Suspense / React Internals |
| 08 | [How Does Streaming Server Rendering Work, and What Rendering Strategies Does Modern React Support?](advance/08_streaming_and_rendering_strategies.md) | Server Rendering / Architecture |
| 09 | [What Are React Server Components (RSC) and How Do They Work?](advance/09_react_server_components.md) | Server Components / Architecture |
| 10 | [How Do You Decide Between Server Components and Client Components?](advance/10_server_vs_client_components.md) | Server Components / Architecture |
| 11 | [How Are Server Components Different from Traditional SSR?](advance/11_server_components_vs_traditional_ssr.md) | Server Components / Server Rendering |
| 12 | [What Is Hydration, and How Does Selective Hydration Work?](advance/12_hydration_and_selective_hydration.md) | Server Rendering / Hydration |
| 13 | [What Causes Hydration Mismatches, and How Do You Fix Them?](advance/13_hydration_mismatches.md) | Server Rendering / Debugging |
| 14 | [Compare CSR, SSR, SSG and ISR. How Do You Choose a Rendering Strategy?](advance/14_ssr_csr_ssg_isr.md) | Architecture / Rendering Strategies |
| 15 | [What Are Actions in React 19, and How Do `useActionState`, `useFormStatus` and `useOptimistic` Work Together?](advance/15_actions_and_react_19_form_apis.md) | React 19 / Mutations |
| 16 | [How Do You Architect a Large-Scale React Application?](advance/16_large_scale_application_architecture.md) | Architecture |
| 17 | [What Are Micro-Frontends, and When Should You Use Them with React?](advance/17_micro_frontends.md) | Architecture |
| 18 | [How Do You Design a Scalable Component Architecture?](advance/18_scalable_component_architecture.md) | Architecture / Design Systems |
| 19 | [How Do You Design State Management Architecture for a Large React Application?](advance/19_advanced_state_management_architecture.md) | State Management / Architecture |
| 20 | [How Do Redux Middleware, Async Logic and Normalized State Work in Redux Toolkit?](advance/20_redux_toolkit_middleware_and_async.md) | State Management / Redux |
| 21 | [Explain TanStack Query's Caching Model in Depth](advance/21_tanstack_query_advanced_caching.md) | Server State / TanStack Query |
| 22 | [How Do You Implement Optimistic Updates Correctly?](advance/22_optimistic_updates.md) | Server State / UX |
| 23 | [How Do You Keep Client-Side Caches Consistent and Avoid Duplicate Requests?](advance/23_cache_consistency_and_request_deduplication.md) | Server State / Data Architecture |
| 24 | [How Do You Profile and Diagnose Performance Problems in a React Application?](advance/24_performance_profiling_and_react_profiler.md) | Performance |
| 25 | [How Do Memory Leaks Happen in React Applications, and How Do You Prevent and Find Them?](advance/25_memory_leaks_and_cleanup.md) | Performance / Reliability |
| 26 | [How Do You Handle Race Conditions in Asynchronous Requests in React?](advance/26_race_conditions_in_async_requests.md) | Async / Data Fetching |
| 27 | [How Do You Design Advanced, Reusable Custom Hooks?](advance/27_advanced_custom_hooks_design.md) | Hooks / API Design |
| 28 | [Explain Advanced React Component Patterns](advance/28_advanced_component_patterns.md) | Design Patterns |
| 29 | [How Do You Build a Production-Grade Compound Component with Controlled and Uncontrolled APIs?](advance/29_compound_components_and_controlled_apis.md) | Design Patterns / Design Systems |
| 30 | [When Should You Colocate State and When Should You Lift It?](advance/30_state_colocation_and_lifting_state.md) | State Architecture / Performance |
| 31 | [How Do You Apply Dependency Injection and Inversion of Control in React?](advance/31_dependency_injection_and_ioc.md) | Architecture / Design Patterns |
| 32 | [How Do You Build Accessibility into a React Application's Architecture?](advance/32_accessibility_architecture.md) | Accessibility |
| 33 | [What Security Considerations Apply to React Applications?](advance/33_security_considerations.md) | Security |
| 34 | [How Do You Design a Testing Strategy for a Large React Application?](advance/34_testing_strategies_large_apps.md) | Testing |
| 35 | [What Advanced TypeScript Patterns Do You Use in React?](advance/35_typescript_advanced_patterns.md) | TypeScript |
| 36 | [How Do You Optimize the JavaScript Bundle of a React Application?](advance/36_bundle_optimization.md) | Performance / Build Tooling |
| 37 | [How Do You Migrate a Legacy React Codebase (Class Components, Old APIs) to Modern React 19?](advance/37_migrating_class_to_modern_react.md) | Migration / Modernization |
| 38 | [What Is the React Compiler and How Does It Change Performance Optimization?](advance/38_react_compiler.md) | Performance / Tooling |
| 39 | [System Design — How Would You Architect a Production React Application, and What Trade-offs Would You Make?](advance/39_architecture_tradeoffs_production.md) | System Design / Architecture |


## Topic Index

Questions grouped by topic, across levels. Some questions appear under more than one topic.

### Fundamentals

- [What is React.js?](basic/01_what_is_react.md) — `basic`
- [Why Do We Use React?](basic/02_why_use_react.md) — `basic`
- [Is React a Library or a Framework? How Does It Compare to Angular, Vue and Svelte?](basic/03_react_vs_javascript_frameworks.md) — `basic`
- [What Is the Difference Between a Single-Page Application (SPA) and a Multi-Page Application (MPA)?](basic/04_spa_vs_mpa.md) — `basic`
- [What Is JSX?](basic/05_what_is_jsx.md) — `basic`
- [How Does JSX Work Behind the Scenes?](basic/06_how_jsx_works_behind_the_scenes.md) — `basic`
- [What Is a React Fragment?](basic/25_react_fragments.md) — `basic`

### Components

- [What Are React Components?](basic/07_what_are_components.md) — `basic`
- [What Are Function Components?](basic/08_functional_components.md) — `basic`
- [What Are Class Components?](basic/09_class_components.md) — `basic`
- [What Are the Differences Between Function and Class Components?](basic/10_functional_vs_class_components.md) — `basic`
- [What Is Component Composition?](basic/22_component_composition.md) — `basic`
- [How Do You Make React Components Reusable?](basic/23_component_reusability.md) — `basic`
- [What Is the `children` Prop?](basic/26_children_prop.md) — `basic`
- [What Are React Portals?](intermediate/37_react_portals.md) — `intermediate`
- [How Do You Design a Scalable Component Architecture?](advance/18_scalable_component_architecture.md) — `advance`

### Props and State

- [What Are Props in React?](basic/11_what_are_props.md) — `basic`
- [What Is State in React?](basic/12_what_is_state.md) — `basic`
- [What Is the Difference Between Props and State?](basic/13_props_vs_state.md) — `basic`
- [What Is Prop Drilling and How Do You Avoid It?](basic/24_what_is_prop_drilling.md) — `basic`
- [How Does React Batch State Updates?](intermediate/07_state_updates_and_batching.md) — `intermediate`
- [How Do Keys and Element Identity Determine State Preservation in React?](advance/03_keys_and_element_identity.md) — `advance`
- [When Should You Colocate State and When Should You Lift It?](advance/30_state_colocation_and_lifting_state.md) — `advance`

### Events, Lists and Forms

- [How Does Event Handling Work in React?](basic/16_event_handling.md) — `basic`
- [How Does Conditional Rendering Work in React?](basic/17_conditional_rendering.md) — `basic`
- [How Do You Render Lists in React?](basic/18_rendering_lists.md) — `basic`
- [Why Does React Require Keys in Lists?](basic/19_why_react_requires_keys.md) — `basic`
- [What Are Controlled and Uncontrolled Components?](basic/20_controlled_vs_uncontrolled_components.md) — `basic`
- [How Do You Handle Forms in React?](basic/21_handling_forms.md) — `basic`
- [How Do You Build Complex Forms in React?](intermediate/33_complex_forms.md) — `intermediate`
- [What Are Actions in React 19, and How Do `useActionState`, `useFormStatus` and `useOptimistic` Work Together?](advance/15_actions_and_react_19_form_apis.md) — `advance`

### Hooks

- [How Does `useState` Work?](basic/14_how_usestate_works.md) — `basic`
- [How Does `useEffect` Work?](basic/15_how_useeffect_works.md) — `basic`
- [What Are React Hooks?](basic/32_what_are_react_hooks.md) — `basic`
- [What Are the Rules of Hooks?](basic/33_rules_of_hooks.md) — `basic`
- [What Is the Difference Between `useEffect` and `useLayoutEffect`?](intermediate/08_useeffect_vs_uselayouteffect.md) — `intermediate`
- [What Are `useMemo` and `useCallback`?](intermediate/09_usememo_and_usecallback.md) — `intermediate`
- [What Are Stale Closures in React?](intermediate/12_stale_closures.md) — `intermediate`
- [How Do Dependency Arrays Work, and Why Does `useEffect` Run Twice in Development?](intermediate/13_dependency_arrays_and_strict_mode.md) — `intermediate`
- [What Are Custom Hooks and How Do You Design Them?](intermediate/14_custom_hooks.md) — `intermediate`
- [What Is `useReducer`, and When Should You Use It Instead of `useState`?](intermediate/15_usereducer.md) — `intermediate`
- [How Do `useRef` and Refs Work in React?](intermediate/16_useref_and_dom_refs.md) — `intermediate`
- [How Do You Design Advanced, Reusable Custom Hooks?](advance/27_advanced_custom_hooks_design.md) — `advance`

### Rendering

- [How Does React Rendering Work?](intermediate/01_how_react_rendering_works.md) — `intermediate`
- [How Does React Decide When a Component Re-renders?](intermediate/05_why_components_rerender.md) — `intermediate`
- [What Is the Difference Between the Render Phase and the Commit Phase?](intermediate/06_render_phase_vs_commit_phase.md) — `intermediate`
- [What Is Concurrent Rendering in React?](advance/04_concurrent_rendering.md) — `advance`
- [How Do Transitions and `useTransition` Work?](advance/05_transitions_and_usetransition.md) — `advance`
- [How Does `useDeferredValue` Work, and When Should You Use It Instead of `useTransition` or Debouncing?](advance/06_usedeferredvalue.md) — `advance`

### Virtual DOM and Reconciliation

- [What Is the Virtual DOM, and How Does It Compare to the Real DOM?](intermediate/02_virtual_dom_explained.md) — `intermediate`
- [What Is Reconciliation in React?](intermediate/03_reconciliation_and_diffing_basics.md) — `intermediate`
- [How Does React's Reconciliation and Diffing Algorithm Work Internally?](advance/02_reconciliation_and_diffing_algorithm.md) — `advance`
- [How Do Keys and Element Identity Determine State Preservation in React?](advance/03_keys_and_element_identity.md) — `advance`

### Fiber and React Internals

- [What Is React Fiber?](intermediate/04_react_fiber_introduction.md) — `intermediate`
- [What Is the Difference Between the Render Phase and the Commit Phase?](intermediate/06_render_phase_vs_commit_phase.md) — `intermediate`
- [Explain React Fiber Architecture in Depth](advance/01_react_fiber_architecture_in_depth.md) — `advance`
- [Explain the Architecture of Suspense](advance/07_suspense_architecture.md) — `advance`

### Lifecycle and Effects

- [What Is the React Component Lifecycle?](basic/27_component_lifecycle_basics.md) — `basic`
- [How Does `useEffect` Work?](basic/15_how_useeffect_works.md) — `basic`
- [How Do Dependency Arrays Work, and Why Does `useEffect` Run Twice in Development?](intermediate/13_dependency_arrays_and_strict_mode.md) — `intermediate`
- [How Do Memory Leaks Happen in React Applications, and How Do You Prevent and Find Them?](advance/25_memory_leaks_and_cleanup.md) — `advance`

### Performance

- [What Are `useMemo` and `useCallback`?](intermediate/09_usememo_and_usecallback.md) — `intermediate`
- [What Is `React.memo`?](intermediate/10_react_memo.md) — `intermediate`
- [When Is Memoization Useful, and When Is It Unnecessary?](intermediate/11_when_memoization_is_useful.md) — `intermediate`
- [What Are Lazy Loading and Code Splitting in React?](intermediate/27_lazy_loading_and_code_splitting.md) — `intermediate`
- [What Performance Optimization Techniques Do You Use in React?](intermediate/36_performance_optimization_techniques.md) — `intermediate`
- [How Do You Profile and Diagnose Performance Problems in a React Application?](advance/24_performance_profiling_and_react_profiler.md) — `advance`
- [How Do Memory Leaks Happen in React Applications, and How Do You Prevent and Find Them?](advance/25_memory_leaks_and_cleanup.md) — `advance`
- [How Do You Optimize the JavaScript Bundle of a React Application?](advance/36_bundle_optimization.md) — `advance`
- [What Is the React Compiler and How Does It Change Performance Optimization?](advance/38_react_compiler.md) — `advance`

### State Management

- [What Is React Context?](basic/31_what_is_react_context.md) — `basic`
- [How Do You Use the Context API Effectively in Complex Applications?](intermediate/17_context_api_in_complex_apps.md) — `intermediate`
- [What State Management Strategies Exist in React, and How Do You Choose One?](intermediate/18_state_management_strategies.md) — `intermediate`
- [What Is the Difference Between Server State and Client State?](intermediate/22_server_state_vs_client_state.md) — `intermediate`
- [How Do You Design State Management Architecture for a Large React Application?](advance/19_advanced_state_management_architecture.md) — `advance`

### Redux

- [What Is Redux, and How Does Its Architecture Work?](intermediate/19_redux_architecture.md) — `intermediate`
- [What Is Redux Toolkit, and How Do You Use It?](intermediate/20_redux_toolkit.md) — `intermediate`
- [Redux vs Context API: What Are the Differences, and When Should You Use Each?](intermediate/21_redux_vs_context.md) — `intermediate`
- [Redux vs TanStack Query: Which Should You Use?](intermediate/24_redux_vs_tanstack_query.md) — `intermediate`
- [How Do Redux Middleware, Async Logic and Normalized State Work in Redux Toolkit?](advance/20_redux_toolkit_middleware_and_async.md) — `advance`

### TanStack Query and Data Fetching

- [How Do You Fetch API Data in React?](basic/29_fetching_api_data.md) — `basic`
- [What Is TanStack Query (React Query), and How Does It Work?](intermediate/23_tanstack_query.md) — `intermediate`
- [How Do You Handle Loading, Success, Empty and Error States for Async Data?](intermediate/25_handling_async_data_states.md) — `intermediate`
- [Explain TanStack Query's Caching Model in Depth](advance/21_tanstack_query_advanced_caching.md) — `advance`
- [How Do You Implement Optimistic Updates Correctly?](advance/22_optimistic_updates.md) — `advance`
- [How Do You Keep Client-Side Caches Consistent and Avoid Duplicate Requests?](advance/23_cache_consistency_and_request_deduplication.md) — `advance`
- [How Do You Handle Race Conditions in Asynchronous Requests in React?](advance/26_race_conditions_in_async_requests.md) — `advance`

### Suspense and Error Handling

- [How Do You Handle Errors in a React Application?](basic/30_basic_error_handling.md) — `basic`
- [How Do Error Boundaries Work in Depth?](intermediate/26_error_boundaries.md) — `intermediate`
- [What Is React Suspense, and How Does It Work?](intermediate/28_suspense_fundamentals.md) — `intermediate`
- [Explain the Architecture of Suspense](advance/07_suspense_architecture.md) — `advance`

### Design Patterns

- [What Is the Container and Presentational Components Pattern?](intermediate/29_container_and_presentational_components.md) — `intermediate`
- [What Are Higher-Order Components (HOCs)?](intermediate/30_higher_order_components.md) — `intermediate`
- [What Is the Render Props Pattern?](intermediate/31_render_props.md) — `intermediate`
- [What Is the Compound Components Pattern?](intermediate/32_compound_components.md) — `intermediate`
- [Explain Advanced React Component Patterns](advance/28_advanced_component_patterns.md) — `advance`
- [How Do You Build a Production-Grade Compound Component with Controlled and Uncontrolled APIs?](advance/29_compound_components_and_controlled_apis.md) — `advance`
- [How Do You Apply Dependency Injection and Inversion of Control in React?](advance/31_dependency_injection_and_ioc.md) — `advance`

### Architecture

- [How Should You Organize a React Project?](basic/34_folder_structure_and_project_organization.md) — `basic`
- [How Do You Architect a Large-Scale React Application?](advance/16_large_scale_application_architecture.md) — `advance`
- [What Are Micro-Frontends, and When Should You Use Them with React?](advance/17_micro_frontends.md) — `advance`
- [How Do You Design a Scalable Component Architecture?](advance/18_scalable_component_architecture.md) — `advance`
- [How Do You Migrate a Legacy React Codebase (Class Components, Old APIs) to Modern React 19?](advance/37_migrating_class_to_modern_react.md) — `advance`
- [System Design — How Would You Architect a Production React Application, and What Trade-offs Would You Make?](advance/39_architecture_tradeoffs_production.md) — `advance`

### Server Components and Server Rendering

- [How Does Streaming Server Rendering Work, and What Rendering Strategies Does Modern React Support?](advance/08_streaming_and_rendering_strategies.md) — `advance`
- [What Are React Server Components (RSC) and How Do They Work?](advance/09_react_server_components.md) — `advance`
- [How Do You Decide Between Server Components and Client Components?](advance/10_server_vs_client_components.md) — `advance`
- [How Are Server Components Different from Traditional SSR?](advance/11_server_components_vs_traditional_ssr.md) — `advance`
- [What Is Hydration, and How Does Selective Hydration Work?](advance/12_hydration_and_selective_hydration.md) — `advance`
- [What Causes Hydration Mismatches, and How Do You Fix Them?](advance/13_hydration_mismatches.md) — `advance`
- [Compare CSR, SSR, SSG and ISR. How Do You Choose a Rendering Strategy?](advance/14_ssr_csr_ssg_isr.md) — `advance`

### Routing

- [What Is React Router?](basic/28_what_is_react_router.md) — `basic`
- [How Do You Implement Nested Routes and Protected Routes with React Router?](intermediate/34_react_router_nested_and_protected_routes.md) — `intermediate`

### Testing

- [How Do You Test React Components with React Testing Library?](intermediate/35_testing_with_react_testing_library.md) — `intermediate`
- [How Do You Design a Testing Strategy for a Large React Application?](advance/34_testing_strategies_large_apps.md) — `advance`

### TypeScript

- [What Advanced TypeScript Patterns Do You Use in React?](advance/35_typescript_advanced_patterns.md) — `advance`
- [How Do You Build a Production-Grade Compound Component with Controlled and Uncontrolled APIs?](advance/29_compound_components_and_controlled_apis.md) — `advance`
- [How Do You Design Advanced, Reusable Custom Hooks?](advance/27_advanced_custom_hooks_design.md) — `advance`

### Security

- [What Security Considerations Apply to React Applications?](advance/33_security_considerations.md) — `advance`
- [How Do You Implement Nested Routes and Protected Routes with React Router?](intermediate/34_react_router_nested_and_protected_routes.md) — `intermediate`
- [What Are React Server Components (RSC) and How Do They Work?](advance/09_react_server_components.md) — `advance`

### Accessibility

- [How Do You Build Accessibility into a React Application's Architecture?](advance/32_accessibility_architecture.md) — `advance`
- [What Are React Portals?](intermediate/37_react_portals.md) — `intermediate`
- [How Do You Build a Production-Grade Compound Component with Controlled and Uncontrolled APIs?](advance/29_compound_components_and_controlled_apis.md) — `advance`

### Best Practices

- [What Are the Most Important React Best Practices for Beginners?](basic/35_react_best_practices_for_beginners.md) — `basic`
- [How Do You Make React Components Reusable?](basic/23_component_reusability.md) — `basic`
- [When Is Memoization Useful, and When Is It Unnecessary?](intermediate/11_when_memoization_is_useful.md) — `intermediate`
- [When Should You Colocate State and When Should You Lift It?](advance/30_state_colocation_and_lifting_state.md) — `advance`
- [What Is the React Compiler and How Does It Change Performance Optimization?](advance/38_react_compiler.md) — `advance`


## Official References

- [React documentation (react.dev)](https://react.dev)
- [React API Reference](https://react.dev/reference/react)
- [React Blog](https://react.dev/blog) (release notes for React 19, 19.1, 19.2 and the React Compiler)
- [Rules of React](https://react.dev/reference/rules)
- [React Compiler](https://react.dev/learn/react-compiler)
- [React Router](https://reactrouter.com/)
- [Redux Toolkit](https://redux-toolkit.js.org/) and [Redux](https://redux.js.org/)
- [TanStack Query](https://tanstack.com/query/latest)
- [Zustand](https://zustand.docs.pmnd.rs/) and [Jotai](https://jotai.org/)
- [Next.js documentation](https://nextjs.org/docs)
- [Testing Library](https://testing-library.com/), [Vitest](https://vitest.dev/), [Playwright](https://playwright.dev/), [MSW](https://mswjs.io/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/) and [React TypeScript Cheatsheets](https://react-typescript-cheatsheet.netlify.app/)
- [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [web.dev: Web Vitals](https://web.dev/articles/vitals)

## Notes on Versions

- Content reflects **React 19.x** (including 19.2 features such as `<Activity>`, `useEffectEvent` and Performance Tracks) and **React Compiler v1.0**.
- Library examples use current major versions: **TanStack Query v5**, **Redux Toolkit 2.x**, **React Router v7**, **Zustand v5**.
- Deprecated or removed items are explicitly labeled, for example **Create React App** (deprecated February 2025), **Recoil** (archived January 2025), `ReactDOM.render`, string refs, legacy context, `defaultProps`/`propTypes` on function components (removed in React 19) and `forwardRef` (no longer needed in React 19).
- Framework APIs (Next.js, React Router) change frequently. Always check the linked official docs for the latest details.

## Contributing

Found an error or an outdated API? Open an issue or a pull request. Please keep the per-question structure, use TypeScript for examples, include a valid Mermaid diagram, and cite official documentation.
