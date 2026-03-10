**Summary**: To access the database, StartER adopts the *Repository pattern*. This pattern encapsulates SQL queries in dedicated classes and provides a clear interface for performing CRUD operations.

## Separating data access

This separates the SQL code from the rest of the application and facilitates maintenance, testing, and model evolution. All communications with a specific table must pass through its Repository.

## Implementing the Repository

A sample implementation is provided in `src/express/modules/item/itemRepository.ts`.

```typescript
import databaseClient, {
  type Result,
  type Rows,
} from "../../../database/client";

class ItemRepository {
  // The C of CRUD - Create operation
  async create(item: Omit<Item, "id">) {
    const [result] = await databaseClient.query<Result>(
      "insert into item (title, user_id) values (?, ?)",
      [item.title, item.user_id],
    );

    return result.insertId;
  }

  // The Rs of CRUD - Read operations
  async read(byId: number): Promise<Item | null> {
    const [rows] = await databaseClient.query<Rows>(
      "select id, title, user_id from item where id = ? and deleted_at is null",
      [byId],
    );

    if (rows[0] == null) {
      return null;
    }

    const { id, title, user_id } = rows[0];

    return { id, title, user_id };
  }

  // ...
}

export default new ItemRepository();
```

This way, each Express module can have its own repository, ensuring a clear and extensible organization of the code.

A TypeScript word: The `databaseClient.query` method is generic for all SQL queries. To allow TypeScript to infer the return type, you must specify whether your query produces rows (`select` query: use `databaseClient.query<Rows>`) or an operation result (`insert`, `update`, or `delete` query: use `databaseClient.query<Result>`).

### Usage in Express (Actions)

An Express action manages the request/response cycle and calls the repository for data.

```typescript
import itemRepository from "./itemRepository";

const browse = async (req, res) => {
  const items = await itemRepository.readAll();
  res.json(items);
};

export default { browse };
```

All item actions and the complete repository (linked to the database) are available in the following files:

* [itemActions.ts](https://github.com/rocambille/start-express-react/blob/main/src/express/modules/item/itemActions.ts)
* [itemRepository.ts](https://github.com/rocambille/start-express-react/blob/main/src/express/modules/item/itemRepository.ts)

### Going further: pagination

The repository provides built-in pagination via `readAll(limit, offset)`:

```typescript
async readAll(limit: number, offset: number): Promise<Item[]> {
  const [rows] = await databaseClient.query<Rows>(
    "select id, title, user_id from item where deleted_at is null limit ? offset ?",
    [limit, offset],
  );

  return rows.map<Item>(({ id, title, user_id }) => ({
    id,
    title,
    user_id,
  }));
}
```

The `browse` action in `itemActions.ts` uses an `offset` calculated from the `?start=` query parameter:

```typescript
const offset = Number(req.query.start ?? "0");

const items = await itemRepository.readAll(10, offset);
```

> [!TIP]
> This basic pagination mechanism is sufficient to get started. For more advanced use cases, you can add a total count, configurable sorting, or cursor-based pagination.

### Going further: soft delete

StartER uses a **soft delete** strategy: records are not physically removed from the database, but marked with a `deleted_at` timestamp.

The repository provides three complementary methods:

| Method          | Behavior                                                        |
|-----------------|-----------------------------------------------------------------|
| `softDelete`    | Marks the record as deleted (`deleted_at = now()`)              |
| `softUndelete`  | Restores a deleted record (`deleted_at = null`)                 |
| `hardDelete`    | **Permanently** removes the record from the database            |

```typescript
async softDelete(id: number) {
  const [result] = await databaseClient.query<Result>(
    "update item set deleted_at = now() where id = ?",
    [id],
  );
  return result.affectedRows;
}
```

Read queries (`readAll`, `read`) automatically filter out deleted records using the `WHERE deleted_at IS NULL` clause.

> [!IMPORTANT]
> By default, the `destroy` action in `itemActions.ts` uses `softDelete`. To permanently delete a record, use `hardDelete` with full awareness of the consequences.

## Best practices and Use cases

* **Strict query typing**: Use `databaseClient.query` generics (`<Rows>` or `<Result>`) to ensure robust TypeScript typing.
* **Default Pagination**: Remember to limit your SQL queries to avoid overloading the application on large tables.
* **Favor Soft Delete**: Keeping history with `deleted_at` secures the data and simplifies restoration if a user makes a mistake.

## See also

* [[Database|Database-en-US]]
* [[Creating your first resource|Creating-your-first-resource-en-US]]
