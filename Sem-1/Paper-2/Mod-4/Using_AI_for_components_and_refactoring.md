# Using AI for Component Generation and Refactoring

## 1. Component generation

AI can create a first version of a component quickly. The quality of the result depends on how clear your prompt is.

**Include in the prompt:**
- What the component does
- Tools and versions (React with Vite, plain CSS, React Router)
- Props and behavior
- Output format (one `.jsx` file, code only)
- Constraints (no external libraries, keep it simple)

**Vague prompt:**
```
Make a todo component.
```

**Better prompt:**
```
Create a React functional component called TodoList using hooks and useReducer.
Props: none. Features: add, toggle done, delete. Use plain CSS in a separate file.
No external libraries. Give the JSX and CSS in two separate code blocks.
```

**Always review the generated code:**
- Does it run without errors?
- Are `key` props used when rendering lists?
- Are hooks used correctly (top level only, dependency arrays correct)?
- Is it using outdated syntax (class components, old React Router `useHistory`)?
- Is the structure clean, with sensible names?

## 2. Refactoring

Refactoring means improving the **structure or readability of code without changing what it does**. AI is useful for suggesting this, but you should ask for specific goals.

**Example prompts:**
```
Refactor this component to use useReducer instead of multiple useState calls.
Keep the behavior exactly the same.
```
```
Split this 150-line component into smaller reusable components and explain
what each one is responsible for.
```
```
Find any unnecessary re-renders in this component and suggest fixes.
Explain why each change helps.
```

**Example: before and after**

```jsx
// Before: three separate states for one idea
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);
const [data, setData] = useState([]);
```

```jsx
// After (suggested by AI): one state object, easier to update together
const [state, setState] = useState({ loading: false, error: null, data: [] });
```

## 3. Good habits when using AI for code

- **Ask for an explanation**, not just the answer, so you understand the changes
- **Run and test** everything. AI can sound confident and still be wrong
- **Refine step by step**: ask for one change at a time instead of rewriting everything at once
- **Check against the official docs** when something looks unfamiliar or outdated
- **Don't accept extra complexity** you didn't ask for (see the next topic)
- Use AI to **learn faster**, but make sure you can explain the final code yourself
