**Summary**: This page describes the StartER testing strategy, based on **Contract-Driven Testing** for the API and **React Testing Library** for the interface.

## The importance of testing

In StartER, tests are not just for avoiding bugs; they serve as **living documentation**. The API's behavior is defined declaratively, making it easier to understand and maintain.

> [!TIP]
> Run the full suite with:
> ```bash
> npm run test
> ```

## API integration: Contract-Driven Testing

StartER uses an innovative approach: instead of writing imperative test files (repetitive `expect(res.status).toBe(200)`), we define **contracts**.

### The `tests/contracts.ts` file

This file is the single source of truth for your API's behavior. Each endpoint is documented by a set of scenarios.

```typescript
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

This approach allows:
* at a glance, to see all the handled error cases (401, 404, 400).
* adding a test by adding an object to a list.
* to ensure each contract is tested the same way (automatic management of JWT, CSRF tokens, and database mocks) by the test runner (`tests/api/contracts.test.ts`).

### The `check()` helper

Under the hood, StartER uses a `check()` utility (in `tests/api/test-utils.ts`) that automates the heavy lifting:
1. Mocking the logged-in user via JWT.
2. Injecting session cookies.
3. Simulating the database.
4. Validating the response structure.

## React Tests

React tests are located in `tests/react/` and focus on user behavior.

* **React Testing Library**: To interact with the DOM semantically (`getByRole`, `userEvent.click`).
* **Data Mocks**: The cache system is simulated to return the necessary data to the component without real network calls.

Example of a component test:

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

## File Organization

* `tests/contracts.ts`: definition of all API scenarios.
* `tests/api/contracts.test.ts`: the engine that executes the contracts.
* `tests/api/test-utils.ts`: database mocks and `check()` helper.
* `tests/react/`: component and navigation tests.

## Best Practices

* **Order by status**: In contracts, list cases by increasing HTTP code (200, 201, 400, 401...).
* **Snake Case**: Name your error scenarios in snake_case (e.g., `bad_request`, `unauthorized`).
* **Realistic data**: Use data close to reality in your mocks so the tests also serve as examples for future developers.

## CLI (Command Line)

| Command | Action |
| --- | --- |
| `npm run test` | Run all tests |
| `npm run coverage` | Display coverage report (V8) |
| `npx vitest tests/react` | Run React tests only |

## See also

* [[Authentication|Authentication-en-US]]
* [[Express API and Validation|Express-API-and-Validation-en-US]]
