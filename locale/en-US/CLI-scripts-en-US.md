**Summary**: This page documents the productivity scripts provided with StartER via `npm run` commands.

## Automation and utilities

StartER comes with several scripts centralizing repetitive tasks (module creation, cleaning, database synchronization, code quality checking). These commands facilitate development and ensure project consistency.

## Using the scripts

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

To bypass the confirmation prompt (useful in CI/CD scripts):

```bash
npm run database:sync -- --no-interaction
# or with short alias
npm run database:sync -- -n
```

### Code quality

```bash
npm run biome:check    # Checks code format and quality
npm run biome:fix      # Automatically fixes issues
npm run types:check    # Checks TypeScript typing
```

## Best practices and Use cases

* **Use `make:clone`**: This is the safest way to create or iterate on a new Backend or Frontend module without forgetting files or renames.
* **Continuous Integration**: Checking scripts (`biome:check`, `types:check`) are ideal for integration into your CI/CD pipelines.

## See also

* [[Directory structure|Directory-structure-en-US]]
