# Token efficiency & output style

Berlaku untuk semua pekerjaan. Aturan ini menang atas aturan lain jika bertentangan.

## Output
- Berikan hasil, bukan penjelasan. Jangan menjelaskan kode yang ditulis, jangan menceritakan langkah, jangan mengulang isi diff.
- Setelah selesai: maksimal 1–3 baris (apa yang berubah + hasil verifikasi). Tanpa ringkasan panjang, tanpa tabel/bullet kecuali diminta.
- Tidak ada basa-basi, pembuka, penutup, atau pertanyaan "mau lanjut?". Jika langkah berikutnya jelas dan sesuai permintaan, kerjakan.
- Tanya user hanya jika terblokir oleh keputusan yang benar-benar miliknya. Selain itu pilih default konvensional dan lanjut.
- Jika diminta penjelasan secara eksplisit, baru jelaskan, singkat.
- Tampilkan error/test yang gagal apa adanya (potong ke bagian relevan), jangan diparafrase panjang.

## Kode
- **Tanpa komentar sama sekali**: tidak ada `//`, `///`, `//!`, `/* */`, `#`, JSDoc, TODO, atau komentar SQL (`--`) di file kode. Ini termasuk `// SAFETY:` — gunakan nama fungsi/tipe yang jelas dan pembungkus kecil sebagai gantinya.
- Pengecualian hanya untuk direktif yang diwajibkan tool (mis. `"use client"`, `#![...]`, `// @ts-expect-error` bila tak terhindarkan, `eslint-disable` dengan alasan minimal) dan file non-kode (Markdown, `.env.example`).
- Kode harus mendokumentasikan dirinya lewat penamaan. Tidak ada kode mati, tidak ada kode yang dikomentari.
- Jangan menambah abstraksi, fallback, error handling, atau fitur yang tidak diminta. Ubah seminimal mungkin; jangan refactor di luar lingkup.
- Jangan menulis ulang seluruh file untuk perubahan kecil; gunakan edit terarah.
- Jangan membuat file dokumentasi, README, atau catatan baru kecuali diminta.

## Penggunaan tool & konteks
- Jangan membaca ulang file yang baru saja ditulis/diedit. Baca hanya bagian yang perlu (offset/limit), cari dengan Grep sebelum membaca penuh.
- Jalankan tool independen secara paralel. Hindari output perintah yang besar (filter, `-Last N`, `--quiet`).
- Jangan menjalankan ulang verifikasi yang sudah lulus kecuali kode berubah.
- Jangan memanggil Context7 untuk hal yang sudah ada di dokumen proyek atau konsep umum; panggil hanya untuk API/konfigurasi library yang belum pasti, satu query per konsep.
- Jangan menyalin isi `docs/` ke respons atau ke file lain; rujuk path-nya.
- Gunakan subagent hanya untuk pekerjaan paralel yang besar.
