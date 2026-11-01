**Summary**: This page describes the StartER verification strategy, based on **Contract-Driven Development** for the API and **React Testing Library** for the interface.

**What you'll learn:**
- Define API contracts as declarative TypeScript objects
- Use in-memory SQLite to ensure test isolation
- Run contract-driven tests and interpret their results

## Verification in the AI era

In StartER, tests are not just for catching bugs; they serve as **AI guardrails** and **living documentation**. By defining the API behavior declaratively in `tests/contracts/`, you provide a clear specification that AI agents can use to generate and verify code.

> [!TIP]
> Run the full suite with:
> ```bash
> npm run test
> ```

## API integration: contracts as AI instruction sets

Instead of writing imperative test files, StartER uses a **contract-based** approach.

### The `tests/contracts/` directory

These files are the **single source of truth** for your API. Because they export a structured TypeScript object, AI agents can parse them to understand exactly what they need to build.

```typescript
// tests/contracts/items.ts: each file in tests/contracts/ is one contract
export default (<Contract>{
  read: {
    method: "get",
    path: "/api/items/1",
    cases: {
      success: {
        request: {},
        response: { status: 200, body: { id: 1, title: "My Item", user_id: 1 } },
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

### Benefits for AI workflow

Declarative contracts provide a clear structure for automated agents:

* An AI model reading the contract sees expected status codes (401, 404, 400) and response bodies upfront.
* Contract test failures provide immediate feedback when generated action logic returns an unexpected status code.
* The test runner (`tests/express/contracts.test.ts`) executes every contract uniformly, preventing test drift.

## Contract execution and failure diagnostics

Contract execution is automated by a single test runner: `tests/express/contracts.test.ts`.

Instead of manually writing tests for each route, the runner imports all contracts from `tests/contracts/`, resets the in-memory database before each case, and calls `check(test, caseName)`:

```bash
# Run only the API contract suite
npx vitest run tests/express/contracts.test.ts
```

When an implementation diverges from the contract, Vitest produces instant, actionable diagnostic feedback:

### Scenario 1: Status code mismatch (e.g. Route error or Auth Wall)

If an action returns `404 Not Found` or `401 Unauthorized` instead of the expected `200 OK`:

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

**Diagnostic**: The route was not registered in `src/express/routes.ts`, or an unexpected middleware (e.g. authentication wall) intercepted the request before reaching the action.

### Scenario 2: Schema & payload drift

If the database query or repository returns unexpected column names (e.g., `name` instead of `title`):

```text
FAIL  tests/express/contracts.test.ts > API Contracts > items > read > success
AssertionError: expected { id: 1, name: 'My Item', …(1) } to deeply equal { id: 1, title: 'My Item', …(1) }

- Expected
+ Received

  Object {
    "id": 1,
-   "title": "My Item",
+   "name": "My Item",
    "user_id": 1,
  }

 ❯ tests/express/test-utils.ts:194:27
    192|
    193|     expect(response.status).toBe(caseDetails.response.status);
    194|     expect(response.body).toEqual(caseDetails.response.body);
       |                           ^
```

**Diagnostic**: The action returned data, but the response schema does not match the contract definition. You immediately know whether to fix the SQL `SELECT` projection in the repository or update the contract.

### The AI correction loop

Because contract failures output exact diffs between expected and received payloads, you can paste the error output directly into your AI prompt:

> 🤖 **Prompt**: *"The contract test failed with this diff: [paste diff]. Fix `src/express/modules/item/itemRepository.ts` to project the columns required by the contract."*

## Isolation and performance (SQLite)

StartER uses in-memory SQLite (`:memory:`) for test verification.

* Each API test starts with a fresh database instance, preventing state leakage between tests.
* The database schema (`schema.sql`) and migration scripts in `src/database/migrations/` are executed before each run to mirror production structure.
* In-memory operation avoids disk I/O, keeping test suite execution fast.

## Test fixtures and the central registry

To guarantee predictable test results, test data is organized into frozen, immutable fixtures (`tests/fixtures/`) and managed centrally via `tests/fixtures/index.ts`.

### Semantic fixture naming

Fixtures use descriptive, intent-revealing names instead of generic placeholders:
* **`standardUser`**: a regular user account used for standard authenticated operations.
* **`userWithAvatar`**: a user fixture with a pre-configured avatar image.
* **`consumedTokenUser`**: a user fixture associated with an expired/consumed authentication token.
* **`firstItem`**, **`secondItem`**: deterministic resource instances linked to specific user owners via foreign keys (`user_id: standardUser.id`).

All fixture objects and collections are wrapped in `Object.freeze()` to prevent test cases from mutating shared state.

### Central fixture registry (`tests/fixtures/index.ts`)

Instead of hardcoded seeding logic inside test harnesses, `tests/fixtures/index.ts` exposes a central registry:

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
> Seeders must be registered in strict foreign key dependency order (e.g. `seedUsers` before `seedItems`).

## React tests

React tests are located in `tests/react/` and focus on user behavior. Instead of manually mocking `fetch` or creating route stubs by hand, StartER provides helpers in `tests/react/test-utils.tsx`:

* **`renderWithStub`**: bundles React Router's route stubbing, `MeContext` authentication state (`me: standardUser`), and initializes `userEvent`.
* **`requestValue` / `responseValue`**: retrieves values directly from your contracts in `tests/contracts/`, ensuring form inputs match contract expectations.
* **`expectContractCall`**: verifies that the component triggered the expected API contract call without manual network inspection.

Here is the contract-driven test for `<ItemCreate />` (`tests/react/components/item/ItemCreate.test.tsx`):

```tsx
it("should submit form and create an item", async () => {
  // 1. Arrange: render component inside a configured route stub with auth
  const { user } = await renderWithStub({
    path: "/items/new",
    Component: ItemCreate,
    initialEntries: ["/items/new"],
    me: standardUser,
  });

  // 2. Act: fill form using contract input data and submit
  await user.type(
    screen.getByLabelText(/title/i),
    String(requestValue("items", "create", "success", "title")),
  );
  await user.click(screen.getByRole("button"));

  // 3. Assert: verify the contract was satisfied and user was redirected
  expectContractCall("items", "create", "success");

  const navigate = ReactRouter.useNavigate();
  expect(navigate).toHaveBeenCalledWith(
    `/items/${responseValue("items", "create", "success", "insertId")}`,
  );
});
```

## Best practices for AI verification

* **Contract first**: always update your contract definitions in `tests/contracts/` *before* asking the AI to implement the logic.
* **Realistic data**: use data close to reality in your mocks so the AI has good examples of what the data looks like.
* **Snake case**: name your scenarios in snake_case (e.g., `bad_request`, `unauthorized`) for consistency.

## See also
* [[AI prototyping workflow]]
* [[Creating your first resource]]
* [[Creating your first tests]]
