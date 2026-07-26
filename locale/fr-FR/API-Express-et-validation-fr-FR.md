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

### Valider les entrées (`createValidator`)

Avant de modifier des données, StartER utilise [Zod](https://zod.dev/) via la factory `createValidator` pour valider et assainir `req.body`.

Exemple dans `itemValidator.ts` :

```typescript
import { z } from "zod";
import { createValidator } from "../../helpers/validation";

const itemDTOSchema = z.object({
  title: z.string().max(255),
});

export default createValidator(itemDTOSchema, {
  inject: (req) => ({
    user_id: req.me.id, // Injection de données serveur de confiance
  }),
});
```

#### Pourquoi utiliser cette factory ?
* **Assainissement** : `req.body` est remplacé par le résultat de `schema.parse()`. Seuls les champs définis dans le schéma sont conservés.
* **Formatage** : Zod peut transformer les types (ex : string en number).
* **Fail fast** : si les données sont invalides, le serveur renvoie immédiatement un `400 Bad Request` avec le détail des erreurs Zod.
* **Données de confiance** : l'option `inject` permet de "fusionner" les entrées client validées avec le contexte serveur de confiance (comme `req.me.id`).

> [!NOTE]
> **Comprendre le flux d'injection** : l'option optionnelle `inject` fournit une **fonction d'injection** qui s'exécute *après* la validation Zod. Le flux est :
>
> 1. `schema.safeParse(req.body)` valide les données envoyées par le client (ex : `{ title: string }`)
> 2. le résultat validé est fusionné avec le résultat de `inject(req)` (ex : `{ user_id: req.me.id }`)
> 3. `req.body` est remplacé par le résultat de la fusion `{ title: "Mon item", user_id: 42 }`
>
> Le schéma Zod définit ainsi *uniquement* ce que le client transmet. Les champs serveur de confiance comme `user_id` sont injectés en toute sécurité sans polluer le schéma contrat du client.
>
> ```text
> Le client envoie :      { title: "Mon item" } ← entrées client
>                                 ↓
> schema.safeParse():     valide { title: string } ← entrées client validées
>                                 ↓
> merge avec inject(req): { title: "Mon item", user_id: req.me.id } ← injection serveur
>                                 ↓
> req.body devient :      { title: "Mon item", user_id: 42 } ← assaini & de confiance
> ```

## Utilisation dans les routes

L'association de ces outils permet de garder les routes et les actions extrêmement propres :

```typescript
// src/express/modules/item/itemRoutes.ts
itemRoutes.param("itemId", itemParamConverter.convert);

itemRoutes.post("/api/items", itemValidator.validate, itemActions.add);
itemRoutes.put("/api/items/:itemId", itemValidator.validate, itemActions.edit);
```

Grâce à cette structure, l'action `edit` peut supposer que `req.item` existe et que `req.body` est parfaitement valide et typé :

```typescript
// src/express/modules/item/itemActions.ts
const edit: RequestHandler = (req, res) => {
  const item = { ...req.body, id: req.item.id };

  itemRepository.update(item);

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
| **auth** | `POST` | `/api/auth/magic_link` | Non | Oui | `{ email: string }` | `204 No Content` | *Vide* + Envoi email |
| | `POST` | `/api/auth/verify` | Non | Oui | `{ token: string }` | `201 Created` | Objet `User` + Cookie |
| | `POST` | `/api/auth/logout` | Oui | Oui | *Aucun* | `204 No Content` | *Vide* + Cookie effacé |
| **user** | `GET` | `/api/users/me` | Oui | Non | *Aucun* | `200 OK` | Objet `User` |
| | `PUT` | `/api/users/me` | Oui | Oui | `{ email: string, name: string }` | `204 No Content` | *Vide* |
| | `DELETE` | `/api/users/me` | Oui | Oui | *Aucun* | `204 No Content` | *Vide* |
| **item** | `GET` | `/api/items` | Oui | Non | *Aucun* | `200 OK` | Tableau `Item[]` |
| | `POST` | `/api/items` | Oui | Oui | `{ title: string }` | `201 Created` | `{ insertId: number }` |
| | `GET` | `/api/items/:itemId` | Oui | Non | *Aucun* | `200 OK` | Objet `Item` |
| | `PUT` | `/api/items/:itemId` | Oui | Oui | `{ title: string }` | `204 No Content` | *Vide* |
| | `DELETE` | `/api/items/:itemId` | Oui | Oui | *Aucun* | `204 No Content` | *Vide* |

> [!TIP]
> **Contrats d'API exécutables** : Ce tableau est continuellement vérifié par des tests de contrat automatisés définis dans [`tests/express/contracts.ts`](https://github.com/rocambille/start-express-react/blob/main/tests/express/contracts.ts). L'exécution de `npm run test` valide ces contrats pour garantir une synchronisation parfaite entre la documentation et le code.

## Bonnes pratiques

* **Validez systématiquement** : ne faites jamais confiance aux données envoyées par le client.
* **Injection serveur** : préférez injecter l'ID de l'utilisateur (`req.me.id`) dans le validateur plutôt que de le recevoir du client.
* **Idempotence** : le convertisseur renvoie `204` sur un `DELETE` si la ressource n'existe plus, assurant qu'une suppression répétée ne provoque pas d'erreur 404 inutile.

## Voir aussi

* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
* [[Composants et hooks React|composants-et-hooks-react-fr-FR]]
* [[Créer ses premiers tests|créer-ses-premiers-tests-fr-FR]]
