# Architecture

Sam [App] is a thin iPhone client in front of a server-side writing system. The phone presents screens. The server stores accounts, metadata, and every accepted story record.

## Parts

| Part | Responsibility |
| --- | --- |
| iPhone app | Sign in, capture, outline, writing, display of loaded records, display of flags |
| Application backend | Story services, loading, writes, links, coherence checks, flag storage |
| Supabase | Account identity and sessions |
| Postgres | Accounts metadata, stories, worlds, notes, objects, links, prose, flags |

The iPhone app sends requests to the application backend for story work. The application backend reads and writes Postgres. Supabase Auth issues the session that the application backend checks on each request.

## Source of stored work

The server holds:

- Account identity
- Account metadata
- Stories and worlds that belong to the account
- Notes, characters, places, scenes, rules, and questions
- Outline order and prose documents
- Coherence flags

The iPhone app holds:

- The signed-in session
- The records loaded for the open screen
- The text currently being typed, until a save is accepted

After a save is accepted, the server copy is the stored copy. When a screen opens, the app loads the records that screen needs.

## Request path

```mermaid
flowchart LR
  iPhoneApp[iPhone app]
  AppBackend[Application backend]
  SupabaseAuth[Supabase Auth]
  PostgresDB[Postgres]
  iPhoneApp -->|"sign in"| SupabaseAuth
  iPhoneApp -->|"story requests with session"| AppBackend
  AppBackend -->|"verify session"| SupabaseAuth
  AppBackend -->|"read and write"| PostgresDB
```

## Loading

Each screen asks for its own records:

- Project list loads stories for the account
- Notes board loads notes for the open story
- Outline loads scenes in order
- Writing loads the prose document and related notes for the open scene
- Check loads open flags for the open story
- World index loads only after a world exists

A small story uses small loads. A large world loads the world index first, then one story or one shared object.

## Domain products on the server

The application backend is organized around four products:

1. Capture
2. Story graph
3. Outline and writing
4. Coherence

These products share account identity, storage, and links. The iPhone app calls them through the application backend.

## Scaling

A project keeps one identity as it grows. A spark project stores a story and notes. A novel stores chapters, characters, and places. A series stores a world around more than one story. The same record types serve every stage. Size changes the number of records and the number of screens.
