**Résumé** : Cette page vous aide à répondre aux questions les plus fréquentes à la fois sur l'architecture de StartER et sur des erreurs courantes.

**Ce que vous apprendrez :**
- Comprendre les choix d'architecture fondamentaux de StartER
- Diagnostiquer et corriger les erreurs courantes de rendu, de routage et de schéma
- Dépanner rapidement les problèmes de SSR, de CSRF et d'authentification

## Idées reçues et choix d'architecture

Avant de déboguer des erreurs opérationnelles, comprendre *pourquoi* StartER est conçu ainsi permet d'éviter les pièges d'architecture les plus fréquents.

### Idée reçue 1 : Pourquoi ne devrais-je pas écrire mes requêtes SQL et mon `res.json()` directement dans mes routes ?

Dans les tutoriels Express basiques, il est courant d'écrire des requêtes de base de données et `res.json()` directement dans les callbacks de route. StartER sépare intentionnellement les responsabilités en trois couches distinctes :

- Repositories (`itemRepository.ts`) : accès direct à la base de données et validation Zod au runtime (`ItemSchema.parse(row)`), sans dépendance aux requêtes HTTP.
- Validateurs (`itemValidators.ts`) : nettoyage et validation des données transmises par le client via les schémas (`itemSchemas.ts`) avant tout traitement.
- Actions (`itemActions.ts`) : fonctions courtes (~5 lignes) responsables du statut HTTP et des en-têtes de réponse.

### Idée reçue 2 : Pourquoi `make:clone` n'enregistre-t-il pas automatiquement les routes ou ne fusionne-t-il pas les modules clonés dans des helpers génériques ?

StartER adhère strictement à une philosophie **Zero-Magic** :

1. **Enregistrement explicite des routes** : Les scripts d'édition automatique de code par expressions régulières sont fragiles et masquent le flux de contrôle de l'application. Exiger des imports explicites dans `src/express/routes.ts` et `src/react/routes.tsx` garantit que vous savez toujours comment le routage est câblé.
2. **Code vs Intention** : `make:clone` duplique du code, **pas une intention**. Chaque module de domaine cloné (`item`, `task`, `user`) possède son propre cycle de vie métier et ses règles qui évoluent. Forcer une abstraction DRY prématurée sur des modules de domaine distincts crée un couplage fort : modifier un helper générique partagé pour un module risque de casser les autres.

### Idée reçue 3 : Pourquoi `user_id` n'est-il pas inclus dans le schéma Zod de validation client ?

Permettre aux clients de soumettre `user_id` dans le corps des requêtes ouvre la porte à des attaques d'élévation de privilèges (ex: un appelant malveillant forgeant `{ "user_id": 999 }`).

StartER utilise un **pipeline de validation en 3 étapes** :
1. `schema.safeParse(req.body)` valide *uniquement* les champs non fiables soumis par le client (ex: `{ title: "Mon item" }`).
2. `inject(req)` injecte le contexte serveur de confiance (ex: `{ user_id: req.me.id }`).
3. `req.body` est remplacé par le résultat assaini et fusionné.

Le schéma Zod client définit uniquement ce que le client est autorisé à transmettre.

### Idée reçue 4 : Pourquoi utiliser `node:sqlite` synchrone au lieu de promesses asynchrones ou d'un ORM comme Prisma/TypeORM ?

StartER utilise l'API native `node:sqlite` de Node.js 22+ en mode synchrone pour des raisons de clarté pédagogique et de performance :

- Élimine 90 % de la surcharge `async/await`, des rejets de promesses non gérés et de la magie des requêtes d'ORM.
- Les méthodes d'accès aux données se lisent comme de pures fonctions TypeScript synchrones.
- Empêche les plantages de sérialisation `BigInt` en convertissant les identifiants SQLite en nombres standard (`Number(result.lastInsertRowid)`).

### Idée reçue 5 : Pourquoi la protection CSRF renvoie-t-elle `401 Unauthorized` au lieu de `403 Forbidden` ?

Lorsqu'un en-tête CSRF est manquant ou ne correspond pas, le middleware `csrf` de StartER renvoie `401 Unauthorized` au lieu de `403 Forbidden`.

C'est un **choix de sécurité délibéré** : renvoyer `401` rend les échecs CSRF indiscernables des échecs de JWT de session, empêchant un attaquant de sonder si un cookie de session est valide ou non.

---

## 2. Erreurs fréquentes et symptômes

### Route introuvable (404 sur un nouvel endpoint)

**Symptôme** : vous avez créé un nouveau module avec `make:clone`, mais les requêtes vers votre nouvel endpoint renvoient `404`.

**Cause** : le fichier de routes n'a pas été enregistré dans `src/express/routes.ts` (backend) ou `src/react/routes.tsx` (frontend).

**Solution** :

```typescript
// src/express/routes.ts
import postRoutes from "./modules/post/postRoutes";

router.use(postRoutes);

// src/react/routes.tsx
import { postRoutes } from "./components/post";
// ... add postRoutes to the children array
```

> [!IMPORTANT]
> `make:clone` crée les fichiers mais ne les enregistre **pas** automatiquement. Vous devez ajouter l'import vous-même.

### 400 Bad Request sur les collections GET (en-tête Range manquant)

**Symptôme** : `GET /api/items` renvoie `400 Bad Request`.

**Cause** : les points de terminaison de collection dans StartER implémentent la sémantique HTTP Range de la RFC 9110 et nécessitent un en-tête `Range: <unité>=début-fin` (ex: `Range: items=0-9`).

**Solution** : ajoutez l'en-tête `Range` à votre requête (ex: `Range: items=0-9`). Dans les composants React, ceci est géré automatiquement via `getOrFetch("/api/items", { headers: { Range: "items=0-9" } })`.

### 401 Unauthorized sur les requêtes POST / PUT / DELETE

**Symptôme** : vos requêtes `GET` fonctionnent, mais toute mutation (POST, PUT, PATCH, DELETE) renvoie `401`.

**Cause** : le jeton CSRF est manquant. StartER utilise un pattern Double-Submit côté client : chaque requête de mutation doit inclure à la fois un cookie et un en-tête correspondant.

**Solution pour le navigateur** : c'est géré automatiquement par la fonction `mutate()` dans `src/react/helpers/mutate.ts`. Si vous faites des requêtes manuellement (ex: avec `fetch`), utilisez plutôt la fonction `mutate()`.

### Guide rapide pour clients API (Postman / Insomnia / Thunder Client / curl)

Lorsque vous testez directement vos endpoints d'API avec des outils comme Postman, Thunder Client ou `curl`, utilisez les en-têtes et cookies suivants :

| Opération | Méthode | Endpoint | En-têtes requis | Cookies requis |
| :--- | :--- | :--- | :--- | :--- |
| **Parcourir les items** | `GET` | `/api/items` | `Range: items=0-9` | _Aucun_ |
| **Lire un item** | `GET` | `/api/items/1` | _Aucun_ | _Aucun_ |
| **Créer un item** | `POST` | `/api/items` | `X-CSRF-Token: test`<br>`Content-Type: application/json` | `__Host-x-csrf-token=test`<br>`__Host-auth=<jwt-token>` (si authentifié) |
| **Modifier un item** | `PUT` | `/api/items/1` | `X-CSRF-Token: test`<br>`Content-Type: application/json` | `__Host-x-csrf-token=test`<br>`__Host-auth=<jwt-token>` |
| **Supprimer un item** | `DELETE` | `/api/items/1` | `X-CSRF-Token: test` | `__Host-x-csrf-token=test`<br>`__Host-auth=<jwt-token>` |

#### Exemples curl prêts à l'emploi :

```bash
# 1. Parcourir les items (GET avec Range)
curl -i http://localhost:5173/api/items -H "Range: items=0-9"

# 2. Requête de mutation (POST avec double-submit CSRF)
curl -i -X POST http://localhost:5173/api/items \
  -H "Content-Type: application/json" \
  -H "X-CSRF-Token: test-token" \
  -b "__Host-x-csrf-token=test-token; __Host-auth=VOTRE_TOKEN_JWT" \
  -d '{"title": "Mon nouvel item"}'
```

### `req.item` est indéfini (convertisseur de paramètre non enregistré)

**Symptôme** : votre action plante avec `Cannot read properties of undefined` lors de l'accès à `req.item` (ou `req.post`, etc.).

**Cause** : le convertisseur de paramètre n'est pas enregistré dans le fichier de routes.

**Solution** : assurez-vous que votre fichier de routes appelle `router.param()` :

```typescript
// src/express/modules/post/postRoutes.ts
import postParamConverter from "./postParamConverter";

router.param("postId", postParamConverter.convert);
```

Sans cette ligne, Express ne sait pas comment convertir le paramètre d'URL `:postId` en une entité chargée.

### Incohérence de schéma après l'ajout d'une colonne

**Symptôme** : après l'ajout d'une colonne à `schema.sql`, votre API renvoie des données sans le nouveau champ, ou TypeScript affiche des erreurs de type.

**Cause** : vous avez mis à jour `schema.sql` mais avez oublié une ou plusieurs de ces étapes :
1. Exécuter `npm run database:reset` pour recréer la base de données
2. Mettre à jour le schéma Zod dans `*Schemas.ts` (le type ambiant de `src/types/index.d.ts` en est inféré)
3. Mettre à jour les requêtes SQL dans le repository (`SELECT`, `INSERT`, `UPDATE`)

**Solution** : suivez la liste de contrôle complète (voir [[Premiers exercices|premiers-exercices-fr-FR]], Exercice 4). Après avoir modifié le schéma, laissez TypeScript vous guider : le compilateur signalera chaque fichier nécessitant une mise à jour.

### Les tests échouent après la modification d'une ressource

**Symptôme** : `npm run test` échoue après l'ajout ou la modification d'un champ sur une ressource.

**Cause** : les fixtures de test et les contrats ne connaissent pas le nouveau champ.

**Solution** : mettez à jour les deux :
1. `tests/fixtures/items.ts` : ajoutez le nouveau champ à chaque objet fixture
2. `tests/contracts/items.ts` : ajoutez le nouveau champ au corps (`body`) de chaque requête de mutation (`add`, `edit`)

Voir [[Premiers exercices|premiers-exercices-fr-FR]], Exercice 5 pour un guide pas à pas.

### `npm run database:reset` ne semble pas fonctionner

**Symptôme** : vos modifications de schéma ne prennent pas effet après avoir exécuté `database:reset`.

**Causes possibles** :
1. **Erreur de syntaxe en SQL** : vérifiez votre `schema.sql` pour détecter d'éventuelles coquilles. SQLite s'arrêtera silencieusement à la première erreur.
2. **Serveur toujours en cours d'exécution** : certains systèmes d'exploitation verrouillent le fichier de base de données. Arrêtez le serveur de dev, exécutez `database:reset`, puis redémarrez.
3. **Mauvais chemin de base de données** : assurez-vous d'exécuter la commande depuis la racine du projet.

### Erreurs JWT / Authentification en développement

**Symptôme** : après le redémarrage du serveur, vous obtenez un `401` sur les requêtes précédemment authentifiées.

**Cause** : la clé `APP_SECRET` a été régénérée (ou non définie).

**Solution** : définissez un `APP_SECRET` persistant dans votre fichier `.env` :

```bash
APP_SECRET=your-development-secret-here
```

Cela garantit que les JWT signés avant un redémarrage restent valides. Redémarrez le serveur pour que la modification prenne effet.

### Erreur `SMTP_URL` au démarrage en production

**Symptôme** : le serveur refuse de démarrer et enregistre une erreur concernant `SMTP_URL`.

**Cause** : en production (`NODE_ENV=production`), StartER exige que `SMTP_URL` soit définie. C'est un contrôle de sécurité pour garantir que votre application peut réellement envoyer des emails aux utilisateurs.

**Solution** : définissez `SMTP_URL` dans votre environnement de production :

```bash
SMTP_URL=smtp://user:password@smtp.example.com:587
```

En développement, si `SMTP_URL` n'est pas définie, le lien magique est affiché dans la console à la place.

### E-mails de lien magique arrivant dans les courriers indésirables / Spams

**Symptôme** : les e-mails d'authentification sont envoyés, mais les destinataires les trouvent dans leur dossier spam ou les serveurs les rejettent.

**Cause** : les grands fournisseurs de messagerie (Google, Yahoo, Microsoft) exigent une signature cryptographique DKIM et l'alignement SPF/DMARC pour les e-mails transactionnels.

**Solution** :
1. Générez une paire de clés DKIM RSA 2048 bits (`openssl genrsa -out dkim-private.pem 2048`).
2. Définissez `DKIM_PRIVATE_KEY` dans votre `.env` pointant vers la clé privée (ou la chaîne PEM directe).
3. Ajoutez un enregistrement DNS `TXT` à `<selector>._domainkey.<votredomaine.com>` contenant la clé publique.
4. Consultez [[Authentification-fr-FR#signature-demails-dkim-pour-la-délivrabilité]] pour les instructions détaillées.

### `ReferenceError: window is not defined` (ou `document` / `localStorage`)

**Symptôme** : le serveur plante lors de la requête initiale avec `ReferenceError: window is not defined` pendant le SSR.

**Cause** : accès à des variables globales réservées au navigateur au niveau supérieur du composant ou en dehors de `useEffect`.

**Solution** : enveloppez la logique réservée au navigateur dans `useEffect` (qui s'exécute exclusivement sur le navigateur) ou protégez avec une vérification de type :

```tsx
// Bon : s'exécute uniquement sur le navigateur client
useEffect(() => {
  const theme = localStorage.getItem("theme");
}, []);

// Autre protection :
if (typeof window !== "undefined") {
  // Exécution côté client uniquement
}
```

### Incohérence d'hydratation React (`Text content does not match server-rendered HTML`)

**Symptôme** : avertissement dans la console du navigateur indiquant que le HTML rendu par le serveur ne correspond pas au DOM du client.

**Cause** : rendu de valeurs dynamiques (ex: `new Date().toLocaleTimeString()` ou `Math.random()`) qui produisent des sorties différentes sur le serveur Node et le navigateur client.

**Solution** : utilisez des props initiales stables ou formatez les dates en utilisant le helper `datetime.ts` de StartER avec `VITE_TIMEZONE`.

### Erreurs de Fetch réseau pendant le SSR (`Failed to parse URL`)

**Symptôme** : le code côté serveur échoue avec `TypeError: Failed to parse URL from /api/items`.

**Cause** : un `fetch("/api/items")` relatif s'est exécuté en dehors d'une requête SSR, par exemple au niveau racine d'un module. Pendant une requête, `server.ts` patche `fetch` pour résoudre les URL relatives et transmettre les cookies, mais ce contexte n'existe pas au chargement d'un module.

**Solution** : appelez `fetch` depuis un loader, ou depuis un composant avec `use(getOrFetch(url))`, pour qu'il s'exécute pendant une requête.

## Bonnes pratiques

* Lisez le message d'erreur et le code de statut HTTP avant d'inspecter le code.
* Le terminal affiche souvent des informations plus détaillées que la console du navigateur, notamment la stack trace complète.
* Utilisez les erreurs TypeScript comme fil conducteur lors de la modification des types ou interfaces.

## Voir aussi

* [[Premiers exercices|premiers-exercices-fr-FR]]
* [[Gestion des erreurs|gestion-des-erreurs-fr-FR]]
* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
* [[Contrats et vérification|contrats-et-vérification-fr-FR]]
