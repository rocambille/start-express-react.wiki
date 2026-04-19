**Summary**: This page documents the productivity scripts provided with StartER via `npm run` commands.

## Automation and utilities

StartER comes with several scripts centralizing repetitive tasks (module creation, cleaning, database synchronization, code quality checking). These commands facilitate development and ensure project consistency.

## Using the scripts

StartER provides several productivity scripts in the `bin/` folder, executable via the `npm run` commands defined in `package.json`:

## Using the scripts

StartER scripts are divided into two categories based on whether they require the infrastructure (database) managed by Docker.

### Local Scripts (Files and Quality)

These scripts manipulate files or check code. They can be run directly with `npm run` if Node.js is installed on your machine.

| Command | Description |
| :--- | :--- |
| `npm run make:clone` | Duplicates an existing module with automatic renaming |
| `npm run make:purge` | Removes example modules (item, auth, user) |
| `npm run biome:check` | Checks code style and quality with Biome |
| `npm run biome:fix` | Automatically fixes issues (Biome) |
| `npm run types:check` | Checks TypeScript typing (`tsc --noEmit`) |

### Environment Scripts (Infrastructure)

These scripts interact with the database. They **must** be run via Docker to access the `database` service.

| Command | Description |
| :--- | :--- |
| `npm run database:sync` | Resets the database from the SQL schema |
| `npm run install:check` | Verifies the installation and the database connection |

---

### `make:clone`

Duplicates a file or folder, automatically replacing all occurrences of a name with another:

```bash
npm run make:clone -- <source> <destination> <OldName> <NewName>
```

For example, to create a `post` module from the `item` module:
```bash
npm run make:clone -- src/express/modules/item src/express/modules/post Item Post
```

> [!TIP]
> Remember to register the new cloned module's routes in `src/express/routes.ts`.

### `make:purge`

Removes the example modules for a fresh start:

```bash
npm run make:purge
```

To keep authentication:
```bash
npm run make:purge -- --keep-auth
```

> [!WARNING]
> This operation is **reversible** thanks to version control with Git.

### `database:sync`

Resets the database. Since this script needs to access the database container, run it via `docker compose`:

```bash
docker compose run --rm server npm run database:sync
```

To include test data (`seeder.sql`):
```bash
docker compose run --rm server npm run database:sync -- --use-seeder
```

To bypass the confirmation prompt (CI/CD):
```bash
docker compose run --rm server npm run database:sync -- -n
```

### `install:check`

Verifies that your `.env` file is correct and that the server can communicate with the database:

```bash
docker compose run --rm server npm run install:check
```

### Code quality

```bash
npm run biome:check    # Checks formatting
npm run biome:fix      # Fixes formatting
npm run types:check    # Checks typing
```

## Best practices and use cases

* **Docker for data**: Always use `docker compose run` for scripts that touch the database. This ensures you are using the same versions and configurations as the rest of the team.
* **Local for code**: Biome and TypeScript scripts are faster when run locally while you are coding.

## See also

* [[Installation|Installation-en-US]]
* [[Directory structure|Directory-structure-en-US]]
