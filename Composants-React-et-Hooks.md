**Résumé** : Cette page documente les concepts de base du routage côté client avec React Router et de la gestion de l'état avec des hooks personnalisés dans StartER.

## Routage et UI

Dans une application React, l'interface utilisateur (UI) est construite à l'aide de composants. Le routage côté client, assuré par React Router, permet de naviguer entre différentes vues sans recharger la page complète. Les **hooks** sont utilisés pour isoler la logique métier (fetch, mise à jour d'états) en dehors des composants purement visuels.

## Construire son interface

### Créer des routes

Couplé à [React Router en mode *data*](https://reactrouter.com/start/data/custom), StartER fournit un point d'entrée pour vos pages React dans le fichier `src/react/routes/tsx` : c'est dans ce fichier que vous devez déclarer vos routes React. Chaque route comporte deux parties obligatoires : un modèle d'URL et un élément à afficher quand le modèle matche avec l'URL courante dans la barre d'URL du navigateur.

Si vous souhaitez réaliser une <abbr title="Single Page Application">SPA</abbr>, votre fichier `routes.tsx` devrait ressembler à :

```tsx
import App from "./components/App";

export default [
  {
    path: "/",
    element: <App />
  },
];
```

Où `App` est le composant racine de votre SPA.

Dans le cas d'une <abbr title="Multi-Page Application">MPA</abbr>, votre fichier `routes.tsx` devrait exporter un tableau qui définit plusieurs routes. Un usage courant est d'ajouter un système de "layout" pour les éléments communs entre les pages : l'élément `<Outlet />` permet l'injection de la partie qui varie d'une page à une autre dans le `<Layout>`.

```tsx
function Layout({ children }) {
  return (
    <>
      <Header />
      <main>
        {children}
      </main>
      <Footer />
    </>
  );
}

export default [
  {
    path: "/",
    element: (
      <Layout>
        <Outlet /> {/* <Home /> or <About />,
        depending on the URL in the browser */}
      </Layout>
    ),
    children: [
      {
        index: true,
        element: <Home />,
      },
      {
        path: "/about",
        element: <About />,
      },
    ],
  },
];
```

Une fois vos routes définies, vous pouvez leur associer des composants React.

### Hook personnalisé

Un hook personnalisé est une fonction réutilisable qui encapsule de la logique liée à un besoin spécifique, comme la récupération ou la mise à jour de données.

Le fichier `hooks.ts` déclare un [hook personnalisé](https://fr.react.dev/learn/reusing-logic-with-custom-hooks) : `useItems`.

```tsx
export const useItems = () => {
  // do something
};
```

Ce hook personnalisé nous permet d'encapsuler une logique et d'en retourner une représentation.

```tsx
export const useItems = () => {
  // do some logic

  return {
    // some values resulting from logic
  };
};
```

Reste à remplir la valeur retournée par `useItems`. C'est là que le hook personnalisé commence à jouer son rôle : récupérer les données.

```tsx
import { cache } from "./utils";

export const useItems = () => {
  const items = use<Item[]>(cache("/api/items"));

  return {
    items,
  };
};
```

La fonction utilitaire `cache` permet de fetcher les données avec une mise en cache : c'est nécessaire pour éviter une boucle infinie d'appels avec la fonction `use` de React.

Également, `useItems` fournit des fonctions de rappel pour mettre à jour les items : ces fonctions ont la charge d'invalider explicitement le cache.

```tsx
import { cache, invalidateCache } from "../utils";

export const useItems = () => {
  const items = use<Item[]>(cache("/api/items"));

  const addItem = (partialItem: Omit<Item, "id">) => {
    // ...

    invalidateCache("/api/items");
  };

  return {
    items,
    addItem,
  };
};
```

> [!NOTE]
> Cet exemple est simplifié. Voir le [code complet](https://github.com/rocambille/start-express-react/blob/main/src/react/components/item/hooks.ts) pour les détails.

De cette façon, l'essentiel de la logique de récupération et de mise à jour des données côté client est centralisé dans le hook, séparant ainsi l'accès aux données de l'affichage.

## Bonnes pratiques et Cas d'usage

* **Séparez logique et affichage** : Utilisez des hooks personnalisés (`useItems`, `useAuth`, etc.) pour garder vos composants UI propres et simples.
* **Mise en cache** : Utilisez intelligemment la fonction utilitaire `cache` pour éviter les appels réseaux superflus.

## Voir aussi

* [[Créer sa première ressource]]
* [[Un serveur unique]]
