# Optimize Rendering and Performance

## 1. Understand unnecessary re-renders

A component re-renders when:
- its own **state** changes
- its **props** change
- its **parent re-renders** (even if the props it receives are exactly the same)
- a **context** it uses changes

```jsx
import { useState } from "react";

function Parent() {
  const [count, setCount] = useState(0);

  return (
    <>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <Child />
    </>
  );
}

function Child() {
  console.log("Child rendered");
  return <p>I don't depend on count</p>;
}
```

Every click re-renders `Child` too, even though nothing in it changed. That is an **unnecessary re-render**.

**Important:** re-rendering is normal and usually cheap. It only becomes a problem when it is slow (heavy calculations, big lists). Always measure before optimizing.

**How to spot it:** add a `console.log` inside the component, or use the **Profiler** tab in React DevTools.

## 2. Learn

### useCallback

Functions written inside a component are **re-created on every render**, so React sees a "new" function each time. `useCallback` keeps the **same function reference** between renders.

```jsx
import { useState, useCallback } from "react";

function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    setCount(c => c + 1);
  }, []); // empty array: the function is created only once

  return <Child onClick={handleClick} />;
}
```

### useMemo

Remembers (caches) a **calculated value** and only recalculates when its dependencies change.

```jsx
import { useMemo } from "react";

const filtered = useMemo(() => {
  return items.filter(item => item.name.includes(search));
}, [items, search]);
```

Without `useMemo`, the filter would run again on every render, even when `items` and `search` haven't changed.

## 3. Difference between React.memo and useMemo

| | React.memo | useMemo |
|---|---|---|
| What it is | A wrapper for a **component** | A **hook** inside a component |
| What it caches | The rendered output of the component | A calculated **value** |
| What it does | Skips re-rendering if the props are unchanged | Skips recalculating if the dependencies are unchanged |

```jsx
import React from "react";

const Child = React.memo(function Child({ onClick }) {
  console.log("Child rendered");
  return <button onClick={onClick}>Click</button>;
});
```

**How they work together:** `React.memo` compares props with a shallow check. If you pass a new function every render, the props always look "changed" and `memo` is useless. `useCallback` keeps the function reference the same, so `React.memo` can actually skip the re-render.

## 4. Identify when to use each

| Situation | Use |
|---|---|
| A child re-renders with the same props and rendering it is expensive | `React.memo` |
| Passing a function as a prop to a memoized child | `useCallback` |
| An expensive calculation (filtering or sorting a big list) | `useMemo` |
| A small, cheap component | **None** (don't optimize) |

**Rule of thumb:**
- Don't add them everywhere. They have their own cost and make code harder to read.
- Find the slow part first (Profiler), then fix only that.
- Newer React versions have an optional **React Compiler** that can add memoization automatically, but you still need to understand these tools.
