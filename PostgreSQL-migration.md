**Summary**: Learn how and when to transition StartER from embedded SQLite to PostgreSQL for multi-instance horizontal scaling and high-concurrency production environments.

**What you'll learn:**
- Identify the architectural tipping points when single-server SQLite reaches its limits
- Configure a PostgreSQL connection pool using `pg.Pool`
- Translate SQLite schema data types and constraints to PostgreSQL DDL
- Refactor repositories from synchronous `node:sqlite` calls to asynchronous `pg` queries
- Update Express actions, parameter converters, and test pipelines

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

Install the standard PostgreSQL client and its TypeScript definitions:

```bash
npm install pg
npm install -D @types/pg
```

### Docker Compose configuration

Add a PostgreSQL container to your local `docker-compose.yml`:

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

### Environment configuration (`.env` and `src/env/server.ts`)

Add the connection URL to your `.env` file:

```env
DATABASE_URL=postgres://starter:starter_password@localhost:5432/starter_dev
```

Enforce validation in `src/env/server.ts`:

```typescript
import { z } from "zod";

const serverEnvSchema = z.object({
  // ... other variables
  DATABASE_URL: z.string().url(),
});

export default serverEnvSchema.parse(process.env);
```

## 3. Database Connection: Swapping `DatabaseSync` for `pg.Pool`

In StartER, all database queries funnel through `src/database/index.ts`. Replace the synchronous SQLite instance with a managed connection pool.

Update `src/database/index.ts`:

```typescript
import { Pool } from "pg";
import serverEnv from "../env/server";

// Create a connection pool singleton
const pool = new Pool({
  connectionString: serverEnv.DATABASE_URL,
  max: 20,                  // Maximum number of clients in the pool
  idleTimeoutMillis: 30000, // Close idle clients after 30 seconds
  connectionTimeoutMillis: 2000, // Return an error after 2 seconds if connection cannot be established
});

// Log connection status
pool.on("connect", () => {
  console.info("Connected to PostgreSQL database");
});

pool.on("error", (err) => {
  console.error("Unexpected error on idle PostgreSQL client", err);
  process.exit(-1);
});

// Graceful shutdown on server termination
const shutdown = async () => {
  await pool.end();
  console.info("PostgreSQL pool has been closed");
};

process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);

export default pool;
```

## 4. DDL & Schema Dialect Differences

PostgreSQL uses standard ANSI SQL, but data types and primary key generation differ slightly from SQLite.

### Dialect Comparison Table

| Concept | SQLite (`schema.sql`) | PostgreSQL (`schema.sql`) |
| :--- | :--- | :--- |
| **Primary Key** | `id integer primary key not null` | `id integer generated always as identity primary key` |
| **Timestamp with timezone** | `datetime default (strftime('%Y-%m-%dT%H:%M:%SZ'))` | `timestamptz not null default now()` |
| **Current timestamp** | `datetime('now')` | `now()` |
| **Boolean** | `integer` (`0` or `1`) | `boolean not null default false` |
| **Foreign Keys** | `PRAGMA foreign_keys = ON;` | Enforced by default |
| **String / Text** | `varchar(255)` or `text` | `varchar(255)` or `text` |

### PostgreSQL Schema Example (`src/database/schema.sql`)

```sql
create table if not exists "user" (
  id integer generated always as identity primary key,
  email varchar(255) not null unique,
  name varchar(255) not null,
  created_at timestamptz not null default now(),
  deleted_at timestamptz default null
);

create table if not exists magic_link_token (
  user_id integer primary key references "user"(id) on delete cascade,
  token_hash varchar(255) not null unique,
  expires_at timestamptz not null,
  consumed_at timestamptz default null,
  created_at timestamptz not null default now()
);

create table if not exists item (
  id integer generated always as identity primary key,
  title varchar(255) not null,
  user_id integer not null references "user"(id),
  created_at timestamptz not null default now(),
  deleted_at timestamptz default null
);
```

> [!TIP]
> Note that `user` is a reserved keyword in PostgreSQL. Wrap table names in double quotes (`"user"`) or rename the table to `users` or `app_user`.

## 5. Refactoring Repositories: Sync to Async

Because network requests are asynchronous, every repository method must return a `Promise`. In addition, PostgreSQL parameter placeholders use numbered `$1, $2, $3` notation instead of positional `?`.

### Key Code Pattern Changes

| Operation | SQLite (`node:sqlite`) | PostgreSQL (`pg`) |
| :--- | :--- | :--- |
| **Placeholders** | Positional `?` | Numbered `$1, $2, $3` |
| **Insert & get ID** | `.prepare(...).run(a, b).lastInsertRowid` | `INSERT INTO ... RETURNING id` → `await pool.query(...)` |
| **Read multiple** | `.prepare(...).all(id)` | `const { rows } = await pool.query(...)` |
| **Read single** | `.prepare(...).get(id)` | `const { rows } = await pool.query(...)` → `rows[0]` |
| **Update / Delete** | `.prepare(...).run(a, b).changes > 0` | `const { rowCount } = await pool.query(...)` → `(rowCount ?? 0) > 0` |

### Complete Repository Example: `ItemRepository.ts`

```typescript
import pool from "../../../database";
import { type ItemDTOWithUserId, ItemSchema } from "./itemSchemas";

class ItemRepository {
  // 1. Create (Insert)
  async create(item: ItemDTOWithUserId): Promise<Item["id"]> {
    const query = `
      INSERT INTO item (title, user_id)
      VALUES ($1, $2)
      RETURNING id
    `;
    const { rows } = await pool.query<{ id: number }>(query, [item.title, item.user_id]);
    return rows[0].id;
  }

  // 2. Read One
  async find(id: Item["id"]): Promise<Item | undefined> {
    const query = `
      SELECT * FROM item
      WHERE id = $1 AND deleted_at IS NULL
    `;
    const { rows } = await pool.query(query, [id]);
    if (!rows[0]) return undefined;

    return ItemSchema.parse(rows[0]);
  }

  // 3. Read Many (Paginated)
  async findSlice(offset: number, limit: number): Promise<{ items: Item[]; total: number }> {
    const dataQuery = `
      SELECT * FROM item
      WHERE deleted_at IS NULL
      ORDER BY id ASC
      OFFSET $1 LIMIT $2
    `;
    const countQuery = `
      SELECT count(*)::int AS total FROM item
      WHERE deleted_at IS NULL
    `;

    const [{ rows: itemRows }, { rows: countRows }] = await Promise.all([
      pool.query(dataQuery, [offset, limit]),
      pool.query<{ total: number }>(countQuery),
    ]);

    const items = itemRows.map(row => ItemSchema.parse(row));
    return { items, total: countRows[0].total };
  }

  // 4. Update
  async update(item: Item): Promise<boolean> {
    const query = `
      UPDATE item
      SET title = $1, user_id = $2
      WHERE id = $3 AND deleted_at IS NULL
    `;
    const result = await pool.query(query, [item.title, item.user_id, item.id]);
    return (result.rowCount ?? 0) > 0;
  }

  // 5. Soft Delete
  async softDelete(id: Item["id"]): Promise<boolean> {
    const query = `
      UPDATE item
      SET deleted_at = now()
      WHERE id = $1 AND deleted_at IS NULL
    `;
    const result = await pool.query(query, [id]);
    return (result.rowCount ?? 0) > 0;
  }
}

export default new ItemRepository();
```

## 6. Express Pipeline Adaptations

Because repository calls are now asynchronous, all Express actions and parameter converters must `await` them.

### Actions (`itemActions.ts`)

In StartER, actions are already standard Express handlers. Simply add `async` and `await`:

```typescript
import type { RequestHandler } from "express";
import itemRepository from "./itemRepository";

export const browse: RequestHandler = async (req, res, next) => {
  try {
    const { offset, limit } = req.pagination;
    const { items, total } = await itemRepository.findSlice(offset, limit);

    res.setHeader("Content-Range", `items ${offset}-${offset + items.length - 1}/${total}`);
    res.status(206).json(items);
  } catch (err) {
    next(err);
  }
};
```

### Parameter Converters (`createParamConverter`)

Ensure `createParamConverter` supports `async` repository lookup:

```typescript
// src/express/helpers/paramConverter.ts
export const createParamConverter = (
  repository: { find: (id: number) => Promise<any> | any },
  paramName: string,
): RequestHandler => {
  return async (req, res, next) => {
    try {
      const id = Number(req.params[`${paramName}Id`]);
      if (Number.isNaN(id)) {
        res.status(404).json({ message: "Invalid ID" });
        return;
      }

      const entity = await repository.find(id);
      if (!entity) {
        res.status(404).json({ message: `${paramName} not found` });
        return;
      }

      req[paramName] = entity;
      next();
    } catch (err) {
      next(err);
    }
  };
};
```

## 7. Data Transfer: Exporting from SQLite to PostgreSQL

To migrate existing development or production data from SQLite to PostgreSQL:

1. Use a simple Node.js migration script to transfer rows table by table:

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

await migrateTable("user", ["id", "email", "name", "created_at"]);
await migrateTable("item", ["id", "title", "user_id", "created_at"]);

// Sync PostgreSQL identity sequences to prevent duplicate key errors
await pgPool.query(`SELECT setval(pg_get_serial_sequence('"user"', 'id'), coalesce(max(id), 1)) FROM "user"`);
await pgPool.query(`SELECT setval(pg_get_serial_sequence('item', 'id'), coalesce(max(id), 1)) FROM item`);

console.info("Data migration complete!");
await pgPool.end();
```

## 8. Testing Strategy with PostgreSQL

With SQLite, StartER runs fast isolated tests using in-memory databases (`:memory:`). With PostgreSQL, you have two recommended options:

1. **Dockerized Test Database**:
   Run a temporary PostgreSQL container during test execution. In `tests/express/test-utils.ts`, run a schema reset or table truncation script before each test suite.
2. **Transaction Rollbacks**:
   Wrap each test case in a database transaction (`BEGIN`) and rollback at the end (`ROLLBACK`), ensuring that database state never persists between tests.

## Summary Checklist

- [ ] Install `pg` and `@types/pg`
- [ ] Add PostgreSQL to `docker-compose.yml` and set `DATABASE_URL` in `.env`
- [ ] Update `src/database/index.ts` with `pg.Pool` and graceful shutdown
- [ ] Adapt `schema.sql` (identity columns, `timestamptz`, double quotes on `"user"`)
- [ ] Update repositories: convert methods to `async`, switch `?` to `$1`, use `RETURNING id`
- [ ] Update Express actions and param converters to `await` repository calls
- [ ] Reset database sequences after data import
- [ ] Configure test suite with dedicated test database or transaction rollbacks

## See also
* [[Database]]
* [[Deployment]]
* [[Database migrations]]
* [[The Repository pattern]]
