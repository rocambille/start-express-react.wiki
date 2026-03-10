**Résumé** : Cette page détaille des concepts avancés du routage Express dans StartER, notamment la conversion des paramètres d'URL en objets métier et la validation des données entrantes.

## Manipulation et sécurité des requêtes

Le backend doit garantir que les données reçues via les requêtes HTTP (dans l'URL ou dans le corps de la requête) sont conformes aux attentes avant de les traiter. Les param converters simplifient la récupération des entités liées à l'URL, tandis qu'un outil comme Zod assure la validation stricte des données entrantes.

## Outils avancés d'Express

### Convertir des paramètres

StartER utilise les ["param converters" d'Express](https://expressjs.com/fr/5x/api.html#app.param), un mécanisme pratique pour transformer des identifiants d'URL en objets métier. Cette approche a deux avantages :

* Les ID invalides sont détectés immédiatement.
* Pas besoin de charger l'entité dans chaque route.

Le fichier [`itemParamConverter.ts`](https://github.com/rocambille/start-express-react/blob/main/src/express/modules/item/itemParamConverter.ts) montre comment implémenter cette fonctionnalité :

```typescript
import type { RequestParamHandler } from "express";

import itemRepository from "./itemRepository";

const convert: RequestParamHandler = async (req, res, next, itemId) => {
  const item = await itemRepository.read(+itemId);

  if (item == null) {
    res.sendStatus(req.method === "DELETE" ? 204 : 404);
    return;
  }

  req.item = item; // Store item in req to use it next

  next();
};

export default { convert };
```

Un mot sur TypeScript : le type `Request` de base dans Express ne définit pas de typage pour les propriétés "custom" comme `req.item`. Pour compléter le typage avec vos propriétés, nous vous recommandons d'étendre le type `Request` d'Express en utilisant la "fusion de déclarations" (*declaration merging* en anglais dans [le manuel](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#merging-interfaces)).

```typescript
import type { RequestParamHandler } from "express";

import itemRepository from "./itemRepository";

/* ************************************************************************ */

declare global {
  namespace Express {
    interface Request {
      item: Item; // Extends Request interface of Express
    }
  }
}

/* ************************************************************************ */

const convert: RequestParamHandler = async (req, res, next, itemId) => {
  // ...
};

export default { convert };
```

Pour activer le convertisseur, il suffit de l'associer au paramètre `itemId` dans `itemRoutes.ts` :

```typescript
import itemParamConverter from "./itemParamConverter";

itemRoutes.param("itemId", itemParamConverter.convert);
```

Ensuite, toute route contenant `:itemId` dans son chemin activera automatiquement le convertisseur. Par exemple :

```typescript
import itemParamConverter from "./itemParamConverter";

itemRoutes.param("itemId", itemParamConverter.convert);

/* ************************************************************************ */

itemRoutes.get("/api/items/:itemId", itemActions.read);

/* ************************************************************************ */
```

L'action `read` dans `itemActions.ts` peut alors accéder directement à l'objet `item` sans se soucier de la récupération ou de la validation :

```typescript
const read: RequestHandler = (req, res) => {
  res.json(req.item); // item is fetched and valid
};
```

### Valider les entrées

Avant d'enregistrer ou de modifier des données, il est essentiel de vérifier leur conformité. StartER s'appuie sur [Zod](https://zod.dev/) pour effectuer cette validation côté serveur.

Le fichier `itemValidator.ts` illustre notre approche :

```typescript
import type { RequestHandler } from "express";
import { type ZodError, z } from "zod";

/* ************************************************************************ */

// Validation schema

const itemDTOSchema = z.object({
  id: z.number().optional(),
  title: z.string().max(255),
  user_id: z.number(),
});

/* ************************************************************************ */

// Validation middleware

const validate: RequestHandler = (req, res, next) => {
  try {
    // Valider et transformer les données d'entrée
    req.body = itemDTOSchema.parse({
      ...req.body,
      user_id: Number(req.auth.sub),
    });

    next();
  } catch (err) {
    const { issues } = err as ZodError;

    res.status(400).json(issues);
  }
};

/* ************************************************************************ */

export default { validate };
```

Le middleware `validate` est ensuite utilisé dans les routes qui nécessitent une validation :

```typescript
import itemValidator from "./itemValidator";

itemRoutes.post(
  "/api/items",
  itemValidator.validate, itemActions.add
);
itemRoutes.put(
  "/api/items/:itemId",
  itemValidator.validate, itemActions.edit
);
```

Cette étape garantit que les données traitées par votre API sont cohérentes, sûres et conformes au modèle attendu.

## Bonnes pratiques et Cas d'usage

* **Validez systématiquement** : Ne faites jamais confiance aux données envoyées par le client. Passez toutes vos données via Zod avant de réaliser des opérations.
* **Fail fast** : Les param converters permettent de renvoyer une erreur 404 immédiatement si la ressource demandée n'existe pas, allégeant la charge du code au niveau des actions.

## Voir aussi

* [[Le cycle requête-réponse]]
* [[Sécurité]]
