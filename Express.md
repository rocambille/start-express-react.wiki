Express est un framework web minimaliste et versatile. Dans StartER, Express sert de support pour créer une API web.

```js
import express from "express";

const app = express();
const port = 5173;

app.get("/api", (req, res) => {
  res.send("hello, world!");
});

app.listen(port, () => {
  console.info(`Listening on http://localhost:${port}`);
});
```

## Créer des routes

## Faire un module

Utiliser les routes d'un module dans `src/express/routes.ts` :

```typescript
// ...

import itemRoutes from "./modules/item/itemRoutes";

router.use(itemRoutes);

// ...
```

Créer une route dans `src/express/modules/itemRoutes.ts` :

```typescript
// ...

import itemActions from "./modules/item/itemActions";

const BASE_PATH = "/api/items";

router.get(BASE_PATH, itemActions.browse);

// ...
```

Définir une action dans `src/express/modules/item/itemActions.ts` :

```typescript
import type { RequestHandler } from "express";

import itemRepository from "./itemRepository";

const browse: RequestHandler = async (_req, res) => {
  const items = await itemRepository.readAll();

  res.json(items);
};

export default { browse };
```

Accéder aux données dans `src/express/modules/item/itemRepository.ts` :

```typescript
import databaseClient, {
  type Result,
  type Rows,
} from "../../../database/client";

class ItemRepository {
  async readAll() {
    const [rows] = await databaseClient.query<Rows>("select * from item");

    return rows as Item[];
  }
}

export default new ItemRepository();
```

### Convertir des paramètres

### Valider les entrées

Voir aussi :

* [[Database]]