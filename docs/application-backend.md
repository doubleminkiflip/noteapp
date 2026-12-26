# Application backend

The application backend is the server-side story stack. The iPhone app calls this service for every story read and write.

The service is built with Node.js, TypeScript, and Fastify. The route list lives in [API index](api.md). The recommended stack lives in [Backend stack](backend-stack.md).

## Responsibilities

The application backend:

1. Verifies the Supabase session
2. Loads account project lists
3. Creates and opens stories and worlds
4. Stores and promotes notes
5. Stores objects and links
6. Stores outline order and prose
7. Runs coherence checks and stores flags
8. Returns the records a screen needs

## Services

1. Identity and project service: create, open, list, and archive stories and worlds for the signed-in account.
2. Note service: create, update, list, and promote notes.
3. Graph service: create and update objects and links.
4. Outline service: order scenes and group chapters.
5. Writing service: store and load prose documents.
6. Coherence service: run checks, store flags, and return open flags for a story.
7. Load service: return the records a given view needs.

## Request rules

1. Every story request carries the writer session.
2. The backend resolves the account from that session.
3. A writer can read and write stories that belong to that account.
4. Identifiers for accepted records come from the backend.
5. Responses return the records the client needs for the open screen.

## Loading rules

- Spark and short story views load the story, its notes, its scenes, and open flags.
- Novel views load the story plus character and place indexes.
- World views load the world index first, then one story or one shared object on request.

## Coherence on the server

Checks run on the application backend because the backend can read the full story snapshot. The iPhone app requests a check and then loads the flags.

A check may run when the writer asks for it. A check may also run after a scene or link change.

## Relationship to Supabase and Postgres

Supabase Auth answers who the writer is. Postgres stores the records. The application backend applies story rules between those two and the iPhone app.

Database files live in `backend/db`. Tables and indexes are tracked in [Database](database.md).

The application backend is a separate service. It can grow the graph, loading, and coherence products while the iPhone app remains a client of these routes.
