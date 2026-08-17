**Résumé** : Cette page documente le fonctionnement de la réactivité des données dans StartER, s'appuyant sur le système de cache de React et le hook `useMutate`.

**Ce que vous apprendrez :**
- Identifier les composants React clés fournis par StartER
- Utiliser le hook `useMe()` et le `DataRefreshProvider`
- Comprendre comment les formulaires et les mutations fonctionnent dans StartER

## Routage, UI et mise en forme

Le routage est géré par **React Router**. Chaque page est un composant React associé à un chemin dans `src/react/routes.tsx`. Pour la mise en forme, StartER s'appuie sur une stratégie en 3 niveaux avec Pico CSS (voir [[Mise en forme et CSS|mise-en-forme-et-css-fr-FR]] pour tous les détails). StartER utilise une approche moderne basée sur les **Promesses** et le cache pour gérer le chargement des données.

## Gestion des données

StartER sépare la récupération des données (Lecture) de leur modification (Écriture).

### Lecture : `use()` et `getOrFetch()`

Pour charger des données, nous conseillons d'utiliser la fonction `use` de React couplé à la fonction utilitaire `getOrFetch` de StartER. Ces fonctions garantissent que la même requête n'est pas envoyée en boucle lors des re-rendus.

Exemple dans `ItemList.tsx` :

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

> [!TIP]
> Cet appel `getOrFetch` basique illustre la suspension de composant. Pour les ressources paginées nécessitant des en-têtes personnalisés et une analyse de réponse, voir [[Pagination|pagination-fr-FR]].

### Écriture : `useMutate()` et réactivité

Le challenge des applications React "data-driven" est de mettre à jour l'interface après une modification (mutation). StartER résout cela via le **DataRefreshContext** et le hook `useMutate`.

#### Le cycle de vie d'une mutation :
1. **Mutation** : appel API (POST/PUT/DELETE) via la fonction `apiMutate()`.
2. **Invalidation** : suppression des données périmées du cache via `forget()`. Il est également possible de vider intégralement le cache en utilisant `forget("*")`.
3. **Refresh** : déclenchement d'un rafraîchissement global via un "tick" (`refreshCounter`) qui force React à re-suspendre les composants et donc à re-fetcher la donnée fraîche.

Le hook `useMutate` encapsule ces trois étapes :

```tsx
// src/react/components/item/ItemCreate.tsx
const mutate = useMutate();

const addItem = async (partialItem) => {
  await mutate(
    "/api/items",     // URL
    "post",           // Méthode
    partialItem,      // Corps de la requête
    ["/api/items"]    // Chemins à oublier dans le cache
  );

  // Redirection ou message de succès
};
```

### DataRefreshProvider

Pour que ce système fonctionne, l'application doit être enveloppée dans un `<DataRefreshProvider>`. Ce dernier est déjà configuré dans `src/react/routes.tsx`.

Il fournit un mécanisme de "global signaling" : dès qu'une mutation réussit, tous les composants utilisant des données mises en cache (et invalidées) vont se mettre à jour automatiquement pour afficher la donnée la plus récente.

## Bonnes pratiques

* Gardez les composants UI simples en utilisant `use(getOrFetch(...))` pour la lecture et `useMutate()` pour l'écriture.
* Fournissez systématiquement le tableau des chemins d'accès impactés à `useMutate()` afin d'invalider le cache après chaque mutation.

## Voir aussi

* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
* [[Comment les données circulent|comment-les-données-circulent-fr-FR]]
* [[API Express et validation|api-express-et-validation-fr-FR]]
* [[Créer ses premiers tests|créer-ses-premiers-tests-fr-FR]]
