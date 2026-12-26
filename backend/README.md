# Application backend

This folder holds the server-side story stack for Sam [App].

The recommended backend stack is Node.js, TypeScript, Fastify, Postgres, and Supabase Auth. Details live in [docs/backend-stack.md](../docs/backend-stack.md).

The database files live in [db/](db/README.md) because the application backend and the database are one server-side system.

The route list lives in [docs/api.md](../docs/api.md).

## First build

Build the minimal backend first:

1. Fastify service and health check
2. Session verification
3. Account, story, and note tables
4. First slice routes in the API index

See [docs/implementation.md](../docs/implementation.md) and [docs/rules.md](../docs/rules.md).
