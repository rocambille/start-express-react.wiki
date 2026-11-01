**Summary**: This section presents the various ways to deploy a StartER application, in both development and production environments.

**What you'll learn:**
- Deploy a StartER application with Docker
- Configure a reverse proxy with Caddy for HTTPS
- Evaluate when SQLite is sufficient and when to consider alternatives

## Isomorphic architecture

StartER is based on an isomorphic architecture (integrated frontend and backend), which simplifies configuration: a single command allows you to build and launch the entire project.

## Implementation in StartER

### Local environment

#### Development mode

In development mode, the server is launched with Vite configured in *middleware mode*. This provides hot reloading, dynamic server-side rendering (SSR), and on-the-fly compilation.

First, initialize your local database if you haven't already:

```bash
npm run database:reset
```

Then, launch the server:

```bash
npm run dev
```

The Express server is then accessible at: `http://localhost:5173`. This mode uses raw sources (TypeScript, JSX...) without going through a build process.

> [!NOTE]
> In production deployments, do not run `database:reset` as it drops all existing tables and data. Instead, run `npm run database:migrate` to safely evolve your schema. See [[Database migrations]] for details.

#### Local production mode

To simulate a production environment without Docker, run the build sequence, then start the server in production mode:

```bash
npm run build
NODE_ENV=production SMTP_URL=smtp://localhost:1025 npm start
```

Without `NODE_ENV=production`, `npm start` runs in development mode (Vite, no CSP). In production mode, the server refuses to start without `SMTP_URL`.

The `npm run build` command executes in succession:

* `vite build --outDir dist/client` to compile the client part (frontend)
* `vite build --outDir dist/server --ssr src/entry-server` to compile the server part (SSR)

When `NODE_ENV=production` is set in the environment variables, the Express server (`server.ts`) automatically detects the `production` mode and:

* enables HTTP response compression
* serves precompiled static files from `dist/client`
* uses server rendering from `dist/server/entry-server`
* enables the Content-Security-Policy and rate limiting

### Using Docker Compose

StartER adopts a **"Zero-Config"** approach. Docker is not necessary to run the database (SQLite), but it is still provided for optional tools like **Mailpit**.

#### Development environment

In development, `compose.yaml` defines two services:

* `server`: your application in development mode, with the project folder mounted for live reloading.
* `mailpit`: a dummy SMTP server to intercept and visualize emails sent by the application.

To start both:

```bash
docker compose up --build
```

To start Mailpit only, while running `npm run dev` on your machine (with `SMTP_URL=smtp://localhost:1025`):

```bash
docker compose up mailpit
```

The Mailpit interface will be accessible at `http://localhost:8025`.

#### Production environment

For a containerized production deployment, StartER provides a `compose.prod.yaml` file. On each start, the `server` container builds the project, applies pending migrations (an empty database gets `schema.sql`), then serves the application.

Settings come from your `.env` file, never from the image. Before the first start, create the `data/` folder, owned by uid 1000 (the unprivileged `node` user of the image):

```bash
mkdir -p data
```

To deploy in production:

```bash
docker compose -f compose.prod.yaml up -d --build
```

The client and server builds will be generated in `dist/`, and the Express server will directly serve the optimized files.

Put a reverse proxy with TLS in front of the container, as the `__Host-` cookies need HTTPS (see the Caddy example below).

#### Database and persistence

Since StartER uses SQLite, the database is a simple file located in `data/sqlite/database.sqlite`.

To keep your data when deploying with Docker, you must use a **volume** that points to the data directory:

```yaml
# Simplified example of compose.prod.yaml
services:
  server:
    # ... server configuration ...
    volumes:
      - ./data:/home/app/data
```

This way, even if you recreate the container, the SQLite file and the uploaded files (`data/uploads/`) will remain intact on your host machine.

### Environment variables

The variables required for StartER to function are defined in the `.env` file. Unlike traditional relational database systems (MySQL, Postgres...), there are no network connection variables to configure for SQLite.

```env
# .env - Environment Variables Configuration

# The base URL where your application is accessible (used for magic links)
APP_BASE_URL=http://localhost:5173

# The port on which the Express server will listen (default: 5173)
APP_PORT=5173

# Secret key used for signing JWTs and other security features.
# TIP: You can use `openssl rand -hex 32` to generate a secure random key.
APP_SECRET=YOUR_APP_SECRET_KEY

# The SMTP connection URL used by the application to send emails.
SMTP_URL=smtps://username:password@smtp.example.com/?pool=true

# Optional DKIM Signing (recommended for production inbox deliverability)
DKIM_PRIVATE_KEY=/etc/ssl/dkim/private.key
DKIM_DOMAIN=my-domain.com
DKIM_SELECTOR=mail
```

### Deployment with Caddy

[Caddy](https://caddyserver.com/) is an excellent reverse proxy that automatically manages HTTPS certificates. It makes your StartER application accessible on the web very easily.

#### Configuration Example (`Caddyfile`)

```text
my-domain.com {
  reverse_proxy localhost:5173
}
```

1. Launch StartER (via Docker or `npm start`).
2. Launch Caddy with this configuration.
3. Your application is available in HTTPS at `https://my-domain.com`.

## When to consider alternatives to SQLite

SQLite is a remarkable database engine that handles far more traffic than most developers expect. However, there are scenarios where you may need to consider alternatives.

### When SQLite is enough

| Scenario | SQLite handles it? |
|----------|-------------------|
| Personal project / portfolio | ✅ Absolutely |
| Internal tool (< 100 users) | ✅ Easily |
| Read-heavy public site (blog, docs) | ✅ Well suited |
| Moderate write traffic (< 50 writes/sec) | ✅ With WAL mode |
| Single-server deployment | ✅ Ideal |

### When to consider PostgreSQL or MySQL

| Signal | Why it matters |
|--------|---------------|
| **Multiple server instances** | SQLite is a file-based database. Two servers cannot safely write to the same file simultaneously. If you need horizontal scaling (multiple app servers behind a load balancer), you need a client-server database. |
| **Heavy concurrent writes** | SQLite uses file-level locking. If your application has many simultaneous write operations (e.g., a real-time collaboration tool), a client-server database handles write concurrency better. |
| **Large datasets (> 1 GB)** | SQLite can handle large files, but query performance degrades without careful indexing. PostgreSQL's query planner is more sophisticated for complex queries on large tables. |
| **Advanced features** | Full-text search, JSON indexing, geospatial queries, pub/sub notifications: PostgreSQL has richer built-in capabilities. |

### How to migrate

StartER uses raw SQL (no ORM), which makes migration straightforward:

1. **Schema**: your `schema.sql` is standard SQL. Most statements work as-is in PostgreSQL (minor adjustments for `INTEGER PRIMARY KEY` → `GENERATED BY DEFAULT AS IDENTITY`).
2. **Repositories**: replace the `database` import with a PostgreSQL client (e.g., `pg`). Since repositories use prepared statements with `?` placeholders, you switch to `$1, $2` syntax.
3. **Sync → Async**: the synchronous `database.prepare().run()` calls become `await pool.query()`.

For the complete step-by-step tutorial, including connection pooling with `pg.Pool`, DDL translation, and data transfer scripts, see the dedicated guide: **[[PostgreSQL migration]]**.

> [!TIP]
> A good rule of thumb: **start with SQLite, migrate when you have a specific reason to**. Premature migration to PostgreSQL adds configuration complexity (Docker, connection pooling, migrations) that slows down prototyping, the very thing StartER is designed to accelerate.

## Best practices and use cases

* **Never commit** the `.env` file or the `database.sqlite` file (they are excluded by default in the `.gitignore`).
* In production, always use a strong and unique `APP_SECRET` key.
* Configure `DKIM_PRIVATE_KEY` and DNS `TXT` records in production to ensure authentication emails avoid spam filters.
* Ensure that the `data` folder has write permissions for the user who launches the server.

## See also

* [[One server]]
* [[Installation]]
* [[Database migrations]]
* [[PostgreSQL migration]]
