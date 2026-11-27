---
name: asa-new-command
description: Add a new end-to-end ASA feature operation — Tauri command, Rust service, repository, and typed TypeScript client. Use when the user asks to add/extend a backend capability (e.g. "create task", "complete quest", "log water") that the UI will call.
---

# Add a Tauri command end-to-end

Follow the layering in `docs/ARCHITECTURE.md` §3 and `.claude/rules/rust-backend.md`.

1. **Clarify the domain** — which module (tasks, projects, habits, ...)? Check `docs/PRD.md` for properties and rules. If the PRD is ambiguous, ask before inventing fields.
2. **Schema** — if a table/column is needed, use the `asa-new-migration` skill first.
3. **Repository** (`src-tauri/src/db/<domain>.rs`): parameterized SQLx queries; soft-delete aware; returns domain structs.
4. **Service** (`src-tauri/src/services/<domain>.rs`): business logic and validation. If it can award XP, advance quests, or touch streaks, route through the XP/quest service (never write XP directly) and run `asa-gamification-check`.
5. **Command** (`src-tauri/src/commands/<domain>.rs`): thin `#[tauri::command]` — deserialize input DTO, call service, map to `Result<T, AppError>`. Register in the invoke handler and check the capability/permission config.
6. **Tests**: unit tests for the service (happy path, validation errors, idempotency if relevant); repository test with in-memory SQLite running all migrations.
7. **TS client** (`src/lib/tauri/<domain>.ts`): typed wrapper around `invoke`; types mirror the Rust DTOs. Components call the wrapper, not `invoke`.
8. **Emit an event** if other views must update (e.g. `xp://changed`), instead of UI polling.
9. **Verify**: `cargo fmt --all`, `cargo clippy --all-targets -- -D warnings`, `cargo test`, `pnpm lint`, `pnpm typecheck`. Update `docs/ROADMAP.md` if a checklist item is completed.
