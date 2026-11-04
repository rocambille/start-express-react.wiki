**Résumé** : Des réponses courtes aux questions qui se posent en premier quand vous construisez une application avec StartER. Chaque recette montre le code à modifier et renvoie vers la page qui explique le mécanisme.

**Ce que vous apprendrez :**
- Montrer des pages aux visiteurs non connectés
- Afficher les erreurs de l'API dans un formulaire
- Gérer les champs nombre, case à cocher et date
- Réserver une page à son propriétaire
- Tester votre application depuis un téléphone ou un autre ordinateur
- Donner un rôle d'administrateur à certains utilisateurs
- Filtrer une liste avec un champ de recherche
- Ajouter une variable d'environnement utilisée dans le navigateur
- Envoyer vos propres emails
- Récupérer les corrections du framework dans votre projet

> [!IMPORTANT]
> `make:purge` retire les modules d'exemple en reconnaissant le code d'origine de fichiers comme `Layout.tsx` et `NavBar.tsx`. Si vous comptez le lancer, faites-le avant d'appliquer ces recettes.

## Montrer une page aux visiteurs non connectés

Par défaut, `Layout.tsx` affiche le formulaire de connexion, à la place de la page, aux visiteurs non connectés. Seul `/verify` échappe à cette règle. L'API n'y est pour rien : `GET /api/items` est public, alors que la page `/items` ne l'est pas. Listez les pages qui doivent être publiques :

```tsx
// src/react/components/Layout.tsx
import { matchPath, Outlet, useLocation } from "react-router";

// ...

// Pages visibles par les visiteurs non connectés
const publicPaths = ["/verify", "/items", "/items/:id"];

function Layout() {
  const { isAuthenticated } = useMe();
  const location = useLocation();

  const isPublic = publicPaths.some((path) =>
    matchPath(path, location.pathname),
  );

  // ...

        {isAuthenticated || isPublic ? (
```

Pour afficher leur lien dans la barre de navigation, sortez-le du bloc `isAuthenticated` dans `NavBar.tsx` :

```tsx
// src/react/components/NavBar.tsx
        {link("/", "Home")}
        {link("/items", "Items")}
        {isAuthenticated && (
```

Une page publique peut garder certaines actions pour les utilisateurs connectés : `ItemList` cache son lien Add aux visiteurs, et `ItemShow` n'affiche ses boutons Edit et Delete qu'au propriétaire. Couvrez la nouvelle règle dans `tests/react/components/auth/Layout.test.tsx` :

```tsx
// tests/react/components/auth/Layout.test.tsx
  it("should render public pages when not authenticated", async () => {
    await renderWithStub({
      path: "/items",
      Component: Layout,
      initialEntries: ["/items"],
      me: null,
    });

    await screen.findByRole("navigation");
    expect(screen.queryByLabelText(/email/i)).toBeNull();
  });
```

Voir [[Authentification|authentification-fr-FR]] et [[Autorisation|autorisation-fr-FR]].

## Afficher les erreurs de l'API dans un formulaire

`mutate()` lève une erreur quand l'API répond avec un statut d'erreur. Si votre code ne l'intercepte pas, l'utilisateur n'a aucun retour utile : dans `ItemCreate` et `ItemEdit`, le formulaire reste tel quel et l'erreur n'apparaît que dans la console du navigateur, parce que `ItemForm` n'attend pas votre action. Dans `ItemDeleteForm`, la page d'erreur remplace toute la page. Interceptez l'erreur dans l'action et affichez-la :

```tsx
// src/react/components/item/ItemCreate.tsx
import { useCallback, useState } from "react";

// ...

  const [error, setError] = useState<string | null>(null);

  const addItem = useCallback(
    async (partialItem: Omit<Item, "id" | "user_id">) => {
      try {
        const response = await mutate("/api/items", "post", partialItem, [
          "/api/items",
        ]);

        const { insertId } = await response.json();

        navigate(`/items/${insertId}`);
      } catch (err) {
        // mutate() lève "<statut>: <texte du statut>", ex. "409: Conflict"
        setError(err instanceof Error ? err.message : String(err));
      }
    },
    [navigate],
  );

  // ...

    <ItemForm defaultValue={newItem} action={addItem}>
      {error && <p role="alert">{error}</p>}
      <button type="submit">Add</button>
    </ItemForm>
```

Testez-le en faisant répondre `fetch` avec une erreur :

```tsx
// tests/react/components/item/ItemCreate.test.tsx
  it("should show the error when the API refuses the item", async () => {
    const { user } = await renderWithStub({
      path: "/items/new",
      Component: ItemCreate,
      initialEntries: ["/items/new"],
      me: standardUser,
    });

    vi.spyOn(globalThis, "fetch").mockResolvedValue(
      new Response(null, { status: 409, statusText: "Conflict" }),
    );

    await user.type(screen.getByLabelText(/title/i), "new title");
    await user.click(screen.getByRole("button"));

    expect((await screen.findByRole("alert")).textContent).toBe(
      "409: Conflict",
    );
  });
```

Pour traiter un statut à part, testez le message, par exemple `err.message.startsWith("409")`. Voir [[Gestion des erreurs|gestion-des-erreurs-fr-FR]].

## Gérer les champs nombre, case à cocher et date

Les valeurs d'un formulaire sont des chaînes, et une case non cochée n'est pas envoyée du tout. Convertissez-les dans le schéma Zod du formulaire, dans `ItemForm.tsx`, pour que l'action reçoive les bons types :

```typescript
const ItemFormSchema = z.object({
  title: z.string().min(1, "Title is required"),
  // <input type="number" name="quantity" /> : "3" devient 3
  quantity: z.coerce.number().int().min(0),
  // <input type="checkbox" name="done" /> : "on" si coché, absent sinon
  done: z.coerce.boolean().default(false),
});
```

- Un champ nombre vide devient `0` : utilisez `.min(1)` si le champ est obligatoire.
- Le schéma du serveur reste `z.number()` : `mutate()` envoie des nombres JSON.
- SQLite n'a pas de type booléen, et `node:sqlite` refuse les booléens JavaScript : enregistrez `Number(item.done)` dans le repository, et lisez la colonne avec `z.coerce.boolean()` dans le schéma de l'entité.
- Pour les dates et les heures, utilisez les helpers de [[Gestion des dates|gestion-des-dates-fr-FR]].

[[Premiers exercices|premiers-exercices-fr-FR]] (exercice 4) ajoute un champ sur toute la pile. Voir aussi [[Comment utiliser Zod|comment-utiliser-zod-fr-FR]].

## Réserver une page à son propriétaire

L'API refuse les modifications de toute autre personne que le propriétaire, avec un `403`. Pourtant, une page comme `/items/1/edit` s'ouvre pour tout le monde, et l'échec n'apparaît qu'à l'envoi du formulaire. Vérifiez la propriété dans la page, comme `ItemShow` le fait pour ses boutons :

```tsx
// src/react/components/item/ItemEdit.tsx
import { useMe } from "../auth/MeContext";

// ...

  const { user } = useMe();

  // ...

  const item = use(getOrFetch<Item>(`/api/items/${id}`));

  if (user?.id !== item.user_id) {
    return <p>Only the owner of this item can edit it.</p>;
  }
```

Testez-le avec un autre utilisateur :

```tsx
// tests/react/components/item/ItemEdit.test.tsx
  it("should not show the form to other users", async () => {
    await renderWithStub({
      path: "/items/:id/edit",
      Component: ItemEdit,
      initialEntries: [`/items/${allItems[0].id}/edit`],
      me: userWithAvatar,
    });

    await screen.findByText(/only the owner/i);
    expect(screen.queryByRole("button")).toBeNull();
  });
```

Voir [[Autorisation|autorisation-fr-FR]].

## Tester votre application depuis un téléphone ou un autre ordinateur

Ouverte par l'adresse réseau de votre machine, comme `http://192.168.1.45:5173`, l'application affiche ses pages, mais la connexion et toute modification échouent, et la console du navigateur affiche `cookieStore is not defined`. Les navigateurs ne fournissent `cookieStore`, que `mutate()` utilise pour le jeton CSRF, qu'en HTTPS ou sur `localhost`, et les cookies `__Host-` exigent la même chose.

Faites accéder l'autre appareil à l'application par son propre `localhost` :

```bash
# Téléphone Android branché en USB, avec le débogage USB activé
adb reverse tcp:5173 tcp:5173

# Autre ordinateur
ssh -L 5173:localhost:5173 you@your-dev-machine
```

Ouvrez ensuite `http://localhost:5173` sur cet appareil. Sinon, placez l'application derrière HTTPS, comme en production (voir [[Déploiement|déploiement-fr-FR]]).

> [!NOTE]
> Le réglage de Chrome qui traite une origine non sécurisée comme sécurisée ne suffit pas : les cookies `__Host-` restent refusés en HTTP.

## Donner un rôle d'administrateur à certains utilisateurs

1. Ajoutez une colonne `role` à la table `user` dans `schema.sql`, puis lancez `npm run database:reset` :

```sql
-- src/database/schema.sql
create table user (
  -- ...
  avatar_url text default null,
  role varchar(20) not null default 'user',
```

2. Ajoutez-la à `UserSchema`, et gardez-la hors du DTO : sinon, n'importe quel utilisateur pourrait envoyer `role: "admin"` en modifiant son compte.

```typescript
// src/express/modules/user/userSchemas.ts
export const UserSchema = z.object({
  // ...
  role: z.enum(["user", "admin"]),
});

// ...

export const UserDTOSchema = UserSchema.omit({
  id: true,
  avatar_url: true,
  role: true, // Ne jamais laisser un utilisateur choisir son rôle
});
```

3. Sélectionnez-la dans les deux requêtes de `userRepository.ts` qui lisent un utilisateur, `find` et `findByEmail` :

```typescript
// src/express/modules/user/userRepository.ts
      "select id, email, name, avatar_url, role from user where id = ? and deleted_at is null",
```

4. Ajoutez `"role"` aux deux types `Omit<User, ...>` de `MeContext.tsx`.

5. Utilisez-la. Par exemple, permettez aux administrateurs de modifier n'importe quel item :

```typescript
// src/express/modules/item/itemRoutes.ts
const checkAccess: RequestHandler = (req, res, next) => {
  if (req.item.user_id === req.me.id || req.me.role === "admin") {
```

Ou protégez toute une section avec un middleware `requireRole`, à côté de `verifyAccessToken` :

```typescript
// src/express/modules/auth/authActions.ts
/*
  N'autorise que les utilisateurs ayant ce rôle. S'exécute après verifyAccessToken.
*/
const requireRole =
  (role: User["role"]): RequestHandler =>
  (req, res, next) => {
    if (req.me.role === role) {
      next();
    } else {
      res.sendStatus(403);
    }
  };

// ...

export default {
  // ...
  verifyAccessToken,
  requireRole,
};
```

```typescript
router.use(
  "/api/admin",
  authActions.verifyAccessToken,
  authActions.requireRole("admin"),
);
```

Pour faire de quelqu'un un administrateur, lancez `npm run database:repl`, puis :

```sql
update user set role = 'admin' where email = 'you@mail.com'
```

Dans les tests, ajoutez `role: "user"` aux fixtures des utilisateurs, ajoutez un administrateur à `allUsers`, insérez le rôle dans `seedUsers`, et couvrez la nouvelle règle avec un cas de contrat :

```typescript
// tests/fixtures/users.ts
export const adminUser: User = Object.freeze({
  id: 6,
  email: "admin@mail.com",
  name: "admin",
  avatar_url: null,
  role: "admin",
});

// ...

  const insertUser = db.prepare(
    "insert into user(id, email, name, avatar_url, role) values(?, ?, ?, ?, ?)",
  );
```

```typescript
// tests/contracts/items.ts
      as_admin: {
        request: {
          body: { title: "updated title" },
          jwtPayload: { sub: adminUser.id },
        },
        response: { status: 204, body: {} },
      },
```

Voir [[Autorisation|autorisation-fr-FR]] et [[Contrats et vérification|contrats-et-vérification-fr-FR]].

## Filtrer une liste avec un champ de recherche

Envoyez la recherche à l'API comme paramètre de requête. Dans le navigateur, gardez-la dans l'URL de la page, comme le numéro de page pour la pagination.

1. Validez le paramètre, et ajoutez le validateur à la route :

```typescript
// src/express/modules/item/itemValidators.ts
import { z } from "zod";

// ...

const browse = createValidator({
  query: z.object({ q: z.string().trim().max(100).optional() }),
});

// ...

export default {
  browse,
  add,
  edit,
};
```

```typescript
// src/express/modules/item/itemRoutes.ts
router.get(BASE_PATH, itemValidators.browse, itemActions.browse);
```

2. Filtrez dans le repository, dans `findAll` comme dans `count`, pour que le total corresponde aux résultats :

```typescript
// src/express/modules/item/itemRepository.ts
  findAll(limit: number, offset: number, q?: string): Item[] {
    const rows = database
      .prepare(
        "select id, title, user_id from item where deleted_at is null and ($q is null or instr(lower(title), lower($q)) > 0) limit $limit offset $offset",
      )
      .all({ q: q ?? null, limit, offset });

    return rows.map((row) => ItemSchema.parse(row));
  }

  count(q?: string): number {
    const row = database
      .prepare(
        "select count(*) as total from item where deleted_at is null and ($q is null or instr(lower(title), lower($q)) > 0)",
      )
      .get({ q: q ?? null });

    return Number(row?.total);
  }
```

3. Transmettez le paramètre depuis l'action :

```typescript
// src/express/modules/item/itemActions.ts
  const { q } = req.query as { q?: string };
  const total = itemRepository.count(q);

  // ...

  const items = itemRepository.findAll(limit, start, q);
```

4. Envoyez-le depuis la page, avec un formulaire de recherche :

```tsx
// src/react/components/item/ItemList.tsx
import { Form, Link, useSearchParams } from "react-router";

// ...

  const q = searchParams.get("q") ?? "";
  const url = q ? `/api/items?${new URLSearchParams({ q })}` : "/api/items";

  // ...

    getOrFetch<{ items: Item[]; total: number }>(url, {

  // ...

      <Form role="search">
        <input type="search" name="q" defaultValue={q} aria-label="Search" />
        <button type="submit">Search</button>
      </Form>
```

`instr(lower(title), lower($q))` trouve le texte n'importe où dans le titre, sans l'échappement que `like` exige pour `%` et `_`. `Pagination` conserve `q` lors d'un changement de page.

Testez-le avec un cas de contrat, puis depuis la page :

```typescript
// tests/contracts/items.ts
      search: {
        specialPath: "/api/items?q=stuff",
        request: { headers: { Range: "items=0-9" } },
        response: {
          status: 206,
          body: [firstItem],
          headers: { "content-range": "items 0-0/1" },
        },
      },
```

```tsx
// tests/react/components/item/ItemList.test.tsx
  it("should search items", async () => {
    await renderWithStub({
      path: "/items",
      Component: ItemList,
      initialEntries: ["/items?q=stuff"],
      me: standardUser,
    });

    await screen.findByRole("heading", { level: 1, name: /items/i });
    expectContractCall("items", "browse", "search");
  });
```

Voir [[Pagination|pagination-fr-FR]] et [[API Express et validation|api-express-et-validation-fr-FR]].

## Ajouter une variable d'environnement utilisée dans le navigateur

Seules les variables dont le nom commence par `VITE_` atteignent le navigateur. Déclarez-les dans le schéma client, avec une valeur par défaut :

```typescript
// src/env/client.ts
export const clientEnvSchema = z.object({
  VITE_APP_NAME: z.string().default("StartER"),
```

Utilisez-les ensuite n'importe où avec `clientEnv` :

```tsx
// src/react/components/Home.tsx
import { clientEnv } from "../../env/client";

// ...

        <h1>{clientEnv.VITE_APP_NAME}</h1>
```

Listez-les dans `.env.sample`. Leurs valeurs sont écrites dans les fichiers du build : après en avoir changé une, relancez `npm run build`. Ne mettez jamais de secret dans une variable `VITE_` : n'importe qui peut la lire dans le navigateur. Pour les variables du serveur, voir la section sur l'environnement de [[Structure des répertoires|structure-des-répertoires-fr-FR]].

## Envoyer vos propres emails

La connexion SMTP se trouve dans `authActions.ts`, pour les liens magiques. Déplacez-la dans un helper, pour que tout module puisse envoyer des emails :

```typescript
// src/express/helpers/mail.ts
import nodemailer from "nodemailer";

import { serverEnv } from "../../env/server";

const transporter = serverEnv.SMTP_URL
  ? nodemailer.createTransport({
      url: serverEnv.SMTP_URL,
      ...(serverEnv.DKIM_PRIVATE_KEY &&
        serverEnv.DKIM_DOMAIN && {
          dkim: {
            domainName: serverEnv.DKIM_DOMAIN,
            keySelector: serverEnv.DKIM_SELECTOR,
            privateKey: serverEnv.DKIM_PRIVATE_KEY,
          },
        }),
    })
  : null;

/*
  Envoie un email, ou renvoie false si aucun serveur SMTP n'est configuré :
  en développement, l'appelant peut alors afficher ce qu'il aurait envoyé.
*/
export const sendMail = async (message: {
  to: string;
  subject: string;
  html: string;
}): Promise<boolean> => {
  if (transporter == null) {
    return false;
  }

  await transporter.sendMail({ from: "starter@mail.com", ...message });

  return true;
};
```

Dans `authActions.ts`, retirez `transporter` et l'import de `nodemailer`, puis envoyez le lien magique avec le helper. Le repli de développement, qui affiche le lien dans le terminal, ne change pas :

```typescript
// src/express/modules/auth/authActions.ts
import { sendMail } from "../../helpers/mail";

// ...

  const sent = await sendMail({
    to: email,
    subject: "Login link",
    html: `<a href="${magicLink}">Click here to login</a>`,
  });

  if (!sent) {
```

Puis, dans n'importe quelle action :

```typescript
await sendMail({
  to: user.email,
  subject: "Welcome!",
  html: "<p>Welcome aboard.</p>",
});
```

Sans `SMTP_URL`, `sendMail` n'envoie rien et renvoie `false`. Voir [[Authentification|authentification-fr-FR]] pour les réglages SMTP et DKIM.

## Récupérer les corrections du framework dans votre projet

Un projet créé depuis le template a son propre historique, sans lien avec StartER. Pour récupérer une correction plus tard, ajoutez StartER comme second dépôt distant, puis appliquez les commits voulus avec un cherry-pick :

```bash
git remote add starter https://github.com/rocambille/start-express-react.git
git fetch starter --tags

# Ce qui a changé entre deux versions
git log --oneline --no-merges v2026.11.01..v2026.11.04

# Appliquer un commit : ici, la correction de durée de session de v2026.11.04
git cherry-pick 8613548
```

Les versions sont étiquetées avec leur date. Un cherry-pick applique les changements d'un commit à vos fichiers : si vous avez modifié les mêmes lignes, Git s'arrête sur un conflit que vous résolvez.

## Voir aussi

* [[Dépannage|dépannage-fr-FR]]
* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
* [[Autorisation|autorisation-fr-FR]]
* [[Gestion des erreurs|gestion-des-erreurs-fr-FR]]
