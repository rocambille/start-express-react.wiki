La structure par défaut d'une application StartER est un point de départ. Vous êtes libre d'organiser votre application comme bon vous semble. StartER n'impose aucune contrainte quant à l'emplacement d'un élément, tant que vous adaptez le code à votre organisation : vous avez la main !

```text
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

Vous pouvez utiliser le script `make:clone` fourni avec StartER pour dupliquer cette structure et créer de nouveaux modules ou composants. Ce script n'impose aucun modèle "opinionated" : il vous sert à répliquer vos propres structures et bonnes pratiques.

## Le répertoire racine

### Les fichiers `.env`

StartER utilise un fichier `.env` pour séparer les variables d'environnement du code. Lors d'une nouvelle installation de StartER, le répertoire racine de votre application contiendra un fichier `.env.sample` qui définit les variables d'environnement courantes. Ce fichier sert de modèle commun pour partager les variables nécessaires sans exposer d'informations sensibles. Après l'installation de StartER, copiez ce fichier `.env.sample` sous le nom `.env`.

```bash
cp .env.sample .env
```

> [!NOTE]
> Pour le guide complet de configuration initiale du `.env`, consultez la page [[Installation]].

Voici les variables obligatoires que vous devez renseigner avec vos propres valeurs :

| Variable            | Description                                                            |
|---------------------|------------------------------------------------------------------------|
| APP_SECRET          | Clé secrète utilisée pour générer la signature pour l'authentification |
| MYSQL_ROOT_PASSWORD | Mot de passe du compte superutilisateur root MySQL                     |
| MYSQL_DATABASE      | Nom de la base de données de votre application                         |

StartER permet une variable supplémentaire `APP_PORT` pour spécifier le port du serveur (5173 par défaut).

L'image Docker MySQL permet des variables supplémentaires comme `MYSQL_USER`, `MYSQL_PASSWORD`
ou `MYSQL_RANDOM_ROOT_PASSWORD`. Référez-vous à la [documentation de l'image mysql](https://hub.docker.com/_/mysql) pour plus de détails.

Également dans votre fichier `.env`, vous pouvez ajouter :

* des variables supplémentaires pour des outils tiers que vous avez installés,
* vos propres variables.

---

**À retenir**

* Vous pouvez inclure des variables supplémentaires dans le fichier `.env.sample` de votre application StartER. En ajoutant des entrées dans le fichier `.env.sample`, les autres développeurs de votre équipe peuvent clairement identifier les variables d'environnement nécessaires à l'exécution de votre application StartER.

* Votre fichier `.env` ne doit jamais être ajouté dans un commit avec Git, car chaque poste (machine locale ou serveur) exécutant votre application StartER pourrait avoir besoin d'une configuration d'environnement différente. De plus, cela constituerait un risque de sécurité si des intrus accédaient à votre dépôt, car vos identifiants sensibles seraient exposés.

---

Pour démarrer votre application, StartER utilise [`tsx`](https://tsx.is) (qui utilise la commande `node` sous le capot) avec l'option `--env-file` pour charger votre fichier `.env`. Vos variables sont alors disponibles sur `process.env`.

```typescript
// Get variables from .env file for database connection
const { MYSQL_ROOT_PASSWORD, MYSQL_DATABASE } = process.env;
```

Vous pouvez éditer les options de la commande `tsx` dans les scripts du fichier `package.json` à la racine du projet.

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

Par exemple, vous pouvez passer plusieurs arguments `--env-file` pour construire une configuration plus complexe avec des fichiers `.env` multiples (`.env.local`, `.env.prod`...). Référez-vous à la [documentation de `--env-file`](https://nodejs.org/api/cli.html#--env-fileconfig) pour plus de détails.

### Les fichiers Docker

D'après la [documentation officielle](https://docs.docker.com/get-started/docker-overview/) :

> Docker permet de packager et d'exécuter une application dans un environnement isolé appelé conteneur.  
[...] Un conteneur est une instance exécutable d'une image.  
[...] Docker peut créer des images automatiquement en lisant les instructions d'un fichier `Dockerfile`.

Un fichier `Dockerfile` définit le contenu et le comportement au démarrage d'un conteneur unique. L'image d'une application StartER est basée sur une image [d'Alpine Linux](https://www.alpinelinux.org/about/) avec la dernière version LTS de Node.js pré-installée.

```docker
ARG NODE_VERSION=22.14.0

FROM node:${NODE_VERSION}-alpine
```

Le fichier `Dockerfile` copie les sources de votre application StartER dans cette image, installe les dépendances et lance la commande `npm run dev`.

```docker
COPY . .

# Run the application.
CMD ["npm", "run", "dev"]
```

Le fichier `.dockerignore` exclut les fichiers non nécessaires à la construction de l'image (tels que `README`, `LICENSE`...).

---

En complément, un fichier `compose.yaml` permet de définir une application multi-conteneurs. Dans un réseau isolé, le fichier `compose.yaml` de StartER définit :

* un conteneur `server` pour votre application StartER,
* un conteneur `database` pour fournir un serveur MySQL à votre application,
* un conteneur `adminer` pour fournir une interface graphique de gestion de base de données avec [Adminer](https://www.adminer.org/).

Pour créer et démarrer les conteneurs en mode développement, lancez la commande :

```bash
docker compose up --build
```

Des options supplémentaires sont disponibles dans la [documentation de `docker compose up`](https://docs.docker.com/reference/cli/docker/compose/up/).

Le fichier `compose.prod.yaml` spécialise les conteneurs pour la production :

* La variable d'environnement `NODE_ENV` est définie avec la valeur `production`.
* Le conteneur `server` est lancé avec la commande `npm run build && npm run start` plutôt que `npm run dev`.
* Le conteneur `adminer` n'est pas fourni.

Pour créer et démarrer les conteneurs en mode production, lancez la commande :

```bash
docker compose -f compose.prod.yaml up --build
```

### Le fichier `index.html`

Le fichier `index.html` fait référence à `entry-client` et inclut un marqueur `<!--ssr-outlet-->` où le balisage rendu par le serveur est injecté (voir les explications sur [[le serveur unique|un serveur unique]] de StartER pour les détails avancés).

Également, le fichier `index.html` est le point d'ancrage pour [Pico CSS](https://picocss.com/) en liant la bibliothèque et en ajustant quelques variables de base.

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

Référez-vous à la [documentation de Pico CSS](https://picocss.com/docs/css-variables) pour la liste des variables disponibles.

### Le fichier `server.ts`

Le fichier `server.ts` est le point d'entrée du framework. Son code fait la liaison entre un serveur Express et un serveur Vite pour créer [[un serveur unique]].

## Le répertoire `src`

La majeure partie de votre application StartER est hébergée dans le répertoire `src`. Par défaut, le répertoire `src` contient les répertoires :

* `database`,
* `express`,
* `react`,
* `types`.

Les répertoires `express` et `react` sont expliqués plus en détail dans leurs pages respectives, mais considérez-les comme le cœur de votre application StartER. Le répertoire `express` contient toutes vos routes backend, tandis que le répertoire `react` contient toutes vos routes frontend.

Le répertoire `database` contient votre schéma de base de données ainsi que la déclaration d'un client pour se connecter au service "database" dans le réseau Docker de votre application StartER.

Le répertoire `types` contient les définitions de types TypeScript partagées par l'ensemble de votre application StartER.

Ces répertoires constituent la base de votre application StartER. Pour en comprendre les rôles et interactions, consultez les pages suivantes :

* [[Database]]
* [[Express]]
* [[React]]
* [[Types]]

## Scripts CLI

StartER fournit plusieurs scripts de productivité dans le dossier `bin/`, exécutables via les commandes `npm run` définies dans `package.json` :

| Commande             | Description                                                 |
|----------------------|-------------------------------------------------------------|
| `npm run make:clone` | Duplique un module existant avec renommage automatique      |
| `npm run make:purge` | Supprime les modules d'exemple (item, auth, user)           |
| `npm run database:sync` | Réinitialise la base de données depuis le schéma SQL     |
| `npm run biome:check` | Vérifie le style et la qualité du code avec Biome          |
| `npm run biome:fix`  | Corrige automatiquement les problèmes détectés par Biome    |
| `npm run types:check` | Vérifie le typage TypeScript sans compiler (`tsc --noEmit`)|

### `make:clone`

Duplique un fichier ou un dossier en remplaçant automatiquement toutes les occurrences d'un nom par un autre (noms de fichiers, imports, références dans le code) :

```bash
npm run make:clone -- <source> <destination> <AncienNom> <NouveauNom>
```

Par exemple, pour créer un module `post` à partir du module `item` :

```bash
npm run make:clone -- src/express/modules/item src/express/modules/post Item Post
```

> [!TIP]
> Pensez à enregistrer les nouvelles routes du module cloné dans `src/express/routes.ts` avec `importAndUse`.

### `make:purge`

Supprime les modules d'exemple fournis par StartER pour démarrer un projet vierge :

```bash
npm run make:purge
```

Par défaut, les modules `item`, `auth` et `user` sont tous supprimés. Pour conserver l'authentification :

```bash
npm run make:purge -- --keep-auth
```

> [!WARNING]
> Cette opération est **irréversible**. Le script supprime les fichiers, les routes, les imports, les types et les données de test associés aux modules ciblés.

### `database:sync`

Réinitialise la base de données en exécutant le fichier `schema.sql`. **La base existante est supprimée et recréée** :

```bash
npm run database:sync
```

Pour également insérer les données de test depuis `seeder.sql` :

```bash
npm run database:sync -- --use-seeder
```

### Qualité du code

```bash
npm run biome:check    # Vérifie le format et la qualité du code
npm run biome:fix      # Corrige automatiquement les problèmes
npm run types:check    # Vérifie le typage TypeScript
```