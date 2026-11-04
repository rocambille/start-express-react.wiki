**Résumé** : Pour bien démarrer avec StartER, voici quelques exercices pratiques à réaliser après l'installation.

**Ce que vous apprendrez :**
- Créer un endpoint API Express avec un test
- Créer une page React avec routage
- Connecter le frontend au backend
- Modifier une ressource existante sur toute la stack
- Mettre à jour les tests pour qu'ils reflètent vos modifications

## Les objectifs

Ces exercices vous permettront de vérifier que votre environnement est fonctionnel et d'expérimenter les principes essentiels du framework, du routage Express à l'intégration React.

## Réaliser les exercices

### Exercice 1 : Hello API

Commençons par un *endpoint* minimaliste qui renvoie le message "hello, world!". Cet exercice valide votre installation et introduit les bases du routage avec Express.

**Étape 1 : écrire le test en premier**

Créez un dossier `hello` dans `src/express/modules`. Ensuite, créez un fichier `hello.test.ts` à l'intérieur pour définir ce que nous attendons de notre API *avant* de la construire :

```typescript
import express from "express";
import request from "supertest";

import routes from "../../routes";

const app = express();
app.use(routes);

describe("Hello API", () => {
  it("should return hello world", async () => {
    const response = await request(app).get("/api/hello");

    expect(response.status).toBe(200);
    expect(response.body).toEqual({ message: "hello, world!" });
  });
});
```

**Le test va échouer** car la route n'existe pas encore

Ouvrez un terminal dans le dossier racine de l'application et exécutez la commande suivante :

```bash
npm run test
```

L'échec en image :

<img width="868" height="464" alt="Test Files 1 failed" src="https://github.com/user-attachments/assets/6daf48bc-4c96-4498-9297-0b7e1cd14f31" />

C'est la première étape du Développement Piloté par les Tests (Test-Driven Development ou TDD).

**Étape 2 : créer un fichier de routes**

Maintenant, faisons passer le test. Créez un fichier `helloRoutes.ts` dans le dossier `src/express/modules/hello` avec le contenu suivant :

```typescript
import { type RequestHandler, Router } from "express";

const router = Router();

/* ************************************************************************ */

const sayHello: RequestHandler = (_req, res) => {
  res.json({ message: "hello, world!" });
};

/* ************************************************************************ */

router.get("/api/hello", sayHello);

/* ************************************************************************ */

export default router;
```

**Étape 3 : intégrer le module dans les routes principales**

Modifiez le fichier `src/express/routes.ts` en ajoutant votre nouveau module à la fin du fichier :

```typescript
// ...

/* ************************************************************************ */

import helloRoutes from "./modules/hello/helloRoutes";

router.use(helloRoutes);

/* ************************************************************************ */

export default router;
```

**Étape 4 : vérifier l'endpoint**

Exécutez `npm run test` à nouveau. Le test devrait maintenant passer !
Vous pouvez également redémarrer votre serveur si nécessaire et visiter http://localhost:5173/api/hello dans votre navigateur. Vous devriez voir la réponse JSON.

🎉 Si tout fonctionne, félicitations : votre première route Express est opérationnelle !

> [!WARNING]
> **À propos des tests de mutation (POST, PUT, DELETE)** : le test ci-dessus utilise une requête `GET`, qui fonctionne sans configuration particulière. Si vous essayez de tester une requête `POST`, `PUT` ou `DELETE`, vous obtiendrez une erreur `401 Unauthorized`. C'est parce que StartER protège les routes de mutation avec des **jetons CSRF**. Vous apprendrez comment gérer cela dans [[Créer ses premiers tests|créer-ses-premiers-tests-fr-FR]]. Pour l'instant, restez sur des requêtes `GET` dans vos tests.

### Exercice 2 : créer une page "À propos"

Passons maintenant au côté client : nous allons créer une page et la relier au système de routage de React Router.

**Étape 1 : créer un composant de page**

Créez un fichier `About.tsx` dans le dossier `src/react/components` :

```tsx
function About() {
  return (
    <>
      <h1>À propos</h1>
      <p>StartER rocks !</p>
    </>
  );
}

export default About;
```

**Étape 2 : ajouter la route dans le fichier `routes.tsx`**

Modifiez le fichier `src/react/routes.tsx` pour intégrer votre nouvelle page :

```tsx
// ...

import About from "./components/About";

// ...

import "./index.css";

const routes: RouteObject[] = [
  {
    // ...
    children: [
      {
        errorElement: <ErrorPage />,
        children: [
          {
            index: true,
            element: <Home />,
          },
          {
            path: "/about",
            element: <About />,
          },
          // ...
        ],
      },
    ],
  },
];

export default routes;
```

**Étape 3 : mettre à jour la navigation**

Modifiez le composant `NavBar` pour inclure un lien vers votre nouvelle page. Ouvrez le fichier `src/react/components/NavBar.tsx` et ajoutez un nouvel élément à la navigation :

```jsx
<nav>
  <ul>
    {link("/", "Home")}
    {link("/about", "About")}
    { /* ... */ }
  </ul>
</nav>
```

**Étape 4 : tester la page**

Visitez http://localhost:5173/about dans votre navigateur (vous devrez peut-être lancer `npm run dev` dans un terminal si ce n'est pas déjà fait). Vous devriez voir votre nouvelle page. Si vous n'êtes pas connecté, le formulaire de connexion s'affiche à la place : connectez-vous d'abord (voir [[Installation|installation-fr-FR]]), ou rendez la page publique (voir [[Recettes|recettes-fr-FR#montrer-une-page-aux-visiteurs-non-connectés]]).

🎉 Si la page s'affiche correctement, vous venez de valider le routage côté client et l'intégration d'un composant autonome.

### Exercice 3 : connecter le frontend au backend

Dans ce dernier exercice, nous allons relier le frontend et le backend : la page React affichera le message renvoyé par votre API Express.

**Étape 1 : ajouter la fonctionnalité de fetch à `About.tsx`**

Modifiez le composant `About.tsx` pour y ajouter un appel au endpoint `/api/hello` :

```tsx
import { use } from "react";

import { getOrFetch } from "../helpers/cache";

function About() {
  const { message } = use(getOrFetch<{ message: string }>("/api/hello"));

  return (
    <>
      <h1>À propos</h1>
      <p>StartER rocks !</p>
      <p>Message de l'API : "{message}"</p>
    </>
  );
}

export default About;
```

> [!NOTE]
> **Comment fonctionne `getOrFetch()`** : `getOrFetch()` est un utilitaire qui effectue un appel API et stocke le résultat en mémoire. Si la même URL est demandée à nouveau, il retourne le résultat stocké au lieu de faire un nouvel appel réseau. Le hook `use()` de React lit le résultat et suspend le composant jusqu'à l'arrivée des données. Vous trouverez une explication complète dans [[Comment les données circulent|comment-les-données-circulent-fr-FR]].

**Étape 2 : tester l'intégration**

Rechargez la page http://localhost:5173/about. Vous devriez maintenant voir le message "hello, world!" récupéré depuis votre API.

🎉 Si vous voyez le message "hello, world!" dans votre navigateur, votre intégration est réussie.
Vous venez de réaliser une boucle complète entre le client React et le serveur Express !

### Exercice 4 : étendre une ressource existante

Maintenant que vous savez connecter le frontend au backend, entraînons-nous à modifier une ressource existante. Nous allons ajouter un champ `description` à la ressource `item`. Cet exercice vous fait traverser un cycle complet de modification : base de données → types → backend → frontend.

**Étape 1 : mettre à jour le schéma de base de données**

Ouvrez `src/database/schema.sql` et ajoutez une colonne `description` à la table `item` :

```sql
create table item (
  id integer primary key not null,
  title varchar(255) not null,
  description text default '',
  created_at datetime default (strftime('%Y-%m-%dT%H:%M:%SZ')),
  deleted_at datetime default null,
  user_id integer not null,
  foreign key(user_id) references user(id) on delete cascade
);
```

Puis réinitialisez la base de données pour appliquer le changement :

```bash
npm run database:reset
```

> [!CAUTION]
> Vous serez invité à confirmer l'écrasement de la base de données. Cette commande efface toutes les données existantes. En phase de prototypage, c'est attendu et sans danger.

**Étape 2 : mettre à jour le schéma source unique de vérité (`itemSchemas.ts`)**

Ouvrez `src/express/modules/item/itemSchemas.ts` et ajoutez `description` à `ItemSchema` :

```typescript
export const ItemSchema = z.object({
  id: z.number(),
  title: z.string().max(255),
  description: z.string().max(1000).optional().default(""),
  user_id: z.number(),
});
```

Puisque `Item` est directement inféré depuis `ItemSchema` (`export type Item = z.infer<typeof ItemSchema>`) et réexporté dans `src/types/index.d.ts`, le type global `Item` et le schéma dérivé `ItemDTOSchema` se mettent à jour automatiquement !

**Étape 3 : mettre à jour le repository**

Ouvrez `src/express/modules/item/itemRepository.ts`. Vous devez modifier deux choses :

1. Les requêtes SQL dans `find` et `findAll` pour inclure la nouvelle colonne :
    ```sql
    select id, title, description, user_id from item where ...
    ```

2. Les méthodes `create` et `update` pour gérer `description` :
    ```typescript
    create(item: ItemDTOWithUserId): Item["id"] {
      const result = database
        .prepare("insert into item (title, description, user_id) values (?, ?, ?)")
        .run(item.title, item.description, item.user_id);

      return Number(result.lastInsertRowid);
    }

    update(item: Item): boolean {
      const result = database
        .prepare(
          "update item set title = ?, description = ?, user_id = ? where id = ? and deleted_at is null",
        )
        .run(item.title, item.description, item.user_id, item.id);

      return result.changes > 0;
    }
    ```

> [!NOTE]
> `itemRepository.ts` importe directement `ItemSchema` depuis `./itemSchemas` pour valider les lignes SQL via `ItemSchema.parse(row)`, la validation de sortie est donc automatiquement mise à jour.

**Étape 4 : mettre à jour le formulaire React et les composants**

Ouvrez `src/react/components/item/ItemForm.tsx` et effectuez les modifications suivantes :

1. Ajoutez `description` au type `ItemFormValues` (`Pick<Item, "title" | "description">`) et au schéma de validation Zod côté client (`ItemFormSchema`).
2. Déclarez un ID unique pour le champ en utilisant `useId()` (ex. : `const descriptionId = useId()`).
3. Ajoutez un `<label>` et un `<input>` pour le champ `description` dans le formulaire.

> [!NOTE]
> `Object.fromEntries(formData)` dans l'action du formulaire extrait automatiquement tous les champs du formulaire par leur attribut `name`, donc aucune modification de l'extraction de `FormData` n'est nécessaire.

N'oubliez pas de mettre à jour `ItemCreate.tsx` pour fournir une valeur initiale par défaut pour `description` dans `newItem` (ex. : `description: ""`).

**Étape 5 : vérifier le résultat**

Lancez le serveur de développement (`npm run dev`) et testez le cycle complet :

1. Créez un nouvel item avec une description
2. Vérifiez que la description apparaît sur la page de détail
3. Modifiez l'item et changez la description

🎉 Si tout fonctionne, félicitations ! Vous venez de réaliser un cycle complet de modification sur toute la stack : **base de données → types → backend → frontend**.

> [!TIP]
> Remarquez comment TypeScript vous a guidé tout au long du processus. Après avoir changé le type `Item`, le compilateur vous a indiqué exactement quels fichiers devaient être mis à jour. C'est la puissance des types partagés dans StartER.

### Exercice 5 : réparer les tests cassés

Si vous exécutez `npm run test` après l'exercice 4, vous verrez que les tests échouent. C'est normal ! Les tests ne connaissent pas encore le nouveau champ `description`. Cet exercice vous apprend à maintenir les tests en phase avec votre code.

**Étape 1 : comprendre pourquoi les tests échouent**

Exécutez les tests :

```bash
npm run test
```

Les erreurs pointent vers les **contrats** (`tests/contracts/items.ts`) et les **fixtures** (`tests/fixtures/items.ts`). Ces fichiers définissent les données de test et les comportements attendus de l'API. Ils ne connaissent pas encore le champ `description`.

> [!NOTE]
> Dans StartER, les **fixtures** (`tests/fixtures/`) sont des objets TypeScript immuables et figés (`firstItem`, `secondItem`) représentant des entités de test connues. Chaque fichier de fixtures exporte également une fonction de seed (`seedItems`) utilisée par le lanceur de tests pour alimenter une base SQLite propre en mémoire avant d'exécuter les tests de contrat. Comme le schéma de base de données a été modifié à l'exercice 4, les objets fixtures et la requête `INSERT` du seeder doivent tous deux être mis à jour.

**Étape 2 : mettre à jour les fixtures**

Ouvrez `tests/fixtures/items.ts`. Vous devez ajouter le champ `description` à chaque item et mettre à jour la requête d'insertion dans `seedItems` :

```typescript
export const firstItem: Item = Object.freeze({
  id: 1,
  title: "Stuff",
  description: "This is stuff",
  user_id: standardUser.id,
});

export const secondItem: Item = Object.freeze({
  id: 2,
  title: "Doodads",
  description: "These are doodads",
  user_id: userWithAvatar.id,
});

export const allItems: Item[] = Object.freeze([
  firstItem,
  secondItem,
]) as Item[];

export const seedItems = (db: DatabaseSync) => {
  const insertItem = db.prepare(
    "insert into item(id, title, description, user_id) values(?, ?, ?, ?)",
  );
  for (const item of allItems) {
    insertItem.run(item.id, item.title, item.description, item.user_id);
  }
};
```

**Étape 3 : mettre à jour les contrats**

Ouvrez `tests/contracts/items.ts`. Vous devez ajouter `description` dans le `body` de chaque requête qui envoie des données (les cas `create` et `edit`). Dans `edit.success`, utilisez la description de la fixture : le formulaire d'édition en est pré-rempli, c'est donc elle qu'il envoie. Voici le fichier complet mis à jour :

```typescript
import { allItems, firstItem } from "../fixtures/items";
import { standardUser, userWithAvatar } from "../fixtures/users";

export default (<Contract>{
  browse: {
    method: "get",
    path: "/api/items",
    cases: {
      success: {
        request: { headers: { Range: "items=0-9" } },
        response: {
          status: 206,
          body: allItems,
          headers: {
            "content-range": `items 0-${allItems.length - 1}/${allItems.length}`,
          },
        },
      },
      no_range: {
        request: {},
        response: { status: 400, body: {} },
      },
      out_of_range: {
        specialPath: "/api/items",
        request: { headers: { Range: "items=9999-9999" } },
        response: {
          status: 416,
          body: {},
          headers: { "content-range": `items */${allItems.length}` },
        },
      },
    },
  },
  create: {
    method: "post",
    path: "/api/items",
    cases: {
      success: {
        request: {
          body: { title: "new title", description: "" },
          jwtPayload: { sub: standardUser.id },
        },
        response: { status: 201, body: { insertId: expect.any(Number) } },
      },
      bad_request: {
        request: { body: {}, jwtPayload: { sub: standardUser.id } },
        response: { status: 400, body: expect.any(Array) },
      },
      unauthorized: {
        request: {
          body: { title: "new title", description: "" },
          jwtPayload: null,
        },
        response: { status: 401, body: {} },
      },
    },
  },
  delete: {
    method: "delete",
    path: `/api/items/${firstItem.id}`,
    cases: {
      success: {
        request: { jwtPayload: { sub: standardUser.id } },
        response: { status: 204, body: {} },
      },
      unauthorized: {
        request: { jwtPayload: null },
        response: { status: 401, body: {} },
      },
      forbidden: {
        request: { jwtPayload: { sub: userWithAvatar.id } },
        response: { status: 403, body: {} },
      },
      not_found: {
        specialPath: `/api/items/${NaN}`,
        request: { jwtPayload: { sub: standardUser.id } },
        response: { status: 204, body: {} },
      },
    },
  },
  edit: {
    method: "put",
    path: `/api/items/${firstItem.id}`,
    cases: {
      success: {
        request: {
          body: { title: "updated title", description: firstItem.description },
          jwtPayload: { sub: firstItem.user_id },
        },
        response: { status: 204, body: {} },
      },
      forbidden: {
        request: {
          body: { title: "updated title", description: "" },
          jwtPayload: { sub: userWithAvatar.id },
        },
        response: { status: 403, body: {} },
      },
      not_found: {
        specialPath: `/api/items/${NaN}`,
        request: {
          body: { title: "updated title", description: "" },
          jwtPayload: { sub: standardUser.id },
        },
        response: { status: 404, body: {} },
      },
    },
  },
  read: {
    method: "get",
    path: `/api/items/${firstItem.id}`,
    cases: {
      success: {
        request: {},
        response: { status: 200, body: firstItem },
      },
      not_found: {
        specialPath: `/api/items/${NaN}`,
        request: {},
        response: { status: 404, body: {} },
      },
    },
  },
});
```

**Étape 4 : mettre à jour les tests unitaires de composants**

`tests/react/components/item/ItemForm.test.tsx` passe une `defaultValue` au formulaire. Ajoutez-y le nouveau champ :

```tsx
<ItemForm defaultValue={{ title: "", description: "" }} action={() => {}}>
```

Si votre contrat spécifie une valeur personnalisée pour la description (ex. : `description: "new description"` au lieu de `""`), les tests de composants comme `tests/react/components/item/ItemCreate.test.tsx` et `ItemEdit.test.tsx` devront simuler la saisie utilisateur dans ce nouveau champ :

```typescript
await user.type(
  screen.getByLabelText(/description/i),
  String(requestValue("items", "create", "success", "description")),
);
```

**Étape 5 : relancer les tests**

```bash
npm run test
npm run types:check
```

🎉 Si tous les tests passent, félicitations ! Vous avez compris le rôle des contrats et des fixtures dans le système de vérification de StartER.

> [!TIP]
> Les contrats sont la **source de vérité** de l'API. En les mettant à jour *avant* ou *juste après* votre implémentation, vous gardez une documentation vivante qui vérifie automatiquement votre code.

### Félicitations !

Vous avez complété les exercices d'introduction à StartER ! Vous savez :

1. Créer un endpoint API avec Express
2. Créer une page React et la relier au routeur
3. Connecter le frontend au backend pour afficher des données dynamiques
4. Modifier une ressource existante sur toute la stack
5. Mettre à jour les tests pour qu'ils reflètent vos modifications

## Bonnes pratiques et cas d'usage

* **Procédez par étapes** : testez chaque partie (backend isolé, puis frontend isolé) avant de tenter de les connecter. Cela facilite grandement le débogage en cas de problème de récupération des données.
* **Laissez TypeScript vous guider** : quand vous modifiez un type partagé, suivez les erreurs du compilateur. Elles vous montrent chaque fichier à mettre à jour.

## Voir aussi

* [[Structure des répertoires|structure-des-répertoires-fr-FR]]
* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
* [[Dépannage|dépannage-fr-FR]]
