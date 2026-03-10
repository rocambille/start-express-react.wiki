**Summary**: This glossary defines the technical terms, acronyms, and concepts commonly used in the StartER documentation.

## Technical vocabulary

Understanding StartER's language makes it easier to grasp your application's architecture and navigate the technical documentation.

## Definitions

| Term | Definition |
|------|------------|
| **Action** | An Express function that processes a request and produces a response (equivalent to a *controller* in other frameworks). |
| **CSP** | Content-Security-Policy — an HTTP header that restricts allowed sources for scripts, styles, and other resources. |
| **CSRF** | Cross-Site Request Forgery — an attack where a malicious site exploits an authenticated user's session. |
| **Double-submit** | A CSRF protection pattern where the client sends the same token in both a cookie and an HTTP header. |
| **Hydration** | The client-side phase where React takes control of a server-rendered (SSR) page by attaching event handlers. |
| **JWT** | JSON Web Token — a signed token that attests a user's identity without server-side state. |
| **Middleware** | An intermediate function in Express that processes the request before it reaches the final action (e.g., validation, authentication). |
| **Module** | An isolated functional unit in `src/express/modules/` grouping routes, actions, repository, and validator for a given entity. |
| **Repository** | A data access class that encapsulates SQL queries for an entity (e.g., `itemRepository`). |
| **Soft delete** | A soft deletion strategy: the record is marked with a `deleted_at` timestamp instead of being physically removed. |
| **SSR** | Server-Side Rendering — the server generates the HTML of the page before sending it to the browser. |
| **Stateless** | A server-side architecture without state: each request contains all the information needed for processing. |

## Best practices and Use cases

* **Refer to the glossary**: Whenever a term seems unclear during a tutorial, feel free to check its meaning here.

## See also

* [[Request lifecycle|Request-lifecycle-en-US]]
