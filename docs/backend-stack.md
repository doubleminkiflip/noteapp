# Backend stack

This is the first build document. The backend is built before the iPhone screens. The first backend is the smallest system that can store an account, a story, and notes.

## Recommended stack

| Layer | Choice | Role |
| --- | --- | --- |
| Runtime | Node.js | Runs the application backend |
| Language | TypeScript | Types for requests, records, and checks |
| HTTP service | Fastify | Receives iPhone requests and returns JSON |
| Request checks | JSON Schema on each route | Rejects incomplete or invalid writes |
| Database | Postgres | Stores account metadata and story records |
| Database access | SQL through a Postgres client | Keeps queries and indexes visible |
| Migrations | SQL files in `backend/db/migrations` | Changes the schema in order |
| Accounts | Supabase Auth | Sign-in and sessions |
| Session check | Verify the Supabase token on each story request | Resolves the account |

The iPhone client remains Swift. The backend uses TypeScript because this service is a JSON and Postgres system: documented routes, account checks, story records, and later coherence reads over those records.

## Why this stack fits Sam [App]

1. The iPhone app sends requests and displays JSON records.
2. Postgres stores relational story objects, links, and flags.
3. Fastify keeps the first server small: routes, schemas, and handlers.
4. SQL migrations live next to the backend in `backend/db`.
5. Supabase Auth covers accounts while the application backend owns story rules.
6. The same service can later run coherence checks against the stored graph.

## Repository layout

```
backend/
  README.md
  src/                  application backend source, added when code starts
  db/
    README.md
    migrations/         SQL schema changes
    indexes.md          planned indexes, mirrored in docs
docs/
  backend-stack.md      this document
  api.md                API index
  database.md           tables and indexes
```

Database files live inside `backend/db` because the application backend and the database are one server-side system.

## First backend system

The minimal backend provides:

1. A running Fastify service
2. Health check
3. Session verification
4. Account metadata read and update
5. Story create, list, open, and update
6. Note create, list, open, and update
7. Postgres tables and indexes for those records

Promotion, links, outline, prose, coherence, and worlds come after this minimal system works.

## Request shape

- Transport: HTTPS
- Style: REST
- Body: JSON
- Version prefix: `/v1`
- Auth header: session token from Supabase Auth
- Identifiers: assigned by the backend

The full route list lives in [API index](api.md).

## Environment

The backend reads configuration from environment variables:

- Service port
- Postgres connection
- Supabase project URL
- Supabase keys used only on the server

Secrets stay out of source control.

## What to document before code

1. This backend stack
2. The API index, including first-slice routes and later routes
3. Database tables and indexes
4. The rules that every route must follow

Code starts after those documents are in place.
