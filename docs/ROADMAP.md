# ASA — Roadmap & Progress

Centang item saat selesai. MVP ditandai **[MVP]**.

## Phase 1 — Foundation
- [ ] Install prasyarat (lihat `SETUP.md`): Rust MSVC, C++ Build Tools
- [ ] Scaffold Tauri 2 + Next.js (static export) + TypeScript + Tailwind + shadcn/ui **[MVP]**
- [ ] Rust backend skeleton (commands/services/db), error model, logging
- [ ] SQLite + SQLx + migration pertama (settings, xp_rules)
- [ ] App layout: sidebar, content, right panel (hideable) + routing
- [ ] Theme system (tokens ASA, reduced motion)
- [ ] Settings page + local data management (export/delete)
- [ ] Baseline profiling (RAM/CPU) dan tetapkan target resource

## Phase 2 — Productivity Core
- [ ] Task CRUD + subtasks + templates **[MVP]**
- [ ] Project CRUD + milestones + detail page **[MVP]**
- [ ] Kanban, List, Calendar, Timeline views
- [ ] Daily planning, focus timer **[MVP]**
- [ ] Habit tracking **[MVP]**
- [ ] Reminder lokal (notifikasi Windows)

## Phase 3 — Gamification
- [ ] XP ledger + rules + level/rank **[MVP]**
- [ ] Daily/Weekly/Personal quest **[MVP]**
- [ ] Achievements **[MVP]**
- [ ] Streak (rest day, freeze, flexible target)
- [ ] Profile, rewards & customization (kosmetik)

## Phase 4 — Activity Monitoring
- [ ] Agent: foreground window (event hook), process, idle **[MVP]**
- [ ] Kategorisasi + rules editable + exclusion list + pause
- [ ] Session tracking, batch writer **[MVP]**
- [ ] Activity timeline + koreksi manual **[MVP]**
- [ ] Gaming detection

## Phase 5 — Developer Intelligence
- [ ] Secrets (Credential Manager)
- [ ] GitHub integration, GitLab integration
- [ ] Repo dashboard, commits, PR/MR
- [ ] Coding session ↔ project directory
- [ ] Developer analytics

## Phase 6 — Health & Lifestyle
- [ ] Sleep, workout, meal, water
- [ ] Mood & energy
- [ ] Break recommendations

## Phase 7 — ASA AI Companion
- [ ] Provider abstraction + consent per kategori data
- [ ] Context-aware chat (Ask/Plan/Analyze/Suggest/Remind/Reflect)
- [ ] `ProposedChange` + approval flow
- [ ] Offline rule engine, proactive notifications

## Phase 8 — Advanced
- [ ] Knowledge Vault, Daily Journal
- [ ] Advanced analytics, automation rules
- [ ] Cloud sync (tentukan strategi konflik dulu), data export, integrasi tambahan

## Definition of Done (per fitur)
1. Berfungsi offline. 2. Lolos `cargo clippy -D warnings`, `cargo test`, `pnpm lint`, `pnpm typecheck`.
3. Mengikuti `.claude/rules/`. 4. Perubahan skema lewat migration. 5. UI sesuai design system, mendukung reduced motion.
6. Tidak ada data sensitif di log. 7. Roadmap & dokumen terkait diperbarui.
