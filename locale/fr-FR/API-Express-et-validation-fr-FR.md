**Résumé** : Cette page détaille des concepts avancés du routage Express dans StartER, notamment l'usage de factories pour simplifier la conversion des paramètres d'URL et la validation des données avec Zod.

**Ce que vous apprendrez :**
- Structurer les routes, actions et validateurs Express
- Comprendre comment les données de requête sont extraites et validées
- Utiliser le pattern param converter pour la recherche de ressources

## Manipulation et sécurité des requêtes

Le backend doit garantir que les données reçues via les requêtes HTTP sont conformes aux attentes avant de les traiter. Pour réduire le code répétitif (boilerplate), StartER fournit deux utilitaires dans `src/express/helpers` : `createParamConverter` et `createValidator`.

### Convertir des paramètres (`createParamConverter`)

Les "param converters" transforment un paramètre d'URL (comme `:itemId`) en un objet métier complet (une entité) chargé depuis la base de données.

Le fichier [`itemParamConverter.ts`](https://github.com/rocambille/start-express-react/blob/main/src/express/modules/item/itemParamConverter.ts) utilise la factory `createParamConverter` :

```typescript
import { createParamConverter } from "../../helpers/paramConverter";
import itemRepository from "./itemRepository";

export default createParamConverter(itemRepository, "item");
```

Cette simple ligne de code :
1. Déclare que nous voulons convertir un paramètre en utilisant `itemRepository`.
2. Indique que l'entité trouvée sera injectée dans `req.item`.
3. Gère automatiquement les erreurs : si l'ID n'existe pas, il renvoie un `404 Not Found` (ou `204 No Content` pour une requête `DELETE`).

#### Typage TypeScript
Pour que `req.item` soit reconnu par TypeScript, nous étendons l'interface `Request` :

```typescript
declare global {
  namespace Express {
    interface Request {
      item: Item;
    }
  }
}
```

### Schémas comme source unique de vérité & Validation des entrées (`createValidator`)

StartER centralise les schémas par module dans `*Schemas.ts` (source unique de vérité) et exporte les handlers middlewares dans `*Validators.ts`.

Les schémas maîtres des entités (ex: `ItemSchema`) définissent les propriétés et règles de validation de l'entité. Les schémas DTO d'entrée (ex: `ItemDTOSchema`) en sont dérivés via `.omit()` :

Exemple dans `itemSchemas.ts` :

```typescript
import { z } from "zod";

export const ItemSchema = z.object({
  id: z.number(),
  title: z.string().max(255),
  user_id: z.number(),
});

export const ItemDTOSchema = ItemSchema.omit({ id: true, user_id: true });
```

Puis dans `itemValidators.ts` :

```typescript
import { createValidator } from "../../helpers/validation";
import { ItemDTOSchema } from "./itemSchemas";

const add = createValidator(
  { body: ItemDTOSchema },
  { inject: (req) => ({ user_id: req.me.id }) }
);

const edit = createValidator(
  { body: ItemDTOSchema },
  { inject: (req) => ({ id: req.item.id, user_id: req.me.id }) }
);

export default { add, edit };
```

#### Fonctionnalités de la factory
* Nettoyage automatique : `req.body` contient le résultat de `schema.parse()`, ce qui élimine les champs non déclarés.
* Conversion de type : Zod transforme si besoin certains types (comme une chaîne en nombre).
* Réponse `400 Bad Request` envoyée immédiatement dès qu'une donnée invalide est détectée, avec le détail des erreurs.
* Injection de contexte : l'option `inject` permet de fusionner les données validées avec des valeurs côté serveur comme `req.me.id` (provenant de `req.me` défini par `verifyAccessToken`) et `req.item.id` (provenant de `req.item` défini par `itemParamConverter`).

> [!NOTE]
> **Comprendre le flux d'injection** : l'option optionnelle `inject` fournit une **fonction d'injection** qui s'exécute *après* la validation Zod. Le flux est :
>
> 1. `schema.safeParse(req.body)` valide les données envoyées par le client (ex : `{ title: string }`)
> 2. le résultat validé est fusionné avec le résultat de `inject(req)` (ex : `{ id: req.item.id, user_id: req.me.id }`)
> 3. `req.body` est remplacé par le résultat de la fusion `{ id: 1, title: "Mon item", user_id: 42 }`
>
> Le schéma Zod définit ainsi *uniquement* ce que le client transmet. Les champs serveur de confiance comme `id` et `user_id` sont injectés en toute sécurité sans polluer le schéma contrat du client.
>
> ```text
> Le client envoie :      { title: "Mon item" } ← entrées client
>                                 ↓
> schema.safeParse():     valide { title: string } ← entrées client validées
>                                 ↓
> merge avec inject(req): { id: req.item.id, title: "Mon item", user_id: req.me.id } ← injection serveur
>                                 ↓
> req.body devient :      { id: 1, title: "Mon item", user_id: 42 } ← assaini & de confiance
> ```

## Utilisation dans les routes

L'association de ces outils permet de garder des routes et des actions lisibles :

```typescript
// src/express/modules/item/itemRoutes.ts
itemRoutes.param("itemId", itemParamConverter.convert);

itemRoutes.post("/api/items", itemValidators.add, itemActions.add);
itemRoutes.put("/api/items/:itemId", itemValidators.edit, itemActions.edit);
```

Grâce à cette structure, l'action `edit` reçoit un objet `Item` complet et de confiance dans `req.body` :

```typescript
// src/express/modules/item/itemActions.ts
const edit: RequestHandler = (req, res) => {
  itemRepository.update(req.body);

  res.sendStatus(204);
};
```

## Tableau de référence de l'API

StartER fournit 4 modules natifs (`health`, `auth`, `user`, `item`). Le tableau ci-dessous liste l'ensemble des points d'entrée HTTP, méthodes, exigences d'authentification, en-têtes CSRF, données attendues et codes de statut.

| Module | Méthode | Route HTTP | Auth | CSRF | Payload Requête (JSON) | Statut Succès | Corps Réponse |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **health** | `GET` | `/api/health` | Non | Non | *Aucun* | `200 OK` | `{ hello: "world" }` |
| | `POST` | `/api/health` | Non | Oui | `{ ...customJson }` | `200 OK` | Miroir du JSON d'entrée |
| | `DELETE` | `/api/health` | Non | Oui | *Aucun* | `204 No Content` | *Vide* |
| **auth** | `POST` | `/api/auth/magic-link` | Non | Oui | `{ email: string }` | `204 No Content` | *Vide* + Envoi email |
| | `POST` | `/api/auth/verify` | Non | Oui | `{ token: string }` | `201 Created` | Objet `User` + Cookie |
| | `POST` | `/api/auth/logout` | Non | Oui | *Aucun* | `204 No Content` | *Vide* + Cookie effacé |
| **user** | `GET` | `/api/users/me` | Oui | Non | *Aucun* | `200 OK` | Objet `User` |
| | `PUT` | `/api/users/me` | Oui | Oui | `{ email: string, name: string }` | `204 No Content` | *Vide* |
| | `DELETE` | `/api/users/me` | Oui | Oui | *Aucun* | `204 No Content` | *Vide* |
| | `POST` | `/api/users/me/avatar` | Oui | Oui | `multipart/form-data` (champ `avatar`) | `201 Created` | `{ avatar_url: string }` |
| | `DELETE` | `/api/users/me/avatar` | Oui | Oui | *Aucun* | `204 No Content` | *Vide* |
| | `GET` | `/uploads/avatars/:filename` | Oui | Non | *Aucun* | `200 OK` | Fichier image |
| **item** | `GET` | `/api/items` | Non | Non | `Range: items=début-fin` (en-tête) | `206 Partial Content` (`200 OK` avec `[]` si la collection est vide) | Tranche `Item[]` + en-tête `Content-Range` |
| | `POST` | `/api/items` | Oui | Oui | `{ title: string }` | `201 Created` | `{ insertId: number }` |
| | `GET` | `/api/items/:itemId` | Non | Non | *Aucun* | `200 OK` | Objet `Item` |
| | `PUT` | `/api/items/:itemId` | Oui | Oui | `{ title: string }` | `204 No Content` | *Vide* |
| | `DELETE` | `/api/items/:itemId` | Oui | Oui | *Aucun* | `204 No Content` | *Vide* |

> [!TIP]
> **Contrats d'API exécutables** : Le comportement décrit dans ce tableau est contrôlé par des tests de contrat automatisés définis dans [`tests/contracts/`](https://github.com/rocambille/start-express-react/tree/main/tests/contracts). L'exécution de `npm run test` lance ces contrats sur l'implémentation.
>
> **Tester avec Postman ou curl** : Consultez la page [[Dépannage|dépannage-fr-FR]] pour obtenir un guide récapitulatif des en-têtes requis (`Range`, `X-CSRF-Token`, cookies).

## Bonnes pratiques

* Validez les données entrantes du client avant tout traitement.
* Injectez les identifiants utilisateur (`req.me.id`) côté serveur plutôt que de faire confiance aux paramètres fournis par le client.
* Les convertisseurs gèrent l'idempotence des requêtes `DELETE` en retournant `204` si la ressource ciblée est déjà absente.

## Voir aussi

* [[Composants et hooks React|composants-et-hooks-react-fr-FR]]
* [[Créer ses premiers tests|créer-ses-premiers-tests-fr-FR]]
* [[Dépannage|dépannage-fr-FR]]
