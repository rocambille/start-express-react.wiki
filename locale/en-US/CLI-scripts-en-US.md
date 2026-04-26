**Summary**: This page documents the productivity scripts provided with StartER via `npm run` commands.

## Automation and utilities

StartER comes with several scripts centralizing repetitive tasks (module creation, cleaning, database synchronization, code quality checking). These commands facilitate development and ensure project consistency.

All the commands listed below can be run directly in your terminal with `npm run`.

| Command | Description |
| :--- | :--- |
| `npm run make:clone` | Duplicates an existing module with automatic renaming |
| `npm run make:purge` | Removes example modules (item, auth, user) |
| `npm run database:sync` | Resets the local SQLite database from the SQL schema |
| `npm run install:check` | Verifies the installation and the database file accessibility |
| `npm run biome:check` | Checks code style and quality with Biome |
| `npm run biome:fix` | Automatically fixes formatting issues (Biome) |
| `npm run types:check` | Checks TypeScript typing (`tsc --noEmit`) |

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

Resets your local SQLite database (`src/database/data/database.sqlite`) from the SQL schema.

```bash
npm run database:sync
```

To include test data (`seeder.sql`):
```bash
npm run database:sync -- --use-seeder
```

To bypass the confirmation prompt (useful in CI/CD):
```bash
npm run database:sync -- -n
```

### `install:check`

Verifies that your `.env` file is correct and that the application can access the SQLite database file:

```bash
npm run install:check
```

### Code quality

```bash
npm run biome:check    # Checks formatting
npm run biome:fix      # Fixes formatting
npm run types:check    # Checks typing
```

## Best practices and use cases

* **Clean reset**: use `npm run database:sync -- --use-seeder` regularly during development to restart from a known and clean database state.
* **Pre-commit check**: the pre-commit hook runs `npm run types:check`, `npm run biome:check` and `npx vitest run --exclude tests/install`. You can run them manually before committing your changes to ensure the code meets project standards.
* **Zero-Config**: thanks to SQLite, none of these scripts require launching Docker beforehand, making the development cycle much faster.

## See also

* [[Installation|Installation-en-US]]
* [[Directory structure|Directory-structure-en-US]]
* [[Database|Database-en-US]]
