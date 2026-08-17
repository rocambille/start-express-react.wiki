**Summary**: Zod is a schema declaration and validation library. StartER uses it to ensure data integrity in both the backend (API) and frontend (Forms).

**What you'll learn:**
- Define centralized Single Source of Truth (SSOT) Zod schemas in `*Schemas.ts`
- Use Zod schemas for Express input validation and SQLite output parsing
- Implement client-side form validation in React components using `z.ZodType`

## Express validation & Single Source of Truth (`*Schemas.ts`)

On the backend, Zod schemas are centralized per resource in `*Schemas.ts` as a Single Source of Truth (SSOT).

In your schema file (e.g., `itemSchemas.ts`), define the master entity schema (`ItemSchema`) and derive the input DTO schema (`ItemDTOSchema`) via `.omit()`:

```typescript
// src/express/modules/item/itemSchemas.ts
import { z } from "zod";

export const ItemSchema = z.object({
  id: z.number(),
  title: z.string().max(255, "The title must not exceed 255 characters"),
  user_id: z.number(),
});

export type Item = z.infer<typeof ItemSchema>;

export const ItemDTOSchema = ItemSchema.omit({
  id: true,
  user_id: true,
});

export type ItemDTO = z.infer<typeof ItemDTOSchema>;
```

Then, in your module validators file (e.g., `itemValidators.ts`), create Express validation middlewares using `createValidator`:

```typescript
// src/express/modules/item/itemValidators.ts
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

Insert these middleware handlers into your API route declarations (in `itemRoutes.ts`):

```typescript
import itemValidators from "./itemValidators";
import itemActions from "./itemActions";

// The validation middleware runs BEFORE the action
router.post("/api/items", itemValidators.add, itemActions.add);
router.put("/api/items/:itemId", itemValidators.edit, itemActions.edit);
```

## Repository Output Parsing

In repositories, Zod is used for **Output Parsing** using the master entity schema (`ItemSchema`). 

By parsing raw SQLite rows through `ItemSchema.parse(row)`, we safely validate SQL primitive outputs without using `as Type` assertions.

> [!IMPORTANT]
> Master entity schemas (`ItemSchema` in `*Schemas.ts`) define all property types and validation rules. Input DTO schemas (`ItemDTOSchema`) inherit those rules via `.omit()`, guaranteeing a Single Source of Truth across both database parsing and HTTP payload validation.

For more details, see [[The Repository pattern]].

## React validation

In StartER, forms extract data using the native `FormData` object. Before sending this data or calling the action, use Zod to make sure the data is valid.

In your components (e.g., `ItemForm.tsx`), define your schema:

```tsx
import { z } from "zod";

const ItemFormSchema = z.object({
  title: z.string().min(1, "The title is required"),
});
```

Then, use it during submission in `action={}`:

```tsx
import { useState } from "react";
import { z } from "zod";
import type { $ZodIssue as ZodIssue } from "zod/v4/core";
import { FormError, hasError } from "../FormError";

// ...

const [errors, setErrors] = useState<ZodIssue[]>([]);

<form
  action={(formData) => {
    // 1. Validation with Zod
    const parsed = ItemFormSchema.safeParse(
      Object.fromEntries(formData.entries()),
    );

    if (!parsed.success) {
      // Display inline errors under each field
      setErrors(parsed.error.issues);
      return;
    }

    // 2. Data is validated and typed (parsed.data)
    setErrors([]);
    action(parsed.data);
  }}
>
  <input
    // undefined omits the attribute; false would show a "valid" style prematurely
    aria-invalid={hasError(errors, "title") || undefined}
    aria-describedby="title-error"
  />
  <FormError issues={errors} name="title" id="title-error" />
</form>
```

> [!NOTE]
> HTML native validation (e.g., `type="email"`, `required`) runs **before** JavaScript. If the browser rejects the input at the HTML level, the `action` callback never executes and `<FormError>` won't trigger. This is expected behavior: the two validation layers are complementary, not redundant. Zod catches constraints that HTML can't express (like `min(1)` on a text field without `required`).

### Type-checking form schemas with shared entity types (`z.ZodType`)

To ensure a component form schema stays aligned with the shared ambient entity type (`Item`), you can annotate the Zod schema with `z.ZodType` using `Pick` or `Omit`:

```tsx
type ItemFormValues = Pick<Item, "title">;

const ItemFormSchema: z.ZodType<ItemFormValues> = z.object({
  title: z.string().min(1, "Title is required"),
});
```

If `Item` is ever modified (e.g. `title` renamed or new fields added), TypeScript will immediately flag an error on `ItemFormSchema` at compile-time without coupling React to backend runtime imports.

> [!TIP]
> **Client Form Schemas vs. Entity Schemas**
> Client form schemas and backend entity schemas serve distinct roles and cannot always be identical:
> - **Direct Property Editing**: Simple text/number forms (like `ItemForm` editing `title: string`) match entity properties directly and can use `z.ZodType<Pick<Item, ...>>`.
> - **Transformed / File Inputs**: Complex forms (like `AvatarUploadForm`) validate a browser DOM `File` object (`avatar: z.file()`), whereas the `User` entity stores the resulting image URL string (`avatar_url: string`).
> 
> Form schemas validate user interaction before HTTP transmission, while entity schemas validate database boundaries.

## Best practices and use cases

* **Shared code**: you can theoretically share your Zod schemas between frontend and backend by placing them in a shared directory (e.g., `src/types`), although StartER advises by default to keep frontend validations dedicated to user experience and backend validations dedicated to database strictness.
* **Displaying errors**: on the client side, `z.treeifyError(parsed.error)` easily structures error messages so they can be displayed below the faulty inputs.

## See also

* [[Express API and validation]]
* [[React components and hooks]]
