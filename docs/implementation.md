# Implementation order

Documentation comes before code. The backend comes before the iPhone screens. The first backend is the minimal system: account, stories, and notes.

## Current phase

The backend stack, API index, and database indexes are documented in:

- [Backend stack](backend-stack.md)
- [API index](api.md)
- [Database](database.md)

## Order

1. Document the backend stack, API index, and database indexes
2. Create the Node.js, TypeScript, and Fastify backend
3. Add Postgres migrations for accounts, stories, notes, and first slice indexes
4. Add session verification with Supabase Auth
5. Build first slice routes: health, account, stories, and notes
6. Build the iPhone client against those routes
7. Promotion of notes into characters, places, scenes, and rules
8. Links and scene order
9. Prose storage for scenes
10. Coherence checks and flags
11. World container and world index
12. Larger load paths for novels and series

## First usable backend slice

The first usable backend slice is:

- The service starts and answers `GET /health`
- A signed-in request can load and update account metadata
- A signed-in request can create, list, open, and update a story
- A signed-in request can capture, list, open, and update notes on that story

That slice proves the backend stack: Fastify, Postgres, and Supabase Auth.

## First usable product slice

After the backend slice, the iPhone app can:

- Sign in
- Create a story
- Capture notes into that story
- Load those notes from the server when the story opens

## After the first slice

Add promotion, links, outline, and prose so a short story can be planned and written. Then add coherence flags. Then add world structure and larger loads.

Every new route is added to [API index](api.md) before it is built. Every new index is added to [Database](database.md) before it is migrated.
