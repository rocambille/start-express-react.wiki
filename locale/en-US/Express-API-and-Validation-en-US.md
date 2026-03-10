**Summary**: This page details advanced concepts of Express routing in StartER, including converting URL parameters into business objects and validating incoming data.

## Request manipulation and security

The backend must ensure that the data received via HTTP requests (in the URL or in the request body) matches expectations before processing it. Param converters simplify the retrieval of entities related to the URL, while a tool like Zod ensures strict validation of incoming data.

## Advanced Express tools

### Param converter

StartER uses [Express param converters](https://expressjs.com/en/5x/api.html#app.param), a convenient mechanism for transforming URL identifiers into business objects. This approach has two advantages:

* Invalid IDs are detected immediately.
* No need to load the entity in each route.

The [`itemParamConverter.ts`](https://github.com/rocambille/start-express-react/blob/main/src/express/modules/item/itemParamConverter.ts) file shows how to implement this functionality:

```typescript
import type { RequestParamHandler } from "express";

import itemRepository from "./itemRepository";

const convert: RequestParamHandler = async (req, res, next, itemId) => {
  const item = await itemRepository.read(+itemId);

  if (item == null) {
    res.sendStatus(req.method === "DELETE" ? 204 : 404);
    return;
  }

  req.item = item; // Store item in req to use it next

  next();
};

export default { convert };
```

A TypeScript word: The base `Request` type in Express does not define typing for custom properties like `req.item`. To complete typing with your properties, we recommend extending Express `Request` type using declaration merging (see [the manual](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#merging-interfaces)).

```typescript
import type { RequestParamHandler } from "express";

import itemRepository from "./itemRepository";

/* ************************************************************************ */

declare global {
  namespace Express {
    interface Request {
      item: Item; // Extends Request interface of Express
    }
  }
}

/* ************************************************************************ */

const convert: RequestParamHandler = async (req, res, next, itemId) => {
  // ...
};

export default { convert };
```

To enable the converter, simply associate it with the `itemId` parameter in `itemRoutes.ts`:

```typescript
import itemParamConverter from "./itemParamConverter";

itemRoutes.param("itemId", itemParamConverter.convert);
```

Then, any route containing `:itemId` in its path will automatically trigger the converter. For example:

```typescript
import itemParamConverter from "./itemParamConverter";

itemRoutes.param("itemId", itemParamConverter.convert);

/* ************************************************************************ */

itemRoutes.get("/api/items/:itemId", itemActions.read);

/* ************************************************************************ */
```

The `read` action in `itemActions.ts` can then directly access the `item` object without worrying about retrieval or validation:

```typescript
const read: RequestHandler = (req, res) => {
  res.json(req.item); // item is fetched and valid
};
```

### Input validation

Before saving or modifying data, it is essential to verify its compliance. StartER relies on [Zod](https://zod.dev/) to perform this validation on server side.

The `itemValidator.ts` file illustrates our approach:

```typescript
import type { RequestHandler } from "express";
import { type ZodError, z } from "zod";

/* ************************************************************************ */

// Validation schema

const itemDTOSchema = z.object({
  id: z.number().optional(),
  title: z.string().max(255),
  user_id: z.number(),
});

/* ************************************************************************ */

// Validation middleware

const validate: RequestHandler = (req, res, next) => {
  try {
    // Valider et transformer les données d'entrée
    req.body = itemDTOSchema.parse({
      ...req.body,
      user_id: Number(req.auth.sub),
    });

    next();
  } catch (err) {
    const { issues } = err as ZodError;

    res.status(400).json(issues);
  }
};

/* ************************************************************************ */

export default { validate };
```

The `validate` middleware is then used in routes that require validation:

```typescript
import itemValidator from "./itemValidator";

itemRoutes.post(
  "/api/items",
  itemValidator.validate, itemActions.add
);
itemRoutes.put(
  "/api/items/:itemId",
  itemValidator.validate, itemActions.edit
);
```

This step ensures that the data processed by your API is consistent, secure, and conforms to the expected model.

## Best practices and Use cases

* **Systematically validate**: Never trust data sent by the client. Pass all your data through Zod before performing operations.
* **Fail fast**: Param converters allow you to immediately return a 404 error if the requested resource does not exist, lightening the code burden at the actions level.

## See also

* [[Request lifecycle|Request-lifecycle-en-US]]
* [[Security|Security-en-US]]
