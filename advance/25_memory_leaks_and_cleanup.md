# Question 25: How Do Memory Leaks Happen in React Applications, and How Do You Prevent and Find Them?

**Level:** Advanced

**Category:** Performance / Reliability

**Difficulty:** Senior

## Question

What causes memory leaks in React apps? How do effect cleanups prevent them, which patterns commonly leak (subscriptions, timers, closures, caches, detached DOM), and how do you detect leaks with browser tools?

## Answer

A **memory leak** happens when memory that is no longer needed stays **reachable**, so the garbage collector can't free it. In single-page apps this accumulates over long sessions (dashboards open all day), causing growing memory use, slower GC pauses, jank and eventually tab crashes.

Common causes in React apps:

1. **Missing effect cleanup** for subscriptions: event listeners, WebSocket/EventSource handlers, store subscriptions, observers (`ResizeObserver`, `IntersectionObserver`, `MutationObserver`).
2. **Timers** (`setInterval`, `setTimeout`, `requestAnimationFrame`) not cleared on unmount.
3. **Closures retaining large data**: a callback registered globally (on `window`, a singleton, a third-party library) captures component state, props or DOM nodes.
4. **Unbounded caches**: module-level `Map`s keyed by ids that only grow; memoization caches without eviction; query caches with `gcTime: Infinity` and ever-changing keys.
5. **Detached DOM nodes** kept alive by references in JS (refs stored in globals, third-party widgets not destroyed).
6. **Third-party library instances** (charts, maps, editors) created in effects without calling their `destroy()`.
7. **Pending async work** that holds references until it completes (long polls, never-resolving promises), and unaborted requests.

**Prevention:** every effect that **subscribes, starts or creates** something must **return a cleanup** that unsubscribes, stops or destroys it. Use `AbortController` for fetches, bound caches (LRU, TTL), avoid storing component data in module scope, and let libraries with lifecycle management (TanStack Query, `useSyncExternalStore`) handle subscriptions.

**Detection:** Chrome DevTools **Memory** panel (heap snapshots and comparison, allocation timeline), **Performance monitor** (JS heap size, DOM nodes, listeners), the "Detached elements" view, and React **Strict Mode** in development (double-invoking effects exposes missing cleanups).

> Note: the old React warning "Can't perform a React state update on an unmounted component" was **removed in React 18**. It was often misleading (setting state after unmount is harmless by itself); the real problem is the **subscription or work that keeps running**, which you must clean up.

### Detailed Explanation

#### Effect cleanup contract

```tsx
useEffect(() => {
  const subscription = source.subscribe(handler);   // start
  return () => subscription.unsubscribe();          // stop (runs before re-run and on unmount)
}, [source]);
```

React runs the cleanup **before the effect re-runs** (dependencies changed) and on **unmount**. In development with Strict Mode, React runs **setup → cleanup → setup** on mount to verify that cleanup correctly reverses setup.

#### Leak pattern 1: global listeners capturing component data

```tsx
// ❌ Leak: a new listener is added every time data changes, none are removed
useEffect(() => {
  window.addEventListener("resize", () => recalc(bigData));
}, [bigData]);

// ✅
useEffect(() => {
  const onResize = () => recalc(bigData);
  window.addEventListener("resize", onResize);
  return () => window.removeEventListener("resize", onResize);
}, [bigData]);
```

Each leaked listener retains its closure, including `bigData`.

An `AbortController` signal can remove many listeners at once:

```tsx
useEffect(() => {
  const controller = new AbortController();
  window.addEventListener("resize", onResize, { signal: controller.signal });
  window.addEventListener("scroll", onScroll, { signal: controller.signal, passive: true });
  return () => controller.abort();
}, []);
```

#### Leak pattern 2: third-party instances

```tsx
useEffect(() => {
  const chart = new ChartLib(canvasRef.current!, config);
  return () => chart.destroy(); // frees internal listeners, canvases, animation frames
}, [config]);
```

#### Leak pattern 3: module-level caches

```ts
// ❌ Grows forever as users browse thousands of items
const thumbnailCache = new Map<string, ImageBitmap>();
```

Use **bounded** caches (LRU with a max size), **TTL eviction**, a `WeakMap` keyed by objects (entries disappear when keys are collected), or a cache library with GC (TanStack Query's `gcTime`).

#### Leak pattern 4: refs and detached DOM

Storing DOM nodes in global arrays, or third-party libraries that keep references to removed nodes, keeps entire detached subtrees (with their listeners and data) in memory. Clear references in cleanups.

#### Leak pattern 5: long-lived async work

```tsx
useEffect(() => {
  const controller = new AbortController();
  pollForever(controller.signal); // loop checks signal.aborted and stops
  return () => controller.abort();
}, []);
```

#### Finding leaks with Chrome DevTools

1. Open **Memory** panel → take a **heap snapshot** (baseline).
2. Perform the suspect action several times (open and close a modal, navigate to a page and back).
3. Click the garbage-collect button, take another snapshot.
4. Use **Comparison** view: look for growing counts of your component-related objects, closures, `Detached HTMLDivElement`, `EventListener`, arrays.
5. Inspect **Retainers** to see *what* keeps them alive (often a global listener or a singleton).
6. **Performance monitor** (More tools) shows JS heap size, DOM nodes and event listeners over time; steadily increasing lines after repeated actions indicate leaks.
7. The **Detached elements** panel lists DOM nodes no longer in the document but still retained.

Automated: Meta's **memlab** can run scenarios with Puppeteer and report leaked objects.

### How It Works Behind the Scenes

1. JavaScript garbage collection frees objects that are no longer **reachable** from roots (globals, active closures, the DOM, timers, pending callbacks).
2. A listener registered on `window` or a socket keeps its callback alive, and the callback's closure keeps component state, props and DOM nodes alive.
3. When a component unmounts, React runs effect cleanups and detaches refs. If cleanup is missing, those external references remain.
4. Heap snapshots show retained objects and their **retainer paths**, which point to the reference keeping them alive.

### Code Example

A live chart widget with correct cleanup of a WebSocket, an observer, a timer and a third-party instance, plus a bounded cache:

```tsx
import { useEffect, useRef, useState } from "react";

// --- Bounded LRU cache (module level, but limited in size) ---
class LruCache<K, V> {
  private map = new Map<K, V>();
  constructor(private readonly maxSize: number) {}
  get(key: K) {
    const value = this.map.get(key);
    if (value !== undefined) {
      this.map.delete(key);
      this.map.set(key, value); // mark as most recently used
    }
    return value;
  }
  set(key: K, value: V) {
    this.map.delete(key);
    this.map.set(key, value);
    if (this.map.size > this.maxSize) {
      const oldestKey = this.map.keys().next().value as K;
      this.map.delete(oldestKey);
    }
  }
}
const historyCache = new LruCache<string, number[]>(50);

// --- Minimal stand-in for a third-party chart library ---
class SparklineChart {
  private frame = 0;
  constructor(private canvas: HTMLCanvasElement) {}
  draw(points: number[]) {
    cancelAnimationFrame(this.frame);
    this.frame = requestAnimationFrame(() => {
      const ctx = this.canvas.getContext("2d");
      if (!ctx) return;
      ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);
      ctx.beginPath();
      points.forEach((p, i) => ctx.lineTo((i / Math.max(points.length - 1, 1)) * this.canvas.width, this.canvas.height - p));
      ctx.stroke();
    });
  }
  resize(width: number) {
    this.canvas.width = width;
  }
  destroy() {
    cancelAnimationFrame(this.frame); // release pending work
  }
}

export function LivePriceWidget({ symbol }: { symbol: string }) {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const containerRef = useRef<HTMLDivElement>(null);
  const [points, setPoints] = useState<number[]>(() => historyCache.get(symbol) ?? []);
  const [stale, setStale] = useState(false);

  // 1) Third-party chart instance: create + destroy
  const chartRef = useRef<SparklineChart | null>(null);
  useEffect(() => {
    const chart = new SparklineChart(canvasRef.current!);
    chartRef.current = chart;
    return () => {
      chart.destroy();
      chartRef.current = null;
    };
  }, []);

  useEffect(() => {
    chartRef.current?.draw(points);
  }, [points]);

  // 2) WebSocket subscription per symbol: open + close
  useEffect(() => {
    const socket = new WebSocket(`wss://example.com/prices/${encodeURIComponent(symbol)}`);
    socket.addEventListener("message", (event) => {
      const price = Number(event.data);
      setPoints((prev) => {
        const next = [...prev.slice(-99), price]; // keep at most 100 points (bounded state)
        historyCache.set(symbol, next);
        return next;
      });
      setStale(false);
    });
    return () => socket.close();
  }, [symbol]);

  // 3) Timer: start + clear
  useEffect(() => {
    const id = setInterval(() => setStale(true), 10_000);
    return () => clearInterval(id);
  }, [symbol, points]);

  // 4) Observer: observe + disconnect
  useEffect(() => {
    const observer = new ResizeObserver(([entry]) => {
      chartRef.current?.resize(Math.floor(entry.contentRect.width));
    });
    observer.observe(containerRef.current!);
    return () => observer.disconnect();
  }, []);

  return (
    <div ref={containerRef}>
      <h3>{symbol} {stale && <small>(no updates for 10s)</small>}</h3>
      <canvas ref={canvasRef} height={60} aria-label={`${symbol} price sparkline`} />
    </div>
  );
}
```

### Code Explanation

- **Chart instance:** created once, `destroy()` cancels its pending animation frame on unmount.
- **WebSocket:** opened per `symbol`; the cleanup closes it before reconnecting to a new symbol and on unmount. Without it, every symbol change would leave an open socket pushing updates into an unmounted component's closure.
- **Bounded state:** only the last 100 points are kept, so a widget open all day doesn't grow without limit.
- **Timer:** cleared on every re-run and unmount.
- **`ResizeObserver`:** disconnected on unmount, releasing the observed DOM node.
- **`LruCache`:** a module-level cache that can never exceed 50 symbols.
- With Strict Mode, React mounts, cleans up and remounts each effect in development; if any cleanup were missing, you'd see two sockets or two timers immediately.

### Visual Diagram

```mermaid
flowchart TD
    Mount["Component mounts"] --> Setup["Effect setup<br/>subscribe, start timer, create instance"]
    Setup --> Live["Resources active"]
    Live --> Change{"Dependencies change<br/>or component unmounts?"}
    Change -->|"Dependencies change"| Cleanup1["Cleanup old resources"]
    Cleanup1 --> Setup
    Change -->|"Unmount"| Cleanup2["Cleanup: unsubscribe, clear, destroy"]
    Cleanup2 --> GC["Closures and DOM become unreachable<br/>garbage collected"]
    Live -.->|"no cleanup"| Leak["Global references keep closures,<br/>state and detached DOM alive: LEAK"]
```

**Explanation:** each effect's setup must be paired with a cleanup that runs before re-running and on unmount. When the cleanup is missing, global objects (window, sockets, singletons, libraries) keep references to the component's closures and DOM, preventing garbage collection and causing memory to grow with every mount.

### Real-World Example

An operations dashboard crashed Chrome tabs after about six hours. Heap snapshot comparison showed thousands of detached chart canvases and `EventListener` objects retained by a map library's global event bus. Each panel re-creation added listeners that were never removed, because the wrapper component didn't call `map.remove()`. Adding proper cleanup and bounding the in-memory history fixed it; memory stayed flat across a 24-hour soak test run with memlab.

### Best Practices

- Pair every subscription, timer, observer and instance with a **cleanup**.
- Use **`AbortController`** for fetches and grouped listeners.
- Keep **state and caches bounded** (sliding windows, LRU, TTL).
- Prefer libraries that manage subscriptions (`useSyncExternalStore`, TanStack Query).
- Keep **Strict Mode** enabled in development.
- Run **soak tests** and heap snapshot comparisons for long-lived apps.

### Common Mistakes

- Adding listeners in effects without removing them.
- Forgetting to destroy third-party instances.
- Module-level maps that only grow.
- Storing DOM nodes or component data in global singletons.
- "Fixing" leaks with an `isMounted` flag instead of stopping the underlying work.

### Interview Tip

List the **leak sources**, show the **cleanup pattern** (including `AbortController`), mention that the **unmounted setState warning was removed in React 18** (and why), and describe a **heap-snapshot comparison workflow**. A real leak story with tools like memlab is a strong signal.

## Key Takeaways

- Leaks happen when unused memory stays reachable through global references.
- Effects that subscribe, start or create must clean up.
- Bound caches and accumulated state; abort long-running async work.
- Strict Mode surfaces missing cleanups in development.
- Use heap snapshots, the Performance monitor and detached-elements tools to find leaks.

## References

- [React – Synchronizing with Effects: How to handle the Effect firing twice](https://react.dev/learn/synchronizing-with-effects#how-to-handle-the-effect-firing-twice-in-development)
- [React – useEffect](https://react.dev/reference/react/useEffect)
- [React Working Group – Removing the setState on unmounted component warning](https://github.com/reactwg/react-18/discussions/82)
- [Chrome DevTools – Fix memory problems](https://developer.chrome.com/docs/devtools/memory-problems)
- [MDN – AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [memlab](https://facebook.github.io/memlab/)
