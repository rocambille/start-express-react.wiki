**Résumé** : Cette page documente les scripts de productivité fournis avec StartER via les commandes `npm run`.

## Automatisation et utilitaires

StartER est livré avec plusieurs scripts centralisant les tâches répétitives (création de modules, nettoyage, synchronisation de la base de données, vérification de la qualité du code). Ces commandes facilitent le développement et assurent la cohérence du projet.

## Utilisation des scripts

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

Pour ignorer l'invite de confirmation (utile dans les scripts CI/CD) :

```bash
npm run database:sync -- --no-interaction
# ou avec l'alias court
npm run database:sync -- -n
```

### Qualité du code

```bash
npm run biome:check    # Vérifie le format et la qualité du code
npm run biome:fix      # Corrige automatiquement les problèmes
npm run types:check    # Vérifie le typage TypeScript
```

## Bonnes pratiques et Cas d'usage

* **Utilisez `make:clone`** : C'est le moyen le plus sûr de créer ou d'itérer sur un nouveau module Backend ou Frontend sans oublier de fichiers ni de renommages.
* **Intégration continue** : Les scripts de vérification (`biome:check`, `types:check`) sont idéaux pour être intégrés dans vos pipelines de CI/CD.

## Voir aussi

* [[Structure des répertoires]]
