# Database

This folder holds Postgres schema files, migrations, and index records for Sam [App].

It sits inside `backend/` because the application backend owns reads and writes to these tables.

- Tables and indexes: [docs/database.md](../../docs/database.md)
- Record meanings: [docs/data.md](../../docs/data.md)
- Backend stack: [docs/backend-stack.md](../../docs/backend-stack.md)

When code starts, add ordered SQL files under `migrations/`. The first migration set creates `accounts`, `stories`, `notes`, and the first slice indexes.

Supabase Auth remains the account sign-in service. This folder stores the application database, including the account metadata row that points at the Auth identity.
