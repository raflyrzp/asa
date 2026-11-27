# ASA — Design System

Arah visual: **Japanese gaming dashboard / modern game launcher** digabung productivity dashboard. Playful tapi modern dan premium; ramah, tidak kekanak-kanakan.

Ciri: frame aplikasi burgundy gelap · background soft pink · kartu rounded · gradient coral/pink · statistik melingkar · kartu kompak ala game ·
elemen avatar/profil · sidebar berbasis ikon · transisi halus · glow & shadow halus.

## Color tokens

| Token | Hex | Penggunaan |
|---|---|---|
| `--asa-pink` | `#F4B7C2` | Aksen utama / highlight |
| `--asa-blush` | `#FBE1E3` | Background terang |
| `--asa-burgundy` | `#461E2B` | Permukaan utama aplikasi |
| `--asa-wine` | `#2B151E` | Sidebar & panel gelap |
| `--asa-coral` | `#E96F75` | Primary action |
| `--asa-lavender` | `#A99BE8` | Aksen sekunder, statistik & progression |
| `--asa-cream` | `#FFF5F1` | Teks pada permukaan gelap |
| `--asa-rose-muted` | `#B77D88` | Teks sekunder |
| `--asa-purple-soft` | `#8D7BC8` | Analytics |
| `--asa-success` | `#8DBB9A` | State selesai |
| `--asa-warning` | `#EBCB78` | Warning |

Prinsip: burgundy dominan · pink untuk highlight · coral untuk primary action · lavender untuk statistik/progression · cream untuk teks/kontras ·
**maksimal satu–dua gradient menonjol per halaman**.
Periksa kontras: `--asa-rose-muted` di atas `--asa-wine`/`--asa-burgundy` harus diverifikasi ≥ 4.5:1 untuk teks body; jika kurang, pakai hanya untuk teks besar/dekoratif.

## Typography

Plus Jakarta Sans (utama) · Inter (pendukung/data) · Nunito (opsional, heading playful). Nyaman dibaca lama. Gunakan `next/font` dengan self-host (tanpa CDN — app offline-first).

## Komponen

- **Card:** sudut rounded, border halus, shadow lembut, aksen gradient tipis.
- **Button:** pill atau rectangle rounded; hover jelas; transisi halus; primary = coral.
- **Progress bar:** gradient pink→coral, animasi progres, persentase jelas.
- **Statistik:** chart melingkar, angka ringkas, indikator visual (Recharts).
- **Avatar:** ilustrasi karakter, aksesori dapat dikustomisasi, dekorasi achievement.
- shadcn/ui sebagai basis; override lewat CSS variables, bukan fork komponen.

## Layout

Sidebar kiri (ikon; label saat expand) · konten tengah · panel kanan kontekstual yang dapat disembunyikan.
Navigasi: Command Center, Tasks, Projects, Activity, Developer, Quests, Habits, Health, Analytics, Knowledge Vault, Settings;
bawah: Quick Add, Focus Mode, User Profile.

## Interaksi & motion

Transisi halaman halus · hover ringan · animasi XP · unlock achievement · feedback quest selesai · level-up · micro-interaction ringan.
**Semua animasi harus ringan dan dapat dikurangi** lewat setting + `prefers-reduced-motion`. Animasikan `transform`/`opacity` saja; hindari animasi layout berat.

## Tone & copy

Ramah, suportif, sedikit playful, tidak terlalu formal/antusias. Tegas bila perlu, tidak pernah merendahkan atau membuat user merasa bersalah.
Streak putus = "Mulai lagi kapan saja", bukan "Kamu gagal".
