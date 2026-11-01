**Summary**: Learn how and when to transition StartER from embedded SQLite to PostgreSQL for multi-instance horizontal scaling and high-concurrency production environments.

**What you'll learn:**
- Identify the architectural tipping points when single-server SQLite reaches its limits
- Configure a PostgreSQL connection pool using `pg.Pool`
- Translate SQLite schema data types and constraints to PostgreSQL DDL
- Refactor repositories from synchronous `node:sqlite` calls to asynchronous `pg` queries
- Update Express actions, parameter converters, CLI scripts, and tests

## 1. The Scaling Trigger: SQLite vs PostgreSQL

StartER ships by default with Node.js native `node:sqlite` because it provides an ideal zero-config development experience and exceptional performance for single-node deployments.

### When SQLite is ideal
* **Single-server deployments**: a single VPS, dedicated server, or container (e.g., Fly.io or Render with persistent disk).
* **Read-heavy applications**: with Write-Ahead Logging (WAL mode enabled by default in StartER), readers never block writers, and writers never block readers.
* **Rapid prototyping & MVPs**: instant startup, zero network latency, and simple backup via single-file copy.

### When to migrate to PostgreSQL
* **Horizontal scaling (Multi-instance clusters)**: SQLite is a file-based database. Two separate Node.js server instances (e.g., in a Kubernetes cluster or behind an AWS ALB) cannot safely write to the same SQLite file over a shared network drive (NFS/EFS) due to file locking limitations and latency.
* **Sustained concurrent writes**: SQLite permits multiple concurrent readers, but only **one writer at a time**. If your application experiences dozens of simultaneous writes per second, lock contention (`SQLITE_BUSY`) will degrade performance.
* **Advanced database features**: full-text search across complex documents, JSONB indexing, pub/sub notifications (`LISTEN`/`NOTIFY`), and specialized extensions (e.g., PostGIS).

```text
       Single Server (SQLite)                       Multi-Instance Cluster (PostgreSQL)
  ┌───────────────────────────────┐           ┌───────────────────────────────────────────────┐
  │         Express Server        │           │                 Load Balancer                 │
  │    ┌─────────────────────┐    │           └───────────┬───────────────────────┬───────────┘
  │    │      React SSR      │    │                       │                       │
  │    └─────────────────────┘    │               ┌───────▼───────┐       ┌───────▼───────┐
  │    ┌─────────────────────┐    │               │   Node App 1  │       │   Node App 2  │
  │    │     Express API     │    │               └───────┬───────┘       └───────┬───────┘
  │    └──────────┬──────────┘    │                       │                       │
  │               ▼               │                       └───────────┬───────────┘
  │       [database.sqlite]       │                                   ▼
  │    (Local synchronous I/O)    │                       ┌───────────────────────┐
  └───────────────────────────────┘                       │  PostgreSQL Database  │
                                                          │  (Network connection) │
                                                          └───────────────────────┘
```

## 2. Dependencies & Infrastructure Setup

### Install `pg`

```bash
npm install pg
npm install -D @types/pg
```

### Docker Compose configuration

Add a PostgreSQL service to `compose.yaml`, under `services:`, and declare its volume:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: starter-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: starter
      POSTGRES_PASSWORD: starter_password
      POSTGRES_DB: starter_dev
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

> [!NOTE]
> The connection URLs below use `localhost`, for an application running on your machine. If the `server` service runs in Compose too, use the `postgres` host instead.

### Environment configuration (`.env` and `src/env/server.ts`)

Add the connection URLs to your `.env` file, and to `.env.sample`:

```env
DATABASE_URL=postgres://starter:starter_password@localhost:5432/starter_dev
TEST_DATABASE_URL=postgres://starter:starter_password@localhost:5432/starter_test
```

Tests wipe their database, so they need their own. Create it once PostgreSQL is running:

```bash
docker compose up -d postgres
docker compose exec postgres createdb -U starter starter_test
```

Enforce validation in `src/env/server.ts`:

```typescript
// src/env/server.ts
export const serverEnvSchema = clientEnvSchema
  .extend({
    // ...
    DATABASE_URL: z.url(),
  })
```

## 3. Database Connection: Swapping `DatabaseSync` for `pg.Pool`

In StartER, all database queries funnel through `src/database/index.ts`. Replace the synchronous SQLite instance with a managed connection pool, and keep the name `database`:

```typescript
// src/database/index.ts
import { Pool } from "pg";
import { serverEnv } from "../env/server";

const database = new Pool({
  connectionString: serverEnv.DATABASE_URL,
  max: 20, // Maximum number of clients in the pool
  idleTimeoutMillis: 30000, // Close idle clients after 30 seconds
  connectionTimeoutMillis: 2000, // Fail after 2 seconds if no connection
});

database.on("error", (err) => {
  console.error("Unexpected error on idle PostgreSQL client", err);
});

// Close the pool on shutdown, then exit: a signal handler replaces the
// default behavior, and the HTTP server would keep the process alive
const shutdown = async () => {
  await database.end();
  process.exit(0);
};

process.once("SIGTERM", shutdown);
process.once("SIGINT", shutdown);

export default database;
```

## 4. DDL & Schema Dialect Differences

PostgreSQL uses standard ANSI SQL, but data types and primary key generation differ slightly from SQLite.

### Dialect Comparison Table

| Concept | SQLite (`schema.sql`) | PostgreSQL (`schema.sql`) |
| :--- | :--- | :--- |
| **Primary Key** | `id integer primary key not null` | `id integer generated by default as identity primary key` |
| **Timestamp with timezone** | `datetime default (strftime('%Y-%m-%dT%H:%M:%SZ'))` | `timestamptz not null default now()` |
| **Current timestamp** | `strftime('%Y-%m-%dT%H:%M:%SZ', 'now')` | `now()` |
| **Boolean** | `integer` (`0` or `1`) | `boolean not null default false` |
| **Foreign Keys** | `PRAGMA foreign_keys = ON;` | Enforced by default |
| **String / Text** | `varchar(255)` or `text` | `varchar(255)` or `text` |

### PostgreSQL schema and seeder

```sql
-- src/database/schema.sql
create table "user" (
  id integer generated by default as identity primary key,
  email varchar(255) not null unique,
  name varchar(255) not null,
  avatar_url text default null,
  created_at timestamptz not null default now(),
  deleted_at timestamptz default null
);

create table magic_link_token (
  id integer generated by default as identity primary key,
  user_id integer not null references "user"(id) on delete cascade,
  token_hash char(64) not null unique,
  expires_at timestamptz not null,
  consumed_at timestamptz default null
);

create table item (
  id integer generated by default as identity primary key,
  title varchar(255) not null,
  created_at timestamptz not null default now(),
  deleted_at timestamptz default null,
  user_id integer not null references "user"(id) on delete cascade
);
```

Use `generated by default`, not `generated always`: `always` refuses explicit ids, which the test fixtures and the data transfer rely on.

The seeder sets no id: `database:reset` restarts the sequences, so the first user always gets the id `1`.

```sql
-- src/database/seeder.sql
insert into "user"(email, name)
values
  ('jdoe@mail.com', 'J. Doe');

insert into item(title, user_id)
values
  ('Stuff', 1),
  ('Doodads', 1);
```

> [!TIP]
> `user` is a reserved keyword in PostgreSQL: always write `"user"`, with double quotes.

## 5. Refactoring Repositories: Sync to Async

Because network requests are asynchronous, every repository method must return a `Promise`. In addition, PostgreSQL parameter placeholders use numbered `$1, $2, $3` notation instead of positional `?`.

### Key Code Pattern Changes

| Operation | SQLite (`node:sqlite`) | PostgreSQL (`pg`) |
| :--- | :--- | :--- |
| **Placeholders** | Positional `?` | Numbered `$1, $2, $3` |
| **Insert & get ID** | `.prepare(...).run(a, b).lastInsertRowid` | `insert ... returning id`, then `rows[0].id` |
| **Read multiple** | `.prepare(...).all(id)` | `const { rows } = await database.query(...)` |
| **Read single** | `.prepare(...).get(id)` | `const { rows } = await database.query(...)`, then `rows[0]` |
| **Update / Delete** | `.prepare(...).run(a, b).changes > 0` | `const { rowCount } = await database.query(...)`, then `(rowCount ?? 0) > 0` |

### Item repository

The methods keep their names and return values. Two details are specific to PostgreSQL: `count(*)` returns a `bigint`, which `pg` turns into a string unless it is cast, and rows have no default order, so paginated queries need an `order by`:

```typescript
// src/express/modules/item/itemRepository.ts
import database from "../../../database";
import { type ItemDTOWithUserId, ItemSchema } from "./itemSchemas";

class ItemRepository {
  async create(item: ItemDTOWithUserId): Promise<Item["id"]> {
    const { rows } = await database.query(
      "insert into item (title, user_id) values ($1, $2) returning id",
      [item.title, item.user_id],
    );

    return rows[0].id;
  }

  async find(id: Item["id"]): Promise<Item | null> {
    const { rows } = await database.query(
      "select id, title, user_id from item where id = $1 and deleted_at is null",
      [id],
    );

    return rows[0] ? ItemSchema.parse(rows[0]) : null;
  }

  async findAll(limit: number, offset: number): Promise<Item[]> {
    const { rows } = await database.query(
      "select id, title, user_id from item where deleted_at is null order by id limit $1 offset $2",
      [limit, offset],
    );

    return rows.map((row) => ItemSchema.parse(row));
  }

  async count(): Promise<number> {
    const { rows } = await database.query(
      "select count(*)::int as total from item where deleted_at is null",
    );

    return rows[0].total;
  }

  async update(item: Item): Promise<boolean> {
    const { rowCount } = await database.query(
      "update item set title = $1, user_id = $2 where id = $3 and deleted_at is null",
      [item.title, item.user_id, item.id],
    );

    return (rowCount ?? 0) > 0;
  }

  async softDelete(id: Item["id"]): Promise<boolean> {
    const { rowCount } = await database.query(
      "update item set deleted_at = now() where id = $1",
      [id],
    );

    return (rowCount ?? 0) > 0;
  }

  async softUndelete(id: Item["id"]): Promise<boolean> {
    const { rowCount } = await database.query(
      "update item set deleted_at = null where id = $1",
      [id],
    );

    return (rowCount ?? 0) > 0;
  }

  async hardDelete(id: Item["id"]): Promise<boolean> {
    const { rowCount } = await database.query(
      "delete from item where id = $1",
      [id],
    );

    return (rowCount ?? 0) > 0;
  }
}

export default new ItemRepository();
```

### User and auth repositories

```typescript
// src/express/modules/user/userRepository.ts
import database from "../../../database";
import { type UserDTO, UserSchema } from "./userSchemas";

class UserRepository {
  async create(user: UserDTO): Promise<User["id"]> {
    const { rows } = await database.query(
      'insert into "user" (email, name) values ($1, $2) returning id',
      [user.email, user.name],
    );

    return rows[0].id;
  }

  async find(id: User["id"]): Promise<User | null> {
    const { rows } = await database.query(
      'select id, email, name, avatar_url from "user" where id = $1 and deleted_at is null',
      [id],
    );

    return rows[0] ? UserSchema.parse(rows[0]) : null;
  }

  async findByEmail(email: string): Promise<User | null> {
    const { rows } = await database.query(
      'select id, email, name, avatar_url from "user" where email = $1 and deleted_at is null',
      [email],
    );

    return rows[0] ? UserSchema.parse(rows[0]) : null;
  }

  async findByEmailOrCreate(email: string): Promise<User["id"]> {
    const user = await this.findByEmail(email);
    if (user) return user.id;

    const name = email.split("@")[0];

    return this.create({ email, name });
  }

  async update(user: Omit<User, "avatar_url">): Promise<boolean> {
    const { rowCount } = await database.query(
      'update "user" set email = $1, name = $2 where id = $3 and deleted_at is null',
      [user.email, user.name, user.id],
    );

    return (rowCount ?? 0) > 0;
  }

  async updateAvatar(
    id: User["id"],
    avatarUrl: string | null,
  ): Promise<boolean> {
    const { rowCount } = await database.query(
      'update "user" set avatar_url = $1 where id = $2 and deleted_at is null',
      [avatarUrl, id],
    );

    return (rowCount ?? 0) > 0;
  }

  async softDelete(id: User["id"]): Promise<boolean> {
    const { rowCount } = await database.query(
      'update "user" set deleted_at = now() where id = $1',
      [id],
    );

    return (rowCount ?? 0) > 0;
  }
}

export default new UserRepository();
```

```typescript
// src/express/modules/auth/authRepository.ts
import database from "../../../database";
import { UserSchema } from "../user/userSchemas";

class AuthRepository {
  async insertToken(userId: User["id"], tokenHash: string, expiresAt: Date) {
    await database.query(
      "insert into magic_link_token (user_id, token_hash, expires_at) values ($1, $2, $3)",
      [userId, tokenHash, expiresAt],
    );
  }

  async consume(tokenHash: string): Promise<User["id"] | null> {
    const { rows } = await database.query(
      `update magic_link_token
       set consumed_at = now()
       where token_hash = $1
         and consumed_at is null
         and expires_at > now()
       returning user_id`,
      [tokenHash],
    );

    return rows[0] ? UserSchema.shape.id.parse(rows[0].user_id) : null;
  }
}

export default new AuthRepository();
```

## 6. Express Pipeline Adaptations

Because repository calls are now asynchronous, all Express actions and parameter converters must `await` them.

### Actions

Add `async` and `await`. No `try/catch` is needed: Express 5 forwards rejected promises to the error handlers.

```typescript
// src/express/modules/item/itemActions.ts
const edit: RequestHandler = async (req, res) => {
  await itemRepository.update(req.body);

  res.sendStatus(204);
};
```

Do the same for `browse`, `add` and `destroy` in `itemActions.ts`, for `editMe`, `destroyMe`, `uploadMeAvatar` and `deleteMeAvatar` in `userActions.ts`, and for `sendMagicLink`, `verifyMagicLink` and `verifyAccessToken` in `authActions.ts`. In `verifyAccessToken`, the `await` stays inside the existing `try`:

```typescript
// src/express/modules/auth/authActions.ts
const verifyAccessToken: RequestHandler = async (req, res, next) => {
  try {
    // ...
    const me = await userRepository.find(Number(payload.sub));
```

### Parameter Converters (`createParamConverter`)

The converter awaits the repository. It also has to check the id first: SQLite finds no row for `NaN` or a huge number, while PostgreSQL raises an error, which would turn a `404` into a `500`.

```typescript
// src/express/helpers/paramConverter.ts
import type { RequestParamHandler } from "express";

// PostgreSQL rejects a value that doesn't fit the column instead of finding
// nothing: "/api/items/NaN" must stay a 404, not become a 500
const isRowId = (id: number) =>
  Number.isInteger(id) && id > 0 && id <= 2_147_483_647;

export const createParamConverter = <
  T extends { id: number },
  Repository extends { find: (id: T["id"]) => Promise<T | null> },
>(
  repository: Repository,
  requestKey: string,
): { convert: RequestParamHandler } => {
  return {
    convert: async (req, res, next, stringId) => {
      const id = Number(stringId);
      const entity = isRowId(id) ? await repository.find(id) : null;

      if (entity == null) {
        res.sendStatus(req.method === "DELETE" ? 204 : 404);
        return;
      }

      Object.assign(req, { [requestKey]: entity });

      next();
    },
  };
};
```

## 7. CLI Scripts

The `database:*` scripts use the SQLite API too.

### Database helpers

In `scripts/database-helpers.ts`, keep the file-scanning functions and `computeChecksum`, replace the `node:sqlite` import with `import type { Pool, PoolClient } from "pg";`, and replace the last three functions:

```typescript
// scripts/database-helpers.ts
/**
 * Drops everything: tables, sequences and the _migrations table.
 */
export async function dropAllTables(database: Pool): Promise<void> {
  await database.query("drop schema public cascade; create schema public;");
}

/**
 * Ensures the _migrations tracking table exists.
 */
export async function ensureMigrationsTable(database: Pool): Promise<void> {
  await database.query(`
    create table if not exists _migrations (
      filename text primary key,
      checksum text not null,
      applied_at timestamptz not null default now()
    );
  `);
}

/**
 * Records an executed SQL file in the _migrations table.
 */
export async function recordMigration(
  database: Pool | PoolClient,
  filename: string,
  checksum: string,
): Promise<void> {
  await database.query(
    "insert into _migrations (filename, checksum) values ($1, $2)",
    [filename, checksum],
  );
}
```

### `database:reset`

```typescript
// scripts/database-reset.ts
import fs from "node:fs";
import path from "node:path";
import readline from "node:readline/promises";
import database from "../src/database";
import {
  computeChecksum,
  dropAllTables,
  ensureMigrationsTable,
  recordMigration,
  scanDatabaseFiles,
} from "./database-helpers";

async function main() {
  const rootDir = path.join(import.meta.dirname, "..");
  const args = process.argv.slice(2);
  const noInteraction =
    args.includes("--no-interaction") || args.includes("-n");

  console.info("This script will drop all existing data.");

  if (!noInteraction) {
    const rl = readline.createInterface({
      input: process.stdin,
      output: process.stdout,
    });

    try {
      const answer = await rl.question(
        "Are you sure you want to continue? This action cannot be undone. (y/N) ",
      );

      if (answer.toLowerCase() !== "y") {
        console.info("\nReset operation cancelled.");
        return;
      }
    } finally {
      rl.close();
    }
  }

  await dropAllTables(database);
  await ensureMigrationsTable(database);

  for (const file of scanDatabaseFiles(rootDir)) {
    const sql = fs.readFileSync(file, "utf8");

    await database.query(sql);
    await recordMigration(database, path.basename(file), computeChecksum(sql));

    console.info(`\n'${path.basename(file)}' loaded ✅`);
  }
}

main()
  .catch((err) => {
    console.error(err instanceof Error ? err.message : err);
    process.exitCode = 1;
  })
  .finally(() => database.end());
```

### `database:migrate`

A PostgreSQL transaction covers schema changes, so the file backup goes away:

```typescript
// scripts/database-migrate.ts
import fs from "node:fs";
import path from "node:path";
import readline from "node:readline/promises";
import database from "../src/database";
import {
  computeChecksum,
  ensureMigrationsTable,
  recordMigration,
  scanMigrationFiles,
} from "./database-helpers";

async function main() {
  const rootDir = path.join(import.meta.dirname, "..");
  const args = process.argv.slice(2);
  const noInteraction =
    args.includes("--no-interaction") || args.includes("-n");

  await ensureMigrationsTable(database);

  const { rows } = await database.query(
    "select filename, checksum from _migrations",
  );
  const applied = new Map<string, string>(
    rows.map((row) => [row.filename, row.checksum]),
  );

  const pending: { filename: string; sql: string }[] = [];

  for (const file of scanMigrationFiles(rootDir)) {
    const sql = fs.readFileSync(file, "utf8");
    const filename = path.basename(file);
    const storedChecksum = applied.get(filename);

    if (storedChecksum == null) {
      pending.push({ filename, sql });
    } else if (storedChecksum !== computeChecksum(sql)) {
      console.warn(
        `\n⚠️  '${filename}' was modified since it was applied. These changes will NOT take effect. Revert your change or write a new migration script.`,
      );
    }
  }

  if (pending.length === 0) {
    console.info("\nNothing to migrate. Database is up to date. ✅");
    return;
  }

  console.info(`\n${pending.length} file(s) to apply:`);
  for (const { filename } of pending) {
    console.info(`  - ${filename}`);
  }

  if (!noInteraction) {
    const rl = readline.createInterface({
      input: process.stdin,
      output: process.stdout,
    });

    try {
      const answer = await rl.question("\nApply these migrations? (y/N) ");

      if (answer.toLowerCase() !== "y") {
        console.info("\nMigration cancelled.");
        return;
      }
    } finally {
      rl.close();
    }
  }

  // PostgreSQL transactions cover schema changes: no file backup is needed.
  // Every statement must run on the same client, not on the pool.
  const client = await database.connect();

  try {
    await client.query("begin");

    for (const { filename, sql } of pending) {
      await client.query(sql);
      await recordMigration(client, filename, computeChecksum(sql));

      console.info(`\n'${filename}' applied ✅`);
    }

    await client.query("commit");

    console.info("\nMigration complete! ✅");
  } catch (error) {
    await client.query("rollback");
    throw error;
  } finally {
    client.release();
  }
}

main()
  .catch((err) => {
    console.error(err instanceof Error ? err.message : err);
    process.exitCode = 1;
  })
  .finally(() => database.end());
```

### `database:repl`

`scripts/database-repl.ts` opens a SQLite file: delete it, and use `psql` instead. In `package.json`:

```json
{
  "scripts": {
    "database:repl": "docker compose exec postgres psql -U starter starter_dev"
  }
}
```

### `make:purge`

`make:purge` edits the SQL files by matching their text. Update its two `user` patterns, or it will leave the table behind:

```typescript
// scripts/make-purge.ts
const userTableRegex = /create table "user"[\s\S]*?;\n\n?/m;
// ...
const userInsertRegex = /insert into "user"[\s\S]*?;\n\n?/m;
```

## 8. Data Transfer: Exporting from SQLite to PostgreSQL

To migrate existing development or production data from SQLite to PostgreSQL, create the schema, then transfer rows table by table:

```typescript
// scripts/migrate-sqlite-to-postgres.ts
import { DatabaseSync } from "node:sqlite";
import pg from "pg";

const sqlite = new DatabaseSync("data/sqlite/database.sqlite");
const pgPool = new pg.Pool({ connectionString: process.env.DATABASE_URL });

const migrateTable = async (table: string, columns: string[]) => {
  const rows = sqlite.prepare(`SELECT * FROM ${table}`).all();
  console.info(`Migrating ${rows.length} rows from ${table}...`);

  for (const row of rows as any[]) {
    const placeholders = columns.map((_, i) => `$${i + 1}`).join(", ");
    const values = columns.map(col => row[col]);

    await pgPool.query(
      `INSERT INTO "${table}" (${columns.join(", ")}) VALUES (${placeholders}) ON CONFLICT DO NOTHING`,
      values,
    );
  }
};

await migrateTable("user", ["id", "email", "name", "avatar_url", "created_at", "deleted_at"]);
await migrateTable("item", ["id", "title", "user_id", "created_at", "deleted_at"]);

// Sync PostgreSQL identity sequences to prevent duplicate key errors
await pgPool.query(`SELECT setval(pg_get_serial_sequence('"user"', 'id'), coalesce(max(id), 1)) FROM "user"`);
await pgPool.query(`SELECT setval(pg_get_serial_sequence('item', 'id'), coalesce(max(id), 1)) FROM item`);

console.info("Data migration complete!");
await pgPool.end();
```

Run it once, on a database created with `npm run database:migrate`:

```bash
npx tsx --env-file=.env scripts/migrate-sqlite-to-postgres.ts
```

Magic link tokens are not transferred: they are short-lived, and users with a pending link just request a new one. Sessions stay valid as long as `APP_SECRET` and the user ids don't change.

## 9. Testing Strategy with PostgreSQL

With SQLite, StartER runs isolated tests on in-memory databases. With PostgreSQL, tests share a real database, which is reset before each test. Run PostgreSQL before `npm run test`.

### Point the tests at their own database

In `vite.config.ts`, give the `node` project the test URL, and run its files one at a time because they share that database:

```typescript
// vite.config.ts
export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), "");

  return {
    // ...
    test: {
      // ...
      projects: [
        {
          extends: true,
          test: {
            include: ["**/*.test.ts"],
            environment: "node",
            name: "node",
            env: { ...env, DATABASE_URL: env.TEST_DATABASE_URL },
            fileParallelism: false,
          },
        },
        // ...
      ],
    },
  };
});
```

### Reset the database before each test

In `tests/express/test-utils.ts`, replace the `vi.mock` of the database and `mockDatabase` with:

```typescript
// tests/express/test-utils.ts
import {
  dropAllTables,
  scanMigrationFiles,
} from "../../scripts/database-helpers";
import database from "../../src/database";
import { seeders } from "../fixtures";

const resetDatabase = async () => {
  // This wipes the database: never run it on anything but a test one
  if (!process.env.DATABASE_URL?.endsWith("_test")) {
    throw new Error("Tests must run on a database whose name ends with _test");
  }

  await dropAllTables(database);

  const rootDir = path.join(import.meta.dirname, "../..");

  for (const file of scanMigrationFiles(rootDir)) {
    await database.query(fs.readFileSync(file, "utf8"));
  }

  for (const seed of seeders) {
    await seed(database);
  }
};

export const setupMocks = async () => {
  await resetDatabase();

  vi.spyOn(jwt, "sign").mockImplementation(() => "fake_jwt_token");
};
```

### Port the fixtures

Seeders become async and take a `Pool`: in `tests/fixtures/index.ts`, the type becomes `export type Seeder = (db: Pool) => Promise<void>;`. Explicit ids don't move identity sequences, so each seeder must sync its sequence, or the next insert fails on a duplicate key. For `seedUsers`, the table is written `'"user"'`:

```typescript
// tests/fixtures/items.ts
export const seedItems = async (db: Pool) => {
  for (const item of allItems) {
    await db.query("insert into item(id, title, user_id) values($1, $2, $3)", [
      item.id,
      item.title,
      item.user_id,
    ]);
  }

  // Explicit ids don't move the identity sequence
  await db.query(
    "select setval(pg_get_serial_sequence('item', 'id'), (select max(id) from item))",
  );
};
```

### Adapt the other tests

- `setupMocks()` is now async: use `await setupMocks()` in an `async` `beforeEach`, in `tests/express/contracts.test.ts` and in the test files under `tests/express/modules/`.
- In `tests/express/modules/`, replace the `database.exec()` and `database.prepare()` calls with `await database.query()`, and import `database` directly: there is no mock anymore.
- In `tests/env/server.test.ts`, add `DATABASE_URL` to the objects that must parse.
- In `tests/install/check.test.ts`, replace `database.isOpen` with a `select 1`, and `sqlite_schema` with `information_schema.tables`.
- In `tests/scripts/make-purge.test.ts`, pass `TEST_DATABASE_URL: process.env.TEST_DATABASE_URL` in the environment of `run()`.
- Delete `tests/scripts/database-migrate.test.ts`, `database-reset.test.ts` and `database-repl.test.ts`: they drive a SQLite sandbox. The scripts are no longer covered until you write PostgreSQL versions.

### Continuous integration

Add a PostgreSQL service to the job in `.github/workflows/test.yml`, then set `TEST_DATABASE_URL` in the environment of the test step, with the `starter_test` database:

```yaml
# .github/workflows/test.yml
services:
  postgres:
    image: postgres:16-alpine
    env:
      POSTGRES_USER: starter
      POSTGRES_PASSWORD: starter_password
      POSTGRES_DB: starter_test
    ports:
      - 5432:5432
    options: --health-cmd pg_isready --health-interval 5s --health-retries 10
```

## Summary Checklist

- [ ] Install `pg` and `@types/pg`
- [ ] Add PostgreSQL to `compose.yaml`, set `DATABASE_URL` and `TEST_DATABASE_URL`, and create the test database
- [ ] Validate `DATABASE_URL` in `src/env/server.ts`
- [ ] Update `src/database/index.ts` with `pg.Pool` and graceful shutdown
- [ ] Adapt `schema.sql` and `seeder.sql` (identity columns, `timestamptz`, double quotes on `"user"`)
- [ ] Update repositories: convert methods to `async`, switch `?` to `$1`, use `returning id`
- [ ] Update Express actions, `authActions.ts` and `createParamConverter`
- [ ] Port the `database:*` scripts and the patterns of `make:purge`
- [ ] Transfer existing data
- [ ] Port the test setup, fixtures and tests, then update CI
- [ ] Update `AGENTS.md` and `.agents/skills/`: they describe SQLite, and agents follow them

## See also
* [[Database]]
* [[Deployment]]
* [[Database migrations]]
* [[The Repository pattern]]
