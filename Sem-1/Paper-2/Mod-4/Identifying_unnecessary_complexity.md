# Identifying Unnecessary Complexity

## What is unnecessary complexity?

Code that is harder than it needs to be: extra tools, extra layers or extra state that don't solve a real problem. Simple code is easier to read, debug and change.

**Two guiding ideas:**
- **KISS** (Keep It Simple): choose the simplest solution that works
- **YAGNI** (You Aren't Gonna Need It): don't add features or abstractions "just in case"

## Common signs in React code

| Sign of unnecessary complexity | Simpler approach |
|---|---|
| `useMemo`, `useCallback` and `React.memo` everywhere | Use them only where you measured a slow render |
| Context for data used by only 1 or 2 nearby components | Just pass props |
| `useReducer` for a single true/false value | `useState` is enough |
| Storing derived data in state and syncing it with `useEffect` | Calculate it during render |
| Copying props into state | Use the props directly |
| Lazy loading tiny components | Only split big or rarely used pages |
| Many tiny wrapper components that add no value | Keep related UI together |
| Redux or other libraries for a small app | `useState` and Context are enough |

## Example: derived state

**Unnecessary:**

```jsx
const [firstName, setFirstName] = useState("");
const [lastName, setLastName] = useState("");
const [fullName, setFullName] = useState("");

useEffect(() => {
  setFullName(firstName + " " + lastName);
}, [firstName, lastName]);
```

**Simple:**

```jsx
const [firstName, setFirstName] = useState("");
const [lastName, setLastName] = useState("");

const fullName = firstName + " " + lastName; // just calculate it
```

The first version needs an extra state and an extra effect, and renders twice. The second does the same job in one line.

## Example: over-memoizing

**Unnecessary:**

```jsx
const label = useMemo(() => "Hello " + name, [name]);
const handleClick = useCallback(() => console.log("hi"), []);
```

Joining two strings is cheap, and nothing here is passed to a memoized child. Plain code is better:

```jsx
const label = "Hello " + name;
const handleClick = () => console.log("hi");
```

## A simple ladder for choosing state tools

Start at the top and move down **only when the simpler option stops working**:

1. Local `useState` in one component
2. Lift state up to the nearest common parent
3. `useReducer` when updates get complex
4. Context when many distant components need the data
5. External library (Redux, Zustand) for large apps

## Questions to ask yourself

- Is there a **real problem** this code solves, or am I adding it "just in case"?
- Could this be done with **fewer** states, files or tools?
- Would a new teammate **understand** this quickly?
- Did I **measure** a performance problem before optimizing?

If the answer to the first question is "no", remove it.
