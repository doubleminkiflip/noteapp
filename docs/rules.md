# Rules

These rules govern design and implementation of Sam [App].

## Product rules

1. Sam [App] is a writing application for short stories and large stories.
2. Notes are the first objects a writer creates.
3. A note may later become a character, place, scene, rule, or question.
4. Every story object belongs to a story. When a world exists, shared objects also belong to that world.
5. The writer remains the author. The system flags breaks and possible repairs. The writer changes the story.
6. Work outside a story or world, such as publishing, social sharing, illustration tools, and a general personal notebook, sits outside the current product scope.

## Client rules

1. The client is an iPhone application written in Swift.
2. The iPhone app presents screens and sends requests.
3. Stored story records load from the server when a screen needs them.
4. The iPhone app may keep the text currently being typed.
5. After a save is accepted, the server copy is the stored copy.
6. The interface shows only the structure the current project needs.
7. A world index appears when a world exists.

## Server rules

1. The application backend owns story identity, storage, links, loading, and coherence.
2. The backend stack is Node.js, TypeScript, Fastify, Postgres, and Supabase Auth.
3. Supabase Auth owns account sign-in and sessions.
4. Postgres owns durable records, including account metadata and story data.
5. Database files live in `backend/db`.
6. The application backend verifies the session on each story request.
7. The application backend assigns stable identifiers for accepted records.
8. Each write that changes the story graph records enough history for a later check to know what changed.
9. Coherence checks read a story snapshot and write flags. The same snapshot must produce the same flags in the first version.
10. A route is added to `docs/api.md` before it is built.
11. An index is added to `docs/database.md` before it is migrated.
12. The first code build is the minimal backend: health, account, stories, and notes.

## Data rules

1. Notes, objects, links, prose documents, and flags are first class records.
2. A story load for a small project stays small.
3. A world load returns the world index first, then one story or one shared object on request.
4. Account metadata stays with the account on the server.
5. Secrets, keys, and service credentials stay in server configuration files that are kept out of source control.

## Coherence rules

1. A check keeps the story coherent and shows plot holes.
2. A plot hole is a point where the story cannot continue in a consistent way, or where an earlier fact and a later fact disagree.
3. The first checks use graph facts: introductions, knowledge, rules, timeline, open questions, and unused endings.
4. Each flag names the story, the objects involved, the break, how the story cannot continue from that point, and possible repairs.
5. A flag has a status of open, dismissed, or resolved.
6. The writer may dismiss a flag. A later check may open a new flag if the same break remains.

## Documentation rules

1. Engineering documents stay in `docs/`.
2. New documents expand the current scope of the writing application.
3. The root README remains the product entry point and points to this folder.
4. Plain English is required in project documents. Use full words. Keep sentences direct.
5. Backend work starts from `docs/backend-stack.md`, `docs/api.md`, and `docs/database.md`.
6. The API index remains the list of routes and their status.
