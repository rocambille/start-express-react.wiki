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
// tests/contracts/items.ts: each file in tests/contracts/ is one contract
export default (<Contract>{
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
    },
  },
});
```

### Avantages pour le workflow IA

Les contrats déclaratifs fournissent une structure claire aux agents automatisés :

* Un modèle IA qui lit le contrat voit d'emblée les codes de statut attendus (401, 404, 400) et les structures de réponses.
* Les échecs de test de contrat fournissent un retour immédiat si l'action générée retourne un statut inattendu.
* Le lanceur de tests (`tests/express/contracts.test.ts`) exécute chaque contrat de manière uniforme, évitant ainsi toute dérive dans les tests.

## Exécution des contrats et diagnostic des échecs

L'exécution des contrats est automatisée par un lanceur de tests unique : `tests/express/contracts.test.ts`.

Plutôt que d'écrire manuellement des fichiers de tests pour chaque route, le lanceur importe tous les contrats depuis `tests/contracts/`, réinitialise la base de données en mémoire avant chaque cas de test, et appelle `check(test, caseName)` :

```bash
# Lancer uniquement la suite de contrats d'API
npx vitest run tests/express/contracts.test.ts
```

Lorsqu'une implémentation s'écarte du contrat, Vitest produit un retour diagnostique clair et immédiat :

### Scénario 1 : Différence de code de statut (ex : Erreur de route ou mur d'authentification)

Si une action renvoie `404 Not Found` ou `401 Unauthorized` au lieu du statut `200 OK` attendu :

```text
FAIL  tests/express/contracts.test.ts > API Contracts > items > read > success
AssertionError: expected 404 to be 200 // Object.is equality

- Expected:
200
+ Received:
404

 ❯ tests/express/test-utils.ts:193:29
    191|     response = await apiCall;
    192|
    193|     expect(response.status).toBe(caseDetails.response.status);
       |                             ^
```

**Diagnostic** : La route n'a pas été déclarée dans `src/express/routes.ts`, ou un middleware (par exemple le mur d'authentification) a intercepté la requête avant d'atteindre l'action.

### Scénario 2 : Dérive de schéma et de données

Si la requête en base de données ou le repository renvoie des noms de colonnes inattendus (ex : `name` au lieu de `title`) :

```text
FAIL  tests/express/contracts.test.ts > API Contracts > items > read > success
AssertionError: expected { id: 1, name: 'Mon Item', …(1) } to deeply equal { id: 1, title: 'Mon Item', …(1) }

- Expected
+ Received

  Object {
    "id": 1,
-   "title": "Mon Item",
+   "name": "Mon Item",
    "user_id": 1,
  }

 ❯ tests/express/test-utils.ts:194:27
    192|
    193|     expect(response.status).toBe(caseDetails.response.status);
    194|     expect(response.body).toEqual(caseDetails.response.body);
       |                           ^
```

**Diagnostic** : L'action a bien renvoyé des données, mais la structure de la réponse ne correspond pas à la définition du contrat. Vous savez immédiatement s'il faut corriger la projection SQL `SELECT` dans le repository ou ajuster le contrat.

### La boucle de correction avec l'IA

Puisque les échecs de contrats affichent la différence exacte entre le résultat attendu et le résultat obtenu, vous pouvez coller directement l'erreur dans votre prompt :

> 🤖 **Prompt** : *"Le test de contrat a échoué avec cette différence : [coller le diff]. Corrige `src/express/modules/item/itemRepository.ts` pour projeter les colonnes requises par le contrat."*

## Isolation et performance (SQLite)

StartER utilise SQLite en mémoire (`:memory:`) pour la vérification des tests.

* Chaque test d'API démarre avec une instance de base de données dédiée, évitant les fuites d'état d'un test à l'autre.
* Le schéma (`schema.sql`) et les migrations dans `src/database/migrations/` sont appliqués avant chaque exécution pour refléter la structure exacte de production.
* L'exécution en mémoire évite les accès disque, ce qui maintient des temps d'exécution rapides.

## Fixtures de test et registre central

Pour garantir des résultats de tests prévisibles, les données de test sont organisées dans des fixtures immuables et figées (`tests/fixtures/`) et gérées de manière centralisée via `tests/fixtures/index.ts`.

### Nommage sémantique des fixtures

Les fixtures utilisent des noms descriptifs et explicites plutôt que des espaces réservés génériques :
* **`standardUser`** : un compte utilisateur classique utilisé pour les opérations authentifiées standards.
* **`userWithAvatar`** : une fixture d'utilisateur disposant d'un avatar préconfiguré.
* **`consumedTokenUser`** : une fixture d'utilisateur associée à un jeton d'authentification expiré ou déjà consommé.
* **`firstItem`**, **`secondItem`** : des instances déterministes de ressources liées à des propriétaires spécifiques via des clés étrangères (`user_id: standardUser.id`).

Tous les objets et collections de fixtures sont encapsulés avec `Object.freeze()` afin d'empêcher les tests de muter l'état partagé.

### Registre central des fixtures (`tests/fixtures/index.ts`)

Plutôt que d'avoir une logique de seed codée en dur dans chaque harnais de test, `tests/fixtures/index.ts` expose un registre centralisé :

```typescript
import type { DatabaseSync } from "node:sqlite";
import { seedAuthTokens } from "./auth";
import { seedItems } from "./items";
import { seedUsers } from "./users";

export type Seeder = (db: DatabaseSync) => void;

export const seeders: readonly Seeder[] = Object.freeze([
  seedUsers,
  seedItems,
  seedAuthTokens,
]);

export * from "./auth";
export * from "./items";
export * from "./users";
```

> [!WARNING]
> Les seeders doivent être enregistrés dans l'ordre strict de dépendance des clés étrangères (ex. `seedUsers` avant `seedItems`).

## Tests React

Les tests React se trouvent dans `tests/react/` et se concentrent sur le comportement utilisateur. Plutôt que de mocker manuellement `fetch` ou de construire des route stubs à la main, StartER fournit des utilitaires dans `tests/react/test-utils.tsx` :

* **`renderWithStub`** : encapsule le stub de routage de React Router, l'état d'authentification de `MeContext` (`me: standardUser`), et initialise `userEvent`.
* **`requestValue` / `responseValue`** : extrait directement les données de vos contrats dans `tests/contracts/`, garantissant que les champs du formulaire correspondent aux attentes du contrat.
* **`expectContractCall`** : vérifie que le composant a déclenché l'appel d'API attendu sans inspection réseau manuelle.

Voici le test basé sur les contrats pour `<ItemCreate />` (`tests/react/components/item/ItemCreate.test.tsx`) :

```tsx
it("should submit form and create an item", async () => {
  // 1. Arrange : rendre le composant dans un stub configuré avec l'authentification
  const { user } = await renderWithStub({
    path: "/items/new",
    Component: ItemCreate,
    initialEntries: ["/items/new"],
    me: standardUser,
  });

  // 2. Act : remplir le formulaire avec les données du contrat et soumettre
  await user.type(
    screen.getByLabelText(/title/i),
    String(requestValue("items", "create", "success", "title")),
  );
  await user.click(screen.getByRole("button"));

  // 3. Assert : vérifier que le contrat est validé et que l'utilisateur est redirigé
  expectContractCall("items", "create", "success");

  const navigate = ReactRouter.useNavigate();
  expect(navigate).toHaveBeenCalledWith(
    `/items/${responseValue("items", "create", "success", "insertId")}`,
  );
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
