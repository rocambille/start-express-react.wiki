The default structure of a StartER application is a starting point. You are free to organize your application however you like. StartER imposes no constraints on the location of an element, as long as you adapt the code to your organization: you have control!

```
.
├── .env
├── .env.sample
├── compose.yaml
├── compose.prod.yaml
├── Dockerfile
├── index.html
├── server.ts
└── src
    ├── entry-client.tsx
    ├── entry-server.tsx
    ├── database
    │   └── schema.sql
    ├── express
    │   ├── routes.ts
    │   └── modules
    │       └── ...
    ├── react
    │   ├── routes.tsx
    │   └── components
    │       └── ...
    └── types
        └── index.d.ts
```

You can use the `make:clone` script provided with StartER to duplicate this structure and create new modules or components. This script does not impose any opinionated templates; it allows you to replicate your own structures and best practices.

## The root directory

### The `.env` files

StartER uses a `.env` file to separate environment variables from code. During a fresh installation of StartER, your application's root directory will contain a `.env.sample` file that defines common environment variables. This file serves as a common template for sharing necessary variables without exposing sensitive information. After installing StartER, copy this `.env.sample` file as `.env`.

```bash
cp .env.sample .env
```

Here are the required variables that you must fill in with your own values:

| Variable            | Description                                                            |
|---------------------|------------------------------------------------------------------------|
| APP_SECRET          | Secret key used to generate the signature for authentication           |
| MYSQL_ROOT_PASSWORD | Password for the MySQL root superuser account                          |
| MYSQL_DATABASE      | Name of your application's database                                    |

StartER allows an additional variable `APP_PORT` to specify server port (5173 by default).

> [!TIP]
> For the initial `.env` file setup, see the [[Installation|installation-en-US]] page.

The MySQL Docker image allows additional variables such as `MYSQL_USER`, `MYSQL_PASSWORD`, or `MYSQL_RANDOM_ROOT_PASSWORD`. Refer to the [mysql image documentation](https://hub.docker.com/_/mysql) for more details.

Also in your `.env` file, you can add:

* additional variables for third-party tools you have installed,
* your own variables.

---

**Keep in mind**

* You can include additional variables in your StartER application's `.env.sample` file. By adding entries to the `.env.sample` file, other developers on your team can clearly identify the environment variables required to run your StartER application.

* Your `.env` file should never be added in a Git commit, as each workstation (local machine or server) running your StartER application may require a different environment configuration. Furthermore, this would pose a security risk if intruders accessed your repository, as your sensitive credentials would be exposed.

---

To start your application, StartER uses [`tsx`](https://tsx.is) (which uses the `node` command under the hood) with the `--env-file` option to load your `.env` file. Your variables are then available in `process.env`.

```typescript
// Get variables from .env file for database connection
const { MYSQL_ROOT_PASSWORD, MYSQL_DATABASE } = process.env;
```

You can edit the `tsx` command options in the scripts in the `package.json` file at the root of the project.

```json
{
  "scripts": {
  "dev": "tsx --env-file=.env server",
  "start": "tsx --env-file=.env server",
    ...
  },
  ...
}
```

For example, you can pass multiple `--env-file` arguments to build a more complex configuration with multiple `.env` files (`.env.local`, `.env.prod`, etc.). Refer to the [`--env-file` documentation](https://nodejs.org/api/cli.html#--env-fileconfig) for more details.

### Docker files

According to the [official documentation](https://docs.docker.com/get-started/docker-overview/):

> Docker provides the ability to package and run an application in a loosely isolated environment called a container.  
[...] A container is a runnable instance of an image.  
[...] To build your own image, you create a Dockerfile with a simple syntax for defining the steps needed to create the image and run it.

A Dockerfile defines the contents and startup behavior of a single container. A StartER application image is based on an [Alpine Linux](https://www.alpinelinux.org/about/) image with the latest LTS version of Node.js pre-installed.

```docker
ARG NODE_VERSION=22.14.0

FROM node:${NODE_VERSION}-alpine
```

The `Dockerfile` copies your StartER application sources into this image, installs dependencies, and runs the `npm run dev` command.

```docker
COPY . .

# Run the application.
CMD ["npm", "run", "dev"]
```

The `.dockerignore` file excludes files not needed to build the image (such as `README`, `LICENSE`...).

---

Additionally, a `compose.yaml` file allows you to define a multi-container application. In an isolated network, the StartER `compose.yaml` file defines:

* a `server` container for your StartER application,
* a `database` container to provide a MySQL server for your application,
* an `adminer` container to provide a graphical database management interface with [Adminer](https://www.adminer.org/).

To create and start the containers in development mode, run the command:

```
docker compose up --build
```

More options are available in the [`docker compose up` documentation](https://docs.docker.com/reference/cli/docker/compose/up/).

The `compose.prod.yaml` file specializes the containers for production:

* The `NODE_ENV` environment variable is set to `production`.
* The `server` container is started with `npm run build && npm run start`, rather than `npm run dev`.
* The `adminer` container is not provided.

To create and start the containers in production mode, run the command:

```
docker compose -f compose.prod.yaml up --build
```

### The `index.html` file

The `index.html` file references `entry-client` and includes a `<!--ssr-outlet-->` tag where the server-rendered markup is injected (see explanation about the [["one server"|one-server-en-us]] of StartER for advanced details).

Also, the `index.html` file is the anchor point for [Pico CSS](https://picocss.com/) by linking the library and adjusting some basic variables.

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Start Express React</title>
    <link
      rel="shortcut icon"
      href="/src/react/assets/images/favicon.png"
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

### The `server.ts` File

The `server.ts` file is the entry point to the framework. Its code bridges the gap between an Express server and a Vite server to create [[one server|one-server-en-us]].

## The `src` Directory

Most of your StartER application is hosted in the `src` directory. By default, the `src` directory contains the following directories:

* `database`,
* `express`,
* `react`,
* `types`.

The `express` and `react` directories are explained in more detail on their respective pages, but think of them as the heart of your StartER application. The `express` directory contains all your backend routes, while the `react` directory contains all your frontend routes.

The `database` directory contains your database schema as well as a client declaration to connect to the "database" service in your StartER application's Docker network.

The `types` directory contains the TypeScript type definitions shared throughout your StartER application.

These directories form the basis of your StartER application. To understand their roles and interactions, see the following pages:

* [[Database|database-en-US]]
* [[Express|express-en-US]]
* [[React|react-en-US]]
* [[Types|types-en-US]]

## CLI scripts

StartER provides several productivity scripts in the `bin/` folder, executable via the `npm run` commands defined in `package.json`:

| Command               | Description                                                 |
|-----------------------|-------------------------------------------------------------|
| `npm run make:clone`  | Duplicates an existing module with automatic renaming       |
| `npm run make:purge`  | Removes example modules (item, auth, user)                  |
| `npm run database:sync` | Resets the database from the SQL schema                   |
| `npm run biome:check` | Checks code style and quality with Biome                    |
| `npm run biome:fix`   | Automatically fixes issues detected by Biome                |
| `npm run types:check` | Checks TypeScript typing without compiling (`tsc --noEmit`) |

### `make:clone`

Duplicates a file or folder, automatically replacing all occurrences of a name with another (file names, imports, code references):

```bash
npm run make:clone -- <source> <destination> <OldName> <NewName>
```

For example, to create a `post` module from the `item` module:

```bash
npm run make:clone -- src/express/modules/item src/express/modules/post Item Post
```

> [!TIP]
> Remember to register the new cloned module's routes in `src/express/routes.ts` with `importAndUse`.

### `make:purge`

Removes the example modules provided by StartER for a fresh start:

```bash
npm run make:purge
```

By default, the `item`, `auth`, and `user` modules are all removed. To keep authentication:

```bash
npm run make:purge -- --keep-auth
```

> [!WARNING]
> This operation is **irreversible**. The script removes files, routes, imports, types, and test data associated with the targeted modules.

### `database:sync`

Resets the database by executing the `schema.sql` file. **The existing database is dropped and recreated**:

```bash
npm run database:sync
```

To also insert test data from `seeder.sql`:

```bash
npm run database:sync -- --use-seeder
```

### Code quality

```bash
npm run biome:check    # Checks code format and quality
npm run biome:fix      # Automatically fixes issues
npm run types:check    # Checks TypeScript typing
```
