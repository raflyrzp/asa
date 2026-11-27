# Architecture Decision Records

Format: Status · Context · Decision · Consequences. Tambahkan ADR baru di bawah; jangan hapus yang lama (ubah Status jadi Superseded).

## ADR-001 — Tauri 2 + Next.js static export
**Status:** Accepted (dari PRD)
**Context:** Perlu desktop app ringan di Windows dengan UI web modern; RAM target 8 GB.
**Decision:** Tauri 2 (webview sistem) + Next.js `output: 'export'`, tanpa Next server runtime. Logic di Rust.
**Consequences:** Tidak ada SSR/API routes/middleware. Dynamic route butuh pola client-side. Binary lebih kecil dan RAM lebih rendah daripada Electron.

## ADR-002 — Tauri IPC sebagai antarmuka utama, Axum opsional
**Status:** Proposed (perlu konfirmasi user — PRD menyebut "Rust + Axum")
**Context:** Di dalam app Tauri, frontend dan Rust sudah terhubung lewat IPC (commands/events). Server HTTP lokal (Axum) menambah port, permukaan serangan
(proses lain di mesin dapat menghubungi port), CSP/CORS, dan konsumsi resource.
**Decision (rekomendasi):** Semua fitur lewat `#[tauri::command]` + event. Tambahkan Axum hanya jika ada kebutuhan konkret: webhook lokal,
companion Android di LAN, atau integrasi eksternal. Bila ditambah: bind `127.0.0.1`, token per-sesi, tanpa CORS longgar.
**Consequences:** Lebih sederhana dan ringan di Phase 1–7. Mudah menambah Axum nanti karena logic ada di `services/` yang tidak bergantung pada transport.

## ADR-003 — XP ledger append-only
**Status:** Accepted
**Context:** Gamification safety melarang XP negatif/penurunan level.
**Decision:** Tabel `xp_events` hanya INSERT, `CHECK(amount > 0)`, idempoten via unique key. Total XP dan level diturunkan.
**Consequences:** Pelanggaran aturan terblokir di level DB. Perubahan nilai XP tidak mengubah riwayat. Koreksi bug dilakukan lewat migration/data fix eksplisit, bukan pengurangan.

## ADR-004 — Secrets di Windows Credential Manager
**Status:** Accepted (dari PRD)
**Decision:** Crate `keyring`; service name `asa`, key per provider (`github`, `gitlab`, `ai`). Tidak ada token di SQLite/`.env`/log.

## ADR-005 — Activity agent event-driven
**Status:** Accepted
**Decision:** `SetWinEventHook` untuk foreground change, idle via `GetLastInputInfo` berfrekuensi rendah, buffer + batch write.
**Consequences:** CPU rendah; butuh message loop thread khusus di Rust.

## ADR-006 — Package manager: pnpm
**Status:** Accepted
**Context:** pnpm sudah terpasang di mesin dev. **Decision:** pnpm untuk frontend; `packageManager` field dikunci saat scaffold.
