Express est un framework web minimaliste et versatile permettant le développement de serveurs. Voici un exemple de code pour mesurer si vous êtes à l'aise avec l'outil :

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

Si vous visualisez le message "hello, world!" retourné dans une réponse HTTP, vous maitrisez les bases du framework.

Sinon, nous vous recommandons de revoir la [documentation d'Express](https://expressjs.com/fr/starter/hello-world.html) avant d'aller plus loin. Plus particulièrement, assurez-vous d'être à l'aise sur [le routage dans Express](https://expressjs.com/fr/starter/basic-routing.html).

## Créer des routes

Dans le code proposé de base, la création du [[serveur unique|Un serveur unique]] de StartER utilise les routes définies dans le fichier `src/express/routes.ts`.

```typescript
const app = express();

// ...

app.use((await import("./src/express/routes")).default);

// ...
```

Le fichier `src/express/routes.ts` déclare et exporte une instance de `express.Router`.

```typescript
import { Router } from "express";

const router = Router();

// ...

export default router;
```

Vous pouvez définir des routes avec cet mini-application `router` comme s'il s'agissait de l'application principale.

Une route Express "simple" associe une méthode HTTP (`get`, `post`...), un chemin d'URL et une fonction de rappel (un *callback* en anglais).

```typescript
router.get("/api", (req, res) => { /* ... */ });
/*      ↓     ↓         ↓
     method  path    callback
*/
```

Le callback `(req, res) => { /* ... */ }` est une fonction ayant accès à l'objet requête (`req`) et à l'objet réponse (`res`) dans [[le cycle requête-réponse]] de l'application. Cette fonction peut :

* Exécuter du code,
* Apporter des modifications aux objets requête et réponse,
* Terminer le cycle requête-réponse.

Par exemple, pour terminer le cycle en envoyant une réponse "hello, world!" :

```typescript
import { Router } from "express";

const router = Router();

/* ************************************************************************ */

router.get("/api", (req, res) => {
  res.send("hello, world!");
});

/* ************************************************************************ */

export default router;
```

<table>
<tr align="center">
<td>
Méthode
</td>
<td>
Chemin
</td>
<td>
Callback
</td>
</tr>
<tr>
<td>
<pre>
router.<mark> get </mark>("/api",(req, res) => {
  res.send("hello, world!");
});
</pre>
</td>
<td>
<pre>
router.get(<mark> "/api" </mark>,(req, res) => {
  res.send("hello, world!");
});
</pre>
</td>
<td>
<pre>
router.get("/api",<mark> (req, res) => {
  res.send("hello, world!");
} </mark>);
</pre>
</td>
</tr>
</table>

Dans cet exemple, le *callback* est inséré directement dans la déclaration de la route.

De façon alternative, vous pouvez séparer la déclaration du *callback* et la déclaration de la route.

```typescript
import { type RequestHandler, Router } from "express";

const router = Router();

/* ************************************************************************ */

// Callback declaration

const sendHelloWorld: RequestHandler = (req, res) => {
  res.send("hello, world!");
};

// Route declaration

router.get("/api", sendHelloWorld);

/* ************************************************************************ */

export default router;
```

Séparer les déclarations permet de déplacer le code des *callbacks* dans des fichiers séparés, et de garder uniquement les déclarations des routes dans le fichier `routes.ts` : un fichier = une responsabilité.

```typescript
import { type RequestHandler, Router } from "express";

const router = Router();

/* ************************************************************************ */

// Callback import

import { sendHelloWorld } from "./path/to/module";

// Route declaration

router.get("/api", sendHelloWorld);

/* ************************************************************************ */

export default router;
```

C'est le fondement de la création de modules dans la partie Express de StartER.

## Créer un module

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