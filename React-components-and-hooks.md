**Summary**: This page documents how data reactivity works in StartER, leveraging React's cache system and the standard `mutate` helper.

**What you'll learn:**
- Identify the key React components provided by StartER
- Use the `useRefresh()` and `useMe()` hooks
- Understand how forms and mutations work in StartER

## Routing, UI, and Styling

Routing is handled by **React Router**. Each page is a React component associated with a path in `src/react/routes.tsx`. For styling, StartER uses an unopinionated 3-tier strategy with Pico CSS (see [[Styling]] for complete details). StartER uses a modern approach based on **Promises** and caching to manage data loading.

## Data management

StartER separates data retrieval (Reading) from data modification (Writing).

### Reading: `use()` and `getOrFetch()`

To fetch data, we advise to use React's `use` function with the `getOrFetch` utility function of StartER. These functions ensure that the same request is not sent repeatedly during re-renders.

Simplified example, based on `ItemList.tsx`:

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

#### The React 19 Suspense mental model

If you are used to fetching data inside `useEffect` or with third-party libraries, React 19's `use()` primitive represents an important mental model shift:

1. When `use(promise)` encounters a pending promise, it immediately halts the component's execution and unwinds up the React tree to find the nearest `<Suspense fallback={<Loading />}>`. React displays the fallback while the promise remains unsettled.
2. Once the promise resolves, React re-renders the component from the top. The second time `use()` runs, the data is immediately available and rendering completes.
3. If the promise rejects (for example, a 500 server error), the rejection bubbles up to the nearest `<ErrorBoundary>`. In StartER, `<Suspense>` handles the *pending* state, while `<ErrorBoundary>` handles the *error* state.

> [!IMPORTANT]
> **The Golden Rule: keep render idempotent.**
>
> Because a suspended component function will execute multiple times (once while pending, again when resolved), **never perform side-effects, state mutations, or external subscriptions before or around `use()`**. Keep your component body pure: place side-effects strictly inside event handlers, form actions, or `useEffect`.

> [!IMPORTANT]
> **Why `getOrFetch()` is essential?**
>
> Calling `use(fetch("/api/items"))` directly would create a brand-new Promise on every single render pass, triggering an infinite loop of suspensions. `getOrFetch()` memoizes the in-flight and resolved promises in an in-memory registry (`promisesByUrl`). All concurrent render passes share the exact same Promise instance, deduplicating network calls automatically.

### Writing: `mutate()` and reactivity

The challenge for "data-driven" React applications is updating the interface after a modification (mutation). StartER solves this via the cache invalidation layer (`src/react/helpers/cache.ts`) and the `mutate()` helper (`src/react/helpers/mutate.ts`).

#### The mutation lifecycle:
1. **Mutation**: API call (POST/PUT/DELETE) via the `mutate()` function with automatic CSRF token attachment.
2. **Refresh & Invalidation**: Passing paths (e.g. `["/api/items"]`) to `mutate()` automatically evicts stale data from the cache via `refresh()` and signals subscribed components to re-render.
3. **Re-rendering**: Components subscribed via `useRefresh(paths)` re-suspend and re-fetch fresh data without re-rendering unrelated parts of the app.

Using `mutate()` in components:

```tsx
// src/react/components/item/ItemCreate.tsx
import { mutate } from "../../helpers/mutate";

const addItem = async (partialItem) => {
  await mutate(
    "/api/items",     // URL
    "post",           // Method
    partialItem,      // Request body
    ["/api/items"]    // Paths to invalidate and refresh
  );

  // Redirect or success message
};
```

### Fine-grained reactivity: `useRefresh()`

StartER provides a fine-grained, zero-overhead subscription mechanism directly through `useRefresh`:
- Components subscribe to updates for a specific path, multiple paths, or all paths (defaulting to `"*"`):
  ```tsx
  useRefresh("/api/items");
  // Or multiple paths:
  useRefresh(["/api/items", "/api/users"]);

  const items = use(getOrFetch<Item[]>("/api/items"));
  ```
- When a mutation succeeds on `/api/items`, only components watching `/api/items` re-render; unrelated pages, menus, and layouts remain untouched.

### User session: `useMe()` and `<MeProvider>`

User authentication state is centralized in `src/react/components/auth/MeContext.tsx`.

The `<MeProvider>` component (configured at the root route in `src/react/routes.tsx`) wraps the application and exposes the current user session and authentication actions through the `useMe()` hook:

```tsx
import MagicLinkForm from "../components/auth/MagicLinkForm";
import { useMe } from "../components/auth/MeContext";

function UserNav() {
  const { user, isAuthenticated, logout } = useMe();

  if (!isAuthenticated) {
    return <MagicLinkForm />;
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
| `updateMe` | `(data) => Promise<void>` | Updates current user profile details (name, email). |
| `updateMeAvatar` | `(file \| null) => Promise<void>` | Uploads a new avatar image or deletes the current one. |
| `deleteMe` | `() => Promise<void>` | Deletes the current user account and logs out. |

## Best practices and use cases

* Keep UI components pure by using `use(getOrFetch(...))` for data queries and `mutate()` for modifications.
* Always supply the array of affected resource paths to `mutate()` to ensure stale cached entries are cleared after a mutation.
* Access user state declaratively with `useMe()` rather than passing user props manually through component hierarchies.

## See also

* [[Creating your first resource]]
* [[How data flows]]
* [[Authentication]]
* [[Express API and validation]]
* [[Creating your first tests]]
