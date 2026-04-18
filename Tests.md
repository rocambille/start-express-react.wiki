**Résumé** : Cette page décrit la stratégie de test de StartER, basée sur le **Contract-Driven Testing** pour l'API et **React Testing Library** pour l'interface.

## L'importance des tests

Dans StartER, les tests ne sont pas seulement là pour éviter les bugs, ils servent de **documentation vivante**. Le comportement de l'API est défini de manière déclarative, ce qui facilite sa compréhension et sa maintenance.

> [!TIP]
> Lancez la suite complète avec :
> ```bash
> npm run test
> ```

## Intégration API : Contract-Driven Testing

StartER utilise une approche innovante : au lieu d'écrire des fichiers de test impératifs (`expect(res.status).toBe(200)` répétitifs), on définit des **contrats**.

### Le fichier `tests/contracts.ts`

Ce fichier est la source de vérité unique pour le comportement de votre API. Chaque endpoint est documenté par un ensemble de scénarios.

```typescript
// Exemple de contrat pour la lecture d'un item
const contracts = {
  // ...
  items: {
    // ...
    read: {
      method: "get",
      path: "/api/items/1",
      cases: {
        success: {
          request: {},
          response: { status: 200, body: { id: 1, title: "Mon Item", user_id: 1 } },
        },
        not_found: {
          path: "/api/items/NaN",
          request: {},
          response: { status: 404, body: {} },
        },
      }
    }
    // ...
  },
  // ...
};
```

Cette approche permet :
* en un coup d'œil, de voir tous les cas d'erreur gérés (401, 404, 400).
* d'ajouter un test en ajoutant un objet dans une liste.
* d'assurer la consistance des tests grâce au lanceur de tests (`tests/api/contracts.test.ts`) qui s'assure que chaque contrat est testé de la même manière (gestion automatique du JWT, des tokens CSRF et des mocks de base de données).

### Le helper `check()`

Sous le capot, StartER utilise un utilitaire `check()` (dans `tests/api/test-utils.ts`) qui automatise les tâches répétitives :
1. Mocking de l'utilisateur connecté via JWT.
2. Injection des cookies de session.
3. Simulation de la base de données.
4. Validation de la structure de la réponse.

## Tests React

Les tests React se trouvent dans `tests/react/` et se concentrent sur le comportement utilisateur.

* **React Testing Library** : pour interagir avec le DOM de manière sémantique (`getByRole`, `userEvent.click`).
* **Mocks de données** : le système de cache est simulé pour renvoyer les données nécessaires au composant sans faire de vrais appels réseau.

Exemple de test de composant :

```tsx
it("should display an item", async () => {
  await renderWithStub(
    "/items/:id",                 // Route avec paramètres
    ItemShow,                     // Composant à tester
    [`/items/${allItems[0].id}`], // URL à tester
    { me: fooUser },              // Utilisateur connecté
  );

  await screen.findByRole("heading", { level: 1, name: allItems[0].title });

  expectContractCall("items", "browse", "success");
});
```

Où `expectContractCall("items", "browse", "success");` vérifie que le cas `success` du test `browse` pour le contrat `items` est bien fetché.

## Organisation des fichiers

* `tests/contracts.ts` : définition de tous les scénarios API.
* `tests/api/contracts.test.ts` : le moteur qui vérifie les contrats.
* `tests/api/test-utils.ts` : mocks de base de données et helper `check()`.
* `tests/react/` : tests des composants et de la navigation.

## Bonnes pratiques

* **Ordonnez par statut** : dans les contrats, listez les cas par code HTTP croissant (200, 201, 400, 401...).
* **Snake Case** : nommez vos scénarios d'erreur en snake_case (ex: `bad_request`, `unauthorized`).
* **Données réalistes** : utilisez des données proches de la réalité dans vos mocks pour que les tests servent aussi d'exemples aux futurs développeurs.

## CLI (Ligne de commande)

| Commande | Action |
| --- | --- |
| `npm run test` | Lance tous les tests |
| `npm run coverage` | Affiche le rapport de couverture (V8) |
| `npx vitest tests/react` | Lance uniquement les tests React |

## Voir aussi

* [[Authentification]]
* [[API Express et Validation]]
