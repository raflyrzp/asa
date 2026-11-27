---
name: asa-privacy-review
description: Review changes to the activity agent, integrations (GitHub/GitLab/AI), storage, logging or settings against ASA's privacy and credential-security rules. Use after touching agent/, integrations/, secrets, logging, export/delete, or anything that stores or sends personal data.
---

# Privacy & security review

Source: PRD §5 and `.claude/rules/privacy-security.md`. Inspect the diff and report PASS / FAIL with `file:line`:

1. **Capture limits** — no keylogging, clipboard, screenshots, message/password capture. Only app name, process name, duration, category, project.
2. **Window titles** — not persisted by default; if used transiently (project detection), not logged or sent anywhere.
3. **Exclusion & pause** — checked *before* any event is stored/processed.
4. **Idle** — based on last-input timestamp only.
5. **Secrets** — tokens only via Credential Manager; none in SQLite, `.env*`, localStorage, logs, error strings, or committed files (grep for `token`, `secret`, `api_key`, `Authorization`).
6. **Logging** — `tracing` calls don't include tokens, titles, journal/notes content.
7. **AI/external calls** — respects per-category consent; minimal/aggregated context; no credentials in prompts; model output validated; any write goes through `ProposedChange` approval.
8. **Network** — HTTPS only (rustls); no remote content in webview; CSP and Tauri capabilities not widened without justification.
9. **Data ownership** — new personal data is covered by export and delete-all.
10. **Local server** — if Axum/HTTP is added: bound to 127.0.0.1, per-session token, no permissive CORS (see ADR-002).

Report failures with concrete fixes. Don't modify code unless asked.
