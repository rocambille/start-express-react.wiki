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

### Single Source of Truth Schemas & Input validation (`createValidator`)

StartER centralizes schemas per module in `*Schemas.ts` (Single Source of Truth) and exports middleware handlers in `*Validators.ts`.

Master entity schemas (e.g. `ItemSchema`) define entity properties and validation rules. Input DTO schemas (`ItemDTOSchema`) are derived using `.omit()`:

Example in `itemSchemas.ts`:

```typescript
import { z } from "zod";

export const ItemSchema = z.object({
  id: z.number(),
  title: z.string().max(255),
  user_id: z.number(),
});

export const ItemDTOSchema = ItemSchema.omit({ id: true, user_id: true });
```

Then in `itemValidators.ts`:

```typescript
import { createValidator } from "../../helpers/validation";
import { ItemDTOSchema } from "./itemSchemas";

const add = createValidator(
  { body: ItemDTOSchema },
  { inject: (req) => ({ user_id: req.me.id }) }
);

const edit = createValidator(
  { body: ItemDTOSchema },
  { inject: (req) => ({ id: req.item.id, user_id: req.me.id }) }
);

export default { add, edit };
```

#### Factory features
* Input sanitization replaces `req.body` with `schema.parse()` output so unused fields are stripped.
* Type coercion automatically transforms string parameters where needed.
* Invalid payloads trigger an immediate `400 Bad Request` containing Zod validation details.
* The optional `inject` option merges validated client input with trusted server-side properties like `req.me.id` (from `req.me` set by `verifyAccessToken`) and `req.item.id` (from `req.item` set by `itemParamConverter`).

> [!NOTE]
> **Understanding the injection flow**: the optional `inject` option provides an **injection function** that runs *after* Zod validation. The flow is:
>
> 1. `schema.safeParse(req.body)` validates the client input (e.g., `{ title: string }`)
> 2. the parsed result is merged with the output of `inject(req)` (e.g., `{ id: req.item.id, user_id: req.me.id }`)
> 3. `req.body` is replaced with the merged result `{ id: 1, title: "My item", user_id: 42 }`
>
> This means the Zod schema defines *only* what the client sends. Trusted server fields like `id` and `user_id` are injected safely without polluting the client schema contract.
>
> ```text
> Client sends:           { title: "My item" } ← client input
>                                 ↓
> schema.safeParse():     validates { title: string } ← parsed client input
>                                 ↓
> merge with inject(req): { id: req.item.id, title: "My item", user_id: req.me.id } ← server-side injection
>                                 ↓
> req.body becomes:       { id: 1, title: "My item", user_id: 42 } ← sanitized & trusted
> ```

## Usage in routes

Combining these tools keeps routes and actions clear and readable:

```typescript
// src/express/modules/item/itemRoutes.ts
itemRoutes.param("itemId", itemParamConverter.convert);

itemRoutes.post("/api/items", itemValidators.add, itemActions.add);
itemRoutes.put("/api/items/:itemId", itemValidators.edit, itemActions.edit);
```

Thanks to this structure, the `edit` action receives a complete, trusted `Item` in `req.body`:

```typescript
// src/express/modules/item/itemActions.ts
const edit: RequestHandler = (req, res) => {
  itemRepository.update(req.body);

  res.sendStatus(204);
};
```

## API Reference Table

StartER provides 4 built-in modules (`health`, `auth`, `user`, `item`). The table below outlines all available HTTP endpoints, methods, authentication requirements, CSRF header requirements, request payloads, and expected status codes.

| Module | Method | Endpoint | Auth | CSRF | Request Payload (JSON) | Success Status | Response Body |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **health** | `GET` | `/api/health` | No | No | *None* | `200 OK` | `{ hello: "world" }` |
| | `POST` | `/api/health` | No | Yes | `{ ...customJson }` | `200 OK` | Echoed input JSON |
| | `DELETE` | `/api/health` | No | Yes | *None* | `204 No Content` | *Empty* |
| **auth** | `POST` | `/api/auth/magic-link` | No | Yes | `{ email: string }` | `204 No Content` | *Empty* + Email sent |
| | `POST` | `/api/auth/verify` | No | Yes | `{ token: string }` | `201 Created` | `User` object + Cookie |
| | `POST` | `/api/auth/logout` | No | Yes | *None* | `204 No Content` | *Empty* + Cookie deleted |
| **user** | `GET` | `/api/users/me` | Yes | No | *None* | `200 OK` | `User` object |
| | `PUT` | `/api/users/me` | Yes | Yes | `{ email: string, name: string }` | `204 No Content` | *Empty* |
| | `DELETE` | `/api/users/me` | Yes | Yes | *None* | `204 No Content` | *Empty* |
| | `POST` | `/api/users/me/avatar` | Yes | Yes | `multipart/form-data` (field `avatar`) | `201 Created` | `{ avatar_url: string }` |
| | `DELETE` | `/api/users/me/avatar` | Yes | Yes | *None* | `204 No Content` | *Empty* |
| | `GET` | `/uploads/avatars/:filename` | Yes | No | *None* | `200 OK` | Image file |
| **item** | `GET` | `/api/items` | No | No | `Range: items=start-end` (header) | `206 Partial Content` (`200 OK` with `[]` if the collection is empty) | `Item[]` slice + `Content-Range` header |
| | `POST` | `/api/items` | Yes | Yes | `{ title: string }` | `201 Created` | `{ insertId: number }` |
| | `GET` | `/api/items/:itemId` | No | No | *None* | `200 OK` | `Item` object |
| | `PUT` | `/api/items/:itemId` | Yes | Yes | `{ title: string }` | `204 No Content` | *Empty* |
| | `DELETE` | `/api/items/:itemId` | Yes | Yes | *None* | `204 No Content` | *Empty* |

> [!TIP]
> **Executable API Contracts**: The behavior described in this table is checked by automated contract tests defined in [`tests/contracts/`](https://github.com/rocambille/start-express-react/tree/main/tests/contracts). Running `npm run test` executes these contracts against the implementation.
>
> **Testing with Postman or curl**: See [[Troubleshooting]] for a complete cheatsheet on required headers (`Range`, `X-CSRF-Token`, cookies).

## Best practices

* Validate incoming client data before executing business logic.
* Inject user IDs (`req.me.id`) on the server side rather than accepting authority parameters directly from the client.
* Param converters handle `DELETE` idempotency by returning `204` if the target entity is already missing.

## See also

* [[React components and hooks]]
* [[Creating your first tests]]
* [[Troubleshooting]]
