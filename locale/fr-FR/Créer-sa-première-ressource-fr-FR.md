**Résumé** : Ce guide explique comment créer une ressource complète de bout en bout (depuis les tables de base de données et les endpoints d'API Express jusqu'aux interfaces CRUD en React), en proposant à la fois une checklist post-clonage immédiate et un tutoriel pas à pas.

**Ce que vous apprendrez :**
- Comprendre le cycle de vie d'une ressource full-stack dans StartER
- Suivre la checklist en 7 étapes pour prototyper rapidement de nouvelles fonctionnalités
- Concevoir une table SQLite avec ses définitions de schéma et de données de test
- Construire un module Express modulaire avec routage, mur d'authentification et requêtes de repository
- Créer des composants React CRUD accessibles et validés avec Zod
- Vérifier le bon fonctionnement de bout en bout avec les tests et les contrats

> [!TIP]
> Si vous maîtrisez déjà l'architecture de StartER et venez d'utiliser `npm run make:clone`, sautez directement au **[Parcours 1 : La checklist complète post-clone](#parcours-1--la-checklist-complète-post-clone)** pour le guide d'intégration en 7 étapes.

## Vue d'ensemble : Le cycle de vie d'une ressource

Dans StartER, une **ressource** représente une entité métier cohérente (telle qu'un `item`, un `user`, un `post`...). La création d'une ressource traverse 4 couches synchronisées :

```text
┌────────────────┐     ┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│ 1. Base SQLite │ ──> │ 2. API Express │ ──> │  3. Vues React │ ──> │4. Vérification │
│  (schema.sql)  │     │ (routes/repo)  │     │  (formulaires) │     │  (contrats)    │
└────────────────┘     └────────────────┘     └────────────────┘     └────────────────┘
```

Vous pouvez construire une ressource en suivant le **Parcours 1 : La checklist complète post-clone** (via la CLI avec `npm run make:clone`) ou le **Parcours 2 : Le tutoriel pas à pas** (en partant de zéro).

## Parcours 1 : La checklist complète post-clone

Lorsque vous clonez un module existant pour créer une nouvelle ressource (par exemple en clonant `item` vers `post`), suivez cette checklist pour vous assurer que chaque couche est correctement configurée :

```bash
# 1. Dupliquer le module backend et les composants frontend
npm run make:clone -- src/express/modules/item src/express/modules/post Item Post
npm run make:clone -- src/react/components/item src/react/components/post Item Post
```

1. **Schéma de base de données** :
   - Ajoutez la définition `CREATE TABLE` dans `src/database/schema.sql` (et optionnellement des données de seed de développement dans `src/database/seeder.sql`).
   - Exécutez `npm run database:reset` pour appliquer les changements à votre base de données locale.
2. **Schémas Zod & Types TypeScript** :
   - Ajustez le schéma d'entité (ex : `PostSchema` et son type inféré `type Post = z.infer<typeof PostSchema>`) dans `src/express/modules/post/postSchemas.ts`.
   - Déclarez le type global dans `src/types/index.d.ts` (`type Post = import("../express/modules/post/postSchemas").Post;`).
3. **Enregistrement des routes Express** :
   - Dans `src/express/routes.ts`, importez votre nouveau router (`import postRoutes from "./modules/post/postRoutes";`) et montez-le avec `router.use(postRoutes);`.
4. **Logique backend & Validation** :
   - Dans `src/express/modules/post/postRoutes.ts`, vérifiez le **mur d'authentification** (`router.use(BASE_PATH, authActions.verifyAccessToken)`) : placez les routes publiques *au-dessus* du mur et les routes protégées *en dessous*.
   - Dans `postValidators.ts`, ajustez les middlewares de validation pour correspondre à vos schémas mis à jour.
   - Dans `postRepository.ts`, ajustez les requêtes SQL et les colonnes projetées.
5. **Enregistrement des routes React** :
   - Dans `src/react/routes.tsx`, importez votre nouveau tableau de routes (`import { postRoutes } from "./components/post";`) et insérez-le dans le tableau principal (`...postRoutes,`).
6. **Interface utilisateur React & Formulaires** :
   - Dans `PostForm.tsx`, ajustez les champs, les libellés, les attributs d'accessibilité (`aria-describedby`, `htmlFor`) et le schéma de validation Zod côté client.
   - Dans `PostList.tsx`, `PostShow.tsx`, `PostCreate.tsx` et `PostEdit.tsx`, ajustez les champs affichés et les endpoints d'API.
7. **Vérification & contrats** :
   - Lancez `npm run types:check` pour vous assurer de l'absence d'erreurs TypeScript.
   - Lancez `npm run biome:check` (ou `npm run biome:fix`) pour valider les règles de formatage.
   - Si vous utilisez les tests de contrats, ajoutez les fixtures de votre ressource dans `tests/fixtures/post.ts`, enregistrez `seedPosts` dans `tests/fixtures/index.ts`, et définissez les cas de contrat dans `tests/contracts/post.ts`.
   - Lancez `npm run test` pour vérifier les contrats d'API et l'intégrité de l'application.

## Parcours 2 : Tutoriel pas à pas (création à partir de zéro)

### Étape 1 : La base de données avec SQLite

Dans notre architecture Zéro-Config avec [SQLite](https://www.sqlite.org/index.html), l'ajout d'une ressource commence par la définition de sa table.

1. **Mise à jour du schéma** : Ouvrez `src/database/schema.sql` et ajoutez la déclaration `CREATE TABLE`. Voici un exemple pour la ressource `item` :
   ```sql
   create table item (
     id integer primary key autoincrement,
     title text not null,
     user_id integer not null,
     created_at text not null default (datetime('now')),
     deleted_at text,
     foreign key (user_id) references user(id)
   );
   ```
2. **Données de seed pour le développement (optionnel)** : Ajoutez des enregistrements initiaux dans `src/database/seeder.sql` pour votre base de données locale.
3. **Réinitialisation locale** : Exécutez le script de remise à zéro pour régénérer votre fichier `database.sqlite` :
   ```bash
   npm run database:reset
   ```

> [!TIP]
> 🤖 **Raccourci IA** : Au lieu d'écrire le SQL à la main, demandez à votre agent IA : *"Crée une déclaration `CREATE TABLE` pour une ressource `task` avec `title`, `description` et `user_id`. Ajoute-la à `schema.sql` et lance `npm run database:reset`."*

> [!CAUTION]
> `npm run database:reset` efface et recrée votre fichier SQLite local. En production, utilisez des migrations versionnées (voir [[Migrations de base de données|migrations-de-base-de-données-fr-FR]]).

### Étape 2 : Le backend avec Express

StartER structure le backend Express selon une **architecture modulaire**, regroupant tous les fichiers d'une même ressource dans `src/express/modules/<ressource>/` :

```text
src/express
├── routes.ts
└── modules
    └── item
        ├── itemActions.ts        # Gestionnaires de requêtes (statuts HTTP et réponses)
        ├── itemParamConverter.ts  # Résolution automatique ID vers entité
        ├── itemRepository.ts     # Requêtes SQL et opérations de base de données
        ├── itemRoutes.ts         # Déclaration des routes et mur d'authentification
        ├── itemSchemas.ts        # Schémas Zod et types TypeScript inférés
        └── itemValidators.ts     # Middlewares de validation des entrées
```

#### 1. Définition des routes et mur d'authentification

Le point d'entrée du module (`itemRoutes.ts`) crée une instance de routeur isolée. StartER utilise un **mur d'authentification** pour séparer clairement les routes publiques des routes protégées :

```typescript
// src/express/modules/item/itemRoutes.ts
import { Router } from "express";
import authActions from "../auth/authActions";
import itemActions from "./itemActions";
import itemValidators from "./itemValidators";

const router = Router();
const BASE_PATH = "/api/items";
const ITEM_PATH = "/api/items/:id";

// ── 1. Routes publiques (pas d'authentification requise) ────────
router.get(BASE_PATH, itemActions.browse);
router.get(ITEM_PATH, itemActions.read);

// ── 2. Mur d'authentification ──────────────────────────────────
router.use(BASE_PATH, authActions.verifyAccessToken);

// ── 3. Routes authentifiées (connexion obligatoire) ────────────
router.post(BASE_PATH, itemValidators.add, itemActions.add);
router.put(ITEM_PATH, itemValidators.edit, itemActions.edit);
router.delete(ITEM_PATH, itemActions.destroy);

export default router;
```

#### 2. Enregistrement des routes du module

Montez le routeur de votre module dans le fichier racine `src/express/routes.ts` :

```typescript
// src/express/routes.ts
import { Router } from "express";
import itemRoutes from "./modules/item/itemRoutes";

const router = Router();

router.use(itemRoutes);

export default router;
```

#### 3. Isolation des actions et des requêtes du repository

Les actions gèrent les aspects HTTP tout en déléguant les requêtes en base de données au repository :

```typescript
// src/express/modules/item/itemActions.ts
import type { RequestHandler } from "express";
import itemRepository from "./itemRepository";

const browse: RequestHandler = (_req, res) => {
  const items = itemRepository.findAll();
  res.json(items);
};

export default { browse /*, read, edit, add, destroy */ };
```

> [!TIP]
> Pour approfondir la mécanique backend, consultez [[Le pattern Repository|le-pattern-repository-fr-FR]], [[API Express et validation|api-express-et-validation-fr-FR]] et [[Pagination|pagination-fr-FR]].

### Étape 3 : Le frontend avec React

Les composants frontend sont regroupés dans `src/react/components/<ressource>/`, fournissant une interface CRUD complète. Voici un exemple pour la ressource `item` :

```text
src/react
├── routes.tsx
└── components
    └── item
        ├── index.tsx           # Définitions des RouteObject
        ├── ItemForm.tsx        # Formulaire partagé accessible avec validation Zod
        ├── ItemList.tsx        # Vue liste (avec pagination)
        ├── ItemShow.tsx        # Vue détaillée d'une entité
        ├── ItemCreate.tsx      # Vue de création enveloppant ItemForm
        ├── ItemEdit.tsx        # Vue d'édition enveloppant ItemForm
        └── ItemDeleteForm.tsx  # Bouton d'action de suppression
```

#### 1. Le formulaire partagé et accessible `ItemForm`

Un composant unique `ItemForm` gère à la fois la création et l'édition, avec validation Zod côté client et accessibilité complète :

```tsx
// src/react/components/item/ItemForm.tsx
import { type PropsWithChildren, useId, useState } from "react";
import { z } from "zod";
import type { $ZodIssue as ZodIssue } from "zod/v4/core";
import { FormError, hasError } from "../FormError";

const itemSchema = z.object({
  title: z.string().min(1, "The title is required"),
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

#### 2. Création et Édition avec `mutate()`

`ItemCreate` et `ItemEdit` fournissent les données initiales et les fonctions de soumission à `ItemForm` :

```tsx
// src/react/components/item/ItemCreate.tsx
import { useNavigate } from "react-router";
import { mutate } from "../../helpers/mutate";
import ItemForm from "./ItemForm";

function ItemCreate() {
  const navigate = useNavigate();

  const addItem = async (partialItem: Omit<Item, "id" | "user_id">) => {
    await mutate("/api/items", "post", partialItem, ["/api/items"]);
    navigate("/items");
  };

  return (
    <ItemForm defaultValue={{ title: "" }} action={addItem}>
      <button type="submit">Add</button>
    </ItemForm>
  );
}

export default ItemCreate;
```

#### 3. Affichage de la liste des items (`ItemList.tsx`)

Le composant `ItemList` récupère et affiche les items avec pagination grâce à `use(getOrFetch(...))` :

```tsx
// src/react/components/item/ItemList.tsx
import { use } from "react";
import { Link, useSearchParams } from "react-router";
import { getOrFetch, useRefresh } from "../../helpers/cache";
import { parseContentRangeTotal } from "../../helpers/pagination";
import Pagination from "../Pagination";

const PAGE_SIZE = 10;

function ItemList() {
  useRefresh("/api/items");

  const [searchParams] = useSearchParams();
  const page = Number(searchParams.get("page")) || 1;
  const start = (page - 1) * PAGE_SIZE;
  const end = start + PAGE_SIZE - 1;

  const { items, total } = use(
    getOrFetch<{ items: Item[]; total: number }>("/api/items", {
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

#### 4. Détails et Suppression (`ItemShow.tsx` et `ItemDeleteForm.tsx`)

`ItemShow` affiche un élément individuel et intègre `ItemDeleteForm` pour la suppression :

```tsx
// src/react/components/item/ItemShow.tsx
import { use } from "react";
import { Link, useParams } from "react-router";
import { getOrFetch, useRefresh } from "../../helpers/cache";
import ItemDeleteForm from "./ItemDeleteForm";

function ItemShow() {
  const { id } = useParams();

  useRefresh(`/api/items/${id}`);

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

```tsx
// src/react/components/item/ItemDeleteForm.tsx
import { useNavigate, useParams } from "react-router";
import { mutate } from "../../helpers/mutate";

function ItemDeleteForm() {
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

#### 5. Enregistrement des routes React

Exportez les définitions de routes depuis `src/react/components/item/index.tsx` et déclarez-les dans `src/react/routes.tsx` :

```tsx
// src/react/components/item/index.tsx
import type { RouteObject } from "react-router";
import ItemCreate from "./ItemCreate";
import ItemEdit from "./ItemEdit";
import ItemList from "./ItemList";
import ItemShow from "./ItemShow";

export const itemRoutes: RouteObject[] = [
  { path: "/items/new", element: <ItemCreate /> },
  { path: "/items/:id/edit", element: <ItemEdit /> },
  { path: "/items", element: <ItemList /> },
  { path: "/items/:id", element: <ItemShow /> },
];
```

### Étape 4 : Vérification

Une fois votre table, votre module backend et vos composants React configurés, lancez la suite de vérification :

```bash
# Vérification des types TypeScript
npm run types:check

# Vérification du formatage et du linter
npm run biome:check

# Exécution des tests et des contrats d'API
npm run test
```

> [!TIP]
> Pour tester votre nouvelle ressource avec le système de contrats de StartER, définissez les données simulées et un seeder dans `tests/fixtures/<resource>.ts`, enregistrez-le dans `tests/fixtures/index.ts`, et créez le contrat déclaratif dans `tests/contracts/<resource>.ts`. Consultez [[Contrats et vérification|contrats-et-vérification-fr-FR]] pour plus de détails.

## Bonnes pratiques et cas d'usage

* **Un fichier = une responsabilité** : Séparez les définitions de routes des gestionnaires de requêtes et des opérations de base de données.
* **Architecture modulaire** : Regroupez tous les fichiers d'une même ressource dans un dossier dédié plutôt que de les disperser dans des dossiers globaux.
* **Formulaires réutilisables** : Centralisez les champs de saisie et la validation côté client dans un composant `<ResourceForm>` unique partagé entre la création et l'édition.
* **Accessibilité dès le premier jour** : Associez systématiquement vos champs de saisie à un `<label htmlFor>` et utilisez les attributs `aria-invalid` et `aria-describedby` pour signaler les erreurs.

## Voir aussi

* [[Workflow de prototypage IA|workflow-de-prototypage-ia-fr-FR]]
* [[Le pattern Repository|le-pattern-repository-fr-FR]]
* [[API Express et validation|api-express-et-validation-fr-FR]]
* [[Composants et hooks React|composants-et-hooks-react-fr-FR]]
* [[Pagination|pagination-fr-FR]]
* [[Contrats et vérification|contrats-et-vérification-fr-FR]]
* [[Créer ses premiers tests|créer-ses-premiers-tests-fr-FR]]
