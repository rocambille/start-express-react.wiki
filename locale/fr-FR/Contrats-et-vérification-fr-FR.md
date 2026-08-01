**Résumé** : Cette page décrit la stratégie de vérification de StartER, basée sur le **Contract-Driven Development** pour l'API et **React Testing Library** pour l'interface.

**Ce que vous apprendrez :**
- Définir des contrats API comme des objets TypeScript déclaratifs
- Utiliser SQLite en mémoire pour assurer l'isolation des tests
- Lancer des tests basés sur les contrats et interpréter leurs résultats

## La vérification à l'ère de l'IA

Dans StartER, les tests ne sont pas seulement là pour attraper des bugs ; ils servent de **garde-fous pour l'IA** et de **documentation vivante**. En définissant le comportement de l'API de manière déclarative dans le dossier `tests/contracts/`, vous fournissez une spécification claire que les agents IA peuvent utiliser pour générer et vérifier du code.

> [!TIP]
> Lancez la suite complète avec :
> ```bash
> npm run test
> ```

## Intégration API : les contrats comme instructions pour l'IA

Au lieu d'écrire des fichiers de test impératifs, StartER utilise une approche basée sur des **contrats**.

### Le dossier `tests/contracts/`

Ces fichiers sont la **source unique de vérité** pour votre API. Puisqu'ils exportent un objet TypeScript structuré, les agents IA peuvent les analyser pour comprendre exactement ce qu'ils doivent construire.

```typescript
// Exemple de contrat pour la lecture d'un item
const contracts = {
  items: {
    read: {
      method: "get",
      path: "/api/items/1",
      cases: {
        success: {
          request: {},
          response: { status: 200, body: { id: 1, title: "Mon Item", user_id: 1 } },
        },
        not_found: {
          specialPath: "/api/items/NaN",
          request: {},
          response: { status: 404, body: {} },
        },
      }
    }
  }
};
```

### Avantages pour le workflow IA

Les contrats déclaratifs fournissent une structure claire aux agents automatisés :

* Un modèle IA qui lit le contrat voit d'emblée les codes de statut attendus (401, 404, 400) et les structures de réponses.
* Les échecs de test de contrat fournissent un retour immédiat si l'action générée retourne un statut inattendu.
* Le lanceur de tests (`tests/express/contracts.test.ts`) exécute chaque contrat de manière uniforme, évitant ainsi toute dérive dans les tests.

## Isolation et performance (SQLite)

StartER utilise SQLite en mémoire (`:memory:`) pour la vérification des tests.

* Chaque test d'API démarre avec une instance de base de données dédiée, évitant les fuites d'état d'un test à l'autre.
* Le schéma (`schema.sql`) et les migrations dans `src/database/migrations/` sont appliqués avant chaque exécution pour refléter la structure exacte de production.
* L'exécution en mémoire évite les accès disque, ce qui maintient des temps d'exécution rapides.

## Tests React

Les tests React se trouvent dans `tests/react/` et se concentrent sur le comportement utilisateur.

* **React Testing Library** : pour interagir avec le DOM de manière sémantique (`getByRole`, `userEvent.click`).
* **Mocks de données** : le système de cache est simulé à l'aide des données du contrat, permettant de tester l'interface de manière isolée du réseau.

Exemple de test de composant :

```tsx
it("should display an item", async () => {
  await renderWithStub({
    path: "/items/:id",
    Component: ItemShow,
    initialEntries: [`/items/${allItems[0].id}`],
    me: fooUser,
  });

  await screen.findByRole("heading", { level: 1, name: allItems[0].title });

  // Vérifie que le composant a "appelé" le contrat
  expectContractCall("items", "read", "success");
});
```

## Bonnes pratiques pour la vérification IA

* **Contrat d'abord** : mettez toujours à jour les contrats dans le dossier `tests/contracts/` *avant* de demander à l'IA d'implémenter la logique.
* **Données réalistes** : utilisez des données proches de la réalité dans vos mocks pour que l'IA ait de bons exemples de structures de données.
* **Snake case** : nommez vos scénarios en snake_case (ex : `bad_request`, `unauthorized`) pour la cohérence.

## Voir aussi
* [[Workflow de prototypage IA|workflow-de-prototypage-ia-fr-FR]]
* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
* [[Créer ses premiers tests|créer-ses-premiers-tests-fr-FR]]
