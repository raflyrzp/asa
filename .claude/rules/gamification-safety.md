---
paths:
  - "src-tauri/src/services/**"
  - "src-tauri/migrations/**"
  - "src/**/*quest*"
  - "src/**/*xp*"
  - "src/**/*streak*"
---

# Gamification safety (PRD §3.4)

Gamifikasi ASA harus mendukung, bukan menekan, pengguna.

- XP **tidak pernah negatif**. Tidak ada pengurangan XP, penurunan level, atau "penalty" dalam bentuk apa pun.
- XP hanya ditulis ke ledger append-only `xp_events` (`amount > 0`). Jangan UPDATE/DELETE baris ledger; total XP dan level selalu diturunkan dari ledger.
- Pemberian XP harus idempoten (unique `source_type, source_id, reason`): menyelesaikan ulang task tidak memberi XP ganda.
- Streak putus tidak menghapus apa pun. Dukung rest day, streak freeze, flexible weekly target. Copy UI tidak boleh menyalahkan.
- Quest terlewat/expired = tidak ada hukuman, boleh dijadwalkan ulang.
- Tidak ada reward untuk overwork: jangan beri XP berdasarkan durasi mentah di depan komputer atau sesi sangat panjang; pertimbangkan batas XP harian dan hargai istirahat.
- Reward bersifat kosmetik; jangan kunci fitur penting di balik level.
- Nilai XP, level curve, threshold ada di konfigurasi (`xp_rules`/`settings`), bukan hardcode.
- Tidak ada leaderboard publik / fitur sosial wajib.
- Setiap perubahan logika XP/level/quest/streak harus disertai unit test (termasuk kasus idempotensi dan "tidak pernah turun").
