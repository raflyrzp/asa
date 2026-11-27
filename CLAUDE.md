# ASA — Personal Life Operating System

Windows desktop app (single user, local-first) yang menggabungkan task/project management, gamifikasi (XP, level, quest),
activity monitor, developer intelligence (GitHub/GitLab), habit, health, dan AI companion. Tagline: *Your Life, Your Progress.*

Dokumen utama: `docs/PRD.md` (produk), `docs/ARCHITECTURE.md` (teknis), `docs/DESIGN_SYSTEM.md` (UI), `docs/ROADMAP.md` (fase & MVP), `docs/DECISIONS.md` (ADR).
Baca dokumen yang relevan sebelum mengerjakan fitur. Jangan menyalin isinya ke sini.

## Stack

Tauri 2 · Next.js (static export, `output: 'export'`) + TypeScript · Tailwind CSS · shadcn/ui · Framer Motion · Recharts ·
Rust (backend + desktop agent) · SQLite via SQLx · pnpm. AI = external API, on-demand.

## Struktur target

```
asa/
├─ src/                 # Next.js (app router) — UI saja, tanpa business logic berat
│  ├─ app/              # route per modul (dashboard, tasks, projects, activity, ...)
│  ├─ components/       # ui/ (shadcn), layout/, feature components
│  ├─ lib/              # tauri client wrapper (invoke), formatters, hooks
│  └─ styles/           # tokens CSS variables
├─ src-tauri/
│  ├─ src/
│  │  ├─ commands/      # #[tauri::command] tipis, hanya validasi + delegasi
│  │  ├─ services/      # business logic (tasks, xp, quests, habits, analytics)
│  │  ├─ agent/         # activity monitor: foreground window, process, idle
│  │  ├─ integrations/  # github, gitlab, ai
│  │  ├─ db/            # pool, repositories
│  │  └─ secrets.rs     # Windows Credential Manager
│  └─ migrations/       # SQLx migrations (sequential, never edit applied ones)
├─ docs/
└─ .claude/             # rules/, skills/, settings.json
```

## Commands (setelah scaffold Phase 1)

```
pnpm install
pnpm tauri dev          # dev app (Next dev server + Rust)
pnpm tauri build        # installer Windows
pnpm lint && pnpm typecheck
cargo fmt --all && cargo clippy --all-targets -- -D warnings   # di src-tauri/
cargo test              # di src-tauri/
sqlx migrate add <name> # di src-tauri/
```

Prasyarat Windows (Rust MSVC, Build Tools, WebView2): lihat `docs/SETUP.md`.

## Aturan non-negotiable (detail di `.claude/rules/`)

1. **Gamification safety**: tidak ada XP negatif, tidak ada penurunan level, tidak ada hukuman karena quest/streak terlewat, tidak ada reward untuk overwork.
2. **Privacy**: tidak ada keylogging, screenshot, atau perekaman isi pesan/password. Hanya metadata aktivitas (app, process, durasi, kategori, project).
3. **Secrets**: token GitHub/GitLab/AI hanya di Windows Credential Manager. Jangan simpan di SQLite, `.env`, log, atau commit.
4. **AI tidak boleh membuat perubahan penting tanpa persetujuan user** (mis. deadline, hapus data). AI hanya mengusulkan.
5. **Offline-first**: semua fitur inti harus jalan tanpa internet. Jaringan hanya untuk sync GitHub/GitLab, AI, backup.
6. **Lightweight**: target RAM 8 GB. Agent event-driven (bukan polling rapat), tulis event ke DB secara batch, AI on-demand, tanpa local LLM.
7. **Frontend = static export**: tidak ada server components yang butuh runtime Node, tidak ada API routes Next.js. Semua data lewat Tauri IPC.

## Konvensi

- Bahasa kode, nama identifier, commit: **English**. Teks UI: English (default). Dokumen produk boleh Indonesia.
- Jawab user dalam bahasa Indonesia kecuali diminta lain.
- **Efisiensi token** (`.claude/rules/token-efficiency.md`): beri hasil saja, jangan jelaskan kode, balasan akhir 1–3 baris, **tanpa komentar apa pun di kode**, tanpa abstraksi/fitur yang tidak diminta.
- Waktu disimpan UTC (unix ms / ISO-8601), ditampilkan di timezone lokal. ID = UUIDv7 (text) agar siap sync.
- Tabel punya `created_at`, `updated_at`, dan soft delete (`deleted_at`) bila datanya milik user.
- Perubahan skema hanya lewat migration baru. Jangan edit migration yang sudah dijalankan.
- Nilai XP, level curve, dan threshold ada di config (DB `settings`/`xp_rules`), bukan hardcode tersebar.
- Jangan tambah dependency berat tanpa alasan; catat keputusan arsitektur di `docs/DECISIONS.md`.
- Lihat `.env.example` untuk konfigurasi dev. `.env*` (selain `.example`) tidak boleh dibaca/commit.

## Skills proyek (`.claude/skills/`)

- `asa-new-command` — tambah Tauri command + service + repository + tipe TS end-to-end.
- `asa-new-migration` — buat migration SQLx yang aman dan sync-ready.
- `asa-gamification-check` — audit perubahan XP/level/quest/streak terhadap safety rules.
- `asa-ui-review` — cek halaman/komponen terhadap design system ASA.
- `asa-privacy-review` — cek perubahan agent/integrasi terhadap aturan privasi & secrets.
