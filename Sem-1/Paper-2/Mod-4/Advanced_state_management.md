# Understanding Advanced State Management

## 1. useReducer for complex state

`useReducer` is an alternative to `useState` when state has **several related values** or **many ways of changing**. All updates go through one function called a **reducer**.

```jsx
import { useReducer } from "react";

const initialState = { count: 0 };

function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    case "decrement":
      return { count: state.count - 1 };
    case "reset":
      return initialState;
    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      <h1>{state.count}</h1>
      <button onClick={() => dispatch({ type: "increment" })}>+</button>
      <button onClick={() => dispatch({ type: "decrement" })}>-</button>
      <button onClick={() => dispatch({ type: "reset" })}>Reset</button>
    </div>
  );
}
```

- **state**: the current value
- **dispatch**: sends an **action** (a small object describing what happened)
- **reducer**: takes `(state, action)` and returns the **new state**. It must be a pure function and never change the old state directly.

| | useState | useReducer |
|---|---|---|
| Best for | Simple, independent values | Complex or related state, many update types |
| Update style | `setValue(newValue)` | `dispatch({ type: "..." })` |
| Logic lives | Scattered in handlers | In one reducer function |

## 2. Global state concept

**Local state** belongs to one component. **Global state** is data that **many components in different places** need, such as the logged-in user, theme or cart.

**Prop drilling problem:** passing data through many layers of components that don't use it, just to reach a deeply nested child.

```
App -> Layout -> Sidebar -> UserMenu -> Avatar   (only Avatar needs "user")
```

Every component in between has to pass `user` down as a prop. This is messy and hard to maintain.

## 3. Context API using useContext

Context lets you share data with any component in the tree **without passing props through every level**.

**Step 1: create the context and a provider**

```jsx
// ThemeContext.jsx
import { createContext, useState, useContext } from "react";

const ThemeContext = createContext();

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  return useContext(ThemeContext);
}
```

**Step 2: wrap your app**

```jsx
// main.jsx
<ThemeProvider>
  <App />
</ThemeProvider>
```

**Step 3: use it in any component**

```jsx
import { useTheme } from "./ThemeContext";

function ThemeButton() {
  const { theme, setTheme } = useTheme();

  return (
    <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>
      Current: {theme}
    </button>
  );
}
```

## 4. Avoiding prop drilling using context

With context, `Avatar` reads `user` directly, and `Layout`, `Sidebar` and `UserMenu` don't need to know about it:

```
Without context: App -> Layout -> Sidebar -> UserMenu -> Avatar (props at every step)
With context:    App (Provider) ................ Avatar (useContext)
```

**Things to remember:**
- When the context value changes, **every component using it re-renders**
- Context is great for rarely changing data (theme, logged-in user, language)
- For very frequent updates or large apps, libraries like Redux or Zustand are often used
- You can combine both: `useReducer` for the logic and Context to share it everywhere
