**Résumé** : Apprenez comment et quand migrer StartER de SQLite embarqué vers PostgreSQL pour le passage à l'échelle horizontal multi-instances et les environnements de production à haute concurrence.

**Ce que vous apprendrez :**
- Identifier les points de bascule architecturaux où SQLite mono-serveur atteint ses limites
- Configurer un pool de connexions PostgreSQL avec `pg.Pool`
- Traduire les types de données et contraintes du schéma SQLite en DDL PostgreSQL
- Refactoriser les repositories d'appels synchrones `node:sqlite` vers des requêtes asynchrones `pg`
- Adapter les actions Express, les convertisseurs de paramètres et la suite de tests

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

Installez le client PostgreSQL standard et ses définitions TypeScript :

```bash
npm install pg
npm install -D @types/pg
```

### Configuration Docker Compose

Ajoutez un conteneur PostgreSQL à votre `docker-compose.yml` local :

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

### Configuration de l'environnement (`.env` et `src/env/server.ts`)

Ajoutez l'URL de connexion dans votre fichier `.env` :

```env
DATABASE_URL=postgres://starter:starter_password@localhost:5432/starter_dev
```

Validez la variable dans `src/env/server.ts` :

```typescript
import { z } from "zod";

const serverEnvSchema = z.object({
  // ... autres variables
  DATABASE_URL: z.string().url(),
});

export default serverEnvSchema.parse(process.env);
```

## 3. Connexion à la base : Remplacer `DatabaseSync` par `pg.Pool`

Dans StartER, tous les accès à la base de données transitent par `src/database/index.ts`. Remplacez l'instance SQLite synchrone par un pool de connexions géré.

Mise à jour de `src/database/index.ts` :

```typescript
import { Pool } from "pg";
import serverEnv from "../env/server";

// Création d'un pool de connexions singleton
const pool = new Pool({
  connectionString: serverEnv.DATABASE_URL,
  max: 20,                  // Nombre maximal de clients dans le pool
  idleTimeoutMillis: 30000, // Ferme les connexions inactives après 30 secondes
  connectionTimeoutMillis: 2000, // Retourne une erreur après 2 secondes si la connexion échoue
});

// Suivi de l'état des connexions
pool.on("connect", () => {
  console.info("Connecté à la base de données PostgreSQL");
});

pool.on("error", (err) => {
  console.error("Erreur inattendue sur un client PostgreSQL inactif", err);
  process.exit(-1);
});

// Fermeture propre du pool à l'arrêt du serveur
const shutdown = async () => {
  await pool.end();
  console.info("Le pool PostgreSQL a été fermé");
};

process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);

export default pool;
```

## 4. Différences de dialecte DDL et de schéma

PostgreSQL utilise le standard ANSI SQL, mais les types de données et la génération des clés primaires diffèrent légèrement de SQLite.

### Tableau comparatif des dialectes

| Concept | SQLite (`schema.sql`) | PostgreSQL (`schema.sql`) |
| :--- | :--- | :--- |
| **Clé primaire auto-incrémentée** | `id integer primary key not null` | `id integer generated always as identity primary key` |
| **Horodatage avec fuseau horaire** | `datetime default (strftime('%Y-%m-%dT%H:%M:%SZ'))` | `timestamptz not null default now()` |
| **Horodatage courant** | `datetime('now')` | `now()` |
| **Booléen** | `integer` (`0` ou `1`) | `boolean not null default false` |
| **Clés étrangères** | `PRAGMA foreign_keys = ON;` | Activées nativement |
| **Chaîne / Texte** | `varchar(255)` ou `text` | `varchar(255)` ou `text` |

### Exemple de schéma PostgreSQL (`src/database/schema.sql`)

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
> Notez que `user` est un mot-clé réservé en PostgreSQL. Entourez le nom de table de guillemets doubles (`"user"`) ou renommez la table en `users` ou `app_user`.

## 5. Refactorisation des Repositories : Du synchrone à l'asynchrone

Puisque les accès réseau sont asynchrones, chaque méthode de repository doit désormais renvoyer une `Promise`. De plus, les marqueurs de paramètres de requête utilisent la syntaxe numérotée `$1, $2, $3` au lieu du point d'interrogation positionnel `?`.

### Changements des motifs de code clés

| Opération | SQLite (`node:sqlite`) | PostgreSQL (`pg`) |
| :--- | :--- | :--- |
| **Marqueurs de paramètres** | Positionnel `?` | Numéroté `$1, $2, $3` |
| **Insérer et récupérer l'ID** | `.prepare(...).run(a, b).lastInsertRowid` | `INSERT INTO ... RETURNING id` → `await pool.query(...)` |
| **Lire plusieurs lignes** | `.prepare(...).all(id)` | `const { rows } = await pool.query(...)` |
| **Lire une seule ligne** | `.prepare(...).get(id)` | `const { rows } = await pool.query(...)` → `rows[0]` |
| **Mise à jour / Suppression** | `.prepare(...).run(a, b).changes > 0` | `const { rowCount } = await pool.query(...)` → `(rowCount ?? 0) > 0` |

### Exemple complet de repository : `ItemRepository.ts`

```typescript
import pool from "../../../database";
import { type ItemDTOWithUserId, ItemSchema } from "./itemSchemas";

class ItemRepository {
  // 1. Création (Insert)
  async create(item: ItemDTOWithUserId): Promise<Item["id"]> {
    const query = `
      INSERT INTO item (title, user_id)
      VALUES ($1, $2)
      RETURNING id
    `;
    const { rows } = await pool.query<{ id: number }>(query, [item.title, item.user_id]);
    return rows[0].id;
  }

  // 2. Lecture unitaire
  async find(id: Item["id"]): Promise<Item | undefined> {
    const query = `
      SELECT * FROM item
      WHERE id = $1 AND deleted_at IS NULL
    `;
    const { rows } = await pool.query(query, [id]);
    if (!rows[0]) return undefined;

    return ItemSchema.parse(rows[0]);
  }

  // 3. Lecture multiple (paginée)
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

  // 4. Mise à jour
  async update(item: Item): Promise<boolean> {
    const query = `
      UPDATE item
      SET title = $1, user_id = $2
      WHERE id = $3 AND deleted_at IS NULL
    `;
    const result = await pool.query(query, [item.title, item.user_id, item.id]);
    return (result.rowCount ?? 0) > 0;
  }

  // 5. Suppression douce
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

## 6. Adaptations du pipeline Express

Puisque les appels aux repositories sont maintenant asynchrones, toutes les actions Express et convertisseurs de paramètres doivent les attendre avec `await`.

### Actions (`itemActions.ts`)

Dans StartER, les actions sont des middlewares Express standards. Ajoutez simplement `async` et `await` :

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

### Convertisseurs de paramètres (`createParamConverter`)

Assurez-vous que `createParamConverter` prend en charge la recherche asynchrone :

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
        res.status(404).json({ message: "ID invalide" });
        return;
      }

      const entity = await repository.find(id);
      if (!entity) {
        res.status(404).json({ message: `${paramName} introuvable` });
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

## 7. Transfert de données : Exporter de SQLite vers PostgreSQL

Pour migrer vos données de développement ou de production existantes de SQLite vers PostgreSQL :

1. Utilisez un script de transfert Node.js simple pour copier les données table par table :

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

await migrateTable("user", ["id", "email", "name", "created_at"]);
await migrateTable("item", ["id", "title", "user_id", "created_at"]);

// Synchronisation des compteurs d'identité pour éviter les conflits d'IDs futurs
await pgPool.query(`SELECT setval(pg_get_serial_sequence('"user"', 'id'), coalesce(max(id), 1)) FROM "user"`);
await pgPool.query(`SELECT setval(pg_get_serial_sequence('item', 'id'), coalesce(max(id), 1)) FROM item`);

console.info("Migration des données terminée avec succès !");
await pgPool.end();
```

## 8. Stratégie de tests avec PostgreSQL

Avec SQLite, StartER exécute des tests ultra-rapides et isolés grâce aux bases en mémoire (`:memory:`). Avec PostgreSQL, deux approches sont recommandées :

1. **Base de données de test conteneurisée (Docker)** :
   Exécutez un conteneur PostgreSQL dédié aux tests. Dans `tests/express/test-utils.ts`, réinitialisez le schéma ou tronquez les tables avant chaque suite de tests.
2. **Transactions annulées (Rollback)** :
   Encapsulez chaque scénario de test dans une transaction (`BEGIN`) et effectuez un `ROLLBACK` à la fin, garantissant qu'aucune donnée de test ne persiste.

## Checklist récapitulative

- [ ] Installer `pg` et `@types/pg`
- [ ] Ajouter PostgreSQL à `docker-compose.yml` et définir `DATABASE_URL` dans `.env`
- [ ] Mettre à jour `src/database/index.ts` avec `pg.Pool` et arrêt propre
- [ ] Adapter `schema.sql` (colonnes d'identité, `timestamptz`, guillemets sur `"user"`)
- [ ] Adapter les repositories : méthodes `async`, marqueurs `$1`, `RETURNING id`
- [ ] Adapter les actions Express et les convertisseurs de paramètres avec `await`
- [ ] Réinitialiser les compteurs d'identité après l'import de données
- [ ] Configurer la suite de tests avec une base de test dédiée ou des rollbacks de transaction

## Voir aussi
* [[Database|database-fr-FR]]
* [[Déploiement|déploiement-fr-FR]]
* [[Migrations de base de données|migrations-de-base-de-données-fr-FR]]
* [[Le pattern Repository|le-pattern-repository-fr-FR]]
