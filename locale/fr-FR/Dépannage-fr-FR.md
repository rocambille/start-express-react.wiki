**Résumé** : Cette page liste les erreurs les plus courantes rencontrées en travaillant avec StartER, avec leurs symptômes et solutions.

**Ce que vous apprendrez :**
- Diagnostiquer les erreurs StartER les plus courantes
- Corriger les problèmes de CSRF, routage et schéma
- Identifier où chercher quand quelque chose ne fonctionne pas

## Route introuvable (404 sur un nouvel endpoint)

**Symptôme** : vous avez créé un nouveau module avec `make:clone`, mais les requêtes vers votre nouvel endpoint renvoient `404`.

**Cause** : le fichier de routes n'a pas été enregistré dans `src/express/routes.ts` (backend) ou `src/react/routes.tsx` (frontend).

**Solution** :

```typescript
// src/express/routes.ts
import postRoutes from "./modules/post/postRoutes";

router.use(postRoutes);

// src/react/routes.tsx
import { postRoutes } from "./components/post";
// ... ajoutez postRoutes dans le tableau children
```

> [!IMPORTANT]
> `make:clone` crée les fichiers mais ne les enregistre **pas** automatiquement. Vous devez ajouter l'import vous-même.

## 401 Unauthorized sur les requêtes POST / PUT / DELETE

**Symptôme** : vos requêtes `GET` fonctionnent, mais toute mutation (POST, PUT, PATCH, DELETE) renvoie `401`.

**Cause** : le jeton CSRF est manquant. StartER utilise un pattern Client-Side Double-Submit : chaque requête mutative doit inclure à la fois un cookie et un header correspondant.

**Solution pour le navigateur** : c'est géré automatiquement par le hook `useMutate()` dans `src/react/helpers/mutate.ts`. Si vous faites des requêtes manuellement (par ex. avec `fetch`), utilisez le hook `useMutate` à la place.

**Solution pour Postman / Insomnia** :

1. Ajoutez un header : `x-csrf-token: test-token`
2. Ajoutez un cookie : `__Host-x-csrf-token=test-token`

Les valeurs doivent correspondre. Leur contenu n'a pas d'importance pour les tests.

## `req.item` est undefined (param converter non enregistré)

**Symptôme** : votre action plante avec `Cannot read properties of undefined` en accédant à `req.item` (ou `req.post`, etc.).

**Cause** : le param converter n'est pas enregistré dans le fichier de routes.

**Solution** : assurez-vous que votre fichier de routes appelle `router.param()` :

```typescript
// src/express/modules/post/postRoutes.ts
import postParamConverter from "./postParamConverter";

router.param("postId", postParamConverter.convert);
```

Sans cette ligne, Express ne sait pas comment convertir le paramètre d'URL `:postId` en entité chargée.

## Décalage de schéma après l'ajout d'une colonne

**Symptôme** : après avoir ajouté une colonne dans `schema.sql`, votre API renvoie les données sans le nouveau champ, ou TypeScript affiche des erreurs de type.

**Cause** : vous avez mis à jour `schema.sql` mais oublié une ou plusieurs de ces étapes :
1. Exécuter `npm run database:reset` pour recréer la base de données
2. Mettre à jour le type dans `src/types/index.d.ts`
3. Mettre à jour le schéma Zod dans le repository
4. Mettre à jour les requêtes SQL dans le repository (`SELECT`, `INSERT`, `UPDATE`)

**Solution** : suivez la checklist complète (voir [[Premiers exercices|premiers-exercices-fr-FR]], exercice 4). Après avoir modifié le type dans `index.d.ts`, laissez TypeScript vous guider : le compilateur signalera chaque fichier à mettre à jour.

## Les tests échouent après modification d'une ressource

**Symptôme** : `npm run test` échoue après l'ajout ou la modification d'un champ sur une ressource.

**Cause** : les fixtures et les contrats de test ne connaissent pas le nouveau champ.

**Solution** : mettez à jour les deux :
1. `tests/fixtures/items.ts` : ajoutez le nouveau champ à chaque objet fixture
2. `tests/contracts/items.ts` : ajoutez le nouveau champ dans le `body` de chaque requête mutative (`add`, `edit`)

Voir [[Premiers exercices|premiers-exercices-fr-FR]], exercice 5 pour un guide pas à pas.

## `npm run database:reset` ne semble pas fonctionner

**Symptôme** : vos modifications de schéma ne prennent pas effet après `database:reset`.

**Causes possibles** :
1. **Erreur de syntaxe SQL** : vérifiez votre `schema.sql` pour les fautes de frappe. SQLite s'arrête silencieusement à la première erreur.
2. **Serveur encore en cours d'exécution** : certains systèmes d'exploitation verrouillent le fichier de base de données. Arrêtez le serveur de développement, exécutez `database:reset`, puis redémarrez.
3. **Mauvais chemin de base de données** : assurez-vous d'exécuter la commande depuis la racine du projet.

## Erreurs JWT / Authentification en développement

**Symptôme** : après un redémarrage du serveur, vous obtenez `401` sur des requêtes précédemment authentifiées.

**Cause** : le `APP_SECRET` a été regénéré (ou n'est pas défini).

**Solution** : définissez un `APP_SECRET` persistant dans votre fichier `.env` :

```bash
APP_SECRET=votre-secret-de-développement-ici
```

Cela garantit que les JWT signés avant un redémarrage restent valides. Redémarrez le serveur pour que le changement prenne effet.

## Erreur `SMTP_URL` au démarrage en production

**Symptôme** : le serveur refuse de démarrer et affiche une erreur concernant `SMTP_URL`.

**Cause** : en production (`NODE_ENV=production`), StartER exige que `SMTP_URL` soit défini. C'est une vérification de sécurité pour s'assurer que votre application peut effectivement envoyer des emails aux utilisateurs.

**Solution** : définissez `SMTP_URL` dans votre environnement de production :

```bash
SMTP_URL=smtp://utilisateur:motdepasse@smtp.example.com:587
```

En développement, si `SMTP_URL` n'est pas défini, le lien magique est affiché dans la console à la place.

## `ReferenceError: window is not defined` (ou `document` / `localStorage`)

**Symptôme** : le serveur plante lors de la première requête avec `ReferenceError: window is not defined` pendant le SSR.

**Cause** : accès à des variables globales réservées au navigateur au niveau supérieur d'un composant ou en dehors d'un `useEffect`.

**Solution** : enrobez la logique propre au navigateur dans un `useEffect` (qui s'exécute exclusivement sur le navigateur) ou protégez avec une vérification de type :

```tsx
// Correct : s'exécute uniquement sur le navigateur client
useEffect(() => {
  const theme = localStorage.getItem("theme");
}, []);

// Alternative de protection :
if (typeof window !== "undefined") {
  // Exécution réservée au client
}
```

## Erreur d'hydratation React (`Text content does not match server-rendered HTML`)

**Symptôme** : avertissement dans la console du navigateur indiquant que le HTML rendu par le serveur ne correspond pas au DOM client.

**Cause** : rendu de valeurs dynamiques (par ex. `new Date().toLocaleTimeString()` ou `Math.random()`) produisant un résultat différent entre le serveur Node et le navigateur client.

**Solution** : utilisez des props initiales stables ou formatez les dates via le helper `datetime.ts` de StartER avec `VITE_TIMEZONE`.

## Erreurs de fetch réseau pendant le SSR (`Absolute URL required`)

**Symptôme** : le loader côté serveur échoue avec `TypeError: Only absolute URLs are supported`.

**Cause** : appel `fetch("/api/items")` relatif direct pendant le rendu serveur sans transmettre les en-têtes ou le contexte d'URL de base.

**Solution** : utilisez le helper intégré `getOrFetch(url)` de StartER ou transmettez les en-têtes de requête dans les loaders comme illustré dans `src/react/routes.tsx`.

## Bonnes pratiques

* **Lisez le message d'erreur en premier** : les réponses d'erreur de StartER incluent le code de statut HTTP et un message descriptif. Commencez par là avant de chercher dans le code.
* **Vérifiez le terminal** : le serveur de développement affiche toutes les erreurs avec les stack traces. La console du navigateur ne montre que le statut HTTP.
* **Utilisez TypeScript comme checklist** : après avoir modifié un type partagé, corrigez chaque erreur TypeScript avant de lancer l'application. Ce sont votre liste de tâches.

## Voir aussi

* [[Premiers exercices|premiers-exercices-fr-FR]]
* [[Gestion des erreurs|gestion-des-erreurs-fr-FR]]
* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
* [[Contrats et vérification|contrats-et-vérification-fr-FR]]
