# Data and accounts

Postgres stores durable records. Supabase Auth stores account identity. Account metadata and story data live with the account on the server.

## Account records

An account has:

- Identity from Supabase Auth
- Metadata needed by the application, such as display name and last opened story
- Stories and worlds that belong to the account

The iPhone app receives a session after sign-in. It sends that session with later story requests.

## Story records

Each stored record has a stable identifier assigned by the application backend.

### Story

A story has a title, an optional pitch, an account, an optional world, an outline, and a coherence state.

### World

A world is optional. It holds shared characters, places, rules, and one or more stories. Creating a world adds a container around work that already exists.

### Note

A note has a body, a time of creation, a story, and an optional type. Types include idea, character, place, scene, rule, and question. A note may remain untyped. Promotion links the note into a structured object and keeps the original note for history.

### Character, place, rule, and question

These objects store the structured form of a promoted note. They belong to a story, and to a world when the object is shared.

### Scene

A scene stores title, summary, order, linked characters, linked places, linked earlier scenes, and an optional prose document. Coherence reads scenes when checking whether the story can continue.

### Outline group

A chapter or outline group appears when the story needs ordered parts.

### Prose document

A prose document stores the written text and the scene or chapter it belongs to.

### Link

Links include:

- Belongs to story
- Belongs to world
- Scene uses character
- Scene happens in place
- Scene depends on earlier scene
- Rule applies to story or world
- Question remains open or is resolved by a scene
- Note was promoted into an object

### Flag

A flag belongs to a story. It stores the objects involved, the break, how the story cannot continue from that point, possible repairs, and a status of open, dismissed, or resolved.

## First storage shape

A relational Postgres schema is sufficient for the first version:

- Accounts metadata
- Stories and worlds
- Notes
- Objects
- Links
- Outline order
- Prose documents
- Flags
- Change history for graph writes

The graph service hides table layout from the iPhone app. Table names, first slice columns, and indexes are tracked in [Database](database.md). Schema files live in `backend/db`.

## Scaling of loads

| Stage | Records typically loaded |
| --- | --- |
| Spark | Story and notes |
| Short story | Story, notes, scenes, open flags |
| Novel | The short story load plus character and place indexes |
| Series or world | World index, then one story or one shared object |

The same tables serve every stage. Larger projects add rows and request narrower loads.
