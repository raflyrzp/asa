---
paths:
  - "src-tauri/migrations/**"
  - "src-tauri/src/db/**"
---

# Database (SQLite + SQLx)

- Perubahan skema **hanya** lewat file migration baru (`sqlx migrate add <name>`). Jangan mengedit migration yang sudah dijalankan/dirilis.
- Konvensi tabel entitas user: `id TEXT PRIMARY KEY` (UUIDv7), `created_at INTEGER NOT NULL`, `updated_at INTEGER NOT NULL`, `deleted_at INTEGER NULL` (soft delete). Waktu = UTC unix ms.
- Tabel ledger/event (`xp_events`, `activity_sessions`) bersifat append-oriented; `xp_events.amount` wajib `CHECK (amount > 0)` dengan unique key idempotensi.
- Gunakan `FOREIGN KEY` + `ON DELETE` yang disengaja, `CHECK` untuk enum (priority, status, category), dan index untuk kolom filter/sort umum (due_date, status, project_id, started_at).
- Tidak menyimpan secrets. Tidak menyimpan judul window penuh/konten sensitif secara default.
- Migration harus dapat dijalankan dari DB kosong dan dari versi sebelumnya; sertakan data backfill bila perlu.
- Tulis test repository dengan SQLite in-memory yang menjalankan seluruh migration.
- Jangan SQL dengan string concatenation; gunakan parameter bind.
