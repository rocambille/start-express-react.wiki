**Summary**: This glossary defines technical terms, acronyms, and concepts commonly used in the StartER documentation.

Whenever a term seems obscure during a tutorial, feel free to come back and check its meaning here.

| Term | Definition | Introduced in |
|------|------------|---------------|
| **Action** | An Express function processing a request and producing a response (Controller). | [[Express API and Validation|express-api-and-validation-en-US]] |
| **Biome** | An ultra-fast all-in-one tool for code formatting and linting. | [[Installation|installation-en-US]] |
| **Cache (React)** | A utility to deduplicate API calls within a single render cycle. | [[React Components and Hooks|react-components-and-hooks-en-US]] |
| **Contract-Driven Testing** | A declarative testing method based on expected response contracts. | [[Testing|testing-en-US]] |
| **CSRF / Double-submit** | Protection against Cross-Site Request Forgery via cookie and header comparison. | [[Security|security-en-US]] |
| **Environment (.env)** | Critical configuration variables with strict validation at startup. | [[Installation|installation-en-US]] |
| **JWT** | JSON Web Token — a signed token carrying the user session in a cookie. | [[Authentication|authentication-en-US]] |
| **Magic Link** | A secure passwordless authentication system via email links. | [[Authentication|authentication-en-US]] |
| **Middleware** | An intermediate function processing a request before the action (Auth, Validation). | [[Express API and Validation|express-api-and-validation-en-US]] |
| **Module** | A self-contained folder grouping all logic for a resource (e.g., `item`). | [[Directory structure|directory-structure-en-US]] |
| **Opaque Token** | A unique random login token, hashed and stored in the database. | [[Authentication|authentication-en-US]] |
| **Param Converter** | A factory for automatically injecting a database entity into `req`. | [[Express API and Validation|express-api-and-validation-en-US]] |
| **RefreshContext** | A React mechanism ensuring UI updates after a data mutation. | [[React Components and Hooks|react-components-and-hooks-en-US]] |
| **Repository** | A data access layer encapsulating SQL queries (e.g., `itemRepository`). | [[The Repository pattern|the-repository-pattern-en-US]] |
| **Soft delete** | A deletion strategy marking an item as deleted without erasing it (`deleted_at`). | [[The Repository pattern|the-repository-pattern-en-US]] |
| **Stateless** | Server-side stateless architecture: each request is standalone via its JWT. | [[Authentication|authentication-en-US]] |
| **Suspense / use()** | A modern React pattern allowing components to wait for their data. | [[React Components and Hooks|react-components-and-hooks-en-US]] |
| **useMutate** | The standard hook for performing mutations (POST/PUT/DELETE) and refreshing UI. | [[React Components and Hooks|react-components-and-hooks-en-US]] |
| **Validator** | A middleware using Zod to validate and type data received from the client. | [[Express API and Validation|express-api-and-validation-en-US]] |
| **Vite** | A modern build tool and dev server for the React frontend. | [[Installation|installation-en-US]] |
| **Zod** | A schema library used to validate data on both Express and React. | [[Express API and Validation|express-api-and-validation-en-US]] |
