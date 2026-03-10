**Résumé** : Pour accéder à la base de données, StartER adopte le *pattern Repository*. Ce modèle encapsule les requêtes SQL dans des classes dédiées et fournit une interface claire pour effectuer les opérations CRUD.

## Séparer l'accès aux données

Cela permet de séparer le code SQL du reste de l'application et de faciliter la maintenance, les tests et l'évolution du modèle. L'ensemble des communications avec une table spécifique doit passer par son Repository.

## Implémentation du Repository

Un exemple d'implémentation est proposé dans `src/express/modules/item/itemRepository.ts`.

```typescript
import databaseClient, {
  type Result,
  type Rows,
} from "../../../database/client";

class ItemRepository {
  // The C of CRUD - Create operation
  async create(item: Omit<Item, "id">) {
    const [result] = await databaseClient.query<Result>(
      "insert into item (title, user_id) values (?, ?)",
      [item.title, item.user_id],
    );

    return result.insertId;
  }

  // The Rs of CRUD - Read operations
  async read(byId: number): Promise<Item | null> {
    const [rows] = await databaseClient.query<Rows>(
      "select id, title, user_id from item where id = ? and deleted_at is null",
      [byId],
    );

    if (rows[0] == null) {
      return null;
    }

    const { id, title, user_id } = rows[0];

    return { id, title, user_id };
  }

  // ...
}

export default new ItemRepository();
```

Ainsi, chaque module Express peut disposer de son propre repository, ce qui garantit une organisation claire et extensible du code.

Un mot sur TypeScript : la méthode `databaseClient.query` est générique pour toutes les requêtes SQL. Pour permettre à TypeScript d'inférer le type du retour, vous devez préciser si votre requête produit des lignes (requête avec `select` : utilisez `databaseClient.query<Rows>`) ou un résultat d'opération (requête avec `insert`, `update` ou `delete` : utilisez `databaseClient.query<Result>`).

### Utilisation dans Express (Actions)

Une action Express gère le cycle requête/réponse et fait appel au repository pour la donnée.

```typescript
import itemRepository from "./itemRepository";

const browse = async (req, res) => {
  const items = await itemRepository.readAll();
  res.json(items);
};

export default { browse };
```

Toutes les actions des items et le repository complet (lié à la base de données) sont disponibles dans les fichiers suivants :

* [itemActions.ts](https://github.com/rocambille/start-express-react/blob/main/src/express/modules/item/itemActions.ts)
* [itemRepository.ts](https://github.com/rocambille/start-express-react/blob/main/src/express/modules/item/itemRepository.ts)

### Aller plus loin : pagination

Le repository propose une pagination intégrée via `readAll(limit, offset)` :

```typescript
async readAll(limit: number, offset: number): Promise<Item[]> {
  const [rows] = await databaseClient.query<Rows>(
    "select id, title, user_id from item where deleted_at is null limit ? offset ?",
    [limit, offset],
  );

  return rows.map<Item>(({ id, title, user_id }) => ({
    id,
    title,
    user_id,
  }));
}
```

L'action `browse` dans `itemActions.ts` utilise un `offset` calculé depuis le paramètre de requête `?start=` :

```typescript
const offset = Number(req.query.start ?? "0");

const items = await itemRepository.readAll(10, offset);
```

> [!TIP]
> Ce mécanisme de pagination basique est suffisant pour démarrer. Pour des cas plus avancés, vous pouvez ajouter un compteur total, un tri configurable, ou une pagination par curseur.

### Aller plus loin : suppression douce (soft delete)

StartER utilise une stratégie de **suppression douce** (soft delete) : les enregistrements ne sont pas physiquement supprimés de la base, mais marqués avec un timestamp `deleted_at`.

Le repository propose trois méthodes complémentaires :

| Méthode         | Comportement                                                    |
|-----------------|-----------------------------------------------------------------|
| `softDelete`    | Marque l'enregistrement comme supprimé (`deleted_at = now()`)   |
| `softUndelete`  | Restaure un enregistrement supprimé (`deleted_at = null`)       |
| `hardDelete`    | Supprime **définitivement** l'enregistrement de la base         |

```typescript
async softDelete(id: number) {
  const [result] = await databaseClient.query<Result>(
    "update item set deleted_at = now() where id = ?",
    [id],
  );
  return result.affectedRows;
}
```

Les requêtes de lecture (`readAll`, `read`) filtrent automatiquement les enregistrements supprimés grâce à la clause `WHERE deleted_at IS NULL`.

> [!IMPORTANT]
> Par défaut, l'action `destroy` dans `itemActions.ts` utilise `softDelete`. Pour supprimer définitivement un enregistrement, utilisez `hardDelete` en connaissance de cause.

## Bonnes pratiques et Cas d'usage

* **Typage strict des requêtes** : Utilisez les génériques de `databaseClient.query` (`<Rows>` ou `<Result>`) pour garantir un typage TypeScript robuste.
* **Pagination par défaut** : Pensez à limiter vos requêtes SQL pour éviter de surcharger l'application sur de grandes tables.
* **Privilégier le Soft Delete** : Garder un historique avec `deleted_at` sécurise la donnée et simplifie les restaurations si un utilisateur fait une erreur.

## Voir aussi

* [[Database]]
* [[Créer sa première ressource]]
