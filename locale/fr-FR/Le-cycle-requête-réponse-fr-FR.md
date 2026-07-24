**Résumé** : Le cycle requête-réponse est au cœur de toute application web. Dans StartER, il est pris en charge par une architecture unifiée combinant Express (API) et React (interface), le tout géré par [[un serveur unique|un-serveur-unique-fr-FR]].

**Ce que vous apprendrez :**
- Tracer une requête du navigateur à la base de données et retour
- Identifier où les middleware s'exécutent dans le pipeline
- Connaître la différence entre les requêtes API et les requêtes de page SSR

## Vue d'ensemble

Lorsqu'un utilisateur interagit avec StartER, chaque action suit un enchaînement précis : de la requête du navigateur à la réponse rendue par le serveur.

1. Le navigateur envoie une **requête HTTP** au serveur unique (GET, POST, PUT, DELETE...)
2. Le serveur Express analyse et traite cette requête à travers une série de middlewares
3. Le contenu est généré selon le chemin correspondant : données JSON pour une API ou page HTML rendue côté serveur
4. Le serveur envoie une **réponse HTTP** au navigateur (contenant les données formatées en JSON ou la page HTML rendue)
5. Le client React s'hydrate (pour les pages web) et devient interactif

```text
┌──────────────┐     HTTP Request (1) ┌─────────────┐    Data Request     ┌─────────────┐
│              │───────────────────>  │             │───────────────────> │             │
│   Browser    │                      │   Express   │                     │  Database   │
│              │  <───────────────────│  Server (2) │  <──────────────────│             │
└──────────────┘    HTTP Response (4) └─────────────┘       Data (3a)     └─────────────┘
        ▲                                  ▲  │
        │                                  │  │
        │                        HTML (3b) │  ▼ Page Request
┌──────────────┐                      ┌─────────────┐
│              │                      │             │
│ React Client │  <────Hydration───── │  React SSR  │
│  (Browser)   │          (5)         │  (Server)   │
└──────────────┘                      └─────────────┘
```

Ce schéma illustre la circulation des données entre le navigateur, le serveur Express, la base de données et le moteur React SSR.

Le cycle peut varier selon le type de requête (API ou page) et l'état d'authentification de l'utilisateur.

## Implémentation dans StartER

### Architecture du serveur

Le fichier `server.ts` est le point d'entrée de l'application. Il configure un serveur Express unique, chargé à la fois de :

* servir les routes API
* rendre les pages React via le Server-Side Rendering (SSR).

```typescript
const app = express();

// Express API routes
app.use((await import("./src/express/routes")).default);

// Middleware "catch-all" for SSR
app.use(/(.*)/, async (req, res, next) => {
  // SSR logic...
});
```

### Traitement des requêtes API

Les requêtes adressées à l'API (préfixées par `/api`) sont traitées par Express via un système de routage modulaire.
Chaque module est isolé dans `src/express/modules`, ce qui rend l'architecture facile à étendre.

Pour une requête mutative authentifiée (par exemple `POST /api/items`), la requête traverse la chaîne de middlewares suivante :

```text
  POST /api/items
       │
       ▼
  ┌───────────────┐
  │ Rate Limiter  │─── 429 Too Many Requests
  └───────┬───────┘
          ▼
  ┌───────────────┐
  │ cookie-parser │─── Analyse __Host-auth, __Host-x-csrf-token
  └───────┬───────┘
          ▼
  ┌───────────────┐
  │  Vérif. CSRF  │─── 401 (cookie ≠ header)
  └───────┬───────┘
          ▼
  ┌───────────────┐
  │ express.json  │─── 400 (JSON malformé)
  └───────┬───────┘
          ▼
  ┌─────────────────┐
  │verifyAccessToken│─── 401 (JWT invalide/absent)
  │  → injecte      │
  │    req.me       │
  └───────┬─────────┘
          ▼
  ┌───────────────┐
  │  Validateur   │─── 400 (erreurs Zod)
  │  → assainit   │
  │    req.body   │
  └───────┬───────┘
          ▼
  ┌───────────────┐
  │    Action     │─── 201 Created
  │  (add item)   │    { insertId }
  └───────────────┘
```

#### Routage

Les routes sont organisées par modules dans le dossier `src/express/modules` pour être utilisées dans `src/express/routes.ts`. Cela pourrait ressembler à :

```typescript
/* ************************************************************************ */

import authRoutes from "./modules/auth/authRoutes";

router.use(authRoutes);

/* ************************************************************************ */

import itemRoutes from "./modules/item/itemRoutes";

router.use(itemRoutes);

/* ************************************************************************ */

import userRoutes from "./modules/user/userRoutes";

router.use(userRoutes);

/* ************************************************************************ */
```

> [!NOTE]
> Le fichier `src/express/routes.ts` fournit la fonction `importAndUse` qui combine `import()` dynamique et `router.use()`. Cela permet de garder le fichier de routes léger et de faciliter l'ajout ou le retrait de modules.
>
> ```typescript
> // Utilitaire pour importer dynamiquement un module et l'enregistrer sur le router
> const importAndUse = async (path: string) =>
>   router.use((await import(path)).default);
>
> await importAndUse("./modules/auth/authRoutes");
> await importAndUse("./modules/item/itemRoutes");
> await importAndUse("./modules/user/userRoutes");
> ```

Chaque module définit ses propres routes. Par exemple, pour le module `src/express/modules/item` dans `itemRoutes.ts` :

```typescript
const BASE_PATH = "/api/items";
const ITEM_PATH = "/api/items/:itemId";

router.get(BASE_PATH, itemActions.browse);
router.get(ITEM_PATH, itemActions.read);

router.post(BASE_PATH, itemValidator.validate, itemActions.add);

router.route(ITEM_PATH)
  .all(checkAccess)
  .put(itemValidator.validate, itemActions.edit)
  .delete(itemActions.destroy);
```

#### Middlewares intermédiaires

Avant d'arriver à leur action finale, les requêtes traversent une chaîne de middlewares :

* Limitation de débit (rate limiting) par IP
* Parsing JSON (`express.json()`)
* Vérification d'authentification via JWT
* Validation des données avec `Zod`
* ...

#### Actions et réponses

Les actions sont responsables du traitement final et de la génération des réponses :

```typescript
const add: RequestHandler = (req, res) => {
  const insertId = itemRepository.create(req.body);

  res.status(201).json({ insertId });
};

const read: RequestHandler = (req, res) => {
  res.json(req.item);
};
```

Les réponses à une requête d'API peuvent être :

* Des objets JSON (pour les requêtes GET et POST)
* Des codes de statut HTTP (pour les requêtes PUT et DELETE)
* Des codes d'erreur (400, 401, 403, 404...)

### Traitement des requêtes de pages

Pour toutes les autres requêtes (celles qui ne visent pas `/api`), StartER utilise React en mode Server-Side Rendering (SSR) pour générer le HTML initial des pages.

#### Processus du SSR

Le processus se déroule en 4 étapes dans `entry-server.tsx` :

1. Obtenir un contexte de routage
   ```typescript
   const context = await query(
     new Request(`${req.protocol}://${req.get("host")}${req.originalUrl}`),
   );
   ```

2. Créer un routeur statique pour le SSR
   ```typescript
   const router = createStaticRouter(dataRoutes, context);
   ```

3. Faire le rendu avec `StaticRouterProvider`
   ```typescript
   const { pipe } = renderToPipeableStream(
     <StrictMode>
       <StaticRouterProvider router={router} context={context} />
     </StrictMode>,
   );
   ```

4. Envoyer la réponse HTML au client
   ```typescript
   res.status(200).set("Content-Type", "text/html; charset=utf-8");
   res.write(htmlStart);
   // ...
   pipe(transformStream);
   ```

Ces quatre étapes aboutissent à une page HTML complète envoyée au navigateur, prête à être "réhydratée" côté client.

> [!NOTE]
> Voir le [code complet](https://github.com/rocambille/start-express-react/blob/main/src/entry-server.tsx) pour les détails.

#### Hydratation côté client

Une fois le HTML initial chargé, le JavaScript client prend le relais : il réactive les composants React déjà présents dans la page et rend l'interface interactive.

```tsx
hydrateRoot(
  root,
  <StrictMode>
    <RouterProvider router={router} />
  </StrictMode>,
);
```

Cette hydratation utilise les données pré-chargées pendant le SSR pour éviter de refaire les requêtes initiales.

> [!NOTE]
> Voir le [code complet](https://github.com/rocambille/start-express-react/blob/main/src/entry-client.tsx) pour les détails.

## Bonnes pratiques et cas d'usage

* **Gardez les actions légères** : déléguez la logique métier aux services ou aux repositories.
* **Comprendre le modèle I/O** : StartER utilise l'API synchrone de SQLite pour les appels à la base de données (pas de `async`/`await` nécessaire pour les requêtes). Utilisez les opérations asynchrones uniquement pour les ressources réellement asynchrones (par exemple, les appels vers des API externes ou l'envoi d'e-mails).

## Voir aussi

* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
* [[Un serveur unique|un-serveur-unique-fr-FR]]
