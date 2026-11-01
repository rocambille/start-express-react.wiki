**Résumé** : Cette page documente les scripts de productivité fournis avec StartER via les commandes `npm run`.

**Ce que vous apprendrez :**
- Utiliser les scripts npm disponibles pour le développement, les tests et la gestion de la base de données
- Lancer `make:clone` pour créer de nouveaux modules
- Lancer `database:reset` pour réinitialiser la base de données
- Lancer `database:migrate` pour migrer la base de données
- Lancer `database:repl` pour interroger la base de données de manière interactive

## Automatisation et utilitaires

StartER est livré avec plusieurs scripts centralisant les tâches répétitives (création de modules, nettoyage, synchronisation de la base de données, vérification de la qualité du code). Ces commandes facilitent le développement et assurent la cohérence du projet.

Toutes les commandes listées ci-dessous peuvent être exécutées directement dans votre terminal avec `npm run`.

| Commande | Description |
| :--- | :--- |
| `npm run make:clone` | Duplique un module existant avec renommage automatique |
| `npm run make:purge` | Supprime les modules d'exemple (item, auth, user) |
| `npm run database:reset` | Supprime toutes les tables et rejoue tous les fichiers SQL (schéma + migrations + seeder) |
| `npm run database:migrate` | Applique les scripts de migration non appliqués (production : préserve les données) |
| `npm run database:repl` | Ouvre un REPL SQLite interactif pour interroger la base de données |
| `npm run install:check` | Vérifie la validité de l'installation et de la base de données |
| `npm run biome:check` | Vérifie le style et la qualité du code avec Biome |
| `npm run biome:fix` | Corrige automatiquement les problèmes de formatage (Biome) |
| `npm run types:check` | Vérifie le typage TypeScript (`tsc --noEmit`) |
| `npm run test` | Lance la suite de tests complète avec couverture (Vitest) |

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

> [!IMPORTANT]
> **Pourquoi aucun enregistrement automatique des routes ou du schéma ?**
>
> Contrairement à des outils comme Rails (`rails g scaffold`) ou le CLI NestJS, `make:clone` évite délibérément de modifier vos fichiers centraux de routage (`src/express/routes.ts`, `src/react/routes.tsx`) ou le schéma de base de données par injection magique d'AST.
>
> L'injection automatique de code génère des effets de bord imprévus, peut échouer silencieusement ou corrompre la mise en page, et masque les connexions réelles entre les couches. L'obligation d'effectuer des imports manuels et explicites préserve une architecture intentionnelle, transparente et facile à appréhender, aussi bien pour le développeur que pour un agent d'IA en binôme.

> [!TIP]
> **La checklist d'intégration post-clone en 4 étapes :**
>
> Après avoir cloné un module, finalisez son raccordement manuel :
> 1. **Schéma de base de données** : déclarez la table dans `src/database/schema.sql`, puis reconstruisez la base avec `npm run database:reset`.
> 2. **Routes backend** : montez le nouveau routeur dans `src/express/routes.ts` (ex. `router.use(postRoutes)` : les routes du module déclarent déjà leurs chemins complets).
> 3. **Routes frontend** : déclarez les composants de page et les liens de navigation dans `src/react/routes.tsx`.
> 4. **Vérification automatisée** : lancez `npm run test` pour exécuter les contrats et tests unitaires du nouveau module.
>
> Consultez [[la checklist complète post-clone|créer-sa-première-ressource-fr-FR#parcours-1--la-checklist-complète-post-clone]] pour le guide pas à pas détaillé.

> [!WARNING]
> **Le compromis du clone (code WET)**
>
> Bien que `make:clone` soit pratique pour un prototypage rapide, il favorise une approche WET (Write Everything Twice). Si vous vous retrouvez à ajouter de manière répétée la même logique (comme des règles de validation identiques, du formatage ou des vérifications d'authentification) à travers plusieurs modules clonés, il est peut-être temps d'extraire cette logique partagée dans les dossiers `src/express/helpers/` ou `src/react/helpers/`.

### `make:purge`

Supprime les modules d'exemple pour démarrer un projet vierge :

```bash
npm run make:purge
```

Pour conserver l'authentification :
```bash
npm run make:purge -- --keep-auth
```

Pour ignorer l'invite de confirmation (utile en CI/CD) :
```bash
npm run make:purge -- -n
```

Cette commande supprime les fichiers des modules et leurs tests, nettoie les imports de routes, les tables et données de la base (`schema.sql`, `seeder.sql`), les types partagés (`src/types/index.d.ts`) et les liens de navigation, et met automatiquement à jour le registre central des fixtures (`tests/fixtures/index.ts`) en retirant les seeders et les ré-exports associés aux modules purgés.

> [!WARNING]
> Cette opération est **réversible** grâce au suivi des versions avec Git.

### `database:reset`

Supprime toutes les tables et rejoue tous les fichiers SQL depuis le début : `schema.sql` d'abord, puis les scripts de migration de `src/database/migrations/` par ordre alphabétique, puis `seeder.sql`.

```bash
npm run database:reset
```

Pour ignorer l'invite de confirmation (utile en CI/CD) :
```bash
npm run database:reset -- -n
```

Cette commande alimente également une table de suivi `_migrations`, de sorte que vous pouvez exécuter `database:migrate` par la suite sans conflit.

### `database:migrate`

Applique uniquement les fichiers SQL non encore appliqués à une base de données existante, préservant ainsi les données. Conçu pour les déploiements en production.

```bash
npm run database:migrate
```

Pour ignorer l'invite de confirmation (utile en CI/CD) :
```bash
npm run database:migrate -- -n
```

Cette commande :
- Sauvegarde la base de données avant d'appliquer les modifications
- Ignore les fichiers déjà appliqués (suivis dans une table `_migrations`)
- Avertit si un fichier déjà appliqué a été modifié (différence de checksum)
- Encapsule toutes les modifications dans une transaction (tout ou rien)
- N'applique PAS `seeder.sql` (les données de test concernent uniquement le développement)

Voir [[Migrations de base de données|migrations-de-base-de-données-fr-FR]] pour plus d'explications.

### `database:repl`

Ouvre un REPL (Read-Eval-Print Loop) interactif pour interroger votre base de données SQLite directement depuis le terminal :

```bash
npm run database:repl
```

Tapez n'importe quelle requête SQL et voyez le résultat immédiatement. Utilisez `.exit` pour fermer l'interface.

```
> select * from user
┌─────────┬────┬─────────────────┬──────────┬────────────┬────────────────────────┬────────────┐
│ (index) │ id │ email           │ name     │ avatar_url │ created_at             │ deleted_at │
├─────────┼────┼─────────────────┼──────────┼────────────┼────────────────────────┼────────────┤
│ 0       │ 1  │ 'jdoe@mail.com' │ 'J. Doe' │ null       │ '2026-08-17T13:48:44Z' │ null       │
└─────────┴────┴─────────────────┴──────────┴────────────┴────────────────────────┴────────────┘
> PRAGMA table_info(user)
┌─────────┬─────┬──────────────┬────────────────┬─────────┬────────────┬────┐
│ (index) │ cid │ name         │ type           │ notnull │ dflt_value │ pk │
...
> .exit
```

> [!TIP]
> Utile pour inspecter rapidement les données pendant le développement sans avoir besoin d'un outil externe comme DB Browser.

### `install:check`

Vérifie que votre fichier `.env` est correct et que l'application parvient à accéder au fichier de base de données SQLite :

```bash
npm run install:check
```

### Qualité du code

```bash
npm run biome:check    # Vérifie le format
npm run biome:fix      # Corrige le format
npm run types:check    # Vérifie le typage
```

### Tests

Lancer la suite de tests complète avec couverture :

```bash
npm run test
```

Pour exécuter un seul fichier de test (rapide, sans bruit de couverture) :

```bash
npx vitest run tests/express/contracts.test.ts
```

Voir [[Créer ses premiers tests|créer-ses-premiers-tests-fr-FR]] pour un guide de tests pas à pas.

## Bonnes pratiques et cas d'usage

* **Réinitialisation propre** : utilisez `npm run database:reset` régulièrement pendant le développement pour repartir d'un état de base de données connu et propre.
* **Vérification avant commit** : le hook pre-commit lance `npm run types:check`, `npm run biome:check` et `npx vitest run --exclude tests/install`. Vous pouvez les lancer manuellement avant de commiter vos changements pour vous assurer que le code respecte les standards du projet.
* **Zéro-Config** : grâce à SQLite, aucun de ces scripts ne nécessite de lancer Docker au préalable, ce qui rend le cycle de développement beaucoup plus rapide.

## Voir aussi

* [[Installation|installation-fr-FR]]
* [[Structure des répertoires|structure-des-répertoires-fr-FR]]
* [[Database|database-fr-FR]]
* [[Migrations de base de données|migrations-de-base-de-données-fr-FR]]
