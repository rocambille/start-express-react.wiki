**Résumé** : StartER repose sur une base de données [SQLite](https://www.sqlite.org/index.html) native pour assurer le stockage persistant des données de l'application. Cette page détaille sa configuration, son utilisation et les bonnes pratiques pour l'étendre selon vos besoins.

**Ce que vous apprendrez :**
- Créer et modifier des tables avec `schema.sql`
- Écrire des données de seed pour le développement et les tests
- Réinitialiser et reconstruire la base de données avec les commandes CLI

## Pourquoi SQLite ?

Le choix de SQLite pour StartER repose sur plusieurs critères qui simplifie le développement :

* une approche "Zéro-Config" : depuis Node.js 22.5.0, SQLite est intégré directement via le module `node:sqlite` et il n'y a plus besoin d'installer un serveur de base de données externe ou de dépendances lourdes.
* la base de données entière réside dans un simple fichier local.
* l'utilisation d'une instance en mémoire (`:memory:`) pour les tests d'API garantit l'isolation des tests et une exécution rapide.

> [!NOTE]
> Jusqu'à Node.js v25.7.0, le module `node:sqlite` est marqué comme expérimental. Un avertissement (Warning) s'affiche dans le terminal au démarrage du serveur : il est attendu et n'empêche pas le bon fonctionnement du framework.

## Implémentation dans StartER

### L'approche "Zéro-Config"

Contrairement aux bases de données traditionnelles (comme MySQL ou PostgreSQL), SQLite ne nécessite aucune configuration réseau. Vous ne trouverez donc ni nom d'utilisateur, ni mot de passe, ni adresse de serveur dans le fichier `.env`.

### L'instance de base de données

Le fichier `src/database/index.ts` configure et expose l'accès à la base de données :

```typescript
import path from "node:path";
import { DatabaseSync } from "node:sqlite";

const dbPath = path.join(import.meta.dirname, "../../data/sqlite/database.sqlite");

// Ouvre le fichier de base de données SQLite en mode synchrone
const database = new DatabaseSync(dbPath);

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
  created_at datetime default (strftime('%Y-%m-%dT%H:%M:%SZ')),
  deleted_at datetime default null
);

create table magic_link_token (
  user_id integer primary key not null,
  token_hash char(64) not null,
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
  (1, "jdoe@mail.com", "J. Doe");

insert into item(id, title, user_id)
values
  (1, "Stuff", 1),
  (2, "Doodads", 1);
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
