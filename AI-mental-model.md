**Summary**: This page explains the "AI-Native" philosophy of StartER and why its architecture is suited for co-creation with AI agents.

**What you'll learn:**
- Identify the key architectural principles that make StartER readable for AI agents
- Understand the "Zero-Magic" philosophy and its practical implications
- Use contracts as AI-readable specifications

## Why "Zero Magic" matters for AI

AI agents work by predicting the next tokens based on context. When a framework uses "Magic" (hidden middleware, complex ORMs, dynamic dependency injection, etc.), that logic is invisible to the AI's current context window.

StartER prioritizes **transparency**. By keeping every layer of the stack explicit and readable, we provide the AI with a clear mental model.

### Synchronous SQLite
Most Node.js frameworks rely heavily on asynchronous operations. Long `async`/`await` chains can lead to context drift where an AI model loses track of execution flow or introduces race conditions. StartER relies on SQLite's synchronous API instead, keeping query execution linear and easier to parse without structural mistakes.

### Output parsing vs. type assertions
LLMs sometimes introduce silent bugs by assuming data structures that do not match what the database actually returns.

To prevent this, StartER parses database outputs through a Zod schema from which the TypeScript type is inferred (`z.infer<typeof ItemSchema>`). Calling `.parse()` at runtime acts as a guardrail: the schema and the type cannot drift apart, and unexpected data throws. The same schema is the single source of truth for inputs: the DTO schemas used by Validators derive from it with `.omit()`.

### Flat module structure
Deeply nested inheritance hierarchies or separate service layers force AI agents to navigate across multiple distant files. StartER groups Actions, Repository, and Routes in a single feature directory (such as `src/express/modules/item/`), allowing the model to analyze the full lifecycle of a resource within a single context window.

## Simplicity as a guardrail

In StartER, keeping things simple also serves as a guardrail for AI-assisted coding:

* Code paths remain explicit, reducing hallucinations about hidden framework behavior.
* Straightforward functions make manual and automated checks faster.
* Minimal boilerplate leaves more space in the context window for application code.

## See also
* [[AI prototyping workflow]]
* [[Installation]]
