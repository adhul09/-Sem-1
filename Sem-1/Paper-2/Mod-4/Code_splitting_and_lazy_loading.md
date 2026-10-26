# Understanding Code Splitting and Lazy Loading

## The problem

By default, the bundler puts all your code into **one big JavaScript file**. The browser must download all of it, even for pages the user never visits. That makes the first load slow.

**Code splitting** breaks the bundle into smaller pieces (chunks) that load **only when needed**.

## 1. React.lazy

`React.lazy` loads a component **only when it is about to be rendered**. It must be used with `Suspense`, which shows a fallback while the component loads.

```jsx
import { lazy, Suspense } from "react";

const About = lazy(() => import("./pages/About"));

function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <About />
    </Suspense>
  );
}
```

**Important:** `lazy` works with components that use a **default export**.

## 2. Dynamic imports

A normal import loads the file upfront. A **dynamic import** `import()` loads it **on demand** and returns a **promise**.

```js
// Static import: always loaded at the start
import { add } from "./math.js";

// Dynamic import: loaded only when this code runs
button.onclick = async () => {
  const module = await import("./math.js");
  console.log(module.add(2, 3)); // 5
};
```

`React.lazy` is built on top of dynamic imports.

## 3. Improving performance using code splitting

The best place to start is **route-based splitting**: each page becomes its own chunk, loaded only when the user visits it.

```jsx
import { lazy, Suspense } from "react";
import { Routes, Route } from "react-router-dom";

const Home = lazy(() => import("./pages/Home"));
const About = lazy(() => import("./pages/About"));
const Dashboard = lazy(() => import("./pages/Dashboard"));

function App() {
  return (
    <Suspense fallback={<p>Loading page...</p>}>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/dashboard" element={<Dashboard />} />
      </Routes>
    </Suspense>
  );
}
```

**Benefits:**
- Smaller first download, so the app **loads faster**
- Users only download the code they actually use
- Vite automatically creates a separate chunk for every dynamic import

**How to see it working:**
- Run `npm run build` and look at the output: you will see multiple JS files
- Open the browser DevTools, go to the Network tab, and watch a new file load when you open a page

**When to use it:** big pages, rarely visited pages (admin, dashboard), heavy libraries (charts, editors). Don't lazy load tiny components, since the extra request costs more than it saves.
