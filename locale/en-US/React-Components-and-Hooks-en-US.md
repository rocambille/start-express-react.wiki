**Summary**: This page documents the basics of client-side routing with React Router and state management with custom hooks in StartER.

## Routing and UI

In a React application, the user interface (UI) is built using components. Client-side routing, provided by React Router, allows navigating between different views without reloading the entire page. **Hooks** are used to isolate business logic (data fetching, state updates) outside purely visual components.

## Building your interface

### Creating routes

Coupled with [React Router in *data* mode](https://reactrouter.com/start/data/custom), StartER provides an entry point for your React pages in the `src/react/routes/tsx` file: this is where you must declare your React routes. Each route has two mandatory parts: a URL pattern and an element to display when the pattern matches the current URL in the browser's address bar.

If you want to build a <abbr title="Single Page Application">SPA</abbr>, your `routes.tsx` file should look like:

```tsx
import App from "./components/App";

export default [
  {
    path: "/",
    element: <App />
  },
];
```

Where `App` is the root component of your SPA.

For a <abbr title="Multi-Page Application">MPA</abbr>, your `routes.tsx` file should export an array defining multiple routes. A common practice is to add a "layout" system for elements shared between pages: the `<Outlet />` element injects the varying part of a page into the `<Layout>`.

```tsx
function Layout({ children }) {
  return (
    <>
      <Header />
      <main>
        {children}
      </main>
      <Footer />
    </>
  );
}

export default [
  {
    path: "/",
    element: (
      <Layout>
        <Outlet /> {/* <Home /> or <About />,
        depending on the URL in the browser */}
      </Layout>
    ),
    children: [
      {
        index: true,
        element: <Home />,
      },
      {
        path: "/about",
        element: <About />,
      },
    ],
  },
];
```

Once your routes are defined, you can associate React components with them.

### Custom hook

A custom hook is a reusable function that encapsulates logic related to a specific need, such as fetching or updating data.

The `hooks.ts` file declares a [custom hook](https://react.dev/learn/reusing-logic-with-custom-hooks): `useItems`.

```tsx
export const useItems = () => {
  // do something
};
```

This custom hook allows us to encapsulate logic and return a representation of it.

```tsx
export const useItems = () => {
  // do some logic

  return {
    // some values resulting from logic
  };
};
```

Now we need to fill the value returned by `useItems`. This is where the custom hook comes into play: fetching data.

```tsx
import { cache } from "./utils";

export const useItems = () => {
  const items = use<Item[]>(cache("/api/items"));

  return {
    items,
  };
};
```

The `cache` utility function fetches data with caching: this is necessary to avoid an infinite loop of calls with React's `use` function.

Also, `useItems` provides callback functions to update items: these functions are responsible for explicitly invalidating the cache.

```tsx
import { cache, invalidateCache } from "../utils";

export const useItems = () => {
  const items = use<Item[]>(cache("/api/items"));

  const addItem = (partialItem: Omit<Item, "id">) => {
    // ...

    invalidateCache("/api/items");
  };

  return {
    items,
    addItem,
  };
};
```

> [!NOTE]
> This example is simplified. See the [full code](https://github.com/rocambille/start-express-react/blob/main/src/react/components/item/hooks.ts) for details.

This way, most of the data fetching and updating logic on the client side is centralized in the hook, separating data access from display.

## Best practices and Use cases

* **Separate logic and display**: Use custom hooks (`useItems`, `useAuth`, etc.) to keep your UI components clean and simple.
* **Caching**: Cleverly use the `cache` utility function to avoid unnecessary network calls.

## See also

* [[Creating your first resource|Creating-your-first-resource-en-US]]
* [[One server|One-server-en-US]]
