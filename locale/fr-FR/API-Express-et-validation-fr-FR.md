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
  user_id: z.number(),
});

export default createValidator(itemDTOSchema, (req) => ({
  ...req.body,
  // Injection de données serveur de confiance (ID de l'utilisateur connecté)
  user_id: req.me.id,
}));
```

#### Pourquoi utiliser cette factory ?
* **Assainissement** : `req.body` est remplacé par le résultat de `schema.parse()`. Seuls les champs définis dans le schéma sont conservés.
* **Formatage** : Zod peut transformer les types (ex : string en number).
* **Fail fast** : si les données sont invalides, le serveur renvoie immédiatement un `400 Bad Request` avec le détail des erreurs Zod.
* **Données de confiance** : le second argument optionnel permet de "fusionner" les données du client avec des données serveur (comme `req.me.id`).

> [!NOTE]
> **Comprendre le flux d'extraction** : le second argument de `createValidator` est une **fonction d'extraction** qui s'exécute *avant* la validation Zod. Le flux est :
>
> 1. `extract(req)` fusionne `req.body` avec des données serveur de confiance (ex : `user_id: req.me.id`)
> 2. `schema.safeParse(extractedData)` valide le résultat *fusionné*
>
> Le schéma Zod valide donc `user_id` même s'il a été écrasé par le serveur. C'est intentionnel : le schéma valide la *forme complète des données* qui seront transmises au repository, pas uniquement les entrées du client. Si vous retiriez `user_id` du schéma, Zod le supprimerait lors de l'assainissement et le repository recevrait un objet incomplet.
>
> ```text
> Le client envoie :  { title: "Mon item", user_id: 999 }
>                           ↓
> extract(req) :      { title: "Mon item", user_id: req.me.id }  ← écrasement
>                           ↓
> safeParse() :       valide { title: string, user_id: number }  ← forme complète
>                           ↓
> req.body =          { title: "Mon item", user_id: 42 }  ← assaini et de confiance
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

## Bonnes pratiques

* **Validez systématiquement** : ne faites jamais confiance aux données envoyées par le client.
* **Injection serveur** : préférez injecter l'ID de l'utilisateur (`req.me.id`) dans le validateur plutôt que de le recevoir du client.
* **Idempotence** : le convertisseur renvoie `204` sur un `DELETE` si la ressource n'existe plus, assurant qu'une suppression répétée ne provoque pas d'erreur 404 inutile.

## Voir aussi

* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
* [[Composants et hooks React|composants-et-hooks-react-fr-FR]]
* [[Créer ses premiers tests|créer-ses-premiers-tests-fr-FR]]
