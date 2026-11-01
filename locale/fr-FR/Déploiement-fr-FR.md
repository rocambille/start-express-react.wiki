**Résumé** : Cette section présente les différentes manières de déployer une application StartER, en environnement de développement ou de production.

**Ce que vous apprendrez :**
- Déployer une application StartER avec Docker
- Configurer un reverse proxy avec Caddy pour le HTTPS
- Évaluer quand SQLite suffit et quand envisager des alternatives

## L'architecture isomorphe

StartER repose sur une architecture isomorphe (frontend et backend intégrés), ce qui simplifie la configuration : une seule commande permet de construire et de lancer l'ensemble du projet.

## Implémentation dans StartER

### Environnement local

#### Mode développement

En mode développement, le serveur est lancé avec Vite configuré en *middleware mode*.
Cela permet de bénéficier du rechargement à chaud, d'un rendu serveur (SSR) dynamique, et d'une compilation à la volée.

Commencez par initialiser votre base de données locale si ce n'est pas déjà fait :

```bash
npm run database:reset
```

Ensuite, lancez le serveur :

```bash
npm run dev
```

Le serveur Express est alors accessible sur l'adresse : `http://localhost:5173`. Ce mode utilise les sources brutes (TypeScript, JSX...) sans passer par un processus de build.

> [!NOTE]
> Pour les déploiements en production, ne lancez pas `database:reset` car cette commande supprime toutes les tables et données existantes. Utilisez plutôt `npm run database:migrate` pour faire évoluer votre schéma en toute sécurité. Voir [[Migrations de base de données|migrations-de-base-de-données-fr-FR]] pour plus de détails.

#### Mode production locale

Pour simuler un environnement de production sans Docker, lancez la séquence de build, puis démarrez le serveur en mode production :

```bash
npm run build
NODE_ENV=production SMTP_URL=smtp://localhost:1025 npm start
```

Sans `NODE_ENV=production`, `npm start` tourne en mode développement (Vite, pas de CSP). En mode production, le serveur refuse de démarrer sans `SMTP_URL`.

La commande `npm run build` exécute successivement :

* `vite build --outDir dist/client` pour compiler la partie cliente (frontend)
* `vite build --outDir dist/server --ssr src/entry-server` pour compiler la partie serveur (SSR)

Quand `NODE_ENV=production` dans les variables d'environnement, le serveur Express (`server.ts`) détecte automatiquement le mode `production` et :

* active la compression des réponses HTTP
* sert les fichiers statiques précompilés depuis `dist/client`
* utilise le rendu serveur depuis `dist/server/entry-server`
* active la Content-Security-Policy et la limitation de débit

### Utiliser avec Docker Compose

StartER adopte une approche **"Zéro-Config"**. Docker n'est pas nécessaire pour faire fonctionner la base de données (SQLite), mais reste fourni pour des outils optionnels comme **Mailpit**.

#### Environnement de développement

En développement, `compose.yaml` définit deux services :

* `server` : votre application en mode développement, avec le dossier du projet monté pour le rechargement à chaud.
* `mailpit` : un serveur SMTP fictif pour intercepter et visualiser les emails envoyés par l'application.

Pour démarrer les deux :

```bash
docker compose up --build
```

Pour démarrer Mailpit seul, en lançant `npm run dev` sur votre machine (avec `SMTP_URL=smtp://localhost:1025`) :

```bash
docker compose up mailpit
```

L'interface de Mailpit sera accessible sur `http://localhost:8025`.

#### Environnement de production

Pour un déploiement conteneurisé en production, StartER fournit un fichier `compose.prod.yaml`. À chaque démarrage, le conteneur `server` construit le projet, applique les migrations en attente (une base vide reçoit `schema.sql`), puis sert l'application.

La configuration vient de votre fichier `.env`, jamais de l'image. Avant le premier démarrage, créez le dossier `data/`, appartenant à l'uid 1000 (l'utilisateur non privilégié `node` de l'image) :

```bash
mkdir -p data
```

Pour déployer en production :

```bash
docker compose -f compose.prod.yaml up -d --build
```

Le build client et serveur sera généré dans `dist/`, et le serveur Express servira directement les fichiers optimisés.

Placez un reverse proxy avec TLS devant le conteneur, car les cookies `__Host-` exigent HTTPS (voir l'exemple Caddy plus bas).

#### Base de données et persistance

Puisque StartER utilise SQLite, la base de données est un simple fichier situé dans `data/sqlite/database.sqlite`.

Pour conserver vos données lors d'un déploiement avec Docker, vous devez utiliser un **volume** qui pointe vers le répertoire des données :

```yaml
# Exemple simplifié de compose.prod.yaml
services:
  server:
    # ... configuration du serveur ...
    volumes:
      - ./data:/home/app/data
```

Ainsi, même si vous recréez le conteneur, le fichier SQLite et les fichiers téléversés (`data/uploads/`) resteront intacts sur votre machine hôte.

### Variables d'environnement

Les variables nécessaires au fonctionnement de StartER sont définies dans le fichier `.env`. Contrairement aux systèmes de bases de données relationnelles traditionnelles (MySQL, Postgres...), il n'y a aucune variable de connexion réseau à configurer pour SQLite.

```env
# .env - Environment Variables Configuration

# The base URL where your application is accessible (used for magic links)
APP_BASE_URL=http://localhost:5173

# The port on which the Express server will listen (default: 5173)
APP_PORT=5173

# Secret key used for signing JWTs and other security features.
# TIP: You can use `openssl rand -hex 32` to generate a secure random key.
APP_SECRET=YOUR_APP_SECRET_KEY

# The SMTP connection URL used by the application to send emails.
SMTP_URL=smtps://username:password@smtp.example.com/?pool=true

# Signature DKIM optionnelle (recommandée pour la délivrabilité en production)
DKIM_PRIVATE_KEY=/etc/ssl/dkim/private.key
DKIM_DOMAIN=mon-domaine.com
DKIM_SELECTOR=mail
```

### Déploiement avec Caddy

[Caddy](https://caddyserver.com/) est un excellent reverse proxy qui gère automatiquement les certificats HTTPS. Il permet de rendre votre application StartER accessible sur le web très simplement.

#### Exemple de configuration (`Caddyfile`)

```text
mon-domaine.com {
  reverse_proxy localhost:5173
}
```

1. Lancez StartER (via Docker ou `npm start`).
2. Lancez Caddy avec cette configuration.
3. Votre application est disponible en HTTPS sur `https://mon-domaine.com`.

## Quand envisager des alternatives à SQLite

SQLite est un moteur de base de données remarquable qui gère bien plus de trafic que ce que la plupart des développeurs imaginent. Cependant, certains scénarios peuvent nécessiter des alternatives.

### Quand SQLite suffit

| Scénario | SQLite le gère ? |
|----------|-----------------|
| Projet personnel / portfolio | ✅ Absolument |
| Outil interne (< 100 utilisateurs) | ✅ Facilement |
| Site public à forte lecture (blog, docs) | ✅ Bien adapté |
| Trafic d'écriture modéré (< 50 écritures/sec) | ✅ Avec le mode WAL |
| Déploiement sur un seul serveur | ✅ Idéal |

### Quand envisager PostgreSQL ou MySQL

| Signal | Pourquoi c'est important |
|--------|-------------------------|
| **Plusieurs instances de serveur** | SQLite est une base de données basée sur un fichier. Deux serveurs ne peuvent pas écrire en toute sécurité dans le même fichier simultanément. Si vous avez besoin de mise à l'échelle horizontale (plusieurs serveurs derrière un load balancer), vous avez besoin d'une base de données client-serveur. |
| **Écritures concurrentes intensives** | SQLite utilise un verrouillage au niveau du fichier. Si votre application a de nombreuses opérations d'écriture simultanées (ex. : outil de collaboration en temps réel), une base client-serveur gère mieux la concurrence en écriture. |
| **Jeux de données volumineux (> 1 Go)** | SQLite peut gérer de gros fichiers, mais les performances des requêtes se dégradent sans indexation soigneuse. Le planificateur de requêtes de PostgreSQL est plus sophistiqué pour les requêtes complexes sur de grandes tables. |
| **Fonctionnalités avancées** | Recherche full-text, indexation JSON, requêtes géospatiales, notifications pub/sub : PostgreSQL offre des capacités natives plus riches. |

### Comment migrer

StartER utilise du SQL brut (sans ORM), ce qui rend la migration assez directe :

1. **Schéma** : votre `schema.sql` est du SQL standard. La plupart des instructions fonctionnent telles quelles dans PostgreSQL (ajustements mineurs pour `INTEGER PRIMARY KEY` → `GENERATED BY DEFAULT AS IDENTITY`).
2. **Repositories** : remplacez l'import `database` par un client PostgreSQL (ex. : `pg`). Puisque les repositories utilisent des requêtes préparées avec des marqueurs `?`, vous devez principalement passer à la syntaxe `$1, $2`.
3. **Synchrone → Asynchrone** : les appels synchrones `database.prepare().run()` doivent devenir `await pool.query()`.

Pour un tutoriel pas à pas complet, incluant le pool de connexions avec `pg.Pool`, la conversion du DDL et les scripts de transfert de données, consultez le guide dédié : **[[Migration PostgreSQL|migration-postgresql-fr-FR]]**.

> [!TIP]
> Une bonne règle : **commencez avec SQLite, migrez quand vous avez une raison spécifique de le faire**. Une migration prématurée vers PostgreSQL ajoute de la complexité de configuration (Docker, pool de connexions, migrations) qui ralentit le prototypage, exactement ce que StartER est conçu pour accélérer.

## Bonnes pratiques et cas d'usage

* **Ne commitez jamais** le fichier `.env` ou le fichier `database.sqlite` (ils sont exclus par défaut dans le `.gitignore`).
* En production, utilisez toujours une clé `APP_SECRET` forte et unique.
* Configurez `DKIM_PRIVATE_KEY` et les enregistrements DNS `TXT` en production pour garantir que les e-mails d'authentification évitent les filtres anti-spam.
* Assurez-vous que le dossier `data` possède les droits d'écriture pour l'utilisateur qui lance le serveur.

## Voir aussi

* [[Un serveur unique|un-serveur-unique-fr-FR]]
* [[Installation|installation-fr-FR]]
* [[Migrations de base de données|migrations-de-base-de-données-fr-FR]]
* [[Migration PostgreSQL|migration-postgresql-fr-FR]]
