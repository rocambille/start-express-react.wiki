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

Visitez http://localhost:5173/about dans votre navigateur. Vous devriez voir votre nouvelle page.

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
> **Comment fonctionne `getOrFetch()`** : `getOrFetch()` est un petit utilitaire qui effectue un appel API et stocke le résultat en mémoire. Si la même URL est demandée à nouveau, il retourne le résultat stocké au lieu de faire un nouvel appel réseau. Le hook `use()` de React lit le résultat et suspend le composant jusqu'à l'arrivée des données. Vous trouverez une explication complète dans [[Comment les données circulent|comment-les-données-circulent-fr-FR]].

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
  created_at datetime default current_timestamp,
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

**Étape 2 : mettre à jour le type partagé**

Ouvrez `src/types/index.d.ts` et ajoutez `description` au type `Item` :

```typescript
type Item = {
  id: RowId;
  title: string;
  description: string;
  user_id: RowId;
};
```

Après la sauvegarde et selon la configuration de votre éditeur, TypeScript signalera peut-être des erreurs partout où `Item` est utilisé sans le nouveau champ. C'est le système de types qui travaille pour vous : il sert de checklist de tous les fichiers à mettre à jour.

**Étape 3 : mettre à jour le repository**

Ouvrez `src/express/modules/item/itemRepository.ts`. Vous devez modifier trois choses :

1. Le schéma Zod de sortie :
    ```typescript
    const itemSchema: z.ZodType<Item> = z.object({
      id: z.number(),
      title: z.string(),
      description: z.string(),
      user_id: z.number(),
    });
    ```

2. Les requêtes SQL dans `find` et `findAll` pour inclure la nouvelle colonne :
    ```sql
    select id, title, description, user_id from item where ...
    ```

3. Les méthodes `create` et `update` pour gérer `description` :
    ```typescript
    create(item: Omit<Item, "id">): RowId {
      const result = database
        .prepare("insert into item (title, description, user_id) values (?, ?, ?)")
        .run(item.title, item.description, item.user_id);

      return Number(result.lastInsertRowid);
    }
    ```

**Étape 4 : mettre à jour le validateur**

Ouvrez `src/express/modules/item/itemValidator.ts` et ajoutez `description` au schéma DTO :

```typescript
const itemDTOSchema = z.object({
  title: z.string().max(255),
  description: z.string().max(1000).optional().default(""),
});
```

**Étape 5 : mettre à jour le formulaire React**

Ouvrez `src/react/components/item/ItemForm.tsx` et ajoutez un champ pour la description. Vous devrez aussi mettre à jour le schéma Zod et l'extraction du `FormData` dans l'`action` du formulaire.

**Étape 6 : vérifier le résultat**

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

**Étape 2 : mettre à jour les fixtures**

Ouvrez `tests/fixtures/items.ts` et ajoutez le champ `description` à chaque item :

```typescript
export const allItems: Item[] = [
  {
    id: 1,
    title: "Stuff",
    description: "",
    user_id: fooUser.id,
  },
  {
    id: 2,
    title: "Doodads",
    description: "",
    user_id: barUser.id,
  },
];
```

**Étape 3 : mettre à jour les contrats**

Ouvrez `tests/contracts/items.ts`. Vous devez ajouter `description` dans le `body` de chaque requête qui envoie des données (les cas `create` et `edit`). Voici le fichier complet mis à jour :

```typescript
import { allItems } from "../fixtures/items";
import { barUser, fooUser } from "../fixtures/users";

export default (<Contract>{
  browse: {
    method: "get",
    path: "/api/items",
    cases: {
      success: {
        request: {},
        response: { status: 200, body: allItems },
      },
    },
  },
  create: {
    method: "post",
    path: "/api/items",
    cases: {
      success: {
        request: {
          body: { title: "new title", description: "new description" },
          jwtPayload: { sub: fooUser.id },
        },
        response: { status: 201, body: { insertId: expect.any(Number) } },
      },
      bad_request: {
        request: { body: {}, jwtPayload: { sub: fooUser.id } },
        response: { status: 400, body: expect.any(Array) },
      },
      unauthorized: {
        request: { body: { title: "new title", description: "new description" }, jwtPayload: null },
        response: { status: 401, body: {} },
      },
    },
  },
  delete: {
    method: "delete",
    path: `/api/items/${allItems[0].id}`,
    cases: {
      success: {
        request: { jwtPayload: { sub: fooUser.id } },
        response: { status: 204, body: {} },
      },
      unauthorized: {
        request: { jwtPayload: null },
        response: { status: 401, body: {} },
      },
      forbidden: {
        request: { jwtPayload: { sub: barUser.id } },
        response: { status: 403, body: {} },
      },
      not_found: {
        specialPath: `/api/items/${NaN}`,
        request: { jwtPayload: { sub: fooUser.id } },
        response: { status: 204, body: {} },
      },
    },
  },
  edit: {
    method: "put",
    path: `/api/items/${allItems[0].id}`,
    cases: {
      success: {
        request: {
          body: { title: "updated title", description: "updated description" },
          jwtPayload: { sub: allItems[0].user_id },
        },
        response: { status: 204, body: {} },
      },
      forbidden: {
        request: {
          body: { title: "updated title", description: "updated description" },
          jwtPayload: { sub: barUser.id },
        },
        response: { status: 403, body: {} },
      },
      not_found: {
        specialPath: `/api/items/${NaN}`,
        request: {
          body: { title: "updated title", description: "updated description" },
          jwtPayload: { sub: fooUser.id },
        },
        response: { status: 404, body: {} },
      },
    },
  },
  read: {
    method: "get",
    path: `/api/items/${allItems[0].id}`,
    cases: {
      success: {
        request: {},
        response: { status: 200, body: allItems[0] },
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

**Étape 4 : relancer les tests**

```bash
npm run test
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
