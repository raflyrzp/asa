---
paths:
  - "src/**/*.ts"
  - "src/**/*.tsx"
  - "next.config.*"
  - "tailwind.config.*"
---

# Frontend (Next.js static export + Tauri)

- `next.config.mjs` harus tetap `output: 'export'`. Dilarang: API routes / route handlers, middleware, server actions, SSR-only fitur, `next/image` optimizer (pakai `images.unoptimized`), dynamic route tanpa `generateStaticParams` (gunakan query param/client routing).
- Semua data dan aksi lewat Tauri: bungkus `invoke` di `src/lib/tauri/` dengan fungsi bertipe; komponen tidak memanggil `invoke` langsung. Tipe request/response selaras dengan struct Rust (satu sumber kebenaran; pertimbangkan generasi tipe).
- Update real-time memakai event Tauri, bukan polling interval dari UI.
- State: server-state dari Rust di-cache dengan TanStack Query atau pola setara; state UI lokal pakai React state/Zustand bila perlu. Jangan duplikasi business logic (XP, level, prioritas) di frontend — minta dari Rust.
- TypeScript `strict`; tanpa `any` kecuali dibenarkan komentar. Validasi input form dengan zod.
- UI: shadcn/ui + Tailwind dengan token ASA (`docs/DESIGN_SYSTEM.md`). Jangan hardcode warna hex di komponen; pakai CSS variable/token.
- Aksesibilitas: elemen interaktif dapat difokus keyboard, label jelas, kontras AA, hormati `prefers-reduced-motion` dan setting "reduce animations".
- Performa: lazy-load route/komponen berat (Recharts, Kanban, Timeline), virtualisasi list panjang, animasi hanya `transform`/`opacity`.
- Font self-host (`next/font/local` atau paket fontsource); tidak ada request CDN — app harus jalan offline.
- Copy UI mengikuti tone ASA: ramah, suportif, tidak menyalahkan.
- Sebelum selesai: `pnpm lint` dan `pnpm typecheck`.
