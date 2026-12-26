# API index

This document tracks every application backend route. The iPhone app uses these routes to load and save work. Status values are `first slice`, `later`, and `planned`.

Base path for story work: `/v1`

Every `/v1` route requires a valid session. The backend resolves the account from that session.

## Index of routes

| Method | Path | What it does | Status |
| --- | --- | --- | --- |
| GET | `/health` | Reports that the backend is running | first slice |
| GET | `/v1/account` | Loads account metadata for the signed-in writer | first slice |
| PATCH | `/v1/account` | Updates account metadata | first slice |
| GET | `/v1/stories` | Lists stories for the account | first slice |
| POST | `/v1/stories` | Creates a story | first slice |
| GET | `/v1/stories/:storyId` | Loads one story | first slice |
| PATCH | `/v1/stories/:storyId` | Updates story title, pitch, or archive state | first slice |
| GET | `/v1/stories/:storyId/notes` | Lists notes for a story | first slice |
| POST | `/v1/stories/:storyId/notes` | Captures a note into a story | first slice |
| GET | `/v1/notes/:noteId` | Loads one note | first slice |
| PATCH | `/v1/notes/:noteId` | Updates a note body or type | first slice |
| POST | `/v1/notes/:noteId/promote` | Turns a note into a story object | later |
| GET | `/v1/stories/:storyId/objects` | Lists characters, places, rules, and questions | later |
| GET | `/v1/objects/:objectId` | Loads one story object | later |
| PATCH | `/v1/objects/:objectId` | Updates one story object | later |
| POST | `/v1/stories/:storyId/links` | Creates a link between objects | later |
| DELETE | `/v1/links/:linkId` | Removes a link | later |
| GET | `/v1/stories/:storyId/outline` | Loads scenes in order | later |
| PUT | `/v1/stories/:storyId/outline` | Saves scene order and chapter groups | later |
| GET | `/v1/scenes/:sceneId` | Loads one scene and its links | later |
| PATCH | `/v1/scenes/:sceneId` | Updates a scene summary or links | later |
| GET | `/v1/scenes/:sceneId/prose` | Loads the prose document for a scene | later |
| PUT | `/v1/scenes/:sceneId/prose` | Saves the prose document for a scene | later |
| POST | `/v1/stories/:storyId/checks` | Runs a coherence check | later |
| GET | `/v1/stories/:storyId/flags` | Lists flags for a story | later |
| PATCH | `/v1/flags/:flagId` | Dismisses or resolves a flag | later |
| POST | `/v1/worlds` | Creates a world around existing stories | planned |
| GET | `/v1/worlds` | Lists worlds for the account | planned |
| GET | `/v1/worlds/:worldId` | Loads the world index | planned |
| PATCH | `/v1/worlds/:worldId` | Updates world title or shared records | planned |

## First slice routes

These routes are the minimal backend.

### GET `/health`

Returns a running status. This route is open so the service can be checked before sign-in.

### GET `/v1/account`

Loads display name, last opened story, and other account metadata.

### PATCH `/v1/account`

Updates account metadata. The account identity itself stays with Supabase Auth.

### GET `/v1/stories`

Returns the story list for the account: identifier, title, pitch, updated time, and archived state. This is the project list load.

### POST `/v1/stories`

Creates a story. Required field: title. Optional field: pitch. The backend assigns the story identifier and attaches the story to the signed-in account.

### GET `/v1/stories/:storyId`

Loads one story that belongs to the account.

### PATCH `/v1/stories/:storyId`

Updates title, pitch, last opened time, or archived state.

### GET `/v1/stories/:storyId/notes`

Lists notes for the story, newest first unless a later screen needs another order. This is the notes board load.

### POST `/v1/stories/:storyId/notes`

Captures a note. Required field: body. Optional field: type. The backend assigns the note identifier.

### GET `/v1/notes/:noteId`

Loads one note that belongs to a story on the account.

### PATCH `/v1/notes/:noteId`

Updates note body or type.

## Request rules

1. JSON in, JSON out.
2. The backend assigns identifiers on create.
3. A missing or invalid session returns an unauthorized result.
4. A record that belongs to another account returns a missing result.
5. List routes return only the records the screen needs.
6. Create and update routes return the accepted record.

## Response records for the first slice

Account:

- `id`
- `displayName`
- `lastOpenedStoryId`
- `updatedAt`

Story:

- `id`
- `title`
- `pitch`
- `archived`
- `createdAt`
- `updatedAt`

Note:

- `id`
- `storyId`
- `body`
- `type`
- `createdAt`
- `updatedAt`

## Later route groups

After the first slice, add routes in this order:

1. Promotion and objects
2. Links and outline
3. Prose
4. Checks and flags
5. Worlds

Each new route must be added to the index table in this document before it is built.

## Loading map

| iPhone screen | Routes |
| --- | --- |
| Project list | `GET /v1/stories` |
| New story | `POST /v1/stories` |
| Notes board | `GET /v1/stories/:storyId` and `GET /v1/stories/:storyId/notes` |
| Capture note | `POST /v1/stories/:storyId/notes` |
| Open note | `GET /v1/notes/:noteId` |
| Account | `GET /v1/account` |
