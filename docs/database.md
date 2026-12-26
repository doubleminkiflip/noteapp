# Database

Postgres stores account metadata and story records. Schema files and indexes live in `backend/db` because the database belongs with the application backend.

Supabase Auth stores sign-in identity. Postgres stores the application account row that points at that identity.

## First slice tables

### `accounts`

Holds application metadata for a signed-in writer.

- `id`
- `auth_user_id`
- `display_name`
- `last_opened_story_id`
- `created_at`
- `updated_at`

### `stories`

- `id`
- `account_id`
- `world_id`, empty until a world exists
- `title`
- `pitch`
- `archived`
- `created_at`
- `updated_at`

### `notes`

- `id`
- `account_id`
- `story_id`
- `body`
- `type`
- `created_at`
- `updated_at`

## Later tables

Add these after the first slice:

- `worlds`
- `objects`
- `links`
- `scenes`
- `outline_groups`
- `prose_documents`
- `flags`
- `graph_changes`

The record meanings stay as described in [Data and accounts](data.md).

## Indexes

Indexes keep list loads small as a project grows.

### First slice indexes

| Name | Table | Columns | Why it exists |
| --- | --- | --- | --- |
| `accounts_auth_user_id_uidx` | `accounts` | `auth_user_id` | Find the account from the session |
| `stories_account_updated_idx` | `stories` | `account_id`, `updated_at` | Project list for one account |
| `stories_account_archived_idx` | `stories` | `account_id`, `archived` | Hide archived stories in the list |
| `notes_story_created_idx` | `notes` | `story_id`, `created_at` | Notes board for one story |
| `notes_account_story_idx` | `notes` | `account_id`, `story_id` | Confirm a note load stays on the account |

### Later indexes

| Name | Table | Columns | Why it exists |
| --- | --- | --- | --- |
| `objects_story_type_idx` | `objects` | `story_id`, `type` | Character, place, rule, and question lists |
| `objects_world_type_idx` | `objects` | `world_id`, `type` | Shared world objects |
| `links_from_idx` | `links` | `from_id`, `link_type` | Walk links from a scene or object |
| `links_to_idx` | `links` | `to_id`, `link_type` | Find scenes that use a character or place |
| `scenes_story_order_idx` | `scenes` | `story_id`, `sort_order` | Outline load |
| `flags_story_status_idx` | `flags` | `story_id`, `status` | Open flags for a story |
| `worlds_account_idx` | `worlds` | `account_id` | World list for one account |
| `stories_world_idx` | `stories` | `world_id` | Stories inside a world |

## Access rules

1. The application backend is the writer of these tables on the product path.
2. Every story, note, and later object row stores `account_id` so a load can stay on the signed-in account.
3. Migrations live in `backend/db/migrations` and run in file order.
4. A new index must be added to this document before it is added to a migration.

## First migration set

When code starts, the first SQL files should create:

1. `accounts`
2. `stories`
3. `notes`
4. The first slice indexes

That set is enough for sign-in metadata, story create and list, and note capture.
