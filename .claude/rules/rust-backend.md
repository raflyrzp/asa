---
paths:
  - "src-tauri/**/*.rs"
  - "src-tauri/Cargo.toml"
---

# Rust backend

- Layering: `commands/` (tipis) → `services/` (logic) → `db/` repositories. Command tidak berisi business logic; service tidak bergantung pada Tauri.
- Error: `thiserror` per domain; boundary command mengembalikan `Result<T, AppError>` dengan `AppError: Serialize` (kode + pesan aman). Tidak ada `unwrap()`/`expect()` di jalur runtime (boleh di test dan startup invariant yang terdokumentasi). `anyhow` hanya di binary/setup.
- Async: `tokio`. Jangan blokir runtime dengan I/O sinkron atau loop panjang; gunakan `spawn_blocking` untuk kerja CPU/FFI berat.
- DB: SQLx + SQLite (WAL, `foreign_keys=ON`). Query terparameter saja (tidak ada string concatenation). Multi-statement yang saling terkait dalam satu transaksi.
- Waktu: simpan UTC unix ms. ID: UUIDv7 string.
- Agent (`agent/`): event-driven, tidak polling rapat; buffer lalu flush batch; hormati pause + exclusion list sebelum menyimpan; hentikan bersih saat shutdown (flush buffer).
- Logging: `tracing`. Jangan log token, judul window, isi journal/notes.
- Win32 FFI: bungkus `unsafe` dalam fungsi kecil bernama jelas yang menjaga invarian (tanpa komentar; lihat `token-efficiency.md`).
- Tambah dependency baru hanya dengan alasan jelas (ukuran binary & RAM penting). Pakai `rustls`, bukan OpenSSL.
- Sebelum selesai: `cargo fmt --all`, `cargo clippy --all-targets -- -D warnings`, `cargo test`.
- Test: unit test untuk service (XP, quest, streak, prioritization, kategori); gunakan SQLite in-memory untuk test repository.
