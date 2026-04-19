**Résumé** : Cette page documente les scripts de productivité fournis avec StartER via les commandes `npm run`.

## Automatisation et utilitaires

StartER est livré avec plusieurs scripts centralisant les tâches répétitives (création de modules, nettoyage, synchronisation de la base de données, vérification de la qualité du code). Ces commandes facilitent le développement et assurent la cohérence du projet.

## Utilisation des scripts

StartER fournit plusieurs scripts de productivité dans le dossier `bin/`, exécutables via les commandes `npm run` définies dans `package.json` :

## Utilisation des scripts

Les scripts de StartER se répartissent en deux catégories selon qu'ils nécessitent ou non l'infrastructure (base de données) gérée par Docker.

### Scripts locaux (fichiers et qualité)

Ces scripts manipulent des fichiers ou vérifient le code. Ils peuvent être exécutés directement avec `npm run` si Node.js est installé sur votre machine.

| Commande | Description |
| :--- | :--- |
| `npm run make:clone` | Duplique un module existant avec renommage automatique |
| `npm run make:purge` | Supprime les modules d'exemple (item, auth, user) |
| `npm run biome:check` | Vérifie le style et la qualité du code avec Biome |
| `npm run biome:fix` | Corrige automatiquement les problèmes (Biome) |
| `npm run types:check` | Vérifie le typage TypeScript (`tsc --noEmit`) |

### Scripts d'environnement (infrastructure)

Ces scripts interagissent avec la base de données. Ils **doivent** être exécutés via Docker pour accéder au service `database`.

| Commande | Description |
| :--- | :--- |
| `npm run database:sync` | Réinitialise la base de données depuis le schéma SQL |
| `npm run install:check` | Vérifie la validité de l'installation et de la connexion DB |

---

### `make:clone`

Duplique un fichier ou un dossier en remplaçant automatiquement toutes les occurrences d'un nom par un autre :

```bash
npm run make:clone -- <source> <destination> <AncienNom> <NouveauNom>
```

Par exemple, pour créer un module `post` à partir du module `item` :
```bash
npm run make:clone -- src/express/modules/item src/express/modules/post Item Post
```

> [!TIP]
> Pensez à enregistrer les nouvelles routes du module cloné dans `src/express/routes.ts`.

### `make:purge`

Supprime les modules d'exemple pour démarrer un projet vierge :

```bash
npm run make:purge
```

Pour conserver l'authentification :
```bash
npm run make:purge -- --keep-auth
```

> [!WARNING]
> Cette opération est **réversible** grâce au suivi des versions avec Git.

### `database:sync`

Réinitialise la base de données. Puisque ce script doit accéder au conteneur de base de données, lancez-le via `docker compose` :

```bash
docker compose run --rm server npm run database:sync
```

Pour inclure les données de test (`seeder.sql`) :
```bash
docker compose run --rm server npm run database:sync -- --use-seeder
```

Pour ignorer l'invite de confirmation (CI/CD) :
```bash
docker compose run --rm server npm run database:sync -- -n
```

### `install:check`

Vérifie que votre fichier `.env` est correct et que le serveur parvient à communiquer avec la base de données :

```bash
docker compose run --rm server npm run install:check
```

### Qualité du code

```bash
npm run biome:check    # Vérifie le format
npm run biome:fix      # Corrige le format
npm run types:check    # Vérifie le typage
```

## Bonnes pratiques et cas d'usage

* **Docker pour les données** : Utilisez toujours `docker compose run` pour les scripts qui touchent à la base de données. Cela garantit que vous utilisez les mêmes versions et configurations que le reste de l'équipe.
* **Local pour le code** : Les scripts Biome et TypeScript sont plus rapides lancés localement pendant que vous tapez du code.

## Voir aussi

* [[Installation]]
* [[Structure des répertoires]]
