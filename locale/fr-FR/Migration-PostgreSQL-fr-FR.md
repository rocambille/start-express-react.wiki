**Résumé** : Apprenez comment et quand migrer StartER de SQLite embarqué vers PostgreSQL pour le passage à l'échelle horizontal multi-instances et les environnements de production à haute concurrence.

**Ce que vous apprendrez :**
- Identifier les points de bascule architecturaux où SQLite mono-serveur atteint ses limites
- Configurer un pool de connexions PostgreSQL avec `pg.Pool`
- Traduire les types de données et contraintes du schéma SQLite en DDL PostgreSQL
- Refactoriser les repositories d'appels synchrones `node:sqlite` vers des requêtes asynchrones `pg`
- Adapter les actions Express, les convertisseurs de paramètres, les scripts CLI et les tests

## 1. Le déclencheur du passage à l'échelle : SQLite vs PostgreSQL

StartER est livré par défaut avec le module natif Node.js `node:sqlite` car il offre une expérience de développement idéale « Zéro-Config » et d'excellentes performances pour les déploiements mono-serveur.

### Quand SQLite est idéal
* **Déploiements sur serveur unique** : un VPS unique, un serveur dédié ou un conteneur unique (ex. Fly.io ou Render avec disque persistant).
* **Applications à prédominance de lecture** : avec le mode WAL (Write-Ahead Logging activé par défaut dans StartER), les lectures ne bloquent jamais les écritures, et les écritures ne bloquent jamais les lectures.
* **Prototypage rapide & MVPs** : démarrage instantané, aucune latence réseau et sauvegardes simplifiées par copie de fichier.

### Quand envisager la migration vers PostgreSQL
* **Mise à l'échelle horizontale (Clusters multi-instances)** : SQLite est une base de données fichier. Deux instances Express indépendantes (par exemple dans un cluster Kubernetes ou derrière un répartiteur de charge AWS ALB) ne peuvent pas écrire de manière fiable et concurrente sur le même fichier SQLite partagé via le réseau (NFS/EFS) en raison des verrous de fichiers.
* **Écritures concurrentes intensives** : SQLite gère de multiples lecteurs simultanés, mais **un seul écrivain à la fois**. Si votre application subit des dizaines d'écritures simultanées par seconde, la contention de verrous (`SQLITE_BUSY`) peut dégrader les performances.
* **Fonctionnalités de base de données avancées** : recherche plein texte complexe, indexation JSONB, notifications pub/sub (`LISTEN`/`NOTIFY`) et extensions spécialisées (ex. PostGIS).

```text
       Serveur Unique (SQLite)                      Cluster Multi-Instances (PostgreSQL)
  ┌───────────────────────────────┐           ┌───────────────────────────────────────────────┐
  │        Serveur Express        │           │             Répartiteur de charge             │
  │    ┌─────────────────────┐    │           └───────────┬───────────────────────┬───────────┘
  │    │      React SSR      │    │                       │                       │
  │    └─────────────────────┘    │               ┌───────▼───────┐       ┌───────▼───────┐
  │    ┌─────────────────────┐    │               │   Node App 1  │       │   Node App 2  │
  │    │     API Express     │    │               └───────┬───────┘       └───────┬───────┘
  │    └──────────┬──────────┘    │                       │                       │
  │               ▼               │                       └───────────┬───────────┘
  │       [database.sqlite]       │                                   ▼
  │     (E/S synchrones locales)  │                       ┌───────────────────────┐
  └───────────────────────────────┘                       │  Base de données PG   │
                                                          │  (Connexion réseau)   │
                                                          └───────────────────────┘
```

## 2. Dépendances et configuration de l'infrastructure

### Installer `pg`

```bash
npm install pg
npm install -D @types/pg
```

### Configuration Docker Compose

Ajoutez un service PostgreSQL à `compose.yaml`, sous `services:`, et déclarez son volume :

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
> Les URL de connexion ci-dessous utilisent `localhost`, pour une application lancée sur votre machine. Si le service `server` tourne aussi dans Compose, utilisez plutôt l'hôte `postgres`.

### Configuration de l'environnement (`.env` et `src/env/server.ts`)

Ajoutez les URL de connexion à votre fichier `.env`, ainsi qu'à `.env.sample` :

```env
DATABASE_URL=postgres://starter:starter_password@localhost:5432/starter_dev
TEST_DATABASE_URL=postgres://starter:starter_password@localhost:5432/starter_test
```

Les tests effacent leur base de données : ils ont donc besoin de la leur. Créez-la une fois PostgreSQL lancé :

```bash
docker compose up -d postgres
docker compose exec postgres createdb -U starter starter_test
```

Ajoutez la validation dans `src/env/server.ts` :

```typescript
// src/env/server.ts
export const serverEnvSchema = clientEnvSchema
  .extend({
    // ...
    DATABASE_URL: z.url(),
  })
```

## 3. Connexion à la base : Remplacer `DatabaseSync` par `pg.Pool`

Dans StartER, toutes les requêtes passent par `src/database/index.ts`. Remplacez l'instance SQLite synchrone par un pool de connexions, en conservant le nom `database` :

```typescript
// src/database/index.ts
import { Pool } from "pg";
import { serverEnv } from "../env/server";

const database = new Pool({
  connectionString: serverEnv.DATABASE_URL,
  max: 20, // Nombre maximum de clients dans le pool
  idleTimeoutMillis: 30000, // Ferme les clients inactifs après 30 secondes
  connectionTimeoutMillis: 2000, // Échoue après 2 secondes sans connexion
});

database.on("error", (err) => {
  console.error("Unexpected error on idle PostgreSQL client", err);
});

// Ferme le pool à l'arrêt, puis quitte : un gestionnaire de signal remplace
// le comportement par défaut, et le serveur HTTP garderait le processus actif
const shutdown = async () => {
  await database.end();
  process.exit(0);
};

process.once("SIGTERM", shutdown);
process.once("SIGINT", shutdown);

export default database;
```

## 4. Différences de dialecte DDL et de schéma

PostgreSQL utilise le standard ANSI SQL, mais les types de données et la génération des clés primaires diffèrent légèrement de SQLite.

### Tableau comparatif des dialectes

| Concept | SQLite (`schema.sql`) | PostgreSQL (`schema.sql`) |
| :--- | :--- | :--- |
| **Clé primaire auto-incrémentée** | `id integer primary key not null` | `id integer generated by default as identity primary key` |
| **Horodatage avec fuseau horaire** | `datetime default (strftime('%Y-%m-%dT%H:%M:%SZ'))` | `timestamptz not null default now()` |
| **Horodatage courant** | `strftime('%Y-%m-%dT%H:%M:%SZ', 'now')` | `now()` |
| **Booléen** | `integer` (`0` ou `1`) | `boolean not null default false` |
| **Clés étrangères** | `PRAGMA foreign_keys = ON;` | Appliquées par défaut |
| **Chaîne / Texte** | `varchar(255)` ou `text` | `varchar(255)` ou `text` |

### Schéma et seeder PostgreSQL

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

Utilisez `generated by default`, pas `generated always` : `always` refuse les identifiants explicites, dont dépendent les fixtures de test et le transfert de données.

Le seeder ne fixe aucun identifiant : `database:reset` redémarre les séquences, donc le premier utilisateur reçoit toujours l'identifiant `1`.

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
> `user` est un mot-clé réservé en PostgreSQL : écrivez toujours `"user"`, avec des guillemets doubles.

## 5. Refactorisation des Repositories : Du synchrone à l'asynchrone

Puisque les accès réseau sont asynchrones, chaque méthode de repository doit désormais renvoyer une `Promise`. De plus, les marqueurs de paramètres PostgreSQL utilisent la notation numérotée `$1, $2, $3` au lieu du `?` positionnel.

### Changements des motifs de code clés

| Opération | SQLite (`node:sqlite`) | PostgreSQL (`pg`) |
| :--- | :--- | :--- |
| **Marqueurs de paramètres** | Positionnel `?` | Numéroté `$1, $2, $3` |
| **Insérer et récupérer l'ID** | `.prepare(...).run(a, b).lastInsertRowid` | `insert ... returning id`, puis `rows[0].id` |
| **Lire plusieurs lignes** | `.prepare(...).all(id)` | `const { rows } = await database.query(...)` |
| **Lire une seule ligne** | `.prepare(...).get(id)` | `const { rows } = await database.query(...)`, puis `rows[0]` |
| **Mise à jour / Suppression** | `.prepare(...).run(a, b).changes > 0` | `const { rowCount } = await database.query(...)`, puis `(rowCount ?? 0) > 0` |

### Repository des items

Les méthodes gardent leurs noms et leurs valeurs de retour. Deux détails sont propres à PostgreSQL : `count(*)` renvoie un `bigint`, que `pg` transforme en chaîne sans conversion explicite, et les lignes n'ont pas d'ordre par défaut, donc les requêtes paginées ont besoin d'un `order by` :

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

### Repositories des utilisateurs et de l'authentification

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

## 6. Adaptations du pipeline Express

Puisque les appels aux repositories sont désormais asynchrones, toutes les actions Express et les convertisseurs de paramètres doivent les attendre avec `await`.

### Actions

Ajoutez `async` et `await`. Aucun `try/catch` n'est nécessaire : Express 5 transmet les promesses rejetées aux gestionnaires d'erreurs.

```typescript
// src/express/modules/item/itemActions.ts
const edit: RequestHandler = async (req, res) => {
  await itemRepository.update(req.body);

  res.sendStatus(204);
};
```

Faites de même pour `browse`, `add` et `destroy` dans `itemActions.ts`, pour `editMe`, `destroyMe`, `uploadMeAvatar` et `deleteMeAvatar` dans `userActions.ts`, et pour `sendMagicLink`, `verifyMagicLink` et `verifyAccessToken` dans `authActions.ts`. Dans `verifyAccessToken`, le `await` reste à l'intérieur du `try` existant :

```typescript
// src/express/modules/auth/authActions.ts
const verifyAccessToken: RequestHandler = async (req, res, next) => {
  try {
    // ...
    const me = await userRepository.find(Number(payload.sub));
```

### Convertisseurs de paramètres (`createParamConverter`)

Le convertisseur attend le repository. Il doit aussi vérifier l'identifiant au préalable : SQLite ne trouve aucune ligne pour `NaN` ou un très grand nombre, alors que PostgreSQL lève une erreur, ce qui transformerait un `404` en `500`.

```typescript
// src/express/helpers/paramConverter.ts
import type { RequestParamHandler } from "express";

// PostgreSQL rejette une valeur incompatible avec la colonne au lieu de ne
// rien trouver : "/api/items/NaN" doit rester un 404, pas devenir un 500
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

## 7. Scripts CLI

Les scripts `database:*` utilisent eux aussi l'API de SQLite.

### Helpers de base de données

Dans `scripts/database-helpers.ts`, gardez les fonctions de parcours de fichiers et `computeChecksum`, remplacez l'import `node:sqlite` par `import type { Pool, PoolClient } from "pg";`, et remplacez les trois dernières fonctions :

```typescript
// scripts/database-helpers.ts
/**
 * Supprime tout : tables, séquences et table _migrations.
 */
export async function dropAllTables(database: Pool): Promise<void> {
  await database.query("drop schema public cascade; create schema public;");
}

/**
 * S'assure que la table de suivi _migrations existe.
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
 * Enregistre un fichier SQL exécuté dans la table _migrations.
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

Une transaction PostgreSQL couvre les changements de schéma : la sauvegarde de fichier disparaît :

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

  // Les transactions PostgreSQL couvrent les changements de schéma : aucune
  // sauvegarde de fichier n'est nécessaire. Toutes les instructions doivent
  // s'exécuter sur le même client, pas sur le pool.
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

`scripts/database-repl.ts` ouvre un fichier SQLite : supprimez-le, et utilisez `psql` à la place. Dans `package.json` :

```json
{
  "scripts": {
    "database:repl": "docker compose exec postgres psql -U starter starter_dev"
  }
}
```

### `make:purge`

`make:purge` modifie les fichiers SQL en reconnaissant leur texte. Mettez à jour ses deux motifs `user`, sinon la table restera en place :

```typescript
// scripts/make-purge.ts
const userTableRegex = /create table "user"[\s\S]*?;\n\n?/m;
// ...
const userInsertRegex = /insert into "user"[\s\S]*?;\n\n?/m;
```

## 8. Transfert de données : Exporter de SQLite vers PostgreSQL

Pour migrer vos données de développement ou de production existantes de SQLite vers PostgreSQL, créez le schéma, puis transférez les lignes table par table :

```typescript
// scripts/migrate-sqlite-to-postgres.ts
import { DatabaseSync } from "node:sqlite";
import pg from "pg";

const sqlite = new DatabaseSync("data/sqlite/database.sqlite");
const pgPool = new pg.Pool({ connectionString: process.env.DATABASE_URL });

const migrateTable = async (table: string, columns: string[]) => {
  const rows = sqlite.prepare(`SELECT * FROM ${table}`).all();
  console.info(`Migration de ${rows.length} lignes pour la table ${table}...`);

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

// Synchronisation des compteurs d'identité pour éviter les conflits d'IDs futurs
await pgPool.query(`SELECT setval(pg_get_serial_sequence('"user"', 'id'), coalesce(max(id), 1)) FROM "user"`);
await pgPool.query(`SELECT setval(pg_get_serial_sequence('item', 'id'), coalesce(max(id), 1)) FROM item`);

console.info("Migration des données terminée avec succès !");
await pgPool.end();
```

Lancez-le une seule fois, sur une base créée avec `npm run database:migrate` :

```bash
npx tsx --env-file=.env scripts/migrate-sqlite-to-postgres.ts
```

Les jetons de liens magiques ne sont pas transférés : leur durée de vie est courte, et un utilisateur avec un lien en attente en demandera simplement un nouveau. Les sessions restent valides tant que `APP_SECRET` et les identifiants des utilisateurs ne changent pas.

## 9. Stratégie de tests avec PostgreSQL

Avec SQLite, StartER exécute des tests isolés sur des bases en mémoire. Avec PostgreSQL, les tests partagent une vraie base, réinitialisée avant chaque test. Lancez PostgreSQL avant `npm run test`.

### Diriger les tests vers leur propre base

Dans `vite.config.ts`, donnez l'URL de test au projet `node`, et exécutez ses fichiers un par un puisqu'ils partagent cette base :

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

### Réinitialiser la base avant chaque test

Dans `tests/express/test-utils.ts`, remplacez le `vi.mock` de la base de données et `mockDatabase` par :

```typescript
// tests/express/test-utils.ts
import {
  dropAllTables,
  scanMigrationFiles,
} from "../../scripts/database-helpers";
import database from "../../src/database";
import { seeders } from "../fixtures";

const resetDatabase = async () => {
  // Ceci efface la base : ne l'exécutez jamais ailleurs que sur une base de test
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

### Adapter les fixtures

Les seeders deviennent asynchrones et reçoivent un `Pool` : dans `tests/fixtures/index.ts`, le type devient `export type Seeder = (db: Pool) => Promise<void>;`. Les identifiants explicites ne font pas avancer les séquences, donc chaque seeder doit synchroniser la sienne, sinon la prochaine insertion échoue sur une clé dupliquée. Pour `seedUsers`, la table s'écrit `'"user"'` :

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

  // Les identifiants explicites ne font pas avancer la séquence
  await db.query(
    "select setval(pg_get_serial_sequence('item', 'id'), (select max(id) from item))",
  );
};
```

### Adapter les autres tests

- `setupMocks()` est désormais asynchrone : utilisez `await setupMocks()` dans un `beforeEach` `async`, dans `tests/express/contracts.test.ts` et dans les fichiers de test sous `tests/express/modules/`.
- Dans `tests/express/modules/`, remplacez les appels `database.exec()` et `database.prepare()` par `await database.query()`, et importez `database` directement : il n'y a plus de mock.
- Dans `tests/env/server.test.ts`, ajoutez `DATABASE_URL` aux objets qui doivent être acceptés.
- Dans `tests/install/check.test.ts`, remplacez `database.isOpen` par un `select 1`, et `sqlite_schema` par `information_schema.tables`.
- Dans `tests/scripts/make-purge.test.ts`, passez `TEST_DATABASE_URL: process.env.TEST_DATABASE_URL` dans l'environnement de `run()`.
- Supprimez `tests/scripts/database-migrate.test.ts`, `database-reset.test.ts` et `database-repl.test.ts` : ils pilotent un bac à sable SQLite. Les scripts ne sont plus couverts tant que vous n'écrivez pas de versions PostgreSQL.

### Intégration continue

Ajoutez un service PostgreSQL au job de `.github/workflows/test.yml`, puis définissez `TEST_DATABASE_URL` dans l'environnement de l'étape de test, avec la base `starter_test` :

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

## Checklist récapitulative

- [ ] Installer `pg` et `@types/pg`
- [ ] Ajouter PostgreSQL à `compose.yaml`, définir `DATABASE_URL` et `TEST_DATABASE_URL`, et créer la base de test
- [ ] Valider `DATABASE_URL` dans `src/env/server.ts`
- [ ] Mettre à jour `src/database/index.ts` avec `pg.Pool` et un arrêt propre
- [ ] Adapter `schema.sql` et `seeder.sql` (colonnes identity, `timestamptz`, guillemets doubles sur `"user"`)
- [ ] Mettre à jour les repositories : méthodes `async`, `?` remplacé par `$1`, `returning id`
- [ ] Mettre à jour les actions Express, `authActions.ts` et `createParamConverter`
- [ ] Adapter les scripts `database:*` et les motifs de `make:purge`
- [ ] Transférer les données existantes
- [ ] Adapter la configuration, les fixtures et les tests, puis mettre à jour la CI
- [ ] Mettre à jour `AGENTS.md` et `.agents/skills/` : ils décrivent SQLite, et les agents les suivent

## Voir aussi
* [[Database|database-fr-FR]]
* [[Déploiement|déploiement-fr-FR]]
* [[Migrations de base de données|migrations-de-base-de-données-fr-FR]]
* [[Le pattern Repository|le-pattern-repository-fr-FR]]
