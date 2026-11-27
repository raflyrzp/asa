# ASA — Personal Life Operating System

> *Your Life, Your Progress.*

Windows desktop app (local-first, single user) yang menyatukan task & project management, gamifikasi (XP, level, quest, achievement),
activity monitor, developer intelligence (GitHub/GitLab), habit, health, dan AI companion — dengan tampilan ala Japanese gaming dashboard
(dark burgundy + soft pink).

**Stack:** Tauri 2 · Next.js (static export) + TypeScript · Tailwind · shadcn/ui · Framer Motion · Recharts · Rust · SQLite (SQLx)

## Dokumentasi

| File | Isi |
|---|---|
| [`docs/PRD.md`](docs/PRD.md) | Product requirements |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Arsitektur teknis |
| [`docs/DESIGN_SYSTEM.md`](docs/DESIGN_SYSTEM.md) | Warna, tipografi, komponen, motion |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Fase 1–8, MVP, Definition of Done |
| [`docs/DECISIONS.md`](docs/DECISIONS.md) | Architecture decision records |
| [`docs/SETUP.md`](docs/SETUP.md) | Prasyarat & setup dev di Windows |
| [`CLAUDE.md`](CLAUDE.md) | Panduan untuk Claude Code (aturan, konvensi, skills) |

## Quick start

Lihat [`docs/SETUP.md`](docs/SETUP.md). Ringkasnya: pasang Rust (MSVC) + C++ Build Tools, `Copy-Item .env.example .env.local`, lalu scaffold Phase 1.

## AI tooling (`.claude/`)

- `rules/` — gamification-safety, privacy-security, rust-backend, frontend, database, ai-companion
- `skills/` — `asa-new-command`, `asa-new-migration`, `asa-gamification-check`, `asa-ui-review`, `asa-privacy-review`
- `settings.json` — izin command dev umum; membaca `.env*` ditolak
