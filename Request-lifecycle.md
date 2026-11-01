**Summary**: The request-response cycle is at the heart of any web application. In StartER, it is supported by a unified architecture combining Express (API) and React (interface), all managed by [[one server]].

**What you'll learn:**
- Trace a request from browser to database and back
- Identify where middleware runs in the pipeline
- Know the difference between API requests and SSR page requests

## Overview

When a user interacts with StartER, each action follows a precise sequence: from the browser request to the response returned by the server.

1. The browser sends a single **HTTP request** to the server (GET, POST, PUT, DELETE, etc.)
2. The Express server parses and processes this request through a series of middleware
3. The content is generated according to the corresponding path: JSON data for an API or a server-rendered HTML page
4. The server sends an **HTTP response** to the browser (containing the JSON-formatted data or the rendered HTML page)
5. The React client hydrates (for web pages) and becomes interactive

```
┌──────────────┐     HTTP Request (1) ┌─────────────┐    Data Request     ┌─────────────┐
│              │───────────────────>  │             │───────────────────> │             │
│   Browser    │                      │   Express   │                     │  Database   │
│              │  <───────────────────│  Server (2) │  <──────────────────│             │
└──────────────┘    HTTP Response (4) └─────────────┘       Data (3a)     └─────────────┘
        ▲                                  ▲  │
        │                                  │  │
        │                        HTML (3b) │  ▼ Page Request
┌──────────────┐                      ┌─────────────┐
│              │                      │             │
│ React Client │  <────Hydration───── │  React SSR  │
│  (Browser)   │          (5)         │  (Server)   │
└──────────────┘                      └─────────────┘
```

This diagram illustrates the flow of data between the browser, the Express server, the database, and the React SSR engine.

The cycle may vary depending on the type of request (API or page) and the user's authentication status.

## Implementation in StartER

### Server architecture

The `server.ts` file is the entry point for the application. It configures a single Express server, responsible for:

* serving API routes
* rendering React pages via Server-Side Rendering (SSR).

```typescript
const app = express();

// Express API routes
app.use((await import("./src/express/routes")).default);

// Middleware "catch-all" for SSR
app.use(/(.*)/, async (req, res, next) => {
  // SSR logic...
});
```

### API request processing

Requests to the API (prefixed with `/api`) are handled by Express using a modular routing system.
Each module is isolated in `src/express/modules`, making the architecture easy to extend.

For an authenticated mutation request (e.g., `POST /api/items`), the request passes through the following middleware pipeline:

```text
  POST /api/items
       │
       ▼
  ┌───────────────┐
  │ Rate Limiter  │─── 429 Too Many Requests (production only)
  └───────┬───────┘
          ▼
  ┌───────────────┐
  │ cookie-parser │─── Parse __Host-auth, __Host-x-csrf-token
  └───────┬───────┘
          ▼
  ┌───────────────┐
  │  CSRF verify  │─── 401 (cookie ≠ header)
  └───────┬───────┘
          ▼
  ┌───────────────┐
  │ express.json  │─── 400 (malformed JSON)
  └───────┬───────┘
          ▼
  ┌─────────────────┐
  │verifyAccessToken│─── 401 (invalid/missing JWT)
  │  → sets req.me  │
  └───────┬─────────┘
          ▼
  ┌───────────────┐
  │  Validator    │─── 400 (Zod issues)
  │  → sanitize   │
  │    req.body   │
  └───────┬───────┘
          ▼
  ┌───────────────┐
  │    Action     │─── 201 Created
  │  (add item)   │    { insertId }
  └───────────────┘
```

#### Routing

Routes are organized by modules in the `src/express/modules` folder to be used in `src/express/routes.ts`. In a fresh installation of StartER, the `src/express/routes.ts` file contains:

```typescript
/* ************************************************************************ */

import authRoutes from "./modules/auth/authRoutes";

router.use(authRoutes);

/* ************************************************************************ */

import itemRoutes from "./modules/item/itemRoutes";

router.use(itemRoutes);

/* ************************************************************************ */

import userRoutes from "./modules/user/userRoutes";

router.use(userRoutes);

/* ************************************************************************ */
```

Each module defines its own routes. For example, for the `src/express/modules/item` module in `itemRoutes.ts`:

```typescript
const BASE_PATH = "/api/items";
const ITEM_PATH = "/api/items/:itemId";

router.get(BASE_PATH, itemActions.browse);
router.get(ITEM_PATH, itemActions.read);

router.post(BASE_PATH, itemValidators.add, itemActions.add);

router.route(ITEM_PATH)
  .all(checkAccess)
  .put(itemValidators.edit, itemActions.edit)
  .delete(itemActions.destroy);
```

#### Intermediate middleware

Before reaching their final action, requests pass through a chain of middleware:

* Rate limiting by IP address (in production)
* JSON parsing (`express.json()`)
* Authentication verification via JWT
* Data validation with `Zod`
* ...

#### Actions and responses

Actions are responsible for final processing and response generation:

```typescript
const add: RequestHandler = (req, res) => {
  const insertId = itemRepository.create(req.body);

  res.status(201).json({ insertId });
};

const read: RequestHandler = (req, res) => {
  res.json(req.item);
};
```

> [!TIP]
> The `itemRepository` is an instance of the `ItemRepository` class. This type of class follows [[The Repository pattern]], and is responsible for handling all database operations related to items.

Responses to an API request can be:

* JSON objects (for GET and POST requests)
* HTTP status codes (for PUT and DELETE requests)
* Error codes (400, 401, 403, 404, etc.)

### Page request processing

For all other requests (those not targeting `/api`), StartER uses React in Server-Side Rendering (SSR) mode to generate the initial HTML of the pages.

#### SSR process

The process takes place in 4 steps in `entry-server.tsx`:

1. Get a routing context
   ```typescript
   const context = await query(
     new Request(`${req.protocol}://${req.get("host")}${req.originalUrl}`),
   );
   ```

2. Create a static router for the SSR
   ```typescript
   const router = createStaticRouter(dataRoutes, context);
   ```

3. Render with a `StaticRouterProvider`
   ```typescript
   const { pipe } = renderToPipeableStream(
     <StrictMode>
       <StaticRouterProvider router={router} context={context} />
     </StrictMode>,
   );
   ```

4. Send the HTML response to the client
   ```typescript
   res.status(200).set("Content-Type", "text/html; charset=utf-8");
   res.write(htmlStart);
   // ...
   pipe(transformStream);
   ```

These four steps result in a complete HTML page sent to the browser, ready to be "rehydrated" on the client side.

> [!NOTE]
> See the [full code](https://github.com/rocambille/start-express-react/blob/main/src/entry-server.tsx) for details.

#### Client-side hydration

Once the initial HTML is loaded, the client JavaScript takes over: it reactivates the React components already present in the page and makes the interface interactive.

```tsx
hydrateRoot(
  root,
  <StrictMode>
    <RouterProvider router={router} />
  </StrictMode>,
);
```

This hydration uses the data preloaded during the SSR to avoid repeating the initial queries.

> [!NOTE]
> See the [full code](https://github.com/rocambille/start-express-react/blob/main/src/entry-client.tsx) for details.

## Best practices and use cases

* **Read the request path to predict the response type**: URLs starting with `/api/` return JSON data. All other URLs return a server-rendered HTML page. This mental model helps when debugging unexpected responses.
* **Leverage the middleware chain for error handling**: most error cases (400, 401, 403, 404) are already caught by middleware before your action runs. Write actions that focus on the *success path* and let middleware handle the rest. See [[error handling]] for the full strategy.
* **Keep actions thin**: delegate data operations to [[The Repository pattern]], validation to [[Using Zod]], and access control to route-level middleware. An action should be a short orchestration function, not a monolith.

## See also

* [[The Repository pattern]]
* [[How data flows]]
* [[One server]]

