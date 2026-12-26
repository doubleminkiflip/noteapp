# Stack

Sam [App] uses one iPhone client and one server-side stack.

## Client

- Platform: iPhone
- Language: Swift
- Role: user interface, session hold, typing draft, request sending, record display

The first client target is iPhone. Other Apple platforms and Android sit outside the current plan.

## Server

- Runtime: Node.js
- Language: TypeScript
- HTTP service: Fastify
- Application backend: the full story stack
- Supabase Auth: accounts and sessions
- Postgres: durable database

The application backend is a separate service from the iPhone app. Story logic, coherence, and loading rules live in that service. The full backend recommendation lives in [Backend stack](backend-stack.md).

## Database

Postgres is the system of record. Tables hold account metadata and story records. The application backend is the only writer of story tables from the product path. The iPhone app reaches those tables through the application backend.

Database files live in `backend/db`. Tables and indexes are tracked in [Database](database.md). Routes are tracked in [API index](api.md).

## Accounts

Supabase Auth stores sign-in identity. Postgres stores account metadata and the stories, notes, and flags that belong to that account.

## What the stack must support

1. Fast note capture into a story
2. Promotion of notes into story objects
3. Links among scenes, people, places, and rules
4. Outline order and prose storage
5. Plot hole checks and flags
6. World structure when a project grows
7. Loads sized to the open screen

## Repository layout for the stack

```
docs/                 engineering documents
ios/                  iPhone application
backend/              application backend
backend/db/           Postgres schema, migrations, and indexes
```

Documentation of the backend comes first. Implementation then fills `backend/` and `backend/db/` before `ios/`, in the order given in [Implementation order](implementation.md).
