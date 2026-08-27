**Summary**: This page documents how data reactivity works in StartER, leveraging React's cache system and the standard `useMutate` hook.

**What you'll learn:**
- Identify the key React components provided by StartER
- Use the `useMe()` hook and `DataRefreshProvider`
- Understand how forms and mutations work in StartER

## Routing, UI, and Styling

Routing is handled by **React Router**. Each page is a React component associated with a path in `src/react/routes.tsx`. For styling, StartER uses an unopinionated 3-tier strategy with Pico CSS (see [[Styling]] for complete details). StartER uses a modern approach based on **Promises** and caching to manage data loading.

## Data management

StartER separates data retrieval (Reading) from data modification (Writing).

### Reading: `use()` and `getOrFetch()`

To fetch data, we advise to use React's `use` function with the `getOrFetch` utility function of StartER. These functions ensure that the same request is not sent repeatedly during re-renders.

Example in `ItemList.tsx`:

```tsx
import { use } from "react";
import { getOrFetch } from "../../helpers/cache";

function ItemList() {
  // Suspends the component until data arrives
  const items = use(getOrFetch<Item[]>("/api/items"));

  return (
    <ul>
      {items.map(item => <li key={item.id}>{item.title}</li>)}
    </ul>
  );
}
```

Why `use(getOrFetch())` instead of `useEffect` or route loaders?

<table>
<tr>
<th>

Traditional React (`useEffect`)

</th>
<th>

StartER React 19 (`use` + `getOrFetch`)

</th>
<th>

React Router (`loader`)

</th>
</tr>
<tr>
<td align="left">

```tsx
const [items, setItems] = useState<Item[]>([]);

const [loading, setLoading] = useState(true);
const [error, setError] = useState(null);

useEffect(() => {
  fetch("/api/items")
    .then(res => res.json())
    .then(setItems)
    .catch(setError)
    .finally(() => setLoading(false));
}, []);

if (loading) return <p>Loading...</p>;
if (error) return <p>Error</p>;
return <ul>{items.map(...)}</ul>;
```

</td>
<td align="left">

```tsx
// 1 single declarative line
const items = use(getOrFetch<Item[]>("/api/items"));

// Loading & errors handled by Suspense & ErrorBoundary
return <ul>{items.map(...)}</ul>;
```

</td>
<td align="left">

```tsx
// src/react/routes.tsx
const routes: RouteObject[] = [
  {
    path: "/",
    loader: () => fetch("/api/items"),
    element: <ItemList />,
  },
];
```

```tsx
// src/react/components/item/ItemList.tsx
const items = useLoaderData<Item[]>();

return <ul>{items.map(...)}</ul>;
```

</td>
</tr>
</table>

The `use(getOrFetch())` approach provides the following advantages:

* No manual `loading`/`error` states scattered across components.
* Data fetching is colocated inside the component rather than detached in a separate route loader, making feature components self-contained.
* React 19 Suspense suspends natively until the promise resolves, with zero external state library dependencies.

> [!TIP]
> This basic `getOrFetch` call demonstrates component suspension. For paginated resources requiring custom headers and response parsing, see [[Pagination]].

### Writing: `useMutate()` and reactivity

The challenge for "data-driven" React applications is updating the interface after a modification (mutation). StartER solves this via **DataRefreshContext** and the `useMutate` hook.

#### The mutation lifecycle:
1. **Mutation**: API call (POST/PUT/DELETE) via the `apiMutate()` function.
2. **Invalidation**: removal of stale data from the cache via `forget()`. You can also clear the entire cache by using `forget("*")`.
3. **Refresh**: triggering a global refresh via a "tick" (a refresh counter) that forces React to re-suspend components and thus re-fetch fresh data.

The `useMutate` hook encapsulates these three steps:

```tsx
// src/react/components/item/ItemCreate.tsx
const mutate = useMutate();

const addItem = async (partialItem) => {
  await mutate(
    "/api/items",     // URL
    "post",           // Method
    partialItem,      // Request body
    ["/api/items"]    // Paths to forget in cache
  );

  // Redirect or success message
};
```

### DataRefreshProvider

For this system to work, the application must be wrapped in a `<DataRefreshProvider>`. This is already configured in `src/react/routes.tsx`.

It provides a "global signaling" mechanism: as soon as a mutation succeeds, all components using cached (and forgotten) data will automatically update to display the most recent data.

### User session: `useMe()` and `<MeProvider>`

User authentication state is centralized in `src/react/components/auth/MeContext.tsx`.

The `<MeProvider>` component (configured at the root route in `src/react/routes.tsx`) wraps the application and exposes the current user session and authentication actions through the `useMe()` hook:

```tsx
import { useMe } from "../components/auth/MeContext";

function UserNav() {
  const { user, isAuthenticated, logout } = useMe();

  if (!isAuthenticated) {
    return <a href="/login">Log in</a>;
  }

  return (
    <div>
      <p>hello, {user.name}!</p>
      <button type="button" onClick={logout}>Log out</button>
    </div>
  );
}
```

The `useMe()` hook exposes the following state and actions:

| Property / Method | Type | Description |
| :--- | :--- | :--- |
| `user` | `User \| null` | The currently authenticated user entity (or `null` if anonymous). |
| `isAuthenticated` | `boolean` | `true` if a user session is active (`user != null`). |
| `sendMagicLink` | `(email: string) => Promise<void>` | Sends a magic login link to the given email address. |
| `verifyMagicLink` | `(token: string) => Promise<void>` | Verifies a magic link token and establishes the session. |
| `logout` | `() => Promise<void>` | Clears the session cookie on the server and resets client user state. |
| `updateMe` | `(data) => Promise<void>` | Updates current user profile details (nickname, email). |
| `updateMeAvatar` | `(file \| null) => Promise<void>` | Uploads a new avatar image or deletes the current one. |
| `deleteMe` | `() => Promise<void>` | Deletes the current user account and logs out. |

## Best practices and use cases

* Keep UI components pure by using `use(getOrFetch(...))` for data queries and `useMutate()` for modifications.
* Always supply the array of affected resource paths to `useMutate()` to ensure stale cached entries are cleared after a mutation.
* Access user state declaratively with `useMe()` rather than passing user props manually through component hierarchies.

## See also

* [[Creating your first resource]]
* [[How data flows]]
* [[Authentication]]
* [[Express API and validation]]
* [[Creating your first tests]]
