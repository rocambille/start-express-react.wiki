Le cycle requête-réponse est au cœur de toute application web.
Dans StartER, il est pris en charge par une architecture unifiée combinant Express (API) et React (interface), le tout géré par [[un serveur unique]].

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

## Architecture du serveur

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

## Traitement des requêtes API

Les requêtes adressées à l'API (préfixées par `/api`) sont traitées par Express via un système de routage modulaire.
Chaque module est isolé dans `src/express/modules`, ce qui rend l'architecture facile à étendre.

### Routage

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

### Middlewares intermédiaires

Avant d'arriver à leur gestionnaire final, les requêtes traversent une chaine de middlewares :

* Limitation de débit (rate limiting) par IP
* Parsing JSON (`express.json()`)
* Vérification d'authentification via JWT
* Validation des données avec `Zod`
* ...

### Actions et réponses

Les gestionnaires de requêtes (actions) sont responsables du traitement final et de la génération des réponses :

```typescript
const add: RequestHandler = async (req, res) => {
  const insertId = await itemRepository.create(req.body);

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

## Traitement des requêtes de pages

Pour toutes les autres requêtes (celles qui ne visent pas `/api`), StartER utilise React en mode Server-Side Rendering (SSR) pour générer le HTML initial des pages.

### Processus du SSR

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

Voir le code complet pour les détails :

* [`entry-server.tsx`](https://github.com/rocambille/start-express-react/blob/main/src/entry-server.tsx)

### Hydratation côté client

Une fois le HTML initial chargé, le JavaScript client prend le relais : il réactive les composants React déjà présents dans la page et rend l'interface interactive.

```typescript
hydrateRoot(
  root,
  <StrictMode>
    <RouterProvider router={router} />
  </StrictMode>,
);
```

Cette hydratation utilise les données pré-chargées pendant le SSR pour éviter de refaire les requêtes initiales.

Voir le code complet pour les détails :

* [`entry-client.tsx`](https://github.com/rocambille/start-express-react/blob/main/src/entry-client.tsx)

## Où aller ensuite

Pour approfondir les aspects techniques du framework, consultez les pages suivantes :

* [[Database]]
* [[Express]]
* [[React]]
* [[Types]]

## Glossaire

| Terme | Définition |
|-------|-----------|
| **Action** | Fonction Express qui traite une requête et produit une réponse (équivalent d'un *controller* dans d'autres frameworks). |
| **CSP** | Content-Security-Policy — en-tête HTTP qui restreint les sources autorisées pour les scripts, styles et autres ressources. |
| **CSRF** | Cross-Site Request Forgery — attaque où un site malveillant exploite la session d'un utilisateur authentifié. |
| **Double-submit** | Pattern de protection CSRF où le client envoie le même jeton dans un cookie et un en-tête HTTP. |
| **Hydratation** | Phase côté client où React reprend le contrôle d'une page rendue par le serveur (SSR), en attachant les événements. |
| **JWT** | JSON Web Token — jeton signé qui atteste l'identité d'un utilisateur sans état côté serveur. |
| **Middleware** | Fonction intermédiaire dans Express qui traite la requête avant qu'elle n'atteigne l'action finale (ex. : validation, authentification). |
| **Module** | Unité fonctionnelle isolée dans `src/express/modules/` regroupant routes, actions, repository et validateur pour une entité donnée. |
| **Repository** | Classe d'accès aux données qui encapsule les requêtes SQL pour une entité (ex. : `itemRepository`). |
| **Soft delete** | Stratégie de suppression logique : l'enregistrement est marqué avec un `deleted_at` au lieu d'être physiquement supprimé. |
| **SSR** | Server-Side Rendering — le serveur génère le HTML de la page avant de l'envoyer au navigateur. |
| **Stateless** | Architecture sans état côté serveur : chaque requête contient toutes les informations nécessaires à son traitement. |
