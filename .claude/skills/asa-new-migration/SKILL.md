---
name: asa-new-migration
description: Create a new SQLx SQLite migration for ASA following project conventions (UUIDv7 ids, UTC unix ms timestamps, soft delete, append-only ledgers, indexes). Use whenever the database schema must change.
---

# New migration

Rules: `.claude/rules/database.md`. Context: `docs/ARCHITECTURE.md` §4.

1. Never edit an existing migration. Create a new one: `sqlx migrate add <snake_case_description>` (run in `src-tauri/`).
2. For a new user-owned entity table include: `id TEXT PRIMARY KEY`, `created_at INTEGER NOT NULL`, `updated_at INTEGER NOT NULL`, `deleted_at INTEGER`. Add `sync_state` only if the entity will sync.
3. Enums (priority, status, category, quest type) as `TEXT` with `CHECK (col IN (...))` matching the PRD values exactly (e.g. task status: backlog, todo, in_progress, review, completed, cancelled).
4. Foreign keys with deliberate `ON DELETE`. Index columns used in filters/sorts (due_date, status, project_id, started_at).
5. Ledger tables (`xp_events`): `CHECK (amount > 0)`, unique idempotency key, no UPDATE/DELETE paths in code.
6. No secrets, no full window titles, no free-text capture of sensitive content by default.
7. Seed defaults (e.g. XP rules from PRD §3.4) via `INSERT` in the migration, not in app code.
8. Verify it runs from an empty DB and from the previous schema; run `cargo test` (repository tests apply all migrations).
9. If new personal data was added, make sure export and delete-all-data cover it.
