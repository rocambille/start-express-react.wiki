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
// Example contract for reading an item
const contracts = {
  items: {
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
      }
    }
  }
};
```

### Benefits for AI workflow

Declarative contracts provide a clear structure for automated agents:

* An AI model reading the contract sees expected status codes (401, 404, 400) and response bodies upfront.
* Contract test failures provide immediate feedback when generated action logic returns an unexpected status code.
* The test runner (`tests/express/contracts.test.ts`) executes every contract uniformly, preventing test drift.

## Isolation and performance (SQLite)

StartER uses in-memory SQLite (`:memory:`) for test verification.

* Each API test starts with a fresh database instance, preventing state leakage between tests.
* The database schema (`schema.sql`) and migration scripts in `src/database/migrations/` are executed before each run to mirror production structure.
* In-memory operation avoids disk I/O, keeping test suite execution fast.

## React tests

React tests are located in `tests/react/` and focus on user behavior.

* **React Testing Library**: interact with the DOM semantically (`getByRole`, `userEvent.click`).
* **Data mocks**: the cache system is simulated using contract data, allowing the UI to be tested in isolation from the network.

Example component test:
```tsx
it("should display an item", async () => {
  await renderWithStub({
    path: "/items/:id",
    Component: ItemShow,
    initialEntries: [`/items/${allItems[0].id}`],
    me: fooUser,
  });

  await screen.findByRole("heading", { level: 1, name: allItems[0].title });

  // Verifies the component "called" the contract
  expectContractCall("items", "read", "success");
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
