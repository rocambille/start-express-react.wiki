**Résumé** : Cette section présente les différentes manières de déployer une application StartER, en environnement de développement ou de production.

## L'architecture isomorphe

StartER repose sur une architecture isomorphe (frontend et backend intégrés), ce qui simplifie la configuration : une seule commande permet de construire et de lancer l'ensemble du projet.

## Implémentation dans StartER

### Environnement local

#### Mode développement

En mode développement, le serveur est lancé avec Vite configuré en *middleware mode*.
Cela permet de bénéficier du rechargement à chaud, d'un rendu serveur (SSR) dynamique, et d'une compilation à la volée.

```bash
npm run dev
```

Le serveur Express est alors accessible sur l'adresse :

```
http://localhost:5173
```

Ce mode utilise les sources brutes (TypeScript, JSX...) sans passer par un processus de build.

#### Mode production locale

Pour simuler un environnement de production sans Docker, il suffit de lancer la séquence de build puis d'exécuter le serveur compilé :

```bash
npm run build
npm start
```

La commande `npm run build` exécute successivement :

* `vite build --outDir dist/client` pour compiler la partie cliente (frontend)
* `vite build --outDir dist/server --ssr src/entry-server` pour compiler la partie serveur (SSR)

Quand `NODE_ENV=production` dans les variables d'environnement, le serveur Express (`server.ts`) détecte automatiquement le mode `production` et :

* active la compression des réponses HTTP
* sert les fichiers statiques précompilés depuis `dist/client`
* utilise le rendu serveur depuis `dist/server/entry-server`

### Déploiement avec Docker Compose

StartER inclut une configuration Docker prête à l'emploi, compatible avec MySQL et Adminer.
Deux fichiers sont fournis : `compose.yaml` pour le développement et `compose.prod.yaml` pour la production.

#### Environnement de développement

Le mode développement lance les services suivants :

* `server` : le serveur Express + Vite
* `database` : une instance MySQL persistante
* `adminer` : une interface web pour la base de données

Pour démarrer l'environnement complet :

```bash
docker compose up --build
```

L'application sera accessible sur `http://localhost:5173`, et Adminer sur `http://localhost:8080`.

#### Environnement de production

Le fichier `compose.prod.yaml` reprend la configuration de développement, mais avec :

* la variable d'environnement `NODE_ENV=production`
* une commande de démarrage adaptée :

  ```bash
  sh -c "npm run build && npm start"
  ```

Cela permet de construire le projet à l'intérieur du conteneur avant de le lancer.

Pour déployer en production :

```bash
docker compose -f compose.prod.yaml up --build
```

Le build client et serveur sera généré dans `dist/`, et le serveur Express servira directement les fichiers optimisés.

#### Base de données et persistance

La configuration de la base MySQL est définie dans `compose.yaml` :

```yaml
database:
  image: mysql:lts
  restart: always
  env_file: ./.env
  volumes:
    - "./src/database/schema.sql:/docker-entrypoint-initdb.d/schema.sql"
    - "./src/database/data:/var/lib/mysql"
```

Au premier lancement, le fichier `schema.sql` est exécuté pour initialiser la base.
Les données sont ensuite stockées dans le volume `src/database/data` pour être conservées entre les redémarrages.

Adminer est accessible en mode développement à l'adresse suivante :

```
http://localhost:8080
```

### Variables d'environnement

Les variables nécessaires au fonctionnement de StartER sont définies dans le fichier `.env`.
Par exemple :

```env
APP_PORT=5173
APP_SECRET=my_secret
MYSQL_ROOT_PASSWORD=123456
MYSQL_DATABASE=starter
```

Le fichier `.env` est automatiquement lu par les scripts `npm` et par les services Docker (`env_file: ./.env`).

### Déploiement avec Caddy

[Caddy](https://caddyserver.com/) est une plateforme puissante et extensible pour servir des sites, services et applications web.
Il gère [automatiquement les certificats HTTPS](https://caddyserver.com/docs/automatic-https) et offre un reverse proxy très simple à configurer.
C'est un bon complément pour finaliser le déploiement de votre application StartER sur une machine serveur.

#### Exemple de configuration

Caddy utilise un format de configuration plutôt accessible : le fichier `Caddyfile`.
Une configuration type pour StartER pourrait ressembler à ceci :

```text
example.com {
    encode zstd gzip

    reverse_proxy localhost:5173 {
        header_up X-Forwarded-For {remote_host}
        header_up X-Forwarded-Proto {scheme}
    }

    log {
        output file /var/log/caddy/example.log
        format single_field common_log
    }
}
```

* `reverse_proxy localhost:5173` redirige tout le trafic entrant vers le serveur Node de StartER (port 5173 par défaut).
* `encode zstd gzip` active la compression HTTP côté Caddy.
* `log` stocke les journaux des requêtes dans un fichier local.
* HTTPS est configuré automatiquement (aucune gestion manuelle de certificat n'est nécessaire).

#### Démarrage de l'application

1. Construire et démarrer StartER en mode production :

   ```bash
   docker compose -f compose.prod.yaml up --build
   ```

2. Lancer Caddy avec le fichier de configuration :

   ```bash
   sudo caddy run --config /path/to/your/Caddyfile
   ```

L'application sera alors disponible à l'adresse configurée (`https://example.com`).

## Bonnes pratiques et Cas d'usage

* **Ne pas inclure** le fichier `.env` dans le dépôt Git.
* En production, **utiliser une clé secrète différente** (`APP_SECRET`) de celle utilisée en développement.
* Toujours exécuter `npm run build` avant un déploiement si vous ne passez pas par Docker.
* Si vous utilisez Caddy, laissez-le gérer TLS et les en-têtes de proxy : aucune configuration SSL n'est nécessaire dans Express.

## Voir aussi

* [[Un serveur unique]]
* [[Installation]]
