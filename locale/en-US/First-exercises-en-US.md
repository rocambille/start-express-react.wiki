**Summary**: To get started with StartER, here are some practical exercises to complete after installation.

## Objectives

They'll allow you to verify that your environment is functional and experiment with the framework's essential principles, from Express routing to React integration.

## Complete the exercises

### Exercise 1: Hello World API

Let's start with a minimalist endpoint that returns "hello, world!". This exercise validates your setup and introduces the basics of routing with Express.

**Step 1: Create a new module**

Create a `hello` folder in `src/express/modules`.

**Step 2: Create a routes file**

Create a `helloRoutes.ts` file in the `src/express/modules/hello` folder with the following contents:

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

**Step 3: Integrate the module into the main routes**

Modify the `src/express/routes.ts` file to integrate your new module at the end of the file:

```typescript
// ...

/* ************************************************************************ */

importAndUse("./modules/hello/helloRoutes");

/* ************************************************************************ */

export default router;
```

**Step 4: Test the endpoint**

Restart your server if necessary and visit http://localhost:5173/api/hello in your browser or use a tool like cURL or Postman. You should see the JSON response with the message "hello, world!".

🎉 If everything works, congratulations: your first Express route is up and running!

### Exercise 2: Create an "About" page

Now let's move on to the client side: we'll create a page and connect it to React Router's routing system.

**Step 1: Create a page component**

Create an `About.tsx` file in the `src/react/components` folder:

```tsx
function About() {
  return (
    <>
      <h1>À propos</h1>
      <p>StartER rocks !</p>
    </>
  );
}

export default About;
```

**Step 2: Add the route to the `routes.tsx` file**

Modify the `src/react/routes.tsx` file to integrate your new page:

```tsx
import { Outlet, type RouteObject } from "react-router";
import About from "./components/About";
// ...

import "./index.css";

const routes: RouteObject[] = [
  {
    path: "/",
    element: (
      <Layout>
        <Outlet />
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
      // ...
    ],
  },
];

export default routes;
```

**Step 3: Update the navigation**

Modify the `NavBar` component to include a link to your new page. Open the `src/react/components/NavBar.tsx` file and add a new element to the navigation.

**Step 4: Test the Page**

Visit http://localhost:5173/about in your browser. You should see your new page.

🎉 If the page displays correctly, you have successfully validated client-side routing and the integration of a standalone component.

### Exercise 3: Connecting the frontend to the backend

In this last exercise, we will connect the frontend and the backend: the React page will display the message returned by your Express API.

**Step 1: Add the fetch functionality to `About.tsx`**

Modify the `About.tsx` component to add a call to the `/api/hello` endpoint:

```tsx
import { use } from "react";

import { cache } from "./item/utils";

function About() {
  const { message } = use<{ message: string }>(cache("/api/hello"));

  return (
    <>
      <h1>À propos</h1>
      <p>StartER rocks !</p>
      <p>Message de l'API : "{message}"</p>
    </>
  );
}

export default About;
```

**Step 2: Test the integration**

Reload the http://localhost:5173/about page. You should now see the "hello, world!" message retrieved from your API.

🎉 If you see the "hello, world!" message in your browser, your integration is successful.
You've just completed a full loop between the React client and the Express server!

### Congratulations!

You have completed the introductory exercises for StartER! You know how to:

1. Create an API endpoint with Express
2. Create a React page and connect it to the router
3. Connect the frontend to the backend to display dynamic data

## Best practices and Use cases

* **Proceed step by step**: Test each part (backend isolated, then frontend isolated) before attempting to connect them. This greatly facilitates debugging in case of data retrieval issues.

## See also

* [[Database|Database-en-US]]
* [[Creating your first resource|Creating-your-first-resource-en-US]]
* [[Express API and Validation|Express-API-and-Validation-en-US]]
* [[React Components and Hooks|React-Components-and-Hooks-en-US]]
* [[Types|Types-en-US]]
