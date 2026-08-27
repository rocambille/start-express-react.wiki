**Résumé** : Ce tutoriel vous guide dans la création d'une ressource complète (un "item") métier, depuis la réception de la requête par le backend jusqu'à la création de l'interface utilisateur sur le frontend.

**Ce que vous apprendrez :**
- Concevoir une table de base de données pour une nouvelle ressource
- Construire un module Express complet (routes, actions, repository, validateur)
- Créer des composants React CRUD connectés à votre API
- Utiliser `make:clone` pour créer un nouveau module

## Le concept de ressource

Dans le développement web moderne, une **ressource** représente une entité métier (un utilisateur, un article, un produit, ou n'importe quel *item*). La gestion de cette ressource implique de créer des points d'accès sur le serveur (via une API) et des vues correspondantes côté client (via des composants React) pour permettre les opérations de création, lecture, mise à jour et suppression (CRUD).

## Partie 1 : la base de données avec SQLite

Dans notre architecture "Zéro-Config" avec [SQLite](https://www.sqlite.org/index.html), lorsque vous ajoutez une nouvelle ressource, la première chose à faire est de définir sa table dans la base de données.

1. **Mise à jour du schéma** : ouvrez le fichier `src/database/schema.sql` et ajoutez la déclaration `CREATE TABLE` pour votre nouvelle ressource.
2. **Mise à jour des données (optionnel)** : si vous le souhaitez, vous pouvez ajouter quelques données de test (appelées *fixtures* ou *seeds* dans d'autres écosystèmes) dans `src/database/seeder.sql`.
3. **Réinitialisation** : pour que votre fichier local `database.sqlite` prenne en compte ces modifications, exécutez la commande suivante dans votre terminal :

```bash
npm run database:reset
```

> [!TIP]
> 🤖 **Raccourci IA** : au lieu d'écrire le SQL à la main, demandez à votre agent IA : "Crée une déclaration `CREATE TABLE` pour une ressource `task` avec `title`, `description` et `user_id`. Ajoute-la à `schema.sql` et lance `npm run database:reset`."

> [!TIP]
> Cela fonctionne parfaitement pendant la phase de prototypage. Si vous déployez ensuite votre application en production, les modifications de schéma sont gérées différemment. Voir [[Migrations de base de données|migrations-de-base-de-données-fr-FR]].

> [!CAUTION]
> Attention, cette commande réinitialise complètement votre base de données locale. Toutes les données existantes seront effacées et remplacées par celles du `seeder.sql`.

## Partie 2 : le backend avec Express

Dans StartER, le serveur principal (dans le fichier `server.ts`) repose sur la définition des routes dans le fichier `src/express/routes.ts`.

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

Vous pouvez définir des routes avec cette mini-application `router`, exactement comme avec l'application principale.

Une route Express "simple" associe une méthode HTTP (`get`, `post`...), un chemin d'URL et une fonction de rappel (*callback* en anglais).

```typescript
router.get("/api", (req, res) => { /* ... */ });
/*      ↓     ↓         ↓
     method  path    callback
*/
```

Le callback `(req, res) => { /* ... */ }` est une fonction ayant accès à l'objet requête (`req`) et à l'objet réponse (`res`) dans [[le cycle requête-réponse|le-cycle-requête-réponse-fr-FR]] de l'application. Cette fonction peut :

* Exécuter du code,
* Apporter des modifications aux objets requête et réponse,
* Terminer le cycle requête-réponse.

De façon alternative, vous pouvez séparer la déclaration du *callback* et la déclaration de la route. Séparer les déclarations permet de déplacer le code des *callbacks* dans des fichiers séparés, et de garder uniquement les déclarations des routes dans le fichier `routes.ts` : un fichier = une responsabilité.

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

Cette pratique est le fondement de la construction de modules dans la partie Express de StartER.

### Créer un module

Express est un framework minimaliste qui n'impose pas d'organisation particulière des fichiers. Dans StartER, nous avons choisi de cadrer la partie Express avec une *architecture modulaire*.

---

**L'architecture modulaire consiste à regrouper les fonctionnalités par thématique, chaque module étant autonome et dédié à une ressource précise.**

---

Le plus souvent, une thématique correspond à une *ressource servie par l'API web*. Par exemple, recréons ensemble un module pour une ressource `item` (dans cet exemple, un *item* est un objet fictif avec un titre : le module `item` est proposé de base dans le code de StartER). La première étape est de créer un dossier `item` dans le dossier `src/express/modules`. La deuxième étape est de créer un "sous-fichier" de routes dans notre dossier `item` :

```text
src/express
├── routes.ts
└── modules
    └── item
        └── itemRoutes.ts
```
> [!TIP]
> **Convention de nommage des fichiers** : StartER présente les modules Express avec un nommage en camelCase (`itemActions.ts`, `itemRepository.ts`) par souci de simplicité et de clarté pédagogique. Cependant, sur des projets plus vastes, les développeurs peuvent adopter une convention en notation pointée (`item.actions.ts`, `item.repository.ts`), qui active le regroupement automatique des fichiers dans l'arborescence d'IDE comme VS Code.

Le fichier `itemRoutes.ts` est le point d'entrée du module `item`: il doit déclarer et exporter un *router* isolé pour les routes des "items".

```typescript
import { Router } from "express";

const itemRoutes = Router();

// ...

export default itemRoutes;
```

Vous pouvez alors utiliser ce module `item` dans `src/express/routes.ts` :

```typescript
// ...

import itemRoutes from "./modules/item/itemRoutes";

router.use(itemRoutes);

// ...
```

À ce stade, le module `item` va se construire de manière "libre" en ajoutant tout ce qui est nécessaire aux routes des items. Au bout de quelques fichiers, cela pourrait donner un dossier `item` comme celui-ci :

```text
src/express
├── routes.ts
└── modules
    └── item
        ├── itemActions.ts
        ├── itemParamConverter.ts
        ├── itemRepository.ts
        ├── itemRoutes.ts
        └── itemValidators.ts
```

La manière "libre" dépend de vos propres pratiques et habitudes, et un module n'est pas obligé de ressembler à un autre. Quelques habitudes qui peuvent justifier d'ajouter un fichier dans un module (liste non-exhaustive) :

* Un fichier = une responsabilité. C'est le principe de base qui pourra vous guider dans vos choix.
* Isoler une fonctionnalité réutilisable entre plusieurs modules.
* Répéter une construction d'un module similaire.

---

**Faites des modules jusqu'à trouver une organisation qui vous parle.**

**Faites confiance à votre logique... et laissez-vous inspirer par celles des autres.**

---

💡 Pour créer un nouveau module Express à partir du module `item`, utilisez le script de clonage :

```bash
npm run make:clone -- src/express/modules/item src/express/modules/post Item Post
```

Ce script duplique tous les fichiers du module et remplace automatiquement les identifiants `Item` par `Post`. Vous obtenez ainsi un module Express complet prêt à personnaliser.

> [!IMPORTANT]
> **N'oubliez pas d'enregistrer vos routes !**
> La commande a créé les fichiers, mais votre application ne les connaît pas encore. Vous devez importer et utiliser vos nouvelles routes dans le fichier `src/express/routes.ts`.

> [!TIP]
> 🤖 **Raccourci IA** : `make:clone` est le meilleur moyen de donner le bon contexte à un agent IA. Prompt : "Clone le module `item` vers `post` via la CLI, puis implémente les requêtes SQL dans `postRepository.ts` pour correspondre au nouveau schéma."

> [!IMPORTANT]
> **Comprendre le mur d'authentification**
> Le fichier `itemRoutes.ts` utilise un pattern appelé "mur d'authentification" : un seul appel `router.use()` qui sépare les routes publiques (au-dessus) des routes authentifiées (en dessous).
>
> ```typescript
> // Routes publiques : pas d'authentification requise
> router.get(BASE_PATH, itemActions.browse);
> router.get(ITEM_PATH, itemActions.read);
>
> // ── Mur d'authentification ──────────────────────
> router.use(BASE_PATH, authActions.verifyAccessToken);
>
> // Routes authentifiées : tout ce qui suit nécessite une connexion
> router.post(BASE_PATH, itemValidators.add, itemActions.add);
> ```
>
> Quand vous clonez un module, ce mur est peut-être déjà en place. Si vous ajoutez de nouvelles routes, assurez-vous de les placer **au-dessus** du mur (accès public) ou **en dessous** (accès authentifié). Une route placée en dessous du mur et appelée sans token valide pour `verifyAccessToken` renverra `401 Unauthorized`.

### Isoler des actions

Une fois les routes en place, il est temps d'isoler la logique métier dans des actions réutilisables.

Pour vous partager notre logique, quand nous avons construit notre module `item`, nous avons créé un premier fichier à côté de `itemRoutes.ts` : un fichier `itemActions.ts` pour déclarer les **actions** utilisées par les routes des "items".

```typescript
const browse = (req, res) => {
  const items = /* we will tackle this next */;

  res.json(items);
};

export default { browse };
```

L'action `browse` est une action importable et utilisable dans `itemRoutes.ts` :

```typescript
import { Router } from "express";

const itemRoutes = Router();

/* ************************************************************************ */

import itemActions from "./modules/item/itemActions";

itemRoutes.get("/api/items", itemActions.browse);

/* ************************************************************************ */

export default itemRoutes;
```

Cette approche rend votre code plus lisible et facilite le test des actions indépendamment des routes.

Un mot sur TypeScript : pour permettre l'inférence de type sur les objets `req` et `res`, nous vous recommandons de typer votre action avec le type `RequestHandler` d'Express.

```typescript
import type { RequestHandler } from "express";

const browse: RequestHandler = (req, res) => {
  const items = /* we will tackle this next */;

  res.json(items);
};

export default { browse };
```

> 👉 Pour accéder et manipuler les données dans vos actions, consultez : [[Le pattern Repository|le-pattern-repository-fr-FR]] et [[API Express et validation|api-express-et-validation-fr-FR]].

## Partie 3 : le frontend avec React

Une fois l'API prête, il faut construire l'interface.

StartER propose des exemples de composants pour manipuler des items (un *item* est ici un objet fictif avec un titre) :

* le composant `<ItemList>` affiche une liste d'items,
* le composant `<ItemShow>` affiche un item en lecture seule et un formulaire de suppression `<ItemDeleteForm>`,
* le composant `<ItemEdit>` affiche un formulaire `<ItemForm>` pour modifier un item,
* le composant `<ItemCreate>` affiche un formulaire `<ItemForm>` pour créer un item.

Ces composants forment un <abbr title="Create Read Update Delete">CRUD</abbr> pour les items, car ils fournissent les interfaces graphiques pour créer, lire, mettre à jour et supprimer des items.

Enfin, un fichier `index.tsx` définit les routes liées aux items.

```tsx
import type { RouteObject } from "react-router";

import ItemCreate from "./ItemCreate";
import ItemEdit from "./ItemEdit";
import ItemList from "./ItemList";
import ItemShow from "./ItemShow";

export const itemRoutes: RouteObject[] = [
  {
    path: "/items/new",
    element: <ItemCreate />,
  },
  {
    path: "/items/:id/edit",
    element: <ItemEdit />,
  },
  {
    path: "/items",
    element: <ItemList />,
  },
  {
    path: "/items/:id",
    element: <ItemShow />,
  },
];
```

Les composants de ce CRUD se trouvent dans les sous-dossiers `item` du dossier `src/react/components`.

```text
src/react
├── routes.tsx
└── components
    └── item
        ├── index.tsx
        ├── ItemCreate.tsx
        ├── ItemDeleteForm.tsx
        ├── ItemEdit.tsx
        ├── ItemForm.tsx
        ├── ItemList.tsx
        └── ItemShow.tsx
```

C'est une manière de faire proposée en exemple : vous êtes libres de l'adapter ou d'organiser vos composants d'une manière complètement différente.

Pour créer un nouveau module React à partir du module `item`, utilisez le script de clonage :

```bash
npm run make:clone -- src/react/components/item src/react/components/post Item Post
```

> [!TIP]
> 🤖 **Raccourci IA** : une fois cloné, demandez à votre IA : "Mets à jour les composants React dans `src/react/components/post` pour utiliser l'endpoint `/api/posts` et afficher les nouveaux champs de la base de données."

> [!IMPORTANT]
> **N'oubliez pas d'enregistrer vos routes !**
> La commande a créé les fichiers, mais votre application ne les connaît pas encore. Vous devez ajouter vos nouvelles routes dans le tableau exporté par le fichier `src/react/routes.tsx` pour les rendre accessibles.

### List

Objectifs :

* afficher la page courante des items.
* fournir un lien d'accès vers la page *Show* de chaque item.
* fournir un lien d'accès vers la page *Create*.

```tsx
import { use } from "react";
import { Link, useSearchParams } from "react-router";

import { getOrFetch, parseContentRangeTotal } from "../../helpers/cache";
import Pagination from "../Pagination";

const PAGE_SIZE = 10;

function ItemList() {
  const [searchParams] = useSearchParams();
  const page = Number(searchParams.get("page")) || 1;
  const start = (page - 1) * PAGE_SIZE;
  const end = start + PAGE_SIZE - 1;

  const { items, total } = use(
    getOrFetch<{
      items: Item[];
      total: number;
    }>("/api/items", {
      headers: { Range: `items=${start}-${end}` },
      parse: async (res) => ({
        items: await res.json(),
        total: parseContentRangeTotal(res.headers.get("Content-Range")),
      }),
    }),
  );

  return (
    <>
      <h1>Items</h1>
      <Link to="/items/new">Add</Link>
      <ul>
        {items.map((item) => (
          <li key={item.id}>
            <Link to={`/items/${item.id}`}>{item.title}</Link>
          </li>
        ))}
      </ul>
      <Pagination total={total} pageSize={PAGE_SIZE} currentPage={page} />
    </>
  );
}

export default ItemList;
```

> Voir [[Pagination|pagination-fr-FR]] pour une explication détaillée de la conception `Range` / `Content-Range` et des options de `getOrFetch`.

### Show

Objectifs :

* afficher les détails de l'item courant (le titre).
* fournir un lien d'accès vers la page *Edit* pour l'item.
* afficher le formulaire de suppression.

```tsx
import { use } from "react";
import { Link, useParams } from "react-router";

import { getOrFetch } from "../../helpers/cache";
import ItemDeleteForm from "./ItemDeleteForm";

function ItemShow() {
  const { id } = useParams();

  const item = use(getOrFetch<Item>(`/api/items/${id}`));

  return (
    <>
      <h1>{item.title}</h1>
      <Link to={`/items/${item.id}/edit`}>Edit</Link>
      <ItemDeleteForm />
    </>
  );
}

export default ItemShow;
```

> [!NOTE]
> `useParams()` lit l'id dans l'adresse courante (`/items/:id`).

### Delete

Objectifs :

* afficher le formulaire de suppression.
* déclencher l'action de suppression à la soumission.

```tsx
import { useNavigate, useParams } from "react-router";

import { useMutate } from "../../helpers/mutate";

function ItemDeleteForm() {
  const mutate = useMutate();
  const navigate = useNavigate();

  const { id } = useParams();

  const deleteItem = async () => {
    await mutate(`/api/items/${id}`, "delete", null, [
      "/api/items",
      `/api/items/${id}`,
    ]);

    navigate("/items");
  };

  return (
    <form action={deleteItem}>
      <button type="submit">Delete</button>
    </form>
  );
}

export default ItemDeleteForm;
```

### Create & Edit

Objectifs pour la page *Create* :

* afficher le formulaire.
* créer un nouvel item "vide".

```tsx
import { useNavigate } from "react-router";

import { useMutate } from "../../helpers/mutate";
import ItemForm from "./ItemForm";

function ItemCreate() {
  const mutate = useMutate();
  const navigate = useNavigate();

  const newItem = {
    title: "",
  };

  const addItem = async (partialItem: Omit<Item, "id" | "user_id">) => {
    await mutate("/api/items", "post", partialItem, ["/api/items"]);

    navigate("/items");
  };

  return (
    <ItemForm defaultValue={newItem} action={addItem}>
      <button type="submit">Add</button>
    </ItemForm>
  );
}

export default ItemCreate;
```

Objectifs pour la page *Edit* :

* afficher le formulaire.
* passer l'item existant fourni par l'API (`getOrFetch("/api/items/:id")`).

```tsx
import { use } from "react";
import { useNavigate, useParams } from "react-router";

import { getOrFetch } from "../../helpers/cache";
import { useMutate } from "../../helpers/mutate";
import ItemForm from "./ItemForm";

function ItemEdit() {
  const mutate = useMutate();
  const navigate = useNavigate();
  const { id } = useParams();

  const editItem = async (partialItem: Omit<Item, "id" | "user_id">) => {
    await mutate(`/api/items/${id}`, "put", partialItem, [
      "/api/items",
      `/api/items/${id}`,
    ]);

    navigate(`/items/${id}`);
  };

  const item = use(getOrFetch<Item>(`/api/items/${id}`));

  return (
    <ItemForm defaultValue={item} action={editItem}>
      <button type="submit">Edit</button>
    </ItemForm>
  );
}

export default ItemEdit;
```

Le même composant `ItemForm` est utilisé pour les 2 pages. Les props permettent de :

* l'alimenter avec un nouvel item ou un item existant,
* choisir l'action à déclencher à la soumission.

```tsx
import { type PropsWithChildren, useId, useState } from "react";
import { z } from "zod";
import type { $ZodIssue as ZodIssue } from "zod/v4/core";
import { FormError, hasError } from "../FormError";

const itemSchema = z.object({
  title: z.string().min(1, "Le titre est requis"),
});

interface ItemFormProps extends PropsWithChildren {
  defaultValue: Omit<Item, "id" | "user_id">;
  action: (partialItem: Omit<Item, "id" | "user_id">) => void;
}

function ItemForm({ children, defaultValue, action }: ItemFormProps) {
  const titleId = useId();
  const [errors, setErrors] = useState<ZodIssue[]>([]);

  return (
    <form
      aria-label="item form"
      action={(formData) => {
        const parsed = itemSchema.safeParse(Object.fromEntries(formData));

        if (!parsed.success) {
          setErrors(parsed.error.issues);
          return;
        }

        setErrors([]);
        action(parsed.data);
      }}
    >
      <p>
        <label htmlFor={titleId}>title</label>
        <input
          id={titleId}
          type="text"
          name="title"
          defaultValue={defaultValue.title}
          // undefined omet l'attribut ; false afficherait un style "valide" prématurément
          aria-invalid={hasError(errors, "title") || undefined}
          aria-describedby={`${titleId}-error`}
        />
        <FormError issues={errors} name="title" id={`${titleId}-error`} />
      </p>

      {children}
    </form>
  );
}

export default ItemForm;
```

Ce pattern rend le code plus réutilisable : un seul composant gère la saisie et la soumission, quelle que soit la page où il est utilisé.

## La checklist complète post-clone

Lorsque vous clonez un module existant pour créer une nouvelle ressource (par exemple en clonant `item` vers `post`), suivez cette checklist complète pour ne rien oublier :

```bash
# 1. Cloner le module backend et les composants frontend
npm run make:clone -- src/express/modules/item src/express/modules/post Item Post
npm run make:clone -- src/react/components/item src/react/components/post Item Post
```

1. **Schéma de base de données** :
   - Ajoutez la définition `CREATE TABLE` dans `src/database/schema.sql` (et éventuellement des données de test dans `src/database/seeder.sql`).
   - Exécutez `npm run database:reset` pour appliquer les modifications à votre base de données locale.
2. **Schémas Zod et types TypeScript** :
   - Adaptez le schéma d'entité (ex : `PostSchema` et son type inféré `type Post = z.infer<typeof PostSchema>`) dans `src/express/modules/post/postSchemas.ts`.
   - Exposez le type global dans `src/types/index.d.ts` (`type Post = import("../express/modules/post/postSchemas").Post;`).
3. **Enregistrement des routes Express** :
   - Dans `src/express/routes.ts`, importez votre nouveau routeur (`import postRoutes from "./modules/post/postRoutes";`) et activez-le avec `router.use(postRoutes);`.
4. **Logique backend et validation** :
   - Dans `src/express/modules/post/postRoutes.ts`, vérifiez le **mur d'authentification** (`router.use(BASE_PATH, authActions.verifyAccessToken)`) : assurez-vous que les routes publiques sont placées *au-dessus* du mur et les routes protégées *en dessous*.
   - Dans `postValidators.ts`, adaptez les middlewares de validation à vos schémas mis à jour.
   - Dans `postRepository.ts`, adaptez les requêtes SQL et les noms de colonnes.
5. **Enregistrement des routes React** :
   - Dans `src/react/routes.tsx`, importez le tableau de routes (`import { postRoutes } from "./components/post";`) et insérez-le dans le tableau principal (`...postRoutes,`).
6. **Interface et formulaires React** :
   - Dans `PostForm.tsx`, adaptez les champs de saisie, les labels, les attributs d'accessibilité (`aria-describedby`, `htmlFor`) et le schéma de validation Zod côté client.
   - Dans `PostList.tsx`, `PostShow.tsx`, `PostCreate.tsx` et `PostEdit.tsx`, adaptez l'affichage des champs et les URLs d'API selon vos besoins.
7. **Vérification** :
   - Lancez `npm run types:check` pour vérifier l'absence d'erreurs TypeScript.
   - Lancez `npm run biome:check` (ou `npm run biome:fix`) pour garantir la conformité du formatage.
   - Lancez `npm run test` pour valider les contrats et l'intégrité de l'application.

## Bonnes pratiques et cas d'usage

* **Un fichier = une responsabilité** : séparez toujours les déclarations de routes des callbacks en isolant vos actions.
* **Architecture modulaire** : regroupez vos fichiers par ressource (`item`, `user`, etc.) plutôt que par type de fichier.
* **Composants réutilisables** : centralisez la logique de formulaire dans un seul composant alimenté par des props différentes selon les cas (création, édition).

> [!IMPORTANT]
> **L'accessibilité compte dès le premier jour.** Utilisez toujours des éléments HTML sémantiques (`<form>`, `<label>`, `<button>`) et associez chaque champ à un `<label>` via la paire `htmlFor` / `id`. Ajoutez des attributs `aria-label` aux formulaires et éléments interactifs. Ces bonnes habitudes ne coûtent rien au développement mais rendent votre application utilisable par tous (y compris les utilisateurs qui dépendent de lecteurs d'écran ou de la navigation au clavier).

## Voir aussi

* [[Créer ses premiers tests|créer-ses-premiers-tests-fr-FR]]
* [[Authentification|authentification-fr-FR]]
* [[Pagination|pagination-fr-FR]]
* [[Many-to-many et transactions|many-to-many-et-transactions-fr-FR]]
