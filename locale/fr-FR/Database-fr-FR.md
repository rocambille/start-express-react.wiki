**Résumé** : StartER repose sur une base de données [SQLite](https://www.sqlite.org/index.html) native pour assurer le stockage persistant des données de l'application. Cette page détaille sa configuration, son utilisation et les bonnes pratiques pour l'étendre selon vos besoins.

**Ce que vous apprendrez :**
- Comprendre pourquoi StartER utilise SQLite et du SQL brut plutôt qu'un ORM
- Créer et modifier des tables avec `schema.sql`
- Écrire des données de seed pour le développement et les tests
- Réinitialiser et reconstruire la base de données avec les commandes CLI

## Pourquoi SQLite ?

Le choix de SQLite pour StartER repose sur plusieurs critères qui simplifie le développement :

* une approche "Zéro-Config" : depuis Node.js 22.5.0, SQLite est intégré directement via le module `node:sqlite` et il n'y a plus besoin d'installer un serveur de base de données externe ou de dépendances lourdes.
* la base de données entière réside dans un simple fichier local.
* l'utilisation d'une instance en mémoire (`:memory:`) pour les tests d'API garantit l'isolation des tests et une exécution rapide.

> [!NOTE]
> Le module `node:sqlite` est encore en évolution. Selon votre version de Node.js, un avertissement expérimental peut s'afficher dans le terminal au démarrage du serveur : il est attendu et n'empêche pas le bon fonctionnement du framework.

## Pourquoi du SQL brut plutôt qu'un ORM ?

Dans de nombreux frameworks web modernes, un ORM (Object-Relational Mapper) tel que Prisma, TypeORM ou Drizzle masque la base de données derrière un DSL TypeScript. StartER fait délibérément le choix de **ne pas utiliser d'ORM**, privilégiant des requêtes SQL brutes et explicites au sein du [[Le pattern Repository|le-pattern-repository-fr-FR]].

Ce choix architectural apporte des avantages majeurs :

* **Zéro magie et transparence totale** : avec un ORM, des requêtes apparemment simples peuvent masquer des requêtes N+1 inattendues, des jointures superflues ou un chargement impatient (eager loading) lourd. Avec du SQL brut, ce que vous écrivez est exactement ce que le moteur de base de données exécute.
* **Exécution déterministe et synchrone** : comme SQLite s'exécute localement via les liaisons C natives de Node.js, les requêtes s'exécutent de façon synchrone, sans complexité asynchrone (`async`/`await`) ni conditions de course (race conditions) dans la couche de données.
* **Efficacité optimale pour l'IA** : les modèles d'IA comprennent universellement le SQL standard ANSI. Les ORMs lourds obligent à charger des définitions de schémas volumineuses et des APIs fluctuantes dans la fenêtre de contexte. Le SQL brut est concis, prévisible et préserve le contexte pour la logique métier.
* **Compétences transférables** : maîtriser le SQL est une compétence durable et universelle, réutilisable sur n'importe quel SGBD et environnement technologique.

> [!IMPORTANT]
> **Zéro magie ne signifie pas zéro sécurité.**
>
> StartER centralise chaque requête en base dans des modules repository dédiés (comme `src/express/modules/item/itemRepository.ts`). De plus, les données retournées par la base sont validées et typées à l'exécution via des schémas Zod (voir [[Modèle mental de l'IA#parsing-de-sortie-vs-assertions-de-type|modèle-mental-de-l-ia-fr-FR]]), garantissant la sécurité des types sans couche d'abstraction supplémentaire.

## Implémentation dans StartER

### L'approche "Zéro-Config"

Contrairement aux bases de données traditionnelles (comme MySQL ou PostgreSQL), SQLite ne nécessite aucune configuration réseau. Vous ne trouverez donc ni nom d'utilisateur, ni mot de passe, ni adresse de serveur dans le fichier `.env`.

### L'instance de base de données

Le fichier `src/database/index.ts` configure et expose l'accès à la base de données :

```typescript
import path from "node:path";
import { DatabaseSync } from "node:sqlite";
import fs from "fs-extra";

const dbPath = path.join(import.meta.dirname, "../../data/sqlite/database.sqlite");

// S'assure que le dossier parent existe
await fs.ensureDir(path.dirname(dbPath));

// Ouvre le fichier de base de données SQLite en mode synchrone
const database = new DatabaseSync(dbPath);

// Active le mode WAL (Write-Ahead Logging) pour les lectures et écritures concurrentes
database.exec("PRAGMA journal_mode = WAL;");

// Affiche le chemin de la base de données au démarrage
console.info(`Using database ${path.normalize(dbPath)}`);

export default database;
```

Par défaut, les données sont stockées dans `data/sqlite/database.sqlite`. Ce dossier est ignoré par Git (`.gitignore`) pour éviter de publier vos données de développement.

### L'API Synchrone SQLite

Le module `node:sqlite` propose une API **synchrone**. Puisque SQLite lit et écrit directement dans un fichier local sur votre machine, il n'y a pas de latence réseau. Node.js n'a donc pas besoin de traiter ces requêtes de manière asynchrone avec `async`/`await`.

Voici comment utiliser l'instance `database` :

1. **Préparer la requête** avec `database.prepare()` et des marqueurs `?` pour se protéger des injections SQL.
2. **Exécuter la requête** avec :
   * `.run(...)` pour `insert`, `update`, `delete`. Cette méthode retourne un objet contenant le nombre de lignes modifiées (`changes`) et l'ID inséré (`lastInsertRowid`).
   * `.get(...)` pour récupérer **une seule ligne** (ex : `select ... limit 1`).
   * `.all(...)` pour récupérer **plusieurs lignes** (ex : `select`).

**Exemples :**

```typescript
import database from "../../../database";

// 1. Lire plusieurs lignes (synchronous)
const queryAll = database.prepare("select * from item where user_id = ?");
const items = queryAll.all(1); // Retourne un tableau d'objets

// 2. Lire une seule ligne (synchronous)
const queryOne = database.prepare("select * from user where id = ?");
const user = queryOne.get(42); // Retourne un objet ou undefined

// 3. Insérer une ligne (synchronous)
const insertQuery = database.prepare("insert into item (title, user_id) values (?, ?)");
const result = insertQuery.run("Nouveau titre", 42);
console.log("Nouvel ID:", result.lastInsertRowid);
```

### Guide SQL rapide pour la rédaction des repositories

Chaque repository dans StartER s'appuie sur des motifs SQL éprouvés. Voici un aide-mémoire des opérations courantes :

| Opération | Motif SQL | Méthode Node:SQLite |
| :--- | :--- | :--- |
| **Lire une collection** | `SELECT * FROM item WHERE user_id = ?` | `database.prepare(...).all(userId)` |
| **Lire un enregistrement** | `SELECT * FROM item WHERE id = ?` | `database.prepare(...).get(id)` |
| **Insérer un enregistrement** | `INSERT INTO item (title, user_id) VALUES (?, ?)` | `database.prepare(...).run(title, userId).lastInsertRowid` |
| **Mettre à jour** | `UPDATE item SET title = ? WHERE id = ?` | `database.prepare(...).run(title, id).changes > 0` |
| **Suppression douce (soft delete)** | `UPDATE item SET deleted_at = strftime('%Y-%m-%dT%H:%M:%SZ', 'now') WHERE id = ?` | `database.prepare(...).run(id).changes > 0` |
| **Restauration (undelete)** | `UPDATE item SET deleted_at = NULL WHERE id = ?` | `database.prepare(...).run(id).changes > 0` |
| **Suppression définitive** | `DELETE FROM item WHERE id = ?` | `database.prepare(...).run(id).changes > 0` |

> [!IMPORTANT]
> **Utilisez systématiquement les marqueurs de paramètres (`?`).**
>
> Ne concaténez ou n'interpolez jamais de variables directement dans vos chaînes SQL (ex. `` `SELECT * FROM item WHERE id = ${id}` ``). L'utilisation de marqueurs `?` garantit la liaison sécurisée des paramètres par SQLite et élimine tout risque d'injection SQL.

## Construire la base de données

### Schéma

Le schéma de la base de données est défini dans le fichier `src/database/schema.sql`. Pendant le prototypage, vous modifiez ce fichier librement pour définir vos tables.

> [!NOTE]
> Si vous déployez votre application en production, `schema.sql` devient gelé après le premier déploiement. Voir [[Migrations de base de données|migrations-de-base-de-données-fr-FR]] pour plus de détails.

Voici un exemple de schéma minimal fourni avec StartER :

```sql
create table user (
  id integer primary key not null,
  email varchar(255) not null unique,
  name varchar(255) not null,
  avatar_url text default null,
  created_at datetime default (strftime('%Y-%m-%dT%H:%M:%SZ')),
  deleted_at datetime default null
);

create table magic_link_token (
  id integer primary key not null,
  user_id integer not null,
  token_hash char(64) not null unique,
  expires_at datetime not null,
  consumed_at datetime default null,
  foreign key(user_id) references user(id) on delete cascade
);

create table item (
  id integer primary key not null,
  title varchar(255) not null,
  created_at datetime default (strftime('%Y-%m-%dT%H:%M:%SZ')),
  deleted_at datetime default null,
  user_id integer not null,
  foreign key(user_id) references user(id) on delete cascade
);
```

Ce schéma définit trois tables (`user`, `magic_link_token` et `item`) avec leurs relations. L'utilisation de `integer primary key` permet à SQLite de gérer l'auto-incrémentation.

### Seeder

Le contenu d'exemple de la base de données peut être défini dans le fichier `src/database/seeder.sql`.

Voici un exemple de "seeder" minimal fourni avec StartER :

```sql
insert into user(id, email, name)
values
  (1, 'jdoe@mail.com', 'J. Doe');

insert into item(id, title, user_id)
values
  (1, 'Stuff', 1),
  (2, 'Doodads', 1);
```

Ce seeder insère quelques enregistrements d'exemple dans les tables `user` et `item`.

### Réinitialisation (Reset)

Pour supprimer toutes les tables et rejouer tous les fichiers SQL (schéma + migrations + seeder) depuis le début, utilisez :

```bash
npm run database:reset
```

> [!CAUTION]
> **Attention :** cette commande est utile pendant le développement pour réinitialiser facilement votre base de données, mais **toutes les données précédentes** seront **perdues**.
> Elle demande confirmation avant l'exécution, sauf si l'argument `--no-interaction` ou `-n` est passé (utile pour les environnements CI/CD).

### Migration (Migrate)

Pour appliquer uniquement les migrations non encore appliquées sur une base de données existante (en préservant les données), utilisez :

```bash
npm run database:migrate
```

Cette commande est conçue pour les déploiements en production. Voir [[Migrations de base de données|migrations-de-base-de-données-fr-FR]] pour l'explication complète.

## Explorer la base de données

La base de données étant un simple fichier (`data/sqlite/database.sqlite`), vous pouvez facilement l'explorer sans avoir besoin de lancer un serveur ou un conteneur externe.

StartER inclut un REPL SQLite interactif qui vous permet de taper des requêtes SQL et de voir les résultats directement dans votre terminal :

```bash
npm run database:repl
```

Pour une interface graphique, nous recommandons :
- **Si vous utilisez VS Code** : l'extension [SQLite Viewer](https://marketplace.visualstudio.com/items?itemName=qwtel.sqlite-viewer) permet d'ouvrir et de consulter le fichier `.sqlite` directement dans votre éditeur.
- **Application de bureau** : le logiciel gratuit [DB Browser for SQLite](https://sqlitebrowser.org/) pour visualiser, éditer et exécuter des requêtes SQL sur votre fichier.

## Bonnes pratiques et cas d'usage

Nous vous recommandons d'inclure les champs suivants dans chaque table, lorsque cela est pertinent :

- `id` : identifiant unique (via `integer primary key`)
- `created_at` : date et heure de création
- `deleted_at` : date et heure de suppression (pour la [suppression douce](https://www.yieldstudio.fr/blog/hard-delete-vs-soft-delete-un-choix-essentiel))

Ces conventions permettent d'assurer la cohérence et la traçabilité des données dans toute l'application.

Utilisez des clés étrangères avec contraintes d'intégrité référentielle pour maintenir la cohérence des données :

```sql
foreign key(user_id) references user(id) on delete cascade
```

## Voir aussi

* [[Le pattern Repository|le-pattern-repository-fr-FR]]
* [[Many-to-many et transactions|many-to-many-et-transactions-fr-FR]]
* [[Migrations de base de données|migrations-de-base-de-données-fr-FR]]
* [[Gestion des dates|gestion-des-dates-fr-FR]]
* [[Scripts CLI|scripts-cli-fr-FR]]
