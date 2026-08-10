**Summary**: To get started with StartER, here are some practical exercises to complete after installation.

**What you'll learn:**
- Create an Express API endpoint with a test
- Create a React page with routing
- Connect the frontend to the backend
- Modify an existing resource across the full stack
- Update tests to reflect your changes

## Objectives

They'll allow you to verify that your environment is functional and experiment with the framework's essential principles, from Express routing to React integration.

## Complete the exercises

### Exercise 1: Hello API

Let's start with a minimalist endpoint that returns "hello, world!". This exercise validates your setup and introduces the basics of routing with Express.

**Step 1: write the test first**

Create a `hello` folder in `src/express/modules`. Then, create a `hello.test.ts` file inside it to define what we expect from our API *before* we build it:

```typescript
import express from "express";
import request from "supertest";

import routes from "../../routes";

const app = express();
app.use(routes);

describe("Hello API", () => {
  it("should return hello world", async () => {
    const response = await request(app).get("/api/hello");

    expect(response.status).toBe(200);
    expect(response.body).toEqual({ message: "hello, world!" });
  });
});
```

The test will **fail** because the route doesn't exist yet.

Open a terminal in the root folder of the application and run the following command:

```bash
npm run test
```

See the failure:

<img width="868" height="464" alt="Test Files 1 failed" src="https://github.com/user-attachments/assets/6daf48bc-4c96-4498-9297-0b7e1cd14f31" />

This is the first step of Test-Driven Development (TDD).

**Step 2: create a routes file**

Now, let's make the test pass. Create a `helloRoutes.ts` file in the `src/express/modules/hello` folder with the following contents:

```typescript
import { type RequestHandler, Router } from "express";

const router = Router();

/* ************************************************************************ */

const sayHello: RequestHandler = (_req, res) => {
  res.json({ message: "hello, world!" });
};

/* ************************************************************************ */

router.get("/api/hello", sayHello);

/* ************************************************************************ */

export default router;
```

**Step 3: integrate the module into the main routes**

Modify the `src/express/routes.ts` file to integrate your new module at the end of the file:

```typescript
// ...

/* ************************************************************************ */

import helloRoutes from "./modules/hello/helloRoutes";

router.use(helloRoutes);

/* ************************************************************************ */

export default router;
```

**Step 4: verify the endpoint**

Run `npm run test` again. The test should now pass!
You can also restart your server if necessary and visit http://localhost:5173/api/hello in your browser or use a tool like cURL or Postman. You should see the JSON response.

🎉 If everything works, congratulations: your first Express route is up and running!

> [!WARNING]
> **About testing mutations (POST, PUT, DELETE)**: the test above uses a `GET` request, which works without any special setup. If you try to test a `POST`, `PUT`, or `DELETE` request, you will get a `401 Unauthorized` error. This is because StartER protects mutation routes with **CSRF tokens**. You'll learn how to handle this in [[Creating your first tests]]. For now, stick with `GET` requests in your tests.

### Exercise 2: Create an "About" page

Now let's move on to the client side: we'll create a page and connect it to React Router's routing system.

**Step 1: create a page component**

Create an `About.tsx` file in the `src/react/components` folder:

```tsx
function About() {
  return (
    <>
      <h1>About</h1>
      <p>StartER rocks !</p>
    </>
  );
}

export default About;
```

**Step 2: add the route to the `routes.tsx` file**

Modify the `src/react/routes.tsx` file to integrate your new page:

```tsx
// ...

import About from "./components/About";

// ...

import "./index.css";

const routes: RouteObject[] = [
  {
    // ...
    children: [
      {
        index: true,
        element: <Home />,
      },
      {
        path: "/about",
        element: <About />,
      },
      // ...
    ],
  },
];

export default routes;
```

**Step 3: update the navigation**

Modify the `NavBar` component to include a link to your new page. Open the `src/react/components/NavBar.tsx` file and add a new element to the navigation:

```jsx
<nav>
  <ul>
    {link("/", "Home")}
    {link("/about", "About")}
    { /* ... */ }
  </ul>
</nav>
```

**Step 4: test the Page**

Visit http://localhost:5173/about in your browser. You should see your new page.

🎉 If the page displays correctly, you have successfully validated client-side routing and the integration of a standalone component.

### Exercise 3: Connecting the frontend to the backend

In this last exercise, we will connect the frontend and the backend: the React page will display the message returned by your Express API.

**Step 1: add the fetch functionality to `About.tsx`**

Modify the `About.tsx` component to add a call to the `/api/hello` endpoint:

```tsx
import { use } from "react";

import { getOrFetch } from "../helpers/cache";

function About() {
  const { message } = use(getOrFetch<{ message: string }>("/api/hello"));

  return (
    <>
      <h1>About</h1>
      <p>StartER rocks !</p>
      <p>Message from the API : "{message}"</p>
    </>
  );
}

export default About;
```

> [!NOTE]
> **How `getOrFetch()` works**: `getOrFetch()` is a small helper that fetches an API URL and stores the result in memory. If the same URL is requested again, it returns the stored result instead of making another network call. React's `use()` hook reads the result and suspends the component until the data arrives. You'll find a full explanation in [[How data flows]].

**Step 2: test the integration**

Reload the http://localhost:5173/about page. You should now see the "hello, world!" message retrieved from your API.

🎉 If you see the "hello, world!" message in your browser, your integration is successful.
You've just completed a full loop between the React client and the Express server!

### Exercise 4: Extending an existing resource

Now that you can connect the frontend to the backend, let's practice modifying an existing resource. We'll add a `description` field to the `item` resource. This exercise walks you through a real modification cycle: database → types → backend → frontend.

**Step 1: update the database schema**

Open `src/database/schema.sql` and add a `description` column to the `item` table:

```sql
create table item (
  id integer primary key not null,
  title varchar(255) not null,
  description text default '',
  created_at datetime default current_timestamp,
  deleted_at datetime default null,
  user_id integer not null,
  foreign key(user_id) references user(id) on delete cascade
);
```

Then reset the database to apply the change:

```bash
npm run database:reset
```

> [!CAUTION]
> You will be prompted to confirm the deletion of the database. This command erases all existing data. During prototyping, this is expected and safe.

**Step 2: update the shared type**

Open `src/types/index.d.ts` and add `description` to the `Item` type:

```typescript
type Item = {
  id: RowId;
  title: string;
  description: string;
  user_id: RowId;
};
```

After saving and depending on your editor configuration, TypeScript may report errors wherever `Item` is used without the new field. This is the type system working for you: it acts as a checklist of all the files you need to update.

**Step 3: update the repository**

Open `src/express/modules/item/itemRepository.ts`. You need to update three things:

1. The Zod output schema:
    ```typescript
    const itemSchema: z.ZodType<Item> = z.object({
      id: z.number(),
      title: z.string(),
      description: z.string(),
      user_id: z.number(),
    });
    ```

2. The SQL queries in `find` and `findAll` to include the new column:
    ```sql
    select id, title, description, user_id from item where ...
    ```

3. The `create` and `update` methods to handle `description`:
    ```typescript
    create(item: Omit<Item, "id">): RowId {
      const result = database
        .prepare("insert into item (title, description, user_id) values (?, ?, ?)")
        .run(item.title, item.description, item.user_id);

      return Number(result.lastInsertRowid);
    }
    ```

**Step 4: update the validator**

Open `src/express/modules/item/itemValidator.ts` and add `description` to the DTO schema:

```typescript
const itemDTOSchema = z.object({
  title: z.string().max(255),
  description: z.string().max(1000).optional().default(""),
});
```

**Step 5: update the React form**

Open `src/react/components/item/ItemForm.tsx` and add an input for the description. You'll also need to update the Zod schema and the `FormData` extraction in the form's `action`.

**Step 6: verify the result**

Run the development server (`npm run dev`) and test the full cycle:

1. Create a new item with a description
2. Verify the description appears on the item's detail page
3. Edit the item and change the description

🎉 If everything works, congratulations! You've just completed a full modification cycle across the entire stack: **database → types → backend → frontend**.

> [!TIP]
> Notice how TypeScript guided you through the process. After changing the `Item` type, the compiler told you exactly which files needed updating. This is the power of shared types in StartER.

### Exercise 5: Fixing the broken tests

If you run `npm run test` after Exercise 4, the tests will fail. This is expected! The tests don't know about the new `description` field yet. This exercise teaches you how to keep tests in sync with your code.

**Step 1: understand why the tests fail**

Run the tests:

```bash
npm run test
```

The errors point to the **contracts** (`tests/contracts/items.ts`) and the **fixtures** (`tests/fixtures/items.ts`). These files define the test data and expected API behaviors. They don't know about the `description` field yet.

**Step 2: update the fixtures**

Open `tests/fixtures/items.ts` and add the `description` field to each item:

```typescript
export const allItems: Item[] = [
  {
    id: 1,
    title: "Stuff",
    description: "",
    user_id: fooUser.id,
  },
  {
    id: 2,
    title: "Doodads",
    description: "",
    user_id: barUser.id,
  },
];
```

**Step 3: update the contracts**

Open `tests/contracts/items.ts`. You need to add `description` to the `body` of every request that sends data (`create` and `edit` cases). Here is the complete updated file:

```typescript
import { allItems } from "../fixtures/items";
import { barUser, fooUser } from "../fixtures/users";

export default (<Contract>{
  browse: {
    method: "get",
    path: "/api/items",
    cases: {
      success: {
        request: {},
        response: { status: 200, body: allItems },
      },
    },
  },
  create: {
    method: "post",
    path: "/api/items",
    cases: {
      success: {
        request: {
          body: { title: "new title", description: "new description" },
          jwtPayload: { sub: fooUser.id },
        },
        response: { status: 201, body: { insertId: expect.any(Number) } },
      },
      bad_request: {
        request: { body: {}, jwtPayload: { sub: fooUser.id } },
        response: { status: 400, body: expect.any(Array) },
      },
      unauthorized: {
        request: { body: { title: "new title", description: "new description" }, jwtPayload: null },
        response: { status: 401, body: {} },
      },
    },
  },
  delete: {
    method: "delete",
    path: `/api/items/${allItems[0].id}`,
    cases: {
      success: {
        request: { jwtPayload: { sub: fooUser.id } },
        response: { status: 204, body: {} },
      },
      unauthorized: {
        request: { jwtPayload: null },
        response: { status: 401, body: {} },
      },
      forbidden: {
        request: { jwtPayload: { sub: barUser.id } },
        response: { status: 403, body: {} },
      },
      not_found: {
        specialPath: `/api/items/${NaN}`,
        request: { jwtPayload: { sub: fooUser.id } },
        response: { status: 204, body: {} },
      },
    },
  },
  edit: {
    method: "put",
    path: `/api/items/${allItems[0].id}`,
    cases: {
      success: {
        request: {
          body: { title: "updated title", description: "updated description" },
          jwtPayload: { sub: allItems[0].user_id },
        },
        response: { status: 204, body: {} },
      },
      forbidden: {
        request: {
          body: { title: "updated title", description: "updated description" },
          jwtPayload: { sub: barUser.id },
        },
        response: { status: 403, body: {} },
      },
      not_found: {
        specialPath: `/api/items/${NaN}`,
        request: {
          body: { title: "updated title", description: "updated description" },
          jwtPayload: { sub: fooUser.id },
        },
        response: { status: 404, body: {} },
      },
    },
  },
  read: {
    method: "get",
    path: `/api/items/${allItems[0].id}`,
    cases: {
      success: {
        request: {},
        response: { status: 200, body: allItems[0] },
      },
      not_found: {
        specialPath: `/api/items/${NaN}`,
        request: {},
        response: { status: 404, body: {} },
      },
    },
  },
});
```

**Step 4: run the tests again**

```bash
npm run test
```

🎉 If all tests pass, congratulations! You now understand the role of contracts and fixtures in StartER's verification system.

> [!TIP]
> Contracts are the **source of truth** for your API. By updating them *before* or *right after* your implementation, you maintain living documentation that automatically verifies your code.

### Congratulations!

You have completed the introductory exercises for StartER! You know how to:

1. Create an API endpoint with Express
2. Create a React page and connect it to the router
3. Connect the frontend to the backend to display dynamic data
4. Modify an existing resource across the full stack
5. Update tests to reflect your changes

## Best practices and use cases

* **Proceed step by step**: test each part (backend isolated, then frontend isolated) before attempting to connect them. This greatly facilitates debugging in case of data retrieval issues.
* **Let TypeScript guide you**: when modifying a shared type, follow the compiler errors. They show you every file that needs updating.

## See also

* [[Directory structure]]
* [[Creating your first resource]]
