**Summary**: This page describes the StartER testing strategy, based on **Contract-Driven Testing** for the API and **React Testing Library** for the interface.

## The importance of testing

In StartER, tests are not just for avoiding bugs; they serve as **living documentation**. The API's behavior is defined declaratively, making it easier to understand and maintain.

> [!TIP]
> Run the full suite with:
> ```bash
> npm run test
> ```

## API integration: Contract-Driven Testing

Instead of writing imperative test files (repetitive `expect(res.status).toBe(200)`), StartER uses a **contract-based** approach.

### The `tests/contracts.ts` file

This file is the single source of truth for your API's behavior. Each endpoint is documented by a set of scenarios.

```typescript
// Example contract for reading an item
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
          response: { status: 200, body: { id: 1, title: "My Item", user_id: 1 } },
        },
        not_found: {
          specialPath: "/api/items/NaN",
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

This approach allows:
* seeing all handled error cases (401, 404, 400) at a glance.
* adding a test by adding an object to a list.
* ensuring consistency through the test runner (`tests/api/contracts.test.ts`) which ensures that every contract is tested the same way.

### Isolation and performance (SQLite)

A major strength of StartER lies in using **in-memory SQLite** for testing:

1. **Perfect isolation**: each API test starts with a fresh, independent database created in memory (`:memory:`). This ensures that one test can never corrupt the data of another.
2. **Schema compliance**: before each scenario, the schema (`schema.sql`) is applied. You are always testing against a real, up-to-date database structure.
3. **Zero side effects**: your local database file (`database.sqlite`) is never touched by the tests.
4. **Speed**: execution is near-instant because no disk access is required.

### The `check()` helper

Under the hood, StartER uses a `check()` utility (in `tests/api/test-utils.ts`) that automates repetitive tasks:
1. Mocking the logged-in user via JWT.
2. Injecting session cookies.
3. **Database mocking** (loading scenario-specific data).
4. Validating the response structure.

## React tests

React tests are located in `tests/react/` and focus on user behavior.

* **React Testing Library**: to interact with the DOM semantically (`getByRole`, `userEvent.click`).
* **Data mocks**: the cache system is simulated to return the necessary data to the component without real network calls.

Example component test:

```tsx
it("should display an item", async () => {
  await renderWithStub(
    "/items/:id",                 // Route with parameters
    ItemShow,                     // Component to test
    [`/items/${allItems[0].id}`], // URL to test
    { me: fooUser },              // Logged-in user
  );

  await screen.findByRole("heading", { level: 1, name: allItems[0].title });

  expectContractCall("items", "read", "success");
});
```

Where `expectContractCall("items", "read", "success");` verifies that the `success` case of the `read` test for the `items` contract is indeed fetched.

## File organization

* `tests/contracts.ts`: definition of all API scenarios.
* `tests/api/contracts.test.ts`: the engine that executes the contracts.
* `tests/api/test-utils.ts`: SQLite `:memory:` initialization and `check()` helper.
* `tests/react/`: component and navigation tests.

## Best practices

* **Order by status**: in contracts, list cases by increasing HTTP code (200, 201, 400, 401...).
* **Snake Case**: name your error scenarios in snake_case (e.g., `bad_request`, `unauthorized`).
* **Realistic data**: use data close to reality in your mocks so the tests also serve as examples for future developers.

## CLI (Command Line Interface)

| Command | Action |
| --- | --- |
| `npm run test` | Run all tests |
| `npm run test -- tests/react` | Run React tests only |

## See also

* [[Authentication|Authentication-en-US]]
* [[Express API and Validation|Express-API-and-Validation-en-US]]
