**Summary**: The default structure of a StartER application is a starting point. You are free to organize your application however you like. StartER imposes no constraints on the location of an element, as long as you adapt the code to your organization: you have control!

**What you'll learn:**
- Identify the role of each directory in a StartER project
- Locate configuration files and environment variables
- Understand the Docker setup for development and production

## File organization

StartER offers a robust, yet non-strict starting structure. The goal is to have a clear organization for your frontend and backend files, as well as the configuration.

## Detailed view of StartER

```text
.
├── .agents
│   └── skills
├── .env
├── .env.sample
├── AGENTS.md
├── compose.yaml
├── compose.prod.yaml
├── Dockerfile
├── index.html
├── server.ts
├── vite.config.ts
├── data
│   ├── mailpit
│   ├── sqlite
│   │   └── database.sqlite
│   └── uploads
├── scripts
│   └── ...
├── src
│   ├── env
│   │   ├── client.ts
│   │   └── server.ts
│   ├── entry-client.tsx
│   ├── entry-server.tsx
│   ├── database
│   │   ├── schema.sql
│   │   ├── migrations
│   │   │   └── ...
│   │   └── seeder.sql
│   ├── express
│   │   ├── routes.ts
│   │   ├── helpers
│   │   │   └── ...
│   │   └── modules
│   │       └── ...
│   ├── react
│   │   ├── routes.tsx
│   │   ├── helpers
│   │   │   └── ...
│   │   └── components
│   │       └── ...
│   └── types
│       └── index.d.ts
└── tests
    ├── contracts
    │   └── ...
    ├── fixtures
    │   ├── index.ts
    │   └── ...
    ├── express
    │   └── ...
    ├── react
    │   └── ...
    └── ...
```

You can use the `make:clone` script provided with StartER to duplicate part of this structure and create new modules or components. This script does not impose any opinionated templates; it allows you to replicate your own structures and best practices.

### The root directory

#### The `.env` files

StartER uses a `.env` file to separate environment variables from code. During a fresh installation of StartER, your application's root directory will contain a `.env.sample` file that defines common environment variables. This file serves as a template for sharing necessary configuration keys without exposing sensitive secrets. After installing StartER, copy this `.env.sample` file as `.env`:

```bash
cp .env.sample .env
```

A minimal version of your local `.env` file for development looks like this:

```ini
APP_BASE_URL=http://localhost:5173
APP_SECRET=18a7a18ac0db9b781836f82c080e1c82314b9b56b51f9a914c39cc41113280e8
```

> [!NOTE]
> Thanks to its Zero-Config architecture with [SQLite](https://www.sqlite.org/index.html), StartER does not require any complex database connection variables.

> [!TIP]
> To generate a robust `APP_SECRET`, run this command in your terminal:
> ```bash
> openssl rand -hex 32
> ```
> Then copy-paste the generated secret into the `APP_SECRET` variable in your `.env` file.

To start your application, StartER uses [`tsx`](https://tsx.is) (which wraps Node.js) with the `--env-file` option to load your `.env` file into `process.env`.

```json
{
  "scripts": {
    "dev": "tsx watch --include .env --env-file=.env server",
    "start": "tsx --env-file-if-exists=.env server"
  }
}
```

**Centralized validation with Zod (`src/env/`)**

StartER centralizes environment variable validation in [`src/env/`](https://github.com/rocambille/start-express-react/tree/main/src/env).

It strictly separates **client** variables (`clientEnvSchema` parsing `import.meta.env` in `src/env/client.ts`) from **server** variables (`serverEnvSchema` parsing `process.env` in `src/env/server.ts`) using Zod:

```typescript
// src/env/client.ts
export const clientEnvSchema = z.object({
  VITE_TIMEZONE: z.string().refine(isValidTimezone, {
    message: "Invalid IANA timezone string",
  }).default("Europe/Paris"),
  NODE_ENV: z.enum(["development", "production", "test"]).optional().default("development"),
});

export const clientEnv = clientEnvSchema.parse(import.meta.env ?? {});

// src/env/server.ts
export const serverEnvSchema = clientEnvSchema
  .extend({
    APP_PORT: z.coerce.number().int().min(1).max(65535).default(5173),
    APP_BASE_URL: z.url().default("http://localhost:5173"),
    APP_SECRET: z.string().min(1, "APP_SECRET is required"),
    SMTP_URL: z.url().optional(),
  })
  .superRefine((data, ctx) => {
    if (data.NODE_ENV === "production" && data.SMTP_URL == null) {
      ctx.addIssue({
        code: "custom",
        path: ["SMTP_URL"],
        message: "SMTP_URL must be defined in production environment",
      });
    }
  });

export const serverEnv = serverEnvSchema.parse(process.env);
```

**Environment variables reference**

| Variable | Scope | Default | Required in Prod | Description |
| :--- | :--- | :--- | :--- | :--- |
| `APP_SECRET` | Server (`process.env`) | _None_ | **Yes** | Cryptographic key used to sign JWT session cookies. Generate with `openssl rand -hex 32`. |
| `APP_BASE_URL` | Server (`process.env`) | `http://localhost:5173` | **Yes** | Public base URL of the application. Used to generate absolute links in authentication emails. |
| `APP_PORT` | Server (`process.env`) | `5173` | Optional | Port on which the Express server listens for incoming HTTP connections. |
| `VITE_TIMEZONE` | Client & Server (`import.meta.env`) | `Europe/Paris` | Optional | Valid IANA timezone name (e.g. `America/New_York`, `UTC`) ensuring consistent date formatting across UI and server. |
| `SMTP_URL` | Server (`process.env`) | _None_ | **Yes** | SMTP connection URL for outgoing emails (e.g. `smtp://mailpit:1025`). In development, if omitted, magic links are printed to the terminal. |
| `DKIM_PRIVATE_KEY` | Server (`process.env`) | _None_ | Optional | Path to private key file (e.g. `/etc/ssl/dkim/private.key`) or inline PEM string for cryptographic email signing. |
| `DKIM_DOMAIN` | Server (`process.env`) | _Auto from SMTP_URL_ | Optional | Domain name used for DKIM signing. Auto-derived from `SMTP_URL` hostname with leading `mail.`/`smtp.` stripped if omitted. |
| `DKIM_SELECTOR` | Server (`process.env`) | `mail` | Optional | DKIM selector matching your DNS `TXT` record (`<selector>._domainkey.<domain>`). |
| `NODE_ENV` | Client & Server | `development` | Optional | Execution environment mode (`development`, `production`, `test`). Governs strict schema assertions and production optimizations. |
| `MP_UI_PORT` | Infrastructure (`compose.yaml`) | `8025` | _Dev only_ | Host port to access the local Mailpit web dashboard. |
| `MP_SMTP_PORT` | Infrastructure (`compose.yaml`) | `1025` | _Dev only_ | Host port exposed by the local Mailpit SMTP server. |

#### Docker files

According to the [official documentation](https://docs.docker.com/get-started/docker-overview/):

> Docker provides the ability to package and run an application in a loosely isolated environment called a container.  
[...] A container is a runnable instance of an image.  
[...] To build your own image, you create a Dockerfile with a simple syntax for defining the steps needed to create the image and run it.

A Dockerfile defines the contents and startup behavior of a single container. A StartER application image is based on an [Alpine Linux](https://www.alpinelinux.org/about/) image with the latest LTS version of Node.js pre-installed.

```docker
ARG NODE_VERSION=24

FROM node:${NODE_VERSION}-alpine
```

The `Dockerfile` copies your StartER application sources into this image, installs dependencies, and runs the `npm run dev` command, as the unprivileged `node` user rather than root.

```docker
USER node

COPY --chown=node:node . .

# Run the application.
CMD ["npm", "run", "dev"]
```

The `.dockerignore` file excludes files not needed to build the image (such as `README`, `LICENSE`...), as well as secrets (`.env`) and data (`data/`): settings come from the container environment, data from a volume.

---

**Docker is optional but recommended**. Additionally, a `compose.yaml` file allows you to define a multi-container application. In an isolated network, the StartER `compose.yaml` file defines:

* a `server` container for your StartER application,
* a `mailpit` container to locally capture emails sent by the application (without complex configuration).

To create and start the containers in development mode, run the command:

```bash
docker compose up --build
```

More options are available in the [`docker compose up` documentation](https://docs.docker.com/reference/cli/docker/compose/up/).

The `compose.prod.yaml` file is a standalone configuration for production, with a single `server` container:

* The `NODE_ENV` environment variable is set to `production`.
* Settings come from `.env`, and the `./data` folder is mounted as a volume.
* The `server` container is started with `npm run build && npm run database:migrate -- -n && npm start`, rather than `npm run dev`.

To create and start the containers in production mode, run the command:

```bash
docker compose -f compose.prod.yaml up -d --build
```

#### The `index.html` file

The `index.html` file references `entry-client` and includes a `<!--ssr-outlet-->` tag where the server-rendered markup is injected (see explanation about the [[One server]] of StartER for details [warning: the page is more technical than the rest of the wiki]).

Also, the `index.html` file is the anchor point for [Pico CSS](https://picocss.com/) by linking the library and adjusting some basic variables.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Start Express React</title>
    <link
      rel="shortcut icon"
      href="/src/react/assets/images/favicon.webp"
      type="image/png"
    />
    <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css"
    />
    <style>
      :root {
        --pico-border-radius: 2rem;
        --pico-form-element-spacing-vertical: 0.5rem;
        --pico-form-element-spacing-horizontal: 1rem;
      }
    </style>
  </head>
  <body>
    <div class="container" id="root"><!--ssr-outlet--></div>
    <script type="module" src="/src/entry-client"></script>
  </body>
</html>
```

Refer to the [Pico CSS documentation](https://picocss.com/docs/css-variables) for a list of available variables.

See also the [[Styling]] page for more details on how to style your application.

#### The `server.ts` file

The `server.ts` file is the entry point to the framework. Its code bridges the gap between an Express server and a Vite server to create [[one server]].

### The `src` directory

Most of your StartER application is hosted in the `src` directory. By default, the `src` directory contains the following directories:

* `database`,
* `env`,
* `express`,
* `react`,
* `types`.

The `express` and `react` directories are the heart of your StartER application. They are organized in a similar way:
* A **`helpers`** folder contains infrastructure tools (cache, mutations, validation, converters).
* A **`modules`** (Express) or **`components`** (React) folder contains your business logic and UI.
* A **`routes`** file centralizes the registration of all endpoints or pages in the application.

The `database` directory contains your database schema (`schema.sql`), an optional seeder (`seeder.sql`), optional migration scripts in the `migrations/` subfolder, and the [SQLite](https://www.sqlite.org/index.html) database declaration. The local `database.sqlite` database file generated on the fly will be hosted at the root of the project in the `data/sqlite/` subdirectory.

The `types` directory contains the [TypeScript](https://www.typescriptlang.org/) type definitions shared throughout your StartER application.

These directories form the basis of your StartER application.

### The `tests` directory

Automated testing in StartER is powered by [Vitest](https://vitest.dev/) and organized under `tests/`, mainly in four specialized areas:

* **`contracts/`**: declarative contract definitions specifying HTTP methods, paths, request expectations, and response schemas for each API endpoint.
* **`fixtures/`**: frozen, immutable test data (`Object.freeze()`) and database seeders, coordinated through a central registry (`tests/fixtures/index.ts`).
* **`express/`**: backend integration tests, including the contract test runner (`contracts.test.ts`) that validates Express routes against contract definitions using an in-memory SQLite database.
* **`react/`**: component and page tests using Testing Library, powered by contract helpers (`renderWithStub`, `requestValue`, `expectContractCall`).

Other folders cover specific concerns: `database/`, `docker/`, `env/`, `install/`, `scripts/` and `vite/`.

See [[Contracts and verification]] for the complete guide to StartER's testing architecture.

## Best practices and use cases

* Include non-sensitive variables in `.env.sample` so team members know what configuration is required to run the project.
* Do not commit `.env` files to Git, as credentials vary by environment and committing secrets poses security risks.
* The `data/` folder containing local SQLite databases and local Mailpit emails is excluded by `.gitignore` to avoid overwriting teammate data.

## See also

* [[First exercises]]
* [[Creating your first resource]]
