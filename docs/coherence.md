# Coherence

Coherence keeps the story consistent and shows plot holes. The application backend runs the checks. The iPhone app displays the flags.

## Purpose

A check answers whether the current story can continue from the facts already stored. A plot hole is a point where the story cannot continue in a consistent way, or where an earlier fact and a later fact disagree.

## Snapshot

The coherence service reads:

- Objects
- Links
- Scene order
- Rules
- Questions
- Current flags

The first version of checks uses graph facts. Text analysis of prose can be added later as an extra source of flags.

## First checks

1. A scene uses a character who has not been introduced.
2. A character uses knowledge that no earlier scene established.
3. A world or story rule is broken by a later scene.
4. Two scenes claim events that cannot both be true on the stored timeline.
5. A question, promise, object, or letter is opened and never closed.
6. A short story leaves a character or ending unused after the outline is marked complete.

## Flag contents

Each flag contains:

- The story
- The objects and scenes involved
- A plain statement of the break
- A statement of how the story cannot continue from that point
- Possible repairs, such as changing the later scene, changing the earlier scene, or adding a missing setup earlier

Example:

Scene 12 uses the locked vault key. Scene 9 destroyed that key. The story cannot continue from scene 12 with the current facts. Possible repairs: change scene 12, change scene 9, or introduce a new key before scene 12.

## Flag status

A flag is open, dismissed, or resolved.

- Open flags appear on the check screen
- The writer may dismiss a flag
- A later check may resolve a flag when the graph no longer contains the break
- A later check may open a new flag if the same break remains

## Scale of checks

For a small story, checks stay local to that story. For a large world, checks walk the graph of notes, scenes, rules, and shared objects, then report flags on the story that contains the break.

## Determinism

Checks in the first version are deterministic. The same snapshot produces the same flags. This keeps the feature testable and keeps the writer in control.
