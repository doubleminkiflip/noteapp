# Sam [App] documentation

This folder holds the engineering documents for Sam [App]. The root README states the product. These documents state the stack, the rules, and how each part works.

Read them in this order when starting work:

1. [Architecture](architecture.md)
2. [Stack](stack.md)
3. [Rules](rules.md)
4. [iOS client](ios-client.md)
5. [Application backend](application-backend.md)
6. [Data and accounts](data.md)
7. [Coherence](coherence.md)
8. [Implementation order](implementation.md)

## Scope

Sam [App] is an iPhone writing application for short stories and large stories. The iPhone app is the client. Stored work lives on the server. The application backend owns story logic. Supabase owns accounts. Postgres owns durable records.

Later documents may add request contracts, table definitions, and screen maps. Those documents should expand this folder and remain inside the writing application scope.
