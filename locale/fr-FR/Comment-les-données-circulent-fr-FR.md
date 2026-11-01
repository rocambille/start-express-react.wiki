**Résumé** : Cette page explique le cycle complet de circulation des données dans StartER, de la récupération des données à leur modification et au rafraîchissement de l'interface.

**Ce que vous apprendrez :**
- Comprendre le cycle cache, rendu, mutation, invalidation
- Utiliser `mutate()` avec l'invalidation explicite des chemins de cache
- Comprendre la réactivité ciblée et l'invalidation avec `useRefresh()`

## Vue d'ensemble

StartER utilise une approche légère et native pour la gestion des données. Il n'y a aucune bibliothèque externe de gestion d'état (Redux, Zustand, etc.). Les données circulent à travers un cycle de **fetch → cache → rendu → mutation → invalidation → re-fetch**.

Les deux fichiers clés sont :

* `src/react/helpers/cache.ts` : mise en cache, invalidation et réactivité
* `src/react/helpers/mutate.ts` : écriture des données

## Le cycle de circulation des données

### Lecture

```text
┌──────────────────────────────────────────────────────────────────┐
│                        Composant React                           │
│                                                                  │
│   const items = use(getOrFetch<Item[]>("/api/items"));           │
│                         │                                        │
│                         ▼                                        │
│              ┌────────────────────────┐                          │
│              │ getOrFetch("/api/...") │──── Cache HIT ──→ return │
│              └────────────────────────┘                          │
│                         │ Cache MISS                             │
│                         ▼                                        │
│              ┌─────────────────────┐                             │
│              │  fetch("/api/...")  │──→ API Express ──→ SQLite   │
│              └─────────────────────┘                             │
│                         │                                        │
│                         ▼                                        │
│                    Stocker en cache                              │
│                    Rendre le composant                           │
└──────────────────────────────────────────────────────────────────┘
```

### Écriture

```text
                   L'utilisateur déclenche
                       une mutation
                            │
                            ▼
┌──────────────────────────────────────────────────────────────────┐
│                        mutate()                                  │
│                                                                  │
│   1. fetch(url, { method, body })                                │
│      └── Inclut le jeton CSRF (cookie + header)                  │
│                                                                  │
│   2. cache.refresh(paths)                                        │
│      ├── supprime les entrées périmées du cache                  │
│      └── notifie les composants abonnés (useRefresh)             │
│          └── Les composants abonnés se re-suspendent             │
│              └── React appelle use(getOrFetch(...)) à nouveau    │
│                  └── Cache MISS → nouveau fetch → re-rendu       │
└──────────────────────────────────────────────────────────────────┘
```

## Lecture des données en détail

### `getOrFetch(path)`

Le helper `getOrFetch` dans `src/react/helpers/cache.ts` stocke les réponses API sous forme de Promesses dans une `Map` en mémoire. Lorsqu'un composant appelle `getOrFetch("/api/items")` :

1. **Cache hit** : retourne immédiatement la Promesse stockée (aucun appel réseau).
2. **Cache miss** : crée une Promesse `fetch()`, la stocke dans la Map, et la retourne.

Voici le cœur de la logique, simplifié. Consultez `cache.ts` pour le paramètre `options`, le TTL et le cache réservé au navigateur (côté serveur, chaque appel lance un fetch) :

```typescript
export const getOrFetch = <T>(url: string): Promise<T> => {
  const cachedPromise = promisesByUrl.get(url);

  if (cachedPromise) {
    return cachedPromise as Promise<T>;
  }

  const promise: Promise<T> = fetch(url).then((response) => {
    if (!response.ok) {
      throw new Error(`${response.status}: ${response.statusText}`);
    }

    return response.json();
  });

  promisesByUrl.set(url, promise);

  return promise;
};
```

> [!NOTE]
> Le cache stocke des **Promesses**, pas des valeurs résolues. C'est un prérequis du hook `use` de React, qui s'appuie sur l'identité de la Promesse pour gérer la suspension correctement.
> Les entrées en cache expirent après un TTL configurable (`DEFAULT_TTL = 5 * 60 * 1000`, 5 minutes) et les promesses rejetées sont automatiquement évincées afin que les nouvelles tentatives re-fetchent les données fraîches.

### `use(promise)`

Le hook `use()` de React 19 suspend le composant jusqu'à ce que la Promesse soit résolue. Combiné avec `getOrFetch()`, cela signifie :

- **Premier rendu** : le composant se suspend → le fetch se déclenche → les données arrivent → le composant se rend.
- **Rendus suivants** : cache hit → pas de suspension → rendu instantané.

```tsx
import { use } from "react";
import { getOrFetch, useRefresh } from "../../helpers/cache";

function ItemList() {
  useRefresh("/api/items");
  const items = use(getOrFetch<Item[]>("/api/items"));

  return (
    <ul>
      {items.map(item => <li key={item.id}>{item.title}</li>)}
    </ul>
  );
}
```

> [!TIP]
> La signature simple `getOrFetch<Item[]>("/api/items")` est présentée ici par souci de clarté. Pour les ressources paginées, `getOrFetch` accepte un paramètre optionnel `options` avec les en-têtes de requête et une analyse personnalisée. Voir [[Pagination|pagination-fr-FR]].

## Écriture des données en détail

### `mutate()`

La fonction `mutate` (`src/react/helpers/mutate.ts`) orchestre deux étapes en séquence :

1. **Appel API** : envoie la requête de mutation (POST, PUT ou DELETE) avec attachement automatique du jeton CSRF.
2. **Éviction ciblée et rafraîchissement** via `cache.refresh(paths)` : si des chemins sont fournis, supprime les chemins spécifiés du cache en mémoire et notifie les composants abonnés (`useRefresh(paths)`) pour qu'ils se re-suspendent et re-fetchent les données fraîches.

```tsx
export const mutate = async (
  url: string,
  method: "post" | "put" | "delete",
  body?: unknown,
  paths?: string | string[],
) => {
  const headers: Record<string, string> = {
    "X-CSRF-Token": await csrfToken(),
  };

  const init: RequestInit = { method, headers };

  if (body != null) {
    if (body instanceof FormData) {
      init.body = body;
    } else {
      headers["Content-Type"] = "application/json";
      init.body = JSON.stringify(body);
    }
  }

  const response = await fetch(url, init);

  if (!response.ok) {
    throw new Error(`${response.status}: ${response.statusText}`);
  }

  if (paths != null) {
    cache.refresh(paths);
  }

  return response;
};
```

### Exemple : créer un item

```tsx
import { mutate } from "../helpers/mutate";

const addItem = async (partialItem: Omit<Item, "id" | "user_id">) => {
  await mutate("/api/items", "post", partialItem, ["/api/items"]);

  navigate("/items");
};
```

Après l'exécution de `mutate()` :
1. La requête POST a été envoyée et a réussi.
2. La Promesse en cache pour `"/api/items"` a été supprimée via `refresh()`.
3. Les composants abonnés ont été notifiés.
4. Tout composant appelant `useRefresh("/api/items")` se re-suspendra, déclenchant un nouveau GET via `use(getOrFetch(...))` et un re-rendu avec la liste mise à jour.

### Réactivité ciblée : `useRefresh()`

L'invalidation du cache et la réactivité sont directement intégrées dans `src/react/helpers/cache.ts`, sans overhead de provider de contexte :
- Les composants s'abonnent via `useRefresh(paths)` pour recevoir des notifications de rafraîchissement pour un chemin, plusieurs chemins, ou tous les chemins (par défaut `"*"`).
- `cache.refresh(paths)` invalide les entrées correspondantes et déclenche les re-rendus uniquement pour les composants abonnés à ces chemins.
- Les pages, menus et layouts non concernés restent totalement inchangés.

### `refresh(paths)`

La fonction `refresh` prend en charge à la fois l'invalidation du cache et les notifications ciblées :

* **Préfixe de chemin** : `refresh("/api/items")` supprime toutes les entrées dont la clé commence par `"/api/items"` (incluant `"/api/items/1"`, `"/api/items/2"`, etc.) et notifie les composants abonnés.
* **Plusieurs chemins** : `refresh(["/api/items", "/api/users"])` supprime les entrées correspondantes et notifie les composants pour plusieurs chemins.
* **Wildcard / Valeur par défaut** : `refresh("*")` ou appeler `refresh()` sans argument vide l'intégralité du cache et notifie tous les abonnés.

## Bonnes pratiques

* **Toujours spécifier les chemins à rafraîchir** : sans spécifier les chemins dans `mutate()`, l'utilisateur verra des données obsolètes.
* **Utiliser `refresh("*")` avec parcimonie** : cela vide l'intégralité du cache et force tous les composants abonnés à re-fetcher.
* **Garder les composants atomiques** : chaque composant devrait posséder son propre appel `use(getOrFetch(...))` plutôt que de propager les données via des chaînes de props profondes.
* **Invalidation explicite plutôt qu'implicite** : il est préférable de lister chaque chemin impacté (par exemple, `["/api/items", "/api/items/1"]`) plutôt que de recourir à l'invalidation par wildcard.

## Voir aussi

* [[Composants et hooks React|composants-et-hooks-react-fr-FR]]
* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
