**Summary**: This tutorial guides you through creating a complete resource (an "item") from receiving the request on the backend to creating the user interface on the frontend.

**What you'll learn:**
- Design a database table for a new resource
- Build a complete Express module (routes, actions, repository, validator)
- Create React CRUD components connected to your API
- Use `make:clone` to scaffold a new module

## The resource concept

In modern web development, a **resource** represents a business entity (a user, an article, a product, or any *item*). Managing this resource involves creating access points on the server (via an API) and corresponding client-side views (via React components) to allow creation, read, update, and deletion operations (CRUD).

## Part 1: the database with SQLite

In our "Zero-Config" architecture with [SQLite](https://www.sqlite.org/index.html), when adding a new resource, the very first thing to do is define its table in the database.

1. **Schema update**: open the `src/database/schema.sql` file and add the `CREATE TABLE` declaration for your new resource.
2. **Data update (optional)**: if you wish, you can add some test data (called *fixtures* or *seeds* in other ecosystems) to `src/database/seeder.sql`.
3. **Reset**: to make your local `database.sqlite` file take these changes into account, run the following command in your terminal:

```bash
npm run database:reset
```

> [!TIP]
> 🤖 **AI shortcut**: instead of writing SQL by hand, ask your AI agent: "Create a `CREATE TABLE` statement for a `task` resource with `title`, `description`, and `user_id`. Add it to `schema.sql` and run `npm run database:reset`."

> [!TIP]
> This works perfectly during prototyping. If you later deploy your application to production, schema changes are handled differently. See [[Database migrations]].

> [!CAUTION]
> Attention, this command completely resets your local database. All existing data will be erased and replaced by the data from `seeder.sql`.

## Part 2: the backend with Express

In StartER, the main server (in the `server.ts` file) relies on the definition of routes in the `src/express/routes.ts` file.

```typescript
const app = express();

// ...

app.use((await import("./src/express/routes")).default);

// ...
```

The `src/express/routes.ts` file declares and exports an instance of `express.Router`.

```typescript
import { Router } from "express";

const router = Router();

// ...

export default router;
```

You can define routes with this `router` mini-app, exactly identically to the main app.

A "simple" Express route combines an HTTP method (`get`, `post`...), a URL path, and a callback function.

```typescript
router.get("/api", (req, res) => { /* ... */ });
/*      ↓     ↓         ↓
     method  path    callback
*/
```

The `(req, res) => { /* ... */ }` callback is a function with access to the request (`req`) and response (`res`) objects in the application's [[request lifecycle]]. This function can:

* Run code,
* Make changes to request and response objects,
* Complete the request-response cycle.

Alternatively, you can separate the callback declaration from the route declaration. Separating declarations allows callback code to be moved to separate files, leaving only route declarations in the `routes.ts` file: one file = one responsibility.

```typescript
import { type RequestHandler, Router } from "express";

const router = Router();

/* ************************************************************************ */

// Callback import

import { sendHelloWorld } from "./path/to/module";

// Route declaration

router.get("/api", sendHelloWorld);

/* ************************************************************************ */

export default router;
```

This practice is the foundation of module construction in the Express part of StartER.

### Creating a module

Express is a minimalist framework that does not dictate any particular file organization. In StartER, we chose to structure the Express part with a *modular architecture*.

---

**Modular architecture consists of grouping functionality by theme, with each module being autonomous and dedicated to a specific resource.**

---

Most often, a theme corresponds to a *resource served by the web API*. For example, let's build a module together for an `item` resource (in this example, an *item* is a fictitious object with a title: the `item` module is provided by default in the StartER code). The first step is to create an `item` folder in the `src/express/modules` folder. The second step is to create a route "sub-file" in our `item` folder:

```text
src/express
├── routes.ts
└── modules
    └── item
        └── itemRoutes.ts
```

> [!TIP]
> **File naming conventions**: StartER presents Express modules using camelCase filenames (`itemActions.ts`, `itemRepository.ts`) for simplicity and pedagogical clarity. However, in larger projects, developers may choose dot-notation conventions (`item.actions.ts`, `item.repository.ts`), which enables automatic file nesting in modern IDEs like VS Code.

The `itemRoutes.ts` file is the entry point for the `item` module: it must declare and export an isolated *router* for "item" routes.

```typescript
import { Router } from "express";

const itemRoutes = Router();

// ...

export default itemRoutes;
```

You can then use this `item` module in `src/express/routes.ts`:

```typescript
// ...

import itemRoutes from "./modules/item/itemRoutes";

router.use(itemRoutes);

// ...
```

At this stage, the `item` module will be built "freely" by adding whatever is necessary to the item routes. After a few files, this might result in an `item` folder like this:

```text
src/express
├── routes.ts
└── modules
    └── item
        ├── itemActions.ts
        ├── itemParamConverter.ts
        ├── itemRepository.ts
        ├── itemRoutes.ts
        └── itemValidators.ts
```

The "free" way depends on your own practices and habits, and one module doesn't have to look like another. Some habits that might justify adding a file to a module (non-exhaustive list):

* One file = one responsibility. This is the basic principle that can guide your choices.
* Isolating reusable functionality across multiple modules.
* Repeating a similar module construction.

---

**Make modules until you find an organization that speaks to you.**

**Trust your logic... and be inspired by others.**

---

💡 To create a new Express module from the `item` module, use the clone script:

```bash
npm run make:clone -- src/express/modules/item src/express/modules/post Item Post
```

This script duplicates all module files and automatically replaces `Item` identifiers with `Post`. This gives you a complete Express module ready to customize.

> [!IMPORTANT]
> **Don't forget to register your routes!**
> The command created the files, but your application doesn't know them yet. You must import and use your new routes in the `src/express/routes.ts` file.

> [!TIP]
> 🤖 **AI shortcut**: `make:clone` is the best way to give an AI agent the correct context. Prompt: "Clone the `item` module into `post` using the CLI, then implement the SQL queries in `postRepository.ts` to match the new schema."

> [!IMPORTANT]
> **Understanding the authentication wall**
> The `itemRoutes.ts` file uses a pattern called the "authentication wall": a single `router.use()` call that separates public routes (above) from authenticated routes (below).
>
> ```typescript
> // Public routes: no authentication required
> router.get(BASE_PATH, itemActions.browse);
> router.get(ITEM_PATH, itemActions.read);
>
> // ── Authentication wall ──────────────────────
> router.use(BASE_PATH, authActions.verifyAccessToken);
>
> // Authenticated routes: everything below requires login
> router.post(BASE_PATH, itemValidators.add, itemActions.add);
> ```
>
> When you clone a module, this wall may be already in place. If you add new routes, make sure they are placed **above** the wall (for public access) or **below** it (for authenticated access). A route placed below the wall and called without a valid token for `verifyAccessToken` will return `401 Unauthorized`.

### Isolating actions

Once the routes are in place, it's time to isolate business logic into reusable actions.

To share our logic, when we built our `item` module, we created a first file next to `itemRoutes.ts`: an `itemActions.ts` file to declare the **actions** used by the "item" routes.

```typescript
const browse = (req, res) => {
  const items = /* we will tackle this next */;

  res.json(items);
};

export default { browse };
```

The `browse` action is importable and usable in `itemRoutes.ts`:

```typescript
import { Router } from "express";

const itemRoutes = Router();

/* ************************************************************************ */

import itemActions from "./modules/item/itemActions";

itemRoutes.get("/api/items", itemActions.browse);

/* ************************************************************************ */

export default itemRoutes;
```

This approach makes your code more readable and facilitates testing actions independently of routes.

A TypeScript word: To enable type inference on `req` and `res` objects, we recommend typing your action with Express `RequestHandler` type.

```typescript
import type { RequestHandler } from "express";

const browse: RequestHandler = (req, res) => {
  const items = /* we will tackle this next */;

  res.json(items);
};

export default { browse };
```

> 👉 To access and manipulate data in your actions, check out: [[The Repository pattern]] and [[Express API and validation]].

## Part 3: the frontend with React

Once the API is ready, you need to build the interface.

StartER provides examples of components for manipulating items (an *item* is here a fictitious object with a title):

* the `<ItemList>` component displays a list of items,
* the `<ItemShow>` component displays a read-only item and an `<ItemDeleteForm>` deletion form,
* the `<ItemEdit>` component displays an `<ItemForm>` form for modifying an item,
* the `<ItemCreate>` component displays an `<ItemForm>` form for creating an item.

These components form a <abbr title="Create Read Update Delete">CRUD</abbr> for items, as they provide graphical interfaces for creating, reading, updating, and deleting items.

Finally, an `index.tsx` file defines the routes related to the items.

```tsx
import type { RouteObject } from "react-router";

import ItemCreate from "./ItemCreate";
import ItemEdit from "./ItemEdit";
import ItemList from "./ItemList";
import ItemShow from "./ItemShow";

export const itemRoutes: RouteObject[] = [
  {
    path: "/items/new",
    element: <ItemCreate />,
  },
  {
    path: "/items/:id/edit",
    element: <ItemEdit />,
  },
  {
    path: "/items",
    element: <ItemList />,
  },
  {
    path: "/items/:id",
    element: <ItemShow />,
  },
];
```

The components of this CRUD are located in the `item` subfolders of the `src/react/components` folder.

```text
src/react
├── routes.tsx
└── components
    └── item
        ├── index.tsx
        ├── ItemCreate.tsx
        ├── ItemDeleteForm.tsx
        ├── ItemEdit.tsx
        ├── ItemForm.tsx
        ├── ItemList.tsx
        └── ItemShow.tsx
```

This is an example way of doing things: you are free to adapt it or organize your components entirely differently.

To create a new React module from the `item` module, use the clone script:

```bash
npm run make:clone -- src/react/components/item src/react/components/post Item Post
```

> [!TIP]
> 🤖 **AI shortcut**: once cloned, ask your AI: "Update the React components in `src/react/components/post` to use the `/api/posts` endpoint and display the new fields from the database."

> [!IMPORTANT]
> **Don't forget to register your routes!**
> The command created the files, but your application doesn't know them yet. You must add your new routes to the array exported by the `src/react/routes.tsx` file to make them accessible.

### List

Objectives:

* Display the current page of items.
* Provide a link to each item's *Show* page.
* Provide a link to the *Create* page.

```tsx
import { use } from "react";
import { Link, useSearchParams } from "react-router";

import { getOrFetch, parseContentRangeTotal } from "../../helpers/cache";
import Pagination from "../Pagination";

const PAGE_SIZE = 10;

function ItemList() {
  const [searchParams] = useSearchParams();
  const page = Number(searchParams.get("page")) || 1;
  const start = (page - 1) * PAGE_SIZE;
  const end = start + PAGE_SIZE - 1;

  const { items, total } = use(
    getOrFetch<{
      items: Item[];
      total: number;
    }>("/api/items", {
      headers: { Range: `items=${start}-${end}` },
      parse: async (res) => ({
        items: await res.json(),
        total: parseContentRangeTotal(res.headers.get("Content-Range")),
      }),
    }),
  );

  return (
    <>
      <h1>Items</h1>
      <Link to="/items/new">Add</Link>
      <ul>
        {items.map((item) => (
          <li key={item.id}>
            <Link to={`/items/${item.id}`}>{item.title}</Link>
          </li>
        ))}
      </ul>
      <Pagination total={total} pageSize={PAGE_SIZE} currentPage={page} />
    </>
  );
}

export default ItemList;
```

> See [[Pagination]] for a detailed explanation of the `Range` / `Content-Range` design and the `getOrFetch` options.

### Show

Objectives:

* Display the details of the current item (the title).
* Provide a link to the item's *Edit* page.
* Display the deletion form.

```tsx
import { use } from "react";
import { Link, useParams } from "react-router";

import { getOrFetch } from "../../helpers/cache";
import ItemDeleteForm from "./ItemDeleteForm";

function ItemShow() {
  const { id } = useParams();

  const item = use(getOrFetch<Item>(`/api/items/${id}`));

  return (
    <>
      <h1>{item.title}</h1>
      <Link to={`/items/${item.id}/edit`}>Edit</Link>
      <ItemDeleteForm />
    </>
  );
}

export default ItemShow;
```

> [!NOTE]
> `useParams` reads the id from the current location (`/items/:id`).

### Delete

Objectives:

* Display the deletion form.
* Trigger the delete action upon submission.

```tsx
import { useNavigate, useParams } from "react-router";

import { useMutate } from "../../helpers/mutate";

function ItemDeleteForm() {
  const mutate = useMutate();
  const navigate = useNavigate();

  const { id } = useParams();

  const deleteItem = async () => {
    await mutate(`/api/items/${id}`, "delete", null, [
      "/api/items",
      `/api/items/${id}`,
    ]);

    navigate("/items");
  };

  return (
    <form action={deleteItem}>
      <button type="submit">Delete</button>
    </form>
  );
}

export default ItemDeleteForm;
```

### Create & Edit

Objectives for the *Create* page:

* Display the form.
* Create a new "empty" item.

```tsx
import { useNavigate } from "react-router";

import { useMutate } from "../../helpers/mutate";
import ItemForm from "./ItemForm";

function ItemCreate() {
  const mutate = useMutate();
  const navigate = useNavigate();

  const newItem = {
    title: "",
  };

  const addItem = async (partialItem: Omit<Item, "id" | "user_id">) => {
    await mutate("/api/items", "post", partialItem, ["/api/items"]);

    navigate("/items");
  };

  return (
    <ItemForm defaultValue={newItem} action={addItem}>
      <button type="submit">Add</button>
    </ItemForm>
  );
}

export default ItemCreate;
```

Objectives for the *Edit* page:

* Display the form.
* Pass the existing item provided by the API (`getOrFetch("/api/items/:id")`).

```tsx
import { use } from "react";
import { useNavigate, useParams } from "react-router";

import { getOrFetch } from "../../helpers/cache";
import { useMutate } from "../../helpers/mutate";
import ItemForm from "./ItemForm";

function ItemEdit() {
  const mutate = useMutate();
  const navigate = useNavigate();
  const { id } = useParams();

  const editItem = async (partialItem: Omit<Item, "id" | "user_id">) => {
    await mutate(`/api/items/${id}`, "put", partialItem, [
      "/api/items",
      `/api/items/${id}`,
    ]);

    navigate(`/items/${id}`);
  };

  const item = use(getOrFetch<Item>(`/api/items/${id}`));

  return (
    <ItemForm defaultValue={item} action={editItem}>
      <button type="submit">Edit</button>
    </ItemForm>
  );
}

export default ItemEdit;
```

The same `ItemForm` component is used for both pages. Props allow you to:

* Feed it with a new item or an existing item,
* Choose the action to trigger upon submission.

```tsx
import { type PropsWithChildren, useId, useState } from "react";
import { z } from "zod";
import type { $ZodIssue as ZodIssue } from "zod/v4/core";
import { FormError, hasError } from "../FormError";

const itemSchema = z.object({
  title: z.string().min(1, "The title is required"),
});

interface ItemFormProps extends PropsWithChildren {
  defaultValue: Omit<Item, "id" | "user_id">;
  action: (partialItem: Omit<Item, "id" | "user_id">) => void;
}

function ItemForm({ children, defaultValue, action }: ItemFormProps) {
  const titleId = useId();
  const [errors, setErrors] = useState<ZodIssue[]>([]);

  return (
    <form
      aria-label="item form"
      action={(formData) => {
        const parsed = itemSchema.safeParse(Object.fromEntries(formData));

        if (!parsed.success) {
          setErrors(parsed.error.issues);
          return;
        }

        setErrors([]);
        action(parsed.data);
      }}
    >
      <p>
        <label htmlFor={titleId}>title</label>
        <input
          id={titleId}
          type="text"
          name="title"
          defaultValue={defaultValue.title}
          // undefined omits the attribute; false would show a "valid" style prematurely
          aria-invalid={hasError(errors, "title") || undefined}
          aria-describedby={`${titleId}-error`}
        />
        <FormError issues={errors} name="title" id={`${titleId}-error`} />
      </p>

      {children}
    </form>
  );
}

export default ItemForm;
```

This pattern makes the code more reusable: a single component handles input and submission, regardless of the page where it is used.

## The complete post-clone checklist

When you clone an existing module to scaffold a new resource (e.g. cloning `item` to `post`), follow this complete checklist to ensure nothing is missed:

```bash
# 1. Scaffold backend module & frontend components
npm run make:clone -- src/express/modules/item src/express/modules/post Item Post
npm run make:clone -- src/react/components/item src/react/components/post Item Post
```

1. **Database schema**:
   - Add the `CREATE TABLE` definition to `src/database/schema.sql` (and optionally sample data to `src/database/seeder.sql`).
   - Run `npm run database:reset` to apply the changes to your local database.
2. **Zod schemas & TypeScript types**:
   - Adjust the entity schema (e.g. `PostSchema` and its inferred `type Post = z.infer<typeof PostSchema>`) in `src/express/modules/post/postSchemas.ts`.
   - Expose the global type in `src/types/index.d.ts` (`type Post = import("../express/modules/post/postSchemas").Post;`).
3. **Express routes registration**:
   - In `src/express/routes.ts`, import your new router (`import postRoutes from "./modules/post/postRoutes";`) and mount it with `router.use(postRoutes);`.
4. **Backend logic & validation**:
   - In `src/express/modules/post/postRoutes.ts`, verify the **authentication wall** (`router.use(BASE_PATH, authActions.verifyAccessToken)`): ensure public routes are placed *above* the wall and protected routes *below* it.
   - In `postValidators.ts`, adjust the validation middleware to match your updated schemas.
   - In `postRepository.ts`, adjust SQL queries and column names.
5. **React routes registration**:
   - In `src/react/routes.tsx`, import your new route array (`import { postRoutes } from "./components/post";`) and spread it into the main routes array (`...postRoutes,`).
6. **React UI & forms**:
   - In `PostForm.tsx`, adjust input fields, labels, accessibility attributes (`aria-describedby`, `htmlFor`), and client-side Zod validation schema.
   - In `PostList.tsx`, `PostShow.tsx`, `PostCreate.tsx`, and `PostEdit.tsx`, adjust rendered fields and API endpoints as needed.
7. **Verification**:
   - Run `npm run types:check` to ensure there are no TypeScript errors.
   - Run `npm run biome:check` (or `npm run biome:fix`) to ensure formatting standards.
   - Run `npm run test` to verify contracts and application integrity.

## Best practices and use cases

* **One file = one responsibility**: always separate route declarations from callbacks by isolating your actions.
* **Modular architecture**: group your files by resource (`item`, `user`, etc.) rather than by file type.
* **Reusable components**: centralize form logic into a single component populated by different props depending on the case (creation, editing).

> [!IMPORTANT]
> **Accessibility matters from day one.** Always use semantic HTML elements (`<form>`, `<label>`, `<button>`) and associate every input with a `<label>` via the `htmlFor` / `id` pair. Add `aria-label` attributes to forms and interactive elements. These small habits cost nothing during development but make your application usable by everyone (including users who rely on screen readers or keyboard navigation).

## See also

* [[Creating your first tests]]
* [[Authentication]]
* [[Pagination]]
* [[Many-to-many and transactions]]
