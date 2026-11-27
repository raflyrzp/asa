# ASA — Architecture

## 1. Layers

| Layer | Tanggung jawab | Teknologi |
|---|---|---|
| Frontend | UI, navigasi, form, chart, animasi | Next.js (static export) + TS, Tailwind, shadcn/ui, Framer Motion, Recharts |
| Application | Business logic: tasks, XP/quest, reminders, analytics | Rust (`services/`) |
| Desktop Agent | Foreground window, process, idle, session tracking | Rust + `windows` crate |
| Data | SQLite, event storage, optional sync | SQLx + SQLite (WAL) |

Frontend hanya memanggil Rust lewat Tauri IPC (`invoke` + event). Tidak ada Next.js server runtime; tidak ada API routes.

## 2. Next.js ↔ Tauri

Sesuai dokumentasi Tauri 2 untuk Next.js:

- `next.config.mjs`: `output: 'export'`, `images.unoptimized: true`, `assetPrefix` ke `http://${TAURI_DEV_HOST || 'localhost'}:3000` saat dev.
- `src-tauri/tauri.conf.json`: `build.devUrl = http://localhost:3000`, `build.frontendDist = ../out`,
  `beforeDevCommand = pnpm dev`, `beforeBuildCommand = pnpm build`.
- Tidak boleh memakai fitur Next yang butuh server (SSR, route handlers, middleware, `next/image` optimizer, dynamic routes tanpa `generateStaticParams`).
  Gunakan query param atau client-side routing untuk detail page (mis. `/projects?id=...`).

## 3. Rust backend

```
commands/   -> tipis: parse input, panggil service, map error ke tipe serializable
services/   -> business logic, tanpa akses Tauri/DB langsung selain lewat repository
db/         -> SQLx pool + repositories (query terikat compile-time bila memungkinkan)
agent/      -> task background (tokio), kirim event via channel ke writer batch
integrations/ -> github, gitlab (reqwest + rustls), ai provider
secrets.rs  -> keyring (Windows Credential Manager)
```

- Error: `thiserror` per domain, di-boundary dikonversi ke `AppError` yang `Serialize` (kode + pesan aman untuk UI).
- State: `tauri::State<AppState>` berisi pool, config, handle agent. Satu instance (plugin single-instance).
- Logging: `tracing` + file rotasi di app data dir. **Jangan** log token, judul window penuh, atau isi data journal.
- Time: simpan UTC (unix ms integer). Konversi ke lokal di UI/analytics.

## 4. Data layer

- SQLite file di app data dir (`%APPDATA%/asa/`), mode WAL, `foreign_keys=ON`, `busy_timeout`.
- Migration SQLx di `src-tauri/migrations/` (urut, tidak diedit setelah dirilis).
- Konvensi tabel: `id TEXT PRIMARY KEY` (UUIDv7), `created_at`, `updated_at`, `deleted_at NULL`, plus `sync_state` bila entitas ikut sync.
- **XP ledger append-only**: `xp_events(id, source_type, source_id, amount CHECK(amount > 0), reason, created_at)`.
  Total XP = SUM, level dihitung dari total. Karena tidak ada baris negatif, XP/level tidak pernah turun (menegakkan gamification safety di level skema).
  Idempotensi: unique `(source_type, source_id, reason)` agar task yang di-complete ulang tidak memberi XP ganda.
- Konfigurasi XP & level curve di tabel `xp_rules` / `settings`, bukan konstanta tersebar.
- Aktivitas: `activity_sessions(app_name, process_name, category, project_id?, started_at, ended_at, is_idle)` — tanpa judul window lengkap secara default
  (judul hanya dipakai transien untuk deteksi project dan tidak disimpan kecuali user opt-in).
- Retention: setting retensi data aktivitas; ekspor dan hapus data tersedia di Settings.

## 5. Activity agent

- **Event-driven**: `SetWinEventHook(EVENT_SYSTEM_FOREGROUND)` untuk perubahan jendela aktif — bukan polling rapat.
- Idle: `GetLastInputInfo` dicek berkala rendah (mis. 15–30 dtk) + threshold configurable; hanya timestamp input terakhir, tanpa konten input.
- Session: tutup session saat jendela berganti / idle / pause; buffer di memori, flush batch ke SQLite (mis. tiap N detik atau M event, dan saat shutdown).
- Process → category: tabel aturan dapat diedit user; exclusion list dicek **sebelum** apa pun disimpan.
- Coding session: baca working directory/proyek dari metadata proses editor secara best-effort; user dapat mengoreksi.

## 6. Integrasi

- GitHub/GitLab: REST/GraphQL via `reqwest` (rustls). Token dari Credential Manager. Sinkronisasi terjadwal + manual, dengan rate-limit & ETag/`since`.
  GitLab base URL configurable (self-hosted).
- AI: provider di belakang trait `AiProvider`. Panggilan on-demand; konteks dibangun dari data yang user izinkan per kategori;
  respons berupa saran terstruktur (mis. `ProposedChange`) yang **harus disetujui user** sebelum diterapkan.
- Offline fallback: rule engine lokal untuk rekomendasi task, summary, dan insight (tanpa jaringan).

## 7. Sync (Phase 8, opsional)

Entitas sync-ready sejak awal (UUID, `updated_at`, soft delete). Strategi konflik ditentukan sebelum implementasi (lihat PRD Open Questions #4).

## 8. Performance budget

Profil di Phase 1 untuk menetapkan baseline. Panduan: lazy-load route berat (Analytics, Developer), virtualisasi list panjang,
chart dirender saat terlihat, analytics di-precompute terjadwal / on-demand, animasi dapat dimatikan (reduced motion), tanpa polling UI —
UI mendengarkan event Tauri.

## 9. Keamanan Tauri

Capabilities Tauri minimal (principle of least privilege) per window; CSP ketat; tidak ada `shell`/`fs` luas tanpa kebutuhan;
semua input command divalidasi di Rust. Tidak memuat konten remote ke webview.
