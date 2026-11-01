**Summary**: StartER relies on a native [SQLite](https://www.sqlite.org/index.html) database for persistent storage. This page details its configuration, usage, and best practices for extending it to suit your needs.

**What you'll learn:**
- Understand why StartER uses SQLite and raw SQL instead of an ORM
- Create and modify database tables using `schema.sql`
- Write seed data for development and testing
- Reset and rebuild the database with CLI commands

## Why SQLite?

The choice of SQLite for StartER is based on several criteria that simplify development:

* a "Zero-Config" approach: since Node.js 22.5.0, SQLite is integrated directly via the `node:sqlite` module and there is no longer a need to install an external database server or heavy dependencies.
* the entire database resides in a simple local file.
* using an in-memory instance (`:memory:`) for API tests provides test isolation and fast execution.

> [!NOTE]
> The `node:sqlite` module is still evolving. Depending on your Node.js version, an experimental warning may be displayed in the terminal at server startup: it is expected and does not prevent the framework from working correctly.

## Why raw SQL instead of an ORM?

In many modern web frameworks, an Object-Relational Mapper (ORM) like Prisma, TypeORM, or Drizzle abstracts the database behind a TypeScript DSL. StartER intentionally chooses **not** to use an ORM, favoring explicit, raw SQL queries within [[The Repository pattern]].

This architectural choice delivers key benefits:

* **Zero magic & complete transparency**: with an ORM, simple queries can hide N+1 select bottlenecks, unexpected joins, or eager loading overhead. With raw SQL, what you write is exactly what runs on the database engine.
* **Deterministic, synchronous execution**: because SQLite operates locally via Node.js C bindings, queries execute synchronously without async/await overhead or promise race conditions in your data layer.
* **Optimal AI context efficiency**: AI models understand standard ANSI SQL universally. Heavy ORMs require feeding large schema definitions and specific API signatures into the model's context window. Raw SQL statements are concise, predictable, and leave maximum context space for application business logic.
* **Transferable developer skills**: learning SQL translates across every database and framework in the industry.

> [!IMPORTANT]
> **Zero magic doesn't mean zero safety.**
>
> StartER isolates every database query inside dedicated repository modules (such as `src/express/modules/item/itemRepository.ts`). Furthermore, database outputs are parsed and typed at runtime through Zod schemas (see [[AI mental model#output-parsing-vs-type-assertions]]), ensuring type safety without an ORM layer.

## Implementation in StartER

### The "Zero-Config" approach

Unlike traditional databases (like MySQL or PostgreSQL), SQLite requires no network configuration. Therefore, you will not find any username, password, or server address in the `.env` file.

### The database instance

The `src/database/index.ts` file configures and exposes the database access:

```typescript
import path from "node:path";
import { DatabaseSync } from "node:sqlite";
import fs from "fs-extra";

const dbPath = path.join(import.meta.dirname, "../../data/sqlite/database.sqlite");

// Ensure the parent directory exists
await fs.ensureDir(path.dirname(dbPath));

// Open the SQLite database file in synchronous mode
const database = new DatabaseSync(dbPath);

// Enable WAL (Write-Ahead Logging) mode for concurrent reads & writes
database.exec("PRAGMA journal_mode = WAL;");

// Log the database availability at startup
console.info(`Using database ${path.normalize(dbPath)}`);

export default database;
```

By default, data is stored in `data/sqlite/database.sqlite`. This folder is ignored by Git (`.gitignore`) to avoid publishing your development data.

### The synchronous SQLite API

The `node:sqlite` module offers a **synchronous** API. Since SQLite reads and writes directly to a local file on your machine, there is no network latency. Node.js therefore does not need to handle these queries asynchronously with `async`/`await`.

Here is how to use the `database` instance:

1. **Prepare the query** with `database.prepare()` and `?` markers to protect against SQL injections.
2. **Execute the query** with:
   * `.run(...)` for `insert`, `update`, `delete`. This method returns an object containing the number of modified rows (`changes`) and the inserted ID (`lastInsertRowid`).
   * `.get(...)` to retrieve **a single row** (e.g., `select ... limit 1`).
   * `.all(...)` to retrieve **multiple rows** (e.g., `select`).

**Examples:**

```typescript
import database from "../../../database";

// 1. Read multiple rows (synchronous)
const queryAll = database.prepare("select * from item where user_id = ?");
const items = queryAll.all(1); // Returns an array of objects

// 2. Read a single row (synchronous)
const queryOne = database.prepare("select * from user where id = ?");
const user = queryOne.get(42); // Returns an object or undefined

// 3. Insert a row (synchronous)
const insertQuery = database.prepare("insert into item (title, user_id) values (?, ?)");
const result = insertQuery.run("New title", 42);
console.log("New ID:", result.lastInsertRowid);
```

### Quick SQL primer for repository writers

Every repository in StartER follows standard SQL patterns. Here is a quick reference for common repository operations:

| Operation | SQL Pattern | Node:SQLite Method |
| :--- | :--- | :--- |
| **Read collection** | `SELECT * FROM item WHERE user_id = ?` | `database.prepare(...).all(userId)` |
| **Read single record** | `SELECT * FROM item WHERE id = ?` | `database.prepare(...).get(id)` |
| **Insert record** | `INSERT INTO item (title, user_id) VALUES (?, ?)` | `database.prepare(...).run(title, userId).lastInsertRowid` |
| **Update record** | `UPDATE item SET title = ? WHERE id = ?` | `database.prepare(...).run(title, id).changes > 0` |
| **Soft delete** | `UPDATE item SET deleted_at = strftime('%Y-%m-%dT%H:%M:%SZ', 'now') WHERE id = ?` | `database.prepare(...).run(id).changes > 0` |
| **Restore (undelete)** | `UPDATE item SET deleted_at = NULL WHERE id = ?` | `database.prepare(...).run(id).changes > 0` |
| **Hard delete** | `DELETE FROM item WHERE id = ?` | `database.prepare(...).run(id).changes > 0` |

> [!IMPORTANT]
> **Always use prepared statement placeholders (`?`).**
>
> Never concatenate or interpolate values directly into your SQL strings (such as `` `SELECT * FROM item WHERE id = ${id}` ``). Using `?` positional placeholders lets SQLite safely escape and bind parameters, neutralizing SQL injection vulnerabilities.

## Build the database

### Schema

The database schema is defined in the `src/database/schema.sql` file. During prototyping, you edit this file freely to define your tables.

> [!NOTE]
> If you deploy your application to production, `schema.sql` becomes frozen after first deployment. See [[Database migrations]] for details.

Here is an example of a minimal schema provided with StartER:

```sql
create table user (
  id integer primary key not null,
  email varchar(255) not null unique,
  name varchar(255) not null,
  avatar_url text default null,
  created_at datetime default (strftime('%Y-%m-%dT%H:%M:%SZ')),
  deleted_at datetime default null
);

create table magic_link_token (
  id integer primary key not null,
  user_id integer not null,
  token_hash char(64) not null unique,
  expires_at datetime not null,
  consumed_at datetime default null,
  foreign key(user_id) references user(id) on delete cascade
);

create table item (
  id integer primary key not null,
  title varchar(255) not null,
  created_at datetime default (strftime('%Y-%m-%dT%H:%M:%SZ')),
  deleted_at datetime default null,
  user_id integer not null,
  foreign key(user_id) references user(id) on delete cascade
);
```

This schema defines three tables (`user`, `magic_link_token` and `item`) with their relationships. Using `integer primary key` allows SQLite to handle auto-incrementation.

### Seeder

The sample database content can be defined in the `src/database/seeder.sql` file.

Here is an example of a minimal seeder provided with StartER:

```sql
insert into user(id, email, name)
values
  (1, 'jdoe@mail.com', 'J. Doe');

insert into item(id, title, user_id)
values
  (1, 'Stuff', 1),
  (2, 'Doodads', 1);
```

This seeder inserts some example records into the `user` and `item` tables.

### Reset

To drop all tables and replay all SQL files (schema + migrations + seeder) from scratch, use:

```bash
npm run database:reset
```

> [!CAUTION]
> **Warning:** This command is useful during development to easily reset your database, but **all the previous data will be lost**.
> It prompts for confirmation before execution, unless the `--no-interaction` or `-n` argument is passed (useful for CI/CD environments).

### Migrate

To apply only un-applied migrations to an existing database (preserving data), use:

```bash
npm run database:migrate
```

This command is designed for production deployments. See [[Database migrations]] for the full explanation.

## Exploring the database

Since the database is a simple file (`data/sqlite/database.sqlite`), you can easily explore it without needing to run a server or external container.

StartER includes an interactive SQLite REPL that lets you type SQL queries and see results directly in your terminal:

```bash
npm run database:repl
```

For a graphical interface, we recommend:
- **If you use VS Code**: the [SQLite Viewer](https://marketplace.visualstudio.com/items?itemName=qwtel.sqlite-viewer) extension allows you to open and view the `.sqlite` file directly in your editor.
- **Desktop application**: the free software [DB Browser for SQLite](https://sqlitebrowser.org/) for viewing, editing, and executing SQL queries on your file.

## Best practices and use cases

We recommend including the following fields in each table, where relevant:

- `id`: unique identifier (via `integer primary key`)
- `created_at`: creation date and time
- `deleted_at`: deletion date and time (for [soft delete](https://www.yieldstudio.fr/blog/hard-delete-vs-soft-delete-un-choix-essentiel))

These conventions allow to ensure the consistency and traceability of your data throughout the application.

Use foreign keys with referential integrity constraints to maintain data consistency:

```sql
foreign key(user_id) references user(id) on delete cascade
```

## See also

* [[The Repository pattern]]
* [[Many-to-many and transactions]]
* [[Database migrations]]
* [[Date management]]
* [[CLI scripts]]
