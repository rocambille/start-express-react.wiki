**Résumé** : Cette page documente le fonctionnement de la réactivité des données dans StartER, s'appuyant sur le système de cache de React et la fonction `mutate`.

**Ce que vous apprendrez :**
- Identifier les composants React clés fournis par StartER
- Utiliser les hooks `useRefresh()` et `useMe()`
- Comprendre comment les formulaires et les mutations fonctionnent dans StartER

## Routage, UI et mise en forme

Le routage est géré par **React Router**. Chaque page est un composant React associé à un chemin dans `src/react/routes.tsx`. Pour la mise en forme, StartER s'appuie sur une stratégie en 3 niveaux avec Pico CSS (voir [[Mise en forme et CSS|mise-en-forme-et-css-fr-FR]] pour tous les détails). StartER utilise une approche moderne basée sur les **Promesses** et le cache pour gérer le chargement des données.

## Gestion des données

StartER sépare la récupération des données (Lecture) de leur modification (Écriture).

### Lecture : `use()` et `getOrFetch()`

Pour charger des données, nous conseillons d'utiliser la fonction `use` de React couplé à la fonction utilitaire `getOrFetch` de StartER. Ces fonctions garantissent que la même requête n'est pas envoyée en boucle lors des re-rendus.

Exemple simplifié, inspiré de `ItemList.tsx` :

```tsx
import { use } from "react";
import { getOrFetch } from "../../helpers/cache";

function ItemList() {
  // Suspend le composant tant que les données ne sont pas arrivées
  const items = use(getOrFetch<Item[]>("/api/items"));

  return (
    <ul>
      {items.map(item => <li key={item.id}>{item.title}</li>)}
    </ul>
  );
}
```

Pourquoi `use(getOrFetch())` plutôt que `useEffect` ou des loaders de route ?

<table>
<tr>
<th>React traditionnel (`useEffect`)</th>
<th>StartER React 19 (`use` + `getOrFetch`)</th>
<th>React Router (`loader`)</th>
</tr>

<tr>
<td>

```tsx
const [items, setItems] = useState<Item[]>([]);

const [loading, setLoading] = useState(true);
const [error, setError] = useState(null);

useEffect(() => {
  fetch("/api/items")
    .then(res => res.json())
    .then(setItems)
    .catch(setError)
    .finally(() => setLoading(false));
}, []);

if (loading) return <p>Chargement...</p>;
if (error) return <p>Erreur</p>;
return <ul>{items.map(...)}</ul>;
```

</td>

<td>

```tsx
// 1 seule ligne déclarative
const items = use(getOrFetch<Item[]>("/api/items"));

// Chargement et erreurs gérés par Suspense & ErrorBoundary
return <ul>{items.map(...)}</ul>;
```

</td>

<td>

```tsx
// src/react/routes.tsx
const routes: RouteObject[] = [
  {
    path: "/",
    loader: () => fetch("/api/items"),
    element: <ItemList />,
  },
];
```

```tsx
// src/react/components/item/ItemList.tsx
const items = useLoaderData<Item[]>();

return <ul>{items.map(...)}</ul>;
```

</td>
</tr>
</table>

L'approche `use(getOrFetch())` procure les avantages suivants :

* Pas d'états `loading` / `error` dispersés dans chaque composant.
* La récupération de données est colocalisée dans le composant au lieu d'être externalisée dans un loader de route, rendant les composants autonomes.
* React 19 Suspense suspend nativement jusqu'à la résolution de la promesse, sans aucune dépendance à une bibliothèque d'état externe.

> [!TIP]
> Cet appel `getOrFetch` basique illustre la suspension de composant. Pour les ressources paginées nécessitant des en-têtes personnalisés et une analyse de réponse, voir [[Pagination|pagination-fr-FR]].

#### Le modèle mental de React 19 et Suspense

Si vous aviez l'habitude de charger vos données dans un hook `useEffect` ou via des bibliothèques tierces, la primitive `use()` de React 19 introduit un changement de modèle mental essentiel :

1. Lorsque `use(promise)` lit une promesse non encore résolue, elle interrompt immédiatement l'exécution du composant et remonte dans l'arbre React jusqu'à la balise `<Suspense fallback={<Chargement />}>` la plus proche. React affiche le composant de repli (fallback) tant que la promesse est en cours.
2. Dès que la promesse se résout, React relance le rendu du composant depuis le début. Cette fois, `use()` dispose immédiatement des données et le composant termine son affichage.
3. Si la promesse est rejetée (par exemple une erreur serveur 500), le rejet remonte jusqu'à l'`<ErrorBoundary>` la plus proche. Dans StartER, `<Suspense>` prend en charge l'état *en attente*, tandis que `<ErrorBoundary>` prend en charge l'état *en erreur*.

> [!IMPORTANT]
> **La règle d'or : un rendu idempotent.**
>
> Comme la fonction du composant s'exécute plusieurs fois (une première fois lors de la suspension, puis à nouveau après résolution), **n'effectuez aucun effet de bord, mutation d'état ou souscription avant ou autour de `use()`**. Le corps du composant doit rester pur : les effets de bord appartiennent exclusivement aux gestionnaires d'événements, aux actions de formulaires ou à `useEffect`.

> [!IMPORTANT]
> **Pourquoi `getOrFetch()` est indispensable ?**
>
> Écrire `use(fetch("/api/items"))` directement créerait une nouvelle promesse à chaque tentative de rendu, provoquant une boucle infinie de suspensions. `getOrFetch()` mémorise les promesses en cours et résolues dans un registre en mémoire (`promisesByUrl`). Tous les rendus concurrents partagent ainsi la même instance de promesse, dédoublonnant automatiquement les requêtes réseau.

### Écriture : `mutate()` et réactivité

Le challenge des applications React "data-driven" est de mettre à jour l'interface après une modification (mutation). StartER résout cela via la couche d'invalidation du cache (`src/react/helpers/cache.ts`) et la fonction `mutate()` (`src/react/helpers/mutate.ts`).

#### Le cycle de vie d'une mutation :
1. **Mutation** : appel API (POST/PUT/DELETE) via la fonction `mutate()` avec attachement automatique du jeton CSRF.
2. **Rafraîchissement & Invalidation** : passer des chemins (ex. `["/api/items"]`) à `mutate()` supprime automatiquement les données périmées du cache via `refresh()` et alerte les composants abonnés.
3. **Re-render ciblé** : les composants abonnés via `useRefresh(paths)` se re-suspendent et re-fetchent la donnée fraîche sans forcer le re-render des composants non concernés.

Utilisation de `mutate()` dans un composant :

```tsx
// src/react/components/item/ItemCreate.tsx
import { mutate } from "../../helpers/mutate";

const addItem = async (partialItem) => {
  await mutate(
    "/api/items",     // URL
    "post",           // Méthode
    partialItem,      // Corps de la requête
    ["/api/items"]    // Chemins à invalider et rafraîchir
  );

  // Redirection ou message de succès
};
```

### Réactivité ciblée : `useRefresh()`

StartER fournit un mécanisme d'abonnement granulaire, direct et sans overhead de contexte :
- Les composants s'abonnent aux mises à jour d'un chemin, de plusieurs chemins ou de tous les chemins (par défaut `"*"`):
  ```tsx
  useRefresh("/api/items");
  // Ou avec plusieurs chemins :
  useRefresh(["/api/items", "/api/users"]);

  const items = use(getOrFetch<Item[]>("/api/items"));
  ```
- Dès qu'une mutation réussit sur `/api/items`, seuls les composants observant `/api/items` se re-rendent ; les autres pages, menus et layouts restent inchangés.

### Session utilisateur : `useMe()` et `<MeProvider>`

L'état d'authentification de l'utilisateur est centralisé dans `src/react/components/auth/MeContext.tsx`.

Le composant `<MeProvider>` (configuré au niveau de la route racine dans `src/react/routes.tsx`) enveloppe l'application et expose la session utilisateur actuelle ainsi que les actions d'authentification via le hook `useMe()` :

```tsx
import MagicLinkForm from "../components/auth/MagicLinkForm";
import { useMe } from "../components/auth/MeContext";

function UserNav() {
  const { user, isAuthenticated, logout } = useMe();

  if (!isAuthenticated) {
    return <MagicLinkForm />;
  }

  return (
    <div>
      <p>hello, {user.name}!</p>
      <button type="button" onClick={logout}>Se déconnecter</button>
    </div>
  );
}
```

Le hook `useMe()` expose l'état et les méthodes suivantes :

| Propriété / Méthode | Type | Description |
| :--- | :--- | :--- |
| `user` | `User \| null` | L'entité utilisateur connectée (ou `null` si anonyme). |
| `isAuthenticated` | `boolean` | `true` si une session utilisateur est active (`user != null`). |
| `sendMagicLink` | `(email: string) => Promise<void>` | Envoie un lien magique de connexion à l'adresse email spécifiée. |
| `verifyMagicLink` | `(token: string) => Promise<void>` | Valide un jeton de lien magique et établit la session. |
| `logout` | `() => Promise<void>` | Supprime le cookie de session sur le serveur et réinitialise l'état client. |
| `updateMe` | `(data) => Promise<void>` | Met à jour les informations du profil utilisateur (nom, email). |
| `updateMeAvatar` | `(file \| null) => Promise<void>` | Téléverse un nouvel avatar ou supprime l'avatar actuel. |
| `deleteMe` | `() => Promise<void>` | Supprime le compte de l'utilisateur connecté et le déconnecte. |

## Bonnes pratiques

* Gardez les composants UI simples en utilisant `use(getOrFetch(...))` pour la lecture et `mutate()` pour l'écriture.
* Fournissez systématiquement le tableau des chemins d'accès impactés à `mutate()` afin d'invalider le cache après chaque mutation.
* Accédez à l'état de session de manière déclarative avec `useMe()` plutôt que de faire transiter les informations utilisateur manuellement via les props de vos composants.

## Voir aussi

* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
* [[Comment les données circulent|comment-les-données-circulent-fr-FR]]
* [[Authentification|authentification-fr-FR]]
* [[API Express et validation|api-express-et-validation-fr-FR]]
* [[Créer ses premiers tests|créer-ses-premiers-tests-fr-FR]]
