**Résumé** : Apprenez à tester votre application, en commençant par les requêtes les plus simples, en gérant les jetons de sécurité, et enfin en comprenant pourquoi StartER utilise un système de "contrats" avancé.

**Ce que vous apprendrez :**
- Écrire un test GET avec supertest
- Gérer les jetons CSRF dans les tests POST/PUT/DELETE
- Tester des composants React avec Testing Library
- Comprendre pourquoi le système de contrats existe

## Le continuum de tests

StartER utilise une architecture de **tests pilotés par contrat** (située dans le dossier `tests/contracts/`) pour vérifier automatiquement la base de code. Bien que ce système soit efficace, il est abstrait et n'est pas recommandé pour les débutants.

Lorsque vous construisez vos propres fonctionnalités, la meilleure façon d'apprendre est d'écrire des tests "linéaires" standards en utilisant `vitest`, `supertest` et `testing-library`. Explorons comment les tests évoluent du plus simple au plus complexe.

## Niveau 1 : le test le plus simple (GET)

La façon la plus simple de tester votre API est avec une requête `GET`, car elle ne modifie pas de données et ne nécessite pas de jetons de sécurité.

StartER fournit un endpoint intégré `/api/health` dans `src/express/routes.ts` qui ne nécessite aucune authentification, aucun jeton CSRF et aucune configuration de base de données. Écrivons un test pour celui-ci :

```typescript
import express from "express";
import request from "supertest";

import routes from "../../src/express/routes";

const app = express();
app.use(routes);

describe("API Health", () => {
  it("devrait renvoyer hello world", async () => {
    // 1. Arrange & Act : Envoyer une requête GET
    const response = await request(app).get("/api/health");

    // 2. Assert : Vérifier le code de statut et le corps
    expect(response.status).toBe(200);
    expect(response.body).toEqual({ hello: "world" });
  });
});
```

> [!TIP]
> **Où placer vos tests ?**
> * **Dossier dédié** : placez vos tests d'intégration dans un dossier `tests/` central (ex : `tests/express/health.test.ts` ou `tests/react/components/`) pour garder vos dossiers sources propres.
> * **Colocalisation** : gardez vos tests unitaires directement à côté de vos fichiers sources (ex : `itemActions.test.ts` à côté de `itemActions.ts`) pour un contexte immédiat.
>
> Les deux sont de bonnes pratiques ! StartER vous laisse choisir ce qui convient le mieux à votre flux de travail.

> [!TIP]
> **Comment lancer vos tests ?**
> Pour exécuter un seul fichier de test sans le bruit de la suite complète et du rapport de couverture :
> ```bash
> npx vitest run tests/express/health.test.ts
> ```
> Voir [[Lancer vos tests|créer-ses-premiers-tests-fr-FR#lancer-vos-tests]] en bas de cette page pour plus d'options.

## Niveau 2 : mutation et CSRF (POST)

Lorsque vous essayez de tester une requête `POST`, `PUT` ou `DELETE`, vous rencontrerez une erreur `401 Unauthorized` si vous ne fournissez pas de jetons CSRF. Pourquoi ? 

StartER impose une protection CSRF par double-submit cookie sur toutes les routes de mutation pour prévenir les attaques malveillantes. Pour tester une requête `POST`, vous devez simuler manuellement cette protection en envoyant un cookie et une en-tête correspondants.

Puisque `POST /api/health` renvoie le corps de la requête sans exiger d'authentification utilisateur, c'est l'endpoint idéal pour isoler et comprendre les tests CSRF :

```typescript
it("devrait renvoyer la charge utile avec un CSRF valide", async () => {
  // 1. Arrange : Créer un faux jeton CSRF
  const fakeCsrfToken = "test-csrf-token";

  // 2. Act : Envoyer la requête POST avec le jeton dans le cookie ET dans l'en-tête
  const response = await request(app)
    .post("/api/health")
    .set("Cookie", [`__Host-x-csrf-token=${fakeCsrfToken}`])
    .set("X-CSRF-Token", fakeCsrfToken)
    .send({ ping: "pong" });

  // 3. Assert
  expect(response.status).toBe(200);
  expect(response.body).toEqual({ ping: "pong" });
});
```

> [!TIP]
> **Tester les endpoints manuellement avec des clients HTTP & cURL**  
> Avant d'écrire des tests d'intégration avec Supertest, vous pouvez tester vos routes de mutation avec l'extension **REST Client** de VS Code (fichiers `.http`), cURL ou Postman. Consultez la page [[Sécurité|sécurité-fr-FR#tester-lapi-hors-du-navigateur-rest-client-vs-code-curl-postman]] pour une séquence d'exécution HTTP brute en 3 étapes.

## Niveau 2.5 : tester l'interface (React)

Tester des composants React implique de les rendre et de simuler les interactions de l'utilisateur. Pour les composants qui dépendent du routage (comme les liens ou la navigation), vous avez besoin d'un **Route Stub**.

Voici à quoi ressemblerait un test manuel du composant `<ItemCreate />`, sans aucune aide du framework :

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { createRoutesStub } from "react-router"; 
import { vi } from "vitest";

import ItemCreate from "../../../../src/react/components/item/ItemCreate";

describe("Composant ItemCreate", () => {
  it("devrait soumettre le formulaire correctement", async () => {
    // 1. Arrange : Mocker manuellement les API du navigateur
    // (jsdom n'a pas de cookieStore, utilisé par mutate() pour le jeton CSRF)
    vi.stubGlobal("cookieStore", { get: vi.fn(), set: vi.fn() });

    const fetchMock = vi.spyOn(global, "fetch").mockResolvedValue({
      ok: true,
      status: 201,
      json: async () => ({ insertId: 1 }),
    } as Response);

    const user = userEvent.setup();

    // 2. Act : Créer un "route stub" pour le composant et sa cible de redirection
    const Stub = createRoutesStub([
      { path: "/items/new", Component: ItemCreate },
      { path: "/items/:id", Component: () => null },
    ]);

    render(<Stub initialEntries={["/items/new"]} />);

    // 3. Act : Simuler l'interaction utilisateur
    await user.type(await screen.findByLabelText(/title/i), "My Test Item");
    await user.click(screen.getByRole("button", { name: /add/i }));

    // 4. Assert : Vérifier l'appel fetch
    await vi.waitFor(() =>
      expect(fetchMock).toHaveBeenCalledWith(
        expect.stringContaining("/api/items"),
        expect.objectContaining({ method: "post" }),
      ),
    );
  });
});
```

Remarquez l'effort : vous devez mocker manuellement `fetch` et `cookieStore`, construire un route stub, simuler chaque interaction utilisateur, et vérifier l'appel mocké. Ça fonctionne pour un composant. Mais à mesure que votre application grandit, répéter cela pour chaque composant devient un fardeau considérable.

## Niveau 3 : le point de bascule (pourquoi les contrats existent)

Dans les niveaux 1 et 2, tester `/api/health` était direct car il ne nécessite ni authentification ni état de base de données.

Maintenant, imaginez tester une véritable mutation métier comme `POST /api/items`. Comme cette route est protégée à la fois par le mur d'authentification (`verifyAccessToken`) et des contraintes de base de données, la tester manuellement nécessite :

1. Générer un faux jeton JWT signé avec `APP_SECRET`
2. S'assurer que l'utilisateur et les entités liées existent dans SQLite (état de la base de données)
3. Envoyer le cookie de session `__Host-auth=jwt`
4. Envoyer le cookie CSRF `__Host-x-csrf-token=token`
5. Envoyer l'en-tête de requête `X-CSRF-Token: token`

La même chose s'applique à React : à mesure que vos composants se développent et effectuent plusieurs appels API, simuler `fetch` manuellement pour chaque test devient un fardeau considérable.

**C'est exactement pour cela que le système de contrats et de fixtures existe.**

StartER abstrait cette lourdeur répétitive grâce à deux mécanismes complémentaires :
* **Les fixtures centrales (`tests/fixtures/`)** : Des données simulées préconfigurées et des seeders qui alimentent automatiquement une base SQLite propre en mémoire avant chaque exécution de test.
* **Les contrats déclaratifs (`tests/contracts/`)** : Une source unique de vérité définissant les requêtes et les réponses HTTP attendues, automatiquement vérifiées sur Express et sur React.

Pour plus de détails, consultez la page [[Contrats et vérification|contrats-et-vérification-fr-FR]].

## Lancer vos tests

Vitest est configuré pour trouver automatiquement tout fichier se terminant par `.test.ts` ou `.test.tsx`.

Pour exécuter un **seul fichier de test** (rapide, sans bruit de couverture) :

```bash
npx vitest run tests/express/health.test.ts
```

Pour exécuter la **suite de tests complète** avec couverture :

```bash
npm run test
```

Voir [[Scripts CLI|scripts-cli-fr-FR]] pour toutes les commandes `npm run` disponibles.

## Voir aussi
* [[Contrats et vérification|contrats-et-vérification-fr-FR]]
* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
