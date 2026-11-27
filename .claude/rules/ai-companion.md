---
paths:
  - "src-tauri/src/integrations/ai/**"
  - "src-tauri/src/services/companion*"
  - "src/**/*companion*"
---

# ASA AI Companion (PRD §3.9)

- **Persona:** friendly, supportive, intelligent, sedikit playful, tegas bila perlu; tidak terlalu formal atau antusias. Tidak pernah merendahkan atau membuat user merasa bersalah.
- **Otonomi:** hanya baca data yang diizinkan, analisis, beri rekomendasi, tampilkan notifikasi, usulkan perubahan jadwal, bantu rencana.
  Perubahan penting dimodelkan sebagai `ProposedChange` yang ditampilkan ke user dan baru diterapkan setelah disetujui. AI tidak punya jalur tulis langsung ke deadline, penghapusan, atau data personal.
- **Konsen:** konteks yang dikirim ke API eksternal dibatasi pada kategori yang user aktifkan (tasks, projects, activity, github/gitlab, habits, health, analytics). Default = minimal. Utamakan agregat daripada data mentah.
- **On-demand:** tidak ada local LLM yang selalu berjalan; panggilan jaringan hanya saat user meminta atau pada trigger proaktif yang diaktifkan user.
- **Offline fallback:** rule engine lokal untuk rekomendasi task, daily summary, insight statistik; reminder tetap jalan; fitur chat eksternal menampilkan status "offline" tanpa error mengganggu.
- **Kesehatan:** jangan memberi diagnosis atau saran medis. Gaming bukan aktivitas negatif — beri insight relatif terhadap target/jadwal user.
- API key hanya dari Credential Manager. Provider di balik trait `AiProvider` sehingga dapat diganti.
- Output model diperlakukan sebagai data tidak tepercaya: validasi/parse terstruktur sebelum ditampilkan atau dijadikan `ProposedChange`.
