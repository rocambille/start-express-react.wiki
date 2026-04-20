**Résumé** : StartER repose sur une base de données MySQL pour assurer le stockage persistant des données de l'application. Cette page détaille sa configuration, son utilisation et les bonnes pratiques pour l'étendre selon vos besoins.

## L'intégration de MySQL

Dans StartER, la connexion à la base de données est gérée via un pool de connexions asynchrones. L'application vérifie sa disponibilité au démarrage pour prévenir les erreurs de configuration au plus tôt.

## Implémentation dans StartER

### Variables d'environnement

StartER utilise des variables d'environnement pour la configuration de la base de données. Ces paramètres sont définis dans le fichier `.env` à la racine du projet.

```env
# Database Configuration
MYSQL_ROOT_PASSWORD=YOUR_MYSQL_ROOT_PASSWORD
MYSQL_DATABASE=YOUR_MYSQL_DATABASE_NAME
```

Ces variables sont utilisées par Docker pour configurer le conteneur MySQL et par l'application pour établir la connexion.

### Client de base de données

Le fichier `src/database/client.ts` configure la connexion à la base de données :

```typescript
// Get variables from .env file for database connection
const { MYSQL_ROOT_PASSWORD, MYSQL_DATABASE } = process.env;

// Create a connection pool to the database
import mysql from "mysql2/promise";

/* ************************************************************************ */

const client = mysql.createPool(
  `mysql://root:${MYSQL_ROOT_PASSWORD}@database:3306/${MYSQL_DATABASE}`,
);

/* ************************************************************************ */

// Ready to export
export default client;

// Types export
import type { Pool, ResultSetHeader, RowDataPacket } from "mysql2/promise";

type DatabaseClient = Pool;
type Result = ResultSetHeader;
type Rows = RowDataPacket[];

export type { DatabaseClient, Result, Rows };
```

Le client repose sur le [package `mysql2`](https://sidorares.github.io/node-mysql2/docs), dont l'API basée sur les promesses s'intègre naturellement avec `async`/`await`.

StartER vérifie au démarrage la connexion à la base de données via le fichier `src/database/checkConnection.ts` :

```typescript
import client from "./client";

// Try to get a connection to the database
client
  .getConnection()
  .then((connection) => {
    console.info(`Using database ${process.env.MYSQL_DATABASE}`);
    connection.release();
  })
  .catch((error: Error) => {
    console.warn(
      "Warning:",
      "Failed to establish a database connection.",
      "Please check your database credentials in the .env file if you need a database access.",
    );
    console.warn(error.message);
  });
```

Cette vérification, importée dans `server.ts`, permet de détecter dès le démarrage toute erreur de configuration.

```typescript
import fs from "node:fs";
import express, { type ErrorRequestHandler, type Express } from "express";
import { rateLimit } from "express-rate-limit";
import { createServer as createViteServer } from "vite";

/* ************************************************************************ */

import "./src/database/checkConnection";

/* ************************************************************************ */

const port = +(process.env.APP_PORT ?? 5173);

createServer().then((server) => {
  server.listen(port, () => {
    console.info(`Listening on http://localhost:${port}`);
  });
});

// ...
```

### Construire la base de données

#### Schéma

Le schéma de la base de données est défini dans le fichier `src/database/schema.sql`.

Voici un exemple de schéma minimal fourni avec StartER :

```sql
create table user (
  id int unsigned primary key auto_increment not null,
  email varchar(255) not null unique,
  name varchar(255) not null,
  created_at datetime default current_timestamp,
  updated_at datetime default current_timestamp on update current_timestamp,
  deleted_at datetime default null
);

create table magic_link_token (
  id int unsigned primary key auto_increment not null,
  user_id int unsigned not null,
  token_hash char(64) not null,
  expires_at datetime not null,
  consumed_at datetime default null,
  foreign key(user_id) references user(id) on delete cascade
);

create table item (
  id int unsigned primary key auto_increment not null,
  title varchar(255) not null,
  created_at datetime default current_timestamp,
  updated_at datetime default current_timestamp on update current_timestamp,
  deleted_at datetime default null,
  user_id int unsigned not null,
  foreign key(user_id) references user(id) on delete cascade
);
```

Ce schéma définit trois tables (`user`, `magic_link_token` et `item`) avec leurs relations.

le fichier est exécuté automatiquement lors du premier démarrage du conteneur MySQL. Passé le premier démarrage, vous pouvez recharger le schéma avec la commande suivante :

```bash
docker compose run --build --rm server npm run database:sync
```

Cette commande est utile pendant le développement pour réinitialiser facilement votre base à un état propre. Elle demande par défaut une confirmation à l'utilisateur, qui peut être ignorée en ajoutant l'argument `--no-interaction` ou `-n` (utile pour les environnements de CI/CD).

**Attention :** le script `database:sync` supprime la base de données existante pour en créer une nouvelle.

Une autre solution est d'importer le schéma depuis l'interface du service Adminer fourni dans StartER.

#### Seeder

Le contenu de la base de données peut être défini dans le fichier `src/database/seeder.sql`.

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

Vous pouvez utiliser le seeder lors de la synchronisation avec le schéma en ajoutant l'option `--use-seeder` à la commande :

```bash
docker compose run --build --rm server npm run database:sync -- --use-seeder
```

**Attention :** le script `database:sync` supprime la base de données existante pour en créer une nouvelle.

Comme pour le schéma, une autre solution est d'importer le seeder depuis l'interface du service Adminer fourni dans StartER.

### Adminer

StartER inclut [Adminer](https://www.adminer.org/), une interface web légère pour gérer votre base de données. Pour y accéder :

1. Assurez-vous que votre application est en cours d'exécution (`docker compose up`)
2. Ouvrez votre navigateur à l'adresse `http://localhost:8080`
3. Connectez-vous avec les identifiants suivants :
   - Système : MySQL
   - Serveur : database
   - Utilisateur : root
   - Mot de passe : (valeur de `MYSQL_ROOT_PASSWORD` dans votre fichier `.env`)
   - Base de données : (valeur de `MYSQL_DATABASE` dans votre fichier `.env`)

Pour importer le schéma ou le seeder, cliquez sur "Importer", ou utilisez ce [lien direct](http://localhost:8080/?server=database&username=root&db=starter&import=), et importez le fichier (`src/database/schema.sql` ou `src/database/seeder.sql`).

## Bonnes pratiques et cas d'usage

Nous vous recommandons d'inclure les champs suivants dans chaque table, lorsque cela est pertinent :

- `id` : Identifiant unique et auto-incrémenté
- `created_at` : Date et heure de création
- `updated_at` : Date et heure de la dernière mise à jour
- `deleted_at` : Date et heure de suppression (pour la [suppression douce](https://www.yieldstudio.fr/blog/hard-delete-vs-soft-delete-un-choix-essentiel))

Ces conventions assurent la cohérence et la traçabilité de vos données dans toute l'application.

Utilisez des clés étrangères avec contraintes d'intégrité référentielle pour maintenir la cohérence des données :

```sql
foreign key(user_id) references user(id) on delete cascade
```

## Voir aussi

* [[Créer sa première ressource]]
* [[Le pattern Repository]]
