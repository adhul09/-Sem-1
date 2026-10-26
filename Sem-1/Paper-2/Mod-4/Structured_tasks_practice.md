# Apply Concepts Through Structured Tasks

## 1. Optimize an existing component using memoization

**Before:** every keystroke in the search box re-renders every product and re-runs the filter.

**After:** `useMemo` for the filter, `React.memo` for the item, `useCallback` for the handler.

```jsx
import React, { useState, useMemo, useCallback } from "react";

const ProductItem = React.memo(function ProductItem({ product, onAdd }) {
  console.log("Rendered:", product.name);
  return (
    <li>
      {product.name}
      <button onClick={() => onAdd(product.id)}>Add</button>
    </li>
  );
});

function ProductList({ products }) {
  const [search, setSearch] = useState("");
  const [cart, setCart] = useState([]);

  const visible = useMemo(
    () => products.filter(p => p.name.toLowerCase().includes(search.toLowerCase())),
    [products, search]
  );

  const handleAdd = useCallback((id) => {
    setCart(prev => [...prev, id]);
  }, []);

  return (
    <div>
      <input value={search} onChange={e => setSearch(e.target.value)} />
      <p>Items in cart: {cart.length}</p>
      <ul>
        {visible.map(p => (
          <ProductItem key={p.id} product={p} onAdd={handleAdd} />
        ))}
      </ul>
    </div>
  );
}
```

**Check:** open the console. Adding to the cart should only log for items whose props changed, not for every product.

## 2. Refactor state using useReducer

**Before:** several `useState` calls and update functions for a to-do list. **After:** one reducer.

```jsx
import { useReducer } from "react";

function todoReducer(state, action) {
  switch (action.type) {
    case "add":
      return [...state, { id: Date.now(), text: action.text, done: false }];
    case "toggle":
      return state.map(t => (t.id === action.id ? { ...t, done: !t.done } : t));
    case "remove":
      return state.filter(t => t.id !== action.id);
    default:
      return state;
  }
}

function Todo() {
  const [todos, dispatch] = useReducer(todoReducer, []);

  return (
    <ul>
      {todos.map(t => (
        <li key={t.id}>
          <span
            onClick={() => dispatch({ type: "toggle", id: t.id })}
            style={{ textDecoration: t.done ? "line-through" : "none" }}
          >
            {t.text}
          </span>
          <button onClick={() => dispatch({ type: "remove", id: t.id })}>X</button>
        </li>
      ))}
    </ul>
  );
}
```

## 3. Implement global state using Context API

Share the to-do state (and `dispatch`) with any component.

```jsx
// TodoContext.jsx
import { createContext, useReducer, useContext } from "react";
import { todoReducer } from "./todoReducer";

const TodoContext = createContext();

export function TodoProvider({ children }) {
  const [todos, dispatch] = useReducer(todoReducer, []);

  return (
    <TodoContext.Provider value={{ todos, dispatch }}>
      {children}
    </TodoContext.Provider>
  );
}

export const useTodos = () => useContext(TodoContext);
```

```jsx
// main.jsx
<TodoProvider>
  <App />
</TodoProvider>

// Any component, no props needed
const { todos, dispatch } = useTodos();
```

## 4. Split components using lazy loading

```jsx
import { lazy, Suspense } from "react";
import { Routes, Route } from "react-router-dom";

const Home = lazy(() => import("./pages/Home"));
const Stats = lazy(() => import("./pages/Stats"));

function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/stats" element={<Stats />} />
      </Routes>
    </Suspense>
  );
}
```

Each page needs a **default export**.

## 5. Build a small application combining all concepts

**Idea: Task Manager**

| Feature | Concept used |
|---|---|
| Add, toggle and delete tasks | `useReducer` |
| Share tasks across components | Context API (`TodoProvider`) |
| Filter by All / Done / Pending | `useMemo` |
| Each task row | `React.memo` and `useCallback` |
| Stats page (done vs pending count) | `React.lazy` and `Suspense` |
| Navigation between pages | React Router |
| Optional: load tasks from an API | Server state (loading and error handling) |

**Suggested structure:**

```
src/
  components/
    TaskItem.jsx
    TaskForm.jsx
  context/
    TodoContext.jsx
    todoReducer.js
  pages/
    Home.jsx
    Stats.jsx
  App.jsx
  main.jsx
```

Build it step by step: first the plain version, then add each optimization one at a time and check that it actually helps.
