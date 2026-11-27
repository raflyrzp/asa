# Privacy & security (PRD §5)

Berlaku untuk seluruh kode.

## Data aktivitas
- Dilarang: keylogging, merekam password/pesan, screenshot otomatis, membaca isi clipboard, merekam isi layar.
- Simpan hanya metadata: application name, process name, durasi, kategori, project association. Judul window penuh tidak disimpan secara default.
- Cek **exclusion list dan status pause SEBELUM** menyimpan atau memproses event apa pun.
- Idle detection hanya memakai timestamp input terakhir, bukan konten input.

## Secrets
- Token GitHub/GitLab/AI hanya di Windows Credential Manager (`keyring`). Jangan di SQLite, `.env`, localStorage, file config, log, atau error message.
- Jangan membaca, menampilkan, atau commit `.env*` yang berisi nilai nyata. Hanya `.env.example` yang dikomit.
- Redact token di log dan di pesan error yang sampai ke UI.

## AI & data eksternal
- Kirim ke API AI hanya kategori data yang diizinkan user. Minimalkan konteks (ringkasan/agregat lebih baik daripada data mentah).
- AI hanya membaca, menganalisis, dan mengusulkan. Perubahan penting (deadline, hapus data, ubah jadwal) memerlukan persetujuan eksplisit user lewat alur `ProposedChange`.
- Jangan pernah mengirim kredensial ke model.

## Kepemilikan data
- Semua data bisa dilihat, diubah, dihapus, diekspor. Tracking bisa dimatikan. Fitur baru yang menyimpan data personal harus ikut tercakup ekspor & hapus.

## Tauri
- Capabilities minimal, CSP ketat, tidak memuat konten remote, validasi semua input command di Rust.
