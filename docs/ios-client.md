# iOS client

The client is a Swift application for iPhone. It is the writing surface. Story records load from the application backend when a screen needs them.

## Responsibilities

The iPhone app:

1. Signs the writer in through Supabase Auth
2. Holds the session
3. Shows the project list
4. Captures notes
5. Shows outline, objects, writing, and flags
6. Sends writes to the application backend
7. Loads the records for the open screen
8. Keeps the text currently being typed until save succeeds

## Screens

Screens follow the user flow:

1. Sign in
2. Project list and new story
3. Notes board
4. Object lists for characters, places, scenes, and rules, shown when the project has those objects
5. Outline
6. Writing view with related notes
7. Check results and open flags
8. World index, shown when a world exists

## User flow

1. Open the application, continue the last project, or create a new story.
2. Write, or capture notes.
3. When useful, turn notes into characters, places, scenes, or rules.
4. Place scenes in order.
5. Write the pages of the story.
6. Ask the system to check the story.
7. If the world grows, the existing records remain in place and more structure appears around them.

## Loading behavior

When a screen opens, the app requests that screen's records from the application backend. The app then renders the returned records.

Examples:

- Opening a story loads the story, its notes, and its open flags when the notes board is the first view
- Opening outline loads scenes in order
- Opening a scene for writing loads the prose document and related notes
- Opening check loads open flags

## Writes

A capture, promotion, outline change, prose save, or flag dismissal is sent to the application backend. The app updates the screen from the accepted result.

## Local hold

The only story text the phone needs to hold on its own is the draft currently being typed. Session data stays on the phone so the writer can remain signed in. Account metadata and accepted story records load from the server.

## Out of scope for the first client

- Android
- iPad-specific layout as a separate product
- macOS client
- On-device story database as the system of record
