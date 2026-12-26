# Sam [App]

Sam [App] is an iPhone writing application for people who want to write short stories or large stories. It holds thoughts in a coherent manner, keeps a story or world organized, and flags plot holes so the writer can see where a story cannot continue from the current point.

The application is a book keeper and a brainstorming space. Notes are the first objects the writer creates. Those notes attach to characters, places, scenes, rules, and later to a wider world when the writer needs that structure.

The iPhone app is the client. Accounts, account metadata, and accepted story records live on the server. The iPhone app loads those records from the server when a screen needs them.

Engineering documents live in [docs/](docs/README.md). The rules for the system live in [docs/rules.md](docs/rules.md). The backend is documented first in [docs/backend-stack.md](docs/backend-stack.md), [docs/api.md](docs/api.md), and [docs/database.md](docs/database.md).

## Purpose

Writers use Sam [App] to:

1. Capture ideas without a required form.
2. Keep characters, places, scenes, and rules attached to the story they belong to.
3. Arrange scenes into an outline.
4. Write the prose of the story.
5. Review flags that show where the story is incomplete or inconsistent.

The same project must serve a short story and a large world. The system grows with the writer.

## Product scope

Sam [App] covers:

- Story projects for short work and long work
- Fast note capture
- Structured story objects created from notes
- World structure when more than one story, or a shared setting, exists
- Scene order and prose writing
- Coherence checks and plot hole flags
- Scaling of the interface and the data model with the size of the project

Work outside a story or world, such as publishing, social sharing, illustration tools, and a general personal notebook, sits outside the current product scope.

The first client is iPhone only.

## Stack

| Part | Role |
| --- | --- |
| iPhone app | Swift client for capture, outline, writing, and flags |
| Application backend | Node.js, TypeScript, and Fastify for story services, loading, writes, and coherence |
| Supabase Auth | Accounts and sessions |
| Postgres | Account metadata and durable story records, stored with the backend in `backend/db` |

See [docs/backend-stack.md](docs/backend-stack.md), [docs/stack.md](docs/stack.md), and [docs/architecture.md](docs/architecture.md).

## System principles

1. Notes are first class. Every thought can enter the system as a note.
2. A note may later become a character, place, scene, rule, or question.
3. Every object belongs to a story. When a world exists, stories and shared objects also belong to that world.
4. Links keep objects connected. A scene points to the people and places it uses.
5. The same object types serve a small story and a large world. Size changes the number of objects and the number of views. The kinds of data stay the same.
6. Coherence is a stored result of checks over the story graph. The writer sees flags. The writer decides the repair.
7. The user interface shows only the structure the current project needs.
8. The application backend owns story identity, storage, links, scaling, and coherence.
9. The iPhone app presents screens and loads stored records from the server when needed.

## User flow

1. Open the application, continue the last project, or create a new story.
2. Write, or capture notes.
3. When useful, turn notes into characters, places, scenes, or rules.
4. Place scenes in order.
5. Write the pages of the story.
6. Ask the system to check the story.
7. If the world grows, the existing records remain in place and more structure appears around them.

## Documentation

| Document | Contents |
| --- | --- |
| [docs/README.md](docs/README.md) | Documentation index |
| [docs/backend-stack.md](docs/backend-stack.md) | Recommended backend stack and first backend system |
| [docs/api.md](docs/api.md) | API route index |
| [docs/database.md](docs/database.md) | Tables and indexes |
| [docs/architecture.md](docs/architecture.md) | System parts, request path, and loading |
| [docs/stack.md](docs/stack.md) | Full product stack |
| [docs/rules.md](docs/rules.md) | Product, client, server, data, and coherence rules |
| [docs/ios-client.md](docs/ios-client.md) | iPhone screens, flow, and loading |
| [docs/application-backend.md](docs/application-backend.md) | Server services and request rules |
| [docs/data.md](docs/data.md) | Accounts and record meanings |
| [docs/coherence.md](docs/coherence.md) | Plot hole checks and flags |
| [docs/implementation.md](docs/implementation.md) | Build order and first usable slice |

Repository folders:

- `ios/` iPhone application
- `backend/` application backend
- `backend/db/` Postgres schema, migrations, and indexes
