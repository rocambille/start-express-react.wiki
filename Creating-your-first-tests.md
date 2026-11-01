**Summary**: Learn how to test your application, starting from the simplest requests to dealing with security tokens and understanding why StartER uses an advanced "contract" system.

**What you'll learn:**
- Write a GET test with supertest
- Handle CSRF tokens in POST/PUT/DELETE tests
- Test React components with Testing Library
- Understand why the contract system exists

## The testing continuum

StartER uses an advanced **Contract-driven testing** architecture (located in `tests/contracts/`) to automatically verify the core framework's health. While this is powerful, it is abstract and not recommended for beginners.

When building your own features, the best way to learn is by writing standard, "linear" tests using `vitest`, `supertest`, and `testing-library`. Let's explore how tests evolve from simple to complex.

## Level 1: the simplest test (GET)

The easiest way to test your API is with a `GET` request, as it doesn't modify data and doesn't require security tokens.

StartER provides a built-in `/api/health` endpoint in `src/express/routes.ts` that requires no authentication, no CSRF token, and no database setup. Let's write a test for it:

```typescript
import express from "express";
import request from "supertest";

import routes from "../../src/express/routes";

const app = express();
app.use(routes);

describe("Health API", () => {
  it("should return hello world", async () => {
    // 1. Arrange & Act: Send a GET request
    const response = await request(app).get("/api/health");

    // 2. Assert: Verify the status code and body
    expect(response.status).toBe(200);
    expect(response.body).toEqual({ hello: "world" });
  });
});
```

> [!TIP]
> **Where to put your tests?**
> * **Dedicated folder**: place integration tests in a central `tests/` directory (e.g. `tests/express/health.test.ts` or `tests/react/components/`) to keep your source folders clean.
> * **Colocation**: keep unit tests right next to your source files (e.g. `itemActions.test.ts` next to `itemActions.ts`) for immediate context.
>
> Both are valid industry practices! StartER lets you choose what fits your workflow best.

> [!TIP]
> **How to run your tests?**
> To run a single test file without the noise of the full suite and coverage report:
> ```bash
> npx vitest run tests/express/health.test.ts
> ```
> See [[Running your tests|Creating-your-first-tests#running-your-tests]] at the bottom of this page for more options.

## Level 2: mutation and CSRF (POST)

When you try to test a `POST`, `PUT`, or `DELETE` request, you will encounter a `401 Unauthorized` error if you do not provide CSRF tokens. Why? 

StartER enforces double-submit cookie CSRF protection on all mutative routes to prevent malicious cross-site attacks. To test a `POST` request, you must manually simulate this protection by sending a matching cookie and header.

Because `POST /api/health` echoes the request body without requiring user authentication, it is the ideal endpoint to learn CSRF testing in isolation:

```typescript
it("should echo the payload with valid CSRF", async () => {
  // 1. Arrange: Create a fake CSRF token
  const fakeCsrfToken = "test-csrf-token";

  // 2. Act: Send the POST request with the token in both the cookie and the header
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
> **Testing endpoints manually with HTTP Clients & cURL**  
> Before writing integration tests with Supertest, you can test mutative API routes using VS Code's **REST Client** extension (`.http` files), cURL, or Postman. See [[Security#testing-apis-outside-the-browser-vs-code-rest-client-curl-postman]] page for a copy-pasteable 3-step raw HTTP execution sequence.

## Level 2.5: testing the interface (React)

Testing React components involves rendering them and simulating user interactions. For components that depend on routing (like links or navigation), you need a **Route Stub**.

Here is what a manual test for the `<ItemCreate />` component would look like, without any framework help:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { createRoutesStub } from "react-router"; 
import { vi } from "vitest";

import ItemCreate from "../../../../src/react/components/item/ItemCreate";

describe("ItemCreate Component", () => {
  it("should submit the form correctly", async () => {
    // 1. Arrange: Manually mock the browser's APIs
    // (jsdom has no cookieStore, which mutate() uses for the CSRF token)
    vi.stubGlobal("cookieStore", { get: vi.fn(), set: vi.fn() });

    const fetchMock = vi.spyOn(global, "fetch").mockResolvedValue({
      ok: true,
      status: 201,
      json: async () => ({ insertId: 1 }),
    } as Response);

    const user = userEvent.setup();

    // 2. Act: Create a route stub for the component and its redirect target
    const Stub = createRoutesStub([
      { path: "/items/new", Component: ItemCreate },
      { path: "/items/:id", Component: () => null },
    ]);

    render(<Stub initialEntries={["/items/new"]} />);

    // 3. Act: Simulate user interaction
    await user.type(await screen.findByLabelText(/title/i), "My Test Item");
    await user.click(screen.getByRole("button", { name: /add/i }));

    // 4. Assert: Verify the fetch call
    await vi.waitFor(() =>
      expect(fetchMock).toHaveBeenCalledWith(
        expect.stringContaining("/api/items"),
        expect.objectContaining({ method: "post" }),
      ),
    );
  });
});
```

Notice the effort: you must manually mock `fetch` and `cookieStore`, build a route stub, simulate every user interaction, and assert on the mocked call. This works for one component. But as your app grows, repeating this for every component becomes a heavy burden.

## Level 3: the tipping point (why contracts exist)

In Levels 1 and 2, testing `/api/health` was straightforward because it requires neither authentication nor database state.

Now, imagine testing a real-world resource mutation like `POST /api/items`. Because this route is protected by both the authentication wall (`verifyAccessToken`) and database constraints, testing it manually requires:

1. Generating a valid JWT signed with `APP_SECRET`
2. Ensuring the user and related entities exist in SQLite (database state)
3. Sending the `__Host-auth=jwt` session cookie
4. Sending the `__Host-x-csrf-token=token` CSRF cookie
5. Sending the `X-CSRF-Token: token` request header

The same applies to React: as components grow and make multiple API calls, manually mocking `fetch` for every single test becomes a heavy burden.

**This is exactly why the contract and fixture system exists.**

StartER abstracts away this boilerplate through two complementary mechanisms:
* **Central fixtures (`tests/fixtures/`)**: Pre-configured mock data and database seeders that automatically populate a fresh in-memory SQLite instance before each test run.
* **Declarative contracts (`tests/contracts/`)**: A single source of truth defining expected HTTP requests and responses, automatically verified across both Express and React.

For more details, see the [[Contracts and verification]] page.

## Running your tests

Vitest is configured to automatically find any file ending in `.test.ts` or `.test.tsx`.

To run a **single test file** (fast, no coverage noise):

```bash
npx vitest run tests/express/health.test.ts
```

To run the **full test suite** with coverage:

```bash
npm run test
```

See [[CLI scripts]] for all available `npm run` commands.

## See also
* [[Contracts and verification]]
* [[Creating your first resource]]
