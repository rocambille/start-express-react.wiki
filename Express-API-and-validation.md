**Summary**: This page details advanced concepts of Express routing in StartER, including using factories to simplify URL parameter conversion and data validation with Zod.

**What you'll learn:**
- Structure Express routes, actions, and validators
- Understand how request data is extracted and validated
- Use the param converter pattern for resource lookup

## Request manipulation and security

The backend must ensure that the data received via HTTP requests matches expectations before processing it. To reduce boilerplate code, StartER provides two utilities in `src/express/helpers`: `createParamConverter` and `createValidator`.

### Param converter (`createParamConverter`)

"Param converters" transform a URL parameter (like `:itemId`) into a fully loaded business object (an entity) from the database.

The [`itemParamConverter.ts`](https://github.com/rocambille/start-express-react/blob/main/src/express/modules/item/itemParamConverter.ts) file uses the `createParamConverter` factory:

```typescript
import { createParamConverter } from "../../helpers/paramConverter";
import itemRepository from "./itemRepository";

export default createParamConverter(itemRepository, "item");
```

This single line of code:
1. Declares that we want to convert a parameter using `itemRepository`.
2. Specifies that the found entity will be injected into `req.item`.
3. Automatically handles errors: if the ID does not exist, it returns a `404 Not Found` (or `204 No Content` for a `DELETE` request).

#### TypeScript typing
To make `req.item` recognized by TypeScript, we extend the `Request` interface:

```typescript
declare global {
  namespace Express {
    interface Request {
      item: Item;
    }
  }
}
```

### Input validation (`createValidator`)

Before modifying data, StartER uses [Zod](https://zod.dev/) via the `createValidator` factory to validate and sanitize `req.body`.

Example in `itemValidator.ts`:

```typescript
import { z } from "zod";
import { createValidator } from "../../helpers/validation";

const itemDTOSchema = z.object({
  title: z.string().max(255),
});

export default createValidator(itemDTOSchema, {
  inject: (req) => ({
    user_id: req.me.id, // Trusted server-side injection
  }),
});
```

#### Why use this factory?
* **Sanitization**: `req.body` is replaced by the result of `schema.parse()`. Only fields defined in the schema are kept.
* **Formatting**: Zod can transform types (e.g., string to number).
* **Fail fast**: if data is invalid, the server immediately returns a `400 Bad Request` with detailed Zod errors.
* **Trusted data**: the optional `inject` option allows "merging" validated client input with trusted server-side context (like `req.me.id`).

> [!NOTE]
> **Understanding the injection flow**: the optional `inject` option provides an **injection function** that runs *after* Zod validation. The flow is:
>
> 1. `schema.safeParse(req.body)` validates the client input (e.g., `{ title: string }`)
> 2. the parsed result is merged with the output of `inject(req)` (e.g., `{ user_id: req.me.id }`)
> 3. `req.body` is replaced with the merged result `{ title: "My item", user_id: 42 }`
>
> This means the Zod schema defines *only* what the client sends. Trusted server fields like `user_id` are injected safely without polluting the client schema contract.
>
> ```text
> Client sends:           { title: "My item" } ← client input
>                                 ↓
> schema.safeParse():     validates { title: string } ← parsed client input
>                                 ↓
> merge with inject(req): { title: "My item", user_id: req.me.id } ← server-side injection
>                                 ↓
> req.body becomes:       { title: "My item", user_id: 42 } ← sanitized & trusted
> ```

## Usage in routes

Combining these tools keeps routes and actions extremely clean:

```typescript
// src/express/modules/item/itemRoutes.ts
itemRoutes.param("itemId", itemParamConverter.convert);

itemRoutes.post("/api/items", itemValidator.validate, itemActions.add);
itemRoutes.put("/api/items/:itemId", itemValidator.validate, itemActions.edit);
```

Thanks to this structure, the `edit` action can assume that `req.item` exists and that `req.body` is perfectly valid and typed:

```typescript
// src/express/modules/item/itemActions.ts
const edit: RequestHandler = (req, res) => {
  const item = { ...req.body, id: req.item.id };

  itemRepository.update(item);

  res.sendStatus(204);
};
```

## Best practices

* **Systematically validate**: never trust data sent by the client.
* **Server-side injection**: prefer injecting the user ID (`req.me.id`) in the validator rather than receiving it from the client.
* **Idempotency**: the converter returns `204` on a `DELETE` if the resource no longer exists, ensuring that repeated deletions do not cause unnecessary 404 errors.

## See also

* [[Creating your first resource]]
* [[React components and hooks]]
* [[Creating your first tests]]
