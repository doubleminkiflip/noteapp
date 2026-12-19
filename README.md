# Sam

Sam is a Swift writing application for people who want to write short stories or large stories. It holds thoughts in a coherent manner, keeps a story or world organized, and flags plot holes so the writer can see where a story cannot continue from the current point.

The application is a book keeper and a brainstorming space. Notes are the first objects the writer creates. Those notes attach to characters, places, scenes, rules, and later to a wider world when the writer needs that structure.

This document is the engineering record for the system. Later documents may expand each section. The scope remains the writing application described here.

## Purpose

Writers use Sam to:

1. Capture ideas without a required form.
2. Keep characters, places, scenes, and rules attached to the story they belong to.
3. Arrange scenes into an outline.
4. Write the prose of the story.
5. Review flags that show where the story is incomplete or inconsistent.

The same project must serve a short story and a large world. The system grows with the writer.

## Product scope

Sam covers:

- Story projects for short work and long work
- Fast note capture
- Structured story objects created from notes
- World structure when more than one story, or a shared setting, exists
- Scene order and prose writing
- Coherence checks and plot hole flags
- Scaling of the interface and the data model with the size of the project

Work outside a story or world, such as publishing, social sharing, illustration tools, and a general personal notebook, sits outside the current product scope.

## System principles

The application is backend heavy. The client presents capture, outline, writing, and flags. The backend owns identity, storage, links, scaling, and coherence.

The system follows these rules:

1. Notes are first class. Every thought can enter the system as a note.
2. A note may later become a character, place, scene, rule, or question.
3. Every object belongs to a story. When a world exists, stories and shared objects also belong to that world.
4. Links keep objects connected. A scene points to the people and places it uses.
5. The same object types serve a small story and a large world. Size changes the number of objects and the number of views. The kinds of data stay the same.
6. Coherence is a stored result of checks over the story graph. The writer sees flags. The writer decides the repair.
7. The user interface shows only the structure the current project needs.

## Core products

The backend is organized around four products. Each product is a bounded part of the same system. They share identity, storage, and links.

### Capture

Capture stores thoughts as notes. A note has a body, a time of creation, a story, and an optional type. Types include idea, character, place, scene, rule, and question. A note may remain untyped.

Capture must stay fast. The writer can save a sentence and attach it later.

### Story graph

The story graph stores structured objects and the links between them.

Objects:

- Story
- World, created when the project needs a shared setting or more than one story
- Character
- Place
- Scene
- Rule
- Question
- Chapter or outline group, when the story needs ordered parts
- Prose document, the written text of a scene or chapter

Links:

- Belongs to story
- Belongs to world
- Scene uses character
- Scene happens in place
- Scene depends on earlier scene
- Rule applies to story or world
- Question remains open or is resolved by a scene
- Note was promoted into an object

The graph is the source of truth for coherence.

### Outline and writing

Outline and writing store scene order, chapter grouping, and the prose of the story. Related notes and objects for the open scene stay available to the writer.

A short story may contain a small outline and one prose document. A novel may contain many chapters. The same services store both.

### Coherence

Coherence inspects the story graph and the prose attachments. It records flags. Each flag names the objects involved, the break in the story, and possible repairs the writer can consider.

Flags stay attached to the story until the writer resolves them or the graph changes and a new check clears them.

## Domain model

Each stored record has a stable identifier. The backend assigns identifiers. The client never invents them after the first local draft is accepted.

### Story

A story has a title, an optional pitch, an optional world, an outline, and a coherence state.

### World

A world is optional. It holds shared characters, places, rules, and one or more stories. Creating a world adds a container around work that already exists, inside the same application.

### Note

A note stores the original thought. Promotion copies or links the note into a structured object and keeps the original note for history.

### Scene

A scene stores title, summary, order, linked characters, linked places, linked earlier scenes, and an optional prose document. A scene is the main unit the coherence product reads when checking whether the story can continue.

### Prose document

A prose document stores the written text and the scene or chapter it belongs to. Coherence may read names and claims in the text when those claims are also stored as graph facts. The first version of checks should rely on graph facts. Text analysis can be added later as an extra source of flags.

## Scaling system

The project scales by revealing structure that already exists in the data model.

| Stage | Writer activity | Structure the system shows |
| --- | --- | --- |
| Spark | One idea and a few notes | Notes board for one story |
| Short story | A few characters and scenes | Outline and notes for that story |
| Novel | Many chapters and recurring people | Characters, places, and a simple timeline |
| Series or world | Several books or a shared setting | World index of stories, shared objects, and rules |

A project keeps the same identity as it grows. Adding a second story creates a world around the first story. Adding chapters creates outline groups inside the story. A project that stays small keeps the simple story views.

The backend must load a small story with a small query. The same services must load a large world by story, by object type, and by link, so the client can request only the current view.

## User flow

The order of work in the application is:

1. Open the application, continue the last project, or create a new story.
2. Write, or capture notes.
3. When useful, turn notes into characters, places, scenes, or rules.
4. Place scenes in order.
5. Write the pages of the story.
6. Ask the system to check the story.
7. If the world grows, the existing files remain in place and more structure appears around them.

Each step writes to the backend. Later steps read the same records. A writer may remain on notes and outline for a long time. Writing and checking are available when the writer wants them.

## Coherence and plot hole flags

The purpose of a check is to keep the story coherent and to show plot holes. A plot hole is a point where the current story cannot continue in a consistent way, or where an earlier fact and a later fact disagree.

The first set of checks:

1. A scene uses a character who has not been introduced.
2. A character uses knowledge that no earlier scene established.
3. A world or story rule is broken by a later scene.
4. Two scenes claim events that cannot both be true on the stored timeline.
5. A question, promise, object, or letter is opened and never closed.
6. A short story leaves a character or ending unused after the outline is marked complete.

Each flag contains:

- The story
- The objects and scenes involved
- A plain statement of the break
- A statement of how the story cannot continue from that point
- Possible repairs, such as changing the later scene, changing the earlier scene, or adding a missing setup earlier

Example flag text:

Scene 12 uses the locked vault key. Scene 9 destroyed that key. The story cannot continue from scene 12 with the current facts. Possible repairs: change scene 12, change scene 9, or introduce a new key before scene 12.

The writer remains the author. The system flags the break and the possible repairs. The written story stays under the control of the writer.

For a small story, checks stay light and local to that story. For a large world, checks walk the graph of notes, scenes, rules, and shared objects, then report flags on the story that contains the break.

## Backend architecture

The backend is the center of the system. It provides services that the Swift client calls.

### Services

1. Identity and project service: create, open, list, and archive stories and worlds.
2. Note service: create, update, list, and promote notes.
3. Graph service: create and update objects and links.
4. Outline service: order scenes and group chapters.
5. Writing service: store and load prose documents.
6. Coherence service: run checks, store flags, and return open flags for a story.
7. Sync and load service: return the records a given view needs.

### Storage

Use a durable store that can hold documents for notes and prose, and a graph of objects and links. A relational store with tables for objects, links, flags, and documents is sufficient for the first version. The graph service hides the table layout from the client.

Every write that changes the graph should record enough history for a later check to know what changed. A coherence run may be requested by the writer, and it may also run after a scene or link change.

### Loading rules

- Spark and short story views load the story, its notes, its scenes, and open flags.
- Novel views load the story plus character and place indexes.
- World views load the world index first, then one story or one shared object on request.

The client remains thin. It renders the current view, sends writes, and displays flags.

## Swift client

The client is a Swift application. Screens follow the user flow:

1. Project list and new story
2. Notes board
3. Object lists for characters, places, scenes, and rules, shown when the project has those objects
4. Outline
5. Writing view with related notes
6. Check results and open flags
7. World index, shown when a world exists

The client may keep a local draft for typing. Accepted records live on the backend. Offline capture can be added later as a queue of notes waiting to sync. The source of truth remains the backend store.

## Coherence service design

The coherence service reads a story snapshot: objects, links, scene order, rules, questions, and current flags.

It runs the check set, compares the new flags with the stored flags, and writes the result. A flag has a status of open, dismissed, or resolved. The writer may dismiss a flag. A later check may open a new flag if the same break remains.

Checks must be deterministic for the first version. The same snapshot should produce the same flags. This keeps the feature testable and keeps the writer in control.

## First implementation order

Build the system in this order so each product rests on the previous one:

1. Story identity, note capture, and durable storage
2. Promotion of notes into characters, places, scenes, and rules
3. Links and scene order
4. Prose storage for scenes
5. Coherence checks and flags
6. World container and world index
7. Larger load paths for novels and series

This order keeps a short story usable before world scale is required, while the data model already allows later scale.

## Documentation

This README is the current engineering document. Later documents may add API contracts, schema, check catalogs, and client screen maps. Those documents should expand these sections and remain inside the writing application scope.
