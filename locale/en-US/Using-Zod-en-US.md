**Summary**: Zod is a schema declaration and validation library. StartER uses it to ensure data integrity in both the backend (API) and frontend (Forms).

## React validation

In StartER, forms extract data using the native `FormData` object. Before sending this data or calling the action, use Zod to make sure the data is valid.

In your components (e.g., `ItemForm.tsx`), define your schema:

```tsx
import { z } from "zod";

const itemSchema = z.object({
  title: z.string().min(1, "The title is required"),
});
```

Then, use it during submission in `action={}`:

```tsx
<form
  action={(formData) => {
    const title = formData.get("title")?.toString() ?? "";

    // 1. Validation with Zod
    const parsed = itemSchema.safeParse({ title });

    if (!parsed.success) {
      // Display errors to the user
      console.error(parsed.error.format());
      return;
    }

    // 2. Data is validated and typed (parsed.data)
    action(parsed.data);
  }}
>
```

## Express validation

On the backend, Express middlewares use Zod to intercept invalid HTTP requests before they reach your actions.

In your module (e.g., `itemValidator.ts`), add a validation schema and create a validation middleware. You can do this "by hand" (see below) or use the `createValidator` helper from `src/express/modules/utils.ts` (see the "tip" right after).

```typescript
import { z } from "zod";
import type { RequestHandler } from "express";

// Business schema definition

const itemSchema = z.object({
  title: z.string().max(255, "The title must not exceed 255 characters"),
});

// Validation middleware

const validate: RequestHandler = (req, res, next) => {
  const parsed = itemSchema.safeParse(req.body);

  if (!parsed.success) {
    const { issues } = parsed.error;

    res.status(400).json(issues);

    return;
  }

  // Inject validated data replacing req.body for the next action
  req.body = parsed.data;

  next();
};

export default { validate };
```

> [!TIP]
>
> You can also use the `createValidator` helper from `src/express/modules/utils.ts`. The code:
>
> ```typescript
> // Validation middleware
> const validate: RequestHandler = (req, res, next) => {
>   const parsed = itemSchema.safeParse(req.body);
>
>   if (!parsed.success) {
>     const { issues } = parsed.error;
>
>     res.status(400).json(issues);
>
>     return;
>   }
>
>   // Inject validated data replacing req.body for the next action
>   req.body = parsed.data;
>
>   next();
> };
>
> export default { validate };
> ```
> Becomes:
> ```typescript
> // Validation middleware using the helper
> import createValidator from "./utils";
>
> export default createValidator(itemSchema);
> ```
>
> This is the recommended approach in StartER.

Then insert this middleware into your API route declarations (in `itemRoutes.ts`):

```typescript
import validateItem from "./itemValidator";
import itemActions from "./itemActions";

// The validation middleware runs BEFORE the `add` action
router.post("/api/items", validateItem.validate, itemActions.add);
```

## Best practices and use cases

* **Shared code**: You can theoretically share your Zod schemas between frontend and backend by placing them in a shared directory (e.g., `src/types`), although StartER advises by default to keep frontend validations dedicated to user experience and backend validations dedicated to database strictness.
* **Displaying errors**: On the client side, `z.treeifyError(parsed.error)` easily structures error messages so they can be displayed below the faulty inputs.

## See also

* [[Express API and Validation|Express-API-and-Validation-en-US]]
* [[React Components and Hooks|React-Components-and-Hooks-en-US]]
