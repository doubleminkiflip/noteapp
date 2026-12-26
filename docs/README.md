# Sam [App] documentation

This folder holds the engineering documents for Sam [App]. The root README states the product. These documents state the stack, the rules, and how each part works.

The current work is documentation of the backend. Read the backend documents first:

1. [Backend stack](backend-stack.md)
2. [API index](api.md)
3. [Database tables and indexes](database.md)
4. [Rules](rules.md)
5. [Implementation order](implementation.md)

Then read the wider system documents:

6. [Architecture](architecture.md)
7. [Stack](stack.md)
8. [Application backend](application-backend.md)
9. [Data and accounts](data.md)
10. [Coherence](coherence.md)
11. [iOS client](ios-client.md)

## Scope

Sam [App] is an iPhone writing application for short stories and large stories. The iPhone app is the client. Stored work lives on the server. The application backend owns story logic. Supabase Auth owns accounts. Postgres owns durable records. Database files live in `backend/db`.

Later documents may add screen maps and the full check catalog. Those documents should expand this folder and remain inside the writing application scope.
