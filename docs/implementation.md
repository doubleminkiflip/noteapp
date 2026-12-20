# Implementation order

Build the system so each step rests on the previous one. A short story should become usable before world scale is required. The data model already allows later scale.

## Order

1. Supabase Auth, account metadata, and Postgres
2. Application backend session checks and story identity
3. iPhone sign-in, project list, and new story
4. Note capture and durable note storage
5. Promotion of notes into characters, places, scenes, and rules
6. Links and scene order
7. Prose storage for scenes
8. Coherence checks and flags
9. World container and world index
10. Larger load paths for novels and series

## First usable slice

The first usable slice is:

- A writer can sign in on iPhone
- A writer can create a story
- A writer can capture notes into that story
- Those notes load from the server when the story opens

That slice proves the stack: iPhone client, application backend, Supabase Auth, and Postgres.

## After the first slice

Add promotion, links, outline, and prose so a short story can be planned and written. Then add coherence flags. Then add world structure and larger loads.

## Documentation after implementation starts

When code lands, expand this folder with:

- Request contracts for the application backend
- Postgres table definitions
- iPhone screen maps
- The full check catalog

Those additions should stay inside `docs/` and remain inside the writing application scope.
