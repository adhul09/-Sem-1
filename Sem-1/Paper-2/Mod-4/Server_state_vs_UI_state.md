# Understanding Server State vs UI State

## 1. Difference between Local/UI state and Server state

| | Local / UI state | Server state |
|---|---|---|
| What it is | Data that only the interface needs | Data that lives on a server or database |
| Examples | Modal open/closed, input text, selected tab, theme | Users list, products, posts, orders |
| Who owns it | The browser (your component) | The backend |
| Speed | Instant and synchronous | Asynchronous (takes time to fetch) |
| Can it be outdated? | No, you control it | Yes, someone else may change it on the server |
| Tool | `useState`, `useReducer`, Context | `fetch` + `useEffect`, or TanStack Query / SWR |

```jsx
const [isOpen, setIsOpen] = useState(false);   // UI state
const [users, setUsers] = useState([]);         // server state (copied from the backend)
```

## 2. Basic server state handling concepts

Server data needs extra handling that UI state does not:

- **Loading**: show something while waiting
- **Error**: handle failed requests
- **Caching**: avoid fetching the same data again and again
- **Refetching**: update the data when it becomes outdated
- **Syncing**: keep the UI matching the server after create, update or delete

**Basic handling with fetch and useEffect:**

```jsx
import { useState, useEffect } from "react";

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then(res => {
        if (!res.ok) throw new Error("Request failed");
        return res.json();
      })
      .then(data => setUsers(data))
      .catch(err => setError(err.message))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <ul>
      {users.map(u => <li key={u.id}>{u.name}</li>)}
    </ul>
  );
}
```

**Libraries that handle this for you** (basic idea): **TanStack Query (React Query)** and **SWR** give you loading, error, caching and refetching automatically.

```jsx
const { data, isLoading, error } = useQuery({
  queryKey: ["users"],
  queryFn: () => fetch("/api/users").then(res => res.json()),
});
```

## 3. Why separation is important

- **Different nature:** UI state is instant and under your control. Server state is async, can get stale and is shared with other users.
- **Less repeated code:** you don't write loading, error and cache logic by hand in every component.
- **Fewer bugs:** mixing them (for example, storing fetched data in global context and updating it manually) leads to outdated or duplicated data.
- **Cleaner code:** UI state stays small and simple, and server data is managed in one dedicated way.
- **Better performance:** caching and refetching are handled properly, so fewer unnecessary network calls.

**Simple rule:** if the data comes from a server, treat it as server state. If it only exists to control what the screen looks like, it's UI state.
