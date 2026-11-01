**Résumé** : La structure par défaut d'une application StartER est un point de départ. Vous êtes libre d'organiser votre application comme bon vous semble. StartER n'impose aucune contrainte quant à l'emplacement d'un élément, tant que vous adaptez le code à votre organisation : vous avez la main !

**Ce que vous apprendrez :**
- Identifier le rôle de chaque répertoire dans un projet StartER
- Localiser les fichiers de configuration et les variables d'environnement
- Comprendre la configuration Docker pour le développement et la production

## L'organisation des fichiers

StartER propose une structure de départ robuste, mais non stricte. L'objectif est d'avoir une organisation claire pour vos fichiers frontend et backend, ainsi que la configuration.

## Vue détaillée de StartER
```text
.
├── .agents
│   └── skills
├── .env
├── .env.sample
├── AGENTS.md
├── compose.yaml
├── compose.prod.yaml
├── Dockerfile
├── index.html
├── server.ts
├── vite.config.ts
├── data
│   ├── mailpit
│   ├── sqlite
│   │   └── database.sqlite
│   └── uploads
├── scripts
│   └── ...
├── src
│   ├── env
│   │   ├── client.ts
│   │   └── server.ts
│   ├── entry-client.tsx
│   ├── entry-server.tsx
│   ├── database
│   │   ├── schema.sql
│   │   ├── migrations
│   │   │   └── ...
│   │   └── seeder.sql
│   ├── express
│   │   ├── routes.ts
│   │   ├── helpers
│   │   │   └── ...
│   │   └── modules
│   │       └── ...
│   ├── react
│   │   ├── routes.tsx
│   │   ├── helpers
│   │   │   └── ...
│   │   └── components
│   │       └── ...
│   └── types
│       └── index.d.ts
└── tests
    ├── contracts
    │   └── ...
    ├── fixtures
    │   ├── index.ts
    │   └── ...
    ├── express
    │   └── ...
    ├── react
    │   └── ...
    └── ...
```

Vous pouvez utiliser le script `make:clone` fourni avec StartER pour dupliquer des morceaux de cette structure et créer de nouveaux modules ou composants. Ce script n'impose aucun modèle "opinionated" : il vous sert à répliquer vos propres structures et bonnes pratiques.

### Le répertoire racine

#### Les fichiers `.env`

StartER utilise un fichier `.env` pour séparer les variables d'environnement du code. Lors d'une nouvelle installation de StartER, le répertoire racine de votre application contiendra un fichier `.env.sample` qui définit les variables d'environnement courantes. Ce fichier sert de modèle pour partager les clés de configuration nécessaires sans exposer d'informations sensibles. Après l'installation de StartER, copiez ce fichier `.env.sample` sous le nom `.env` :

```bash
cp .env.sample .env
```

En développement, une version minimale de votre fichier `.env` ressemble à ceci :

```ini
APP_BASE_URL=http://localhost:5173
APP_SECRET=18a7a18ac0db9b781836f82c080e1c82314b9b56b51f9a914c39cc41113280e8
```

> [!NOTE]
> Grâce à son architecture Zéro-Config avec [SQLite](https://www.sqlite.org/index.html), StartER ne requiert aucune variable de configuration complexe pour la base de données.

> [!TIP]
> Pour générer un `APP_SECRET` robuste, vous pouvez utiliser la commande suivante dans votre terminal :
> ```bash
> openssl rand -hex 32
> ```
> Ensuite, copiez le secret généré dans la variable `APP_SECRET` de votre fichier `.env`.

Pour démarrer votre application, StartER utilise [`tsx`](https://tsx.is) (qui encapsule Node.js) avec l'option `--env-file` pour charger votre fichier `.env` dans `process.env`.

```json
{
  "scripts": {
    "dev": "tsx watch --include .env --env-file=.env server",
    "start": "tsx --env-file-if-exists=.env server"
  }
}
```

**Validation centralisée avec Zod (`src/env/`)**

StartER centralise la validation des variables d'environnement dans [`src/env/`](https://github.com/rocambille/start-express-react/tree/main/src/env).

Il sépare strictement la validation des variables **client** (`clientEnvSchema` analysant `import.meta.env` dans `src/env/client.ts`) et **serveur** (`serverEnvSchema` analysant `process.env` dans `src/env/server.ts`) grâce à Zod :

```typescript
// src/env/client.ts
export const clientEnvSchema = z.object({
  VITE_TIMEZONE: z.string().refine(isValidTimezone, {
    message: "Chaîne de fuseau horaire IANA invalide",
  }).default("Europe/Paris"),
  NODE_ENV: z.enum(["development", "production", "test"]).optional().default("development"),
});

export const clientEnv = clientEnvSchema.parse(import.meta.env ?? {});

// src/env/server.ts
export const serverEnvSchema = clientEnvSchema
  .extend({
    APP_PORT: z.coerce.number().int().min(1).max(65535).default(5173),
    APP_BASE_URL: z.url().default("http://localhost:5173"),
    APP_SECRET: z.string().min(1, "APP_SECRET est requis"),
    SMTP_URL: z.url().optional(),
  })
  .superRefine((data, ctx) => {
    if (data.NODE_ENV === "production" && data.SMTP_URL == null) {
      ctx.addIssue({
        code: "custom",
        path: ["SMTP_URL"],
        message: "SMTP_URL doit être défini en environnement de production",
      });
    }
  });

export const serverEnv = serverEnvSchema.parse(process.env);
```

**Référence des variables d'environnement**

| Variable | Portée | Valeur par défaut | Requise en prod | Description |
| :--- | :--- | :--- | :--- | :--- |
| `APP_SECRET` | Serveur (`process.env`) | _Aucune_ | **Oui** | Clé cryptographique secrète utilisée pour signer les cookies JWT. Générez-la avec `openssl rand -hex 32`. |
| `APP_BASE_URL` | Serveur (`process.env`) | `http://localhost:5173` | **Oui** | URL publique de base de l'application. Utilisée pour générer les liens absolus dans les e-mails d'authentification. |
| `APP_PORT` | Serveur (`process.env`) | `5173` | Optionnelle | Port sur lequel le serveur Express écoute les requêtes HTTP entrantes. |
| `VITE_TIMEZONE` | Client & Serveur (`import.meta.env`) | `Europe/Paris` | Optionnelle | Nom de fuseau horaire IANA valide (ex : `America/New_York`, `UTC`) garantissant un formatage de date identique côté client et serveur. |
| `SMTP_URL` | Serveur (`process.env`) | _Aucune_ | **Oui** | URL de connexion SMTP pour l'envoi d'e-mails (ex : `smtp://mailpit:1025`). En développement, si omise, les liens magiques sont affichés dans le terminal. |
| `DKIM_PRIVATE_KEY` | Serveur (`process.env`) | _Aucune_ | Optionnelle | Chemin vers le fichier de clé privée (ex : `/etc/ssl/dkim/private.key`) ou chaîne PEM directe pour la signature des e-mails. |
| `DKIM_DOMAIN` | Serveur (`process.env`) | _Auto depuis SMTP_URL_ | Optionnelle | Domaine utilisé pour la signature DKIM. Dérivé automatiquement de l'hôte `SMTP_URL` (sans préfixe `mail.`/`smtp.`) si omis. |
| `DKIM_SELECTOR` | Serveur (`process.env`) | `mail` | Optionnelle | Sélecteur DKIM correspondant à l'enregistrement DNS `TXT` (`<selector>._domainkey.<domaine>`). |
| `NODE_ENV` | Client & Serveur | `development` | Optionnelle | Mode d'exécution de l'environnement (`development`, `production`, `test`). Contrôle les validations strictes et les optimisations. |
| `MP_UI_PORT` | Infrastructure (`compose.yaml`) | `8025` | _Dev uniquement_ | Port hôte pour accéder à l'interface web de Mailpit. |
| `MP_SMTP_PORT` | Infrastructure (`compose.yaml`) | `1025` | _Dev uniquement_ | Port hôte exposé par le serveur SMTP local de Mailpit. |

#### Les fichiers Docker

D'après la [documentation officielle](https://docs.docker.com/get-started/docker-overview/) :

> Docker permet de packager et d'exécuter une application dans un environnement isolé appelé conteneur.  
[...] Un conteneur est une instance exécutable d'une image.  
[...] Docker peut créer des images automatiquement en lisant les instructions d'un fichier `Dockerfile`.

Un fichier `Dockerfile` définit le contenu et le comportement au démarrage d'un conteneur unique. L'image d'une application StartER est basée sur une image [d'Alpine Linux](https://www.alpinelinux.org/about/) avec la dernière version LTS de Node.js pré-installée.

```docker
ARG NODE_VERSION=24

FROM node:${NODE_VERSION}-alpine
```

Le fichier `Dockerfile` copie les sources de votre application StartER dans cette image, installe les dépendances et lance la commande `npm run dev`, avec l'utilisateur non privilégié `node` plutôt que root.

```docker
USER node

COPY --chown=node:node . .

# Run the application.
CMD ["npm", "run", "dev"]
```

Le fichier `.dockerignore` exclut les fichiers non nécessaires à la construction de l'image (tels que `README`, `LICENSE`...), ainsi que les secrets (`.env`) et les données (`data/`) : la configuration vient de l'environnement du conteneur, les données d'un volume.

---

**Docker est optionnel mais recommandé**. En complément du `Dockerfile`, un fichier `compose.yaml` permet de définir une application multi-conteneurs. Dans un réseau isolé, le fichier `compose.yaml` de StartER définit :

* un conteneur `server` pour votre application StartER,
* un conteneur `mailpit` pour capturer localement les emails envoyés par l'application (sans configuration complexe).

Pour créer et démarrer les conteneurs en mode développement, lancez la commande :

```bash
docker compose up --build
```

Des options supplémentaires sont disponibles dans la [documentation de `docker compose up`](https://docs.docker.com/reference/cli/docker/compose/up/).

Le fichier `compose.prod.yaml` est une configuration autonome pour la production, avec un seul conteneur `server` :

* La variable d'environnement `NODE_ENV` est définie avec la valeur `production`.
* La configuration vient de `.env`, et le dossier `./data` est monté comme volume.
* Le conteneur `server` est lancé avec la commande `npm run build && npm run database:migrate -- -n && npm start` plutôt que `npm run dev`.

Pour créer et démarrer les conteneurs en mode production, lancez la commande :

```bash
docker compose -f compose.prod.yaml up -d --build
```

#### Le fichier `index.html`

Le fichier `index.html` fait référence à `entry-client` et inclut un marqueur `<!--ssr-outlet-->` où le balisage rendu par le serveur est injecté (voir les explications sur [[un serveur unique|un-serveur-unique-fr-FR]] de StartER pour les détails [attention : la page est d'un niveau technique plus élevé que le reste du wiki]).

Également, le fichier `index.html` est le point d'ancrage pour [Pico CSS](https://picocss.com/) en liant la bibliothèque et en ajustant quelques variables de base.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Start Express React</title>
    <link
      rel="shortcut icon"
      href="/src/react/assets/images/favicon.webp"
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

Vous pouvez aussi voir la page [[Mise en forme et CSS|mise-en-forme-et-css-fr-fr]] pour plus de détails sur les manières de gérer le style dans votre application.

#### Le fichier `server.ts`

Le fichier `server.ts` est le point d'entrée du framework. Son code fait la liaison entre un serveur Express et un serveur Vite pour créer [[un serveur unique|un-serveur-unique-fr-FR]].

### Le répertoire `src`

La majeure partie de votre application StartER est hébergée dans le répertoire `src`. Par défaut, le répertoire `src` contient les répertoires :

* `database`,
* `env`,
* `express`,
* `react`,
* `types`.

Les répertoires `express` et `react` sont le cœur de votre application StartER. Ils sont organisés de manière similaire :
* un dossier **`helpers`** contient les outils d'infrastructure (cache, mutations, validation, convertisseurs).
* un dossier **`modules`** (Express) ou **`components`** (React) contient votre logique métier et votre UI.
* un fichier **`routes`** centralise l'enregistrement de tous les endpoints ou pages de l'application.

Le répertoire `database` contient votre schéma de base de données (`schema.sql`), les scripts de migration éventuels dans le sous-dossier `migrations/`, le seeder éventuel (`seeder.sql`) et la déclaration de la base de données [SQLite](https://www.sqlite.org/index.html). Le fichier de base de données local `database.sqlite` généré à la volée sera hébergé à la racine du projet dans le sous-répertoire `data/sqlite/`.

Le répertoire `types` contient les définitions de types [TypeScript](https://www.typescriptlang.org/) partagées par l'ensemble de votre application StartER.

Ces répertoires constituent la base de votre application StartER.

### Le dossier `tests`

Les tests automatisés dans StartER s'appuient sur [Vitest](https://vitest.dev/) et sont organisés sous `tests/`, principalement en quatre espaces dédiés :

* **`contracts/`** : définitions déclaratives des contrats spécifiant la méthode HTTP, le chemin, les attentes de la requête et les schémas de réponse de chaque endpoint API.
* **`fixtures/`** : données de test immuables et figées (`Object.freeze()`) et seeders de base de données, coordonnés via un registre central (`tests/fixtures/index.ts`).
* **`express/`** : tests d'intégration backend, comprenant le lanceur de contrats (`contracts.test.ts`) qui valide les routes Express par rapport aux définitions de contrats sur une base SQLite en mémoire.
* **`react/`** : tests de composants et de pages avec Testing Library, alimentés par les utilitaires de contrats (`renderWithStub`, `requestValue`, `expectContractCall`).

D'autres dossiers couvrent des sujets précis : `database/`, `docker/`, `env/`, `install/`, `scripts/` et `vite/`.

Consultez [[Contrats et vérification|contrats-et-vérification-fr-FR]] pour le guide complet de l'architecture de test de StartER.

## Bonnes pratiques et cas d'usage

* Ajoutez les variables non sensibles dans `.env.sample` afin d'indiquer aux autres développeurs la configuration attendue.
* Ne commitez jamais vos fichiers `.env` sur Git : chaque environnement nécessite ses propres paramètres et publier des secrets présente un risque de sécurité.
* Le dossier `data/` hébergeant la base SQLite et les e-mails locaux est exclu via `.gitignore` pour éviter d'écraser les données locales des collègues.

## Voir aussi

* [[Premiers exercices|premiers-exercices-fr-FR]]
* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
