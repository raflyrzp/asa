# Setup Development (Windows 11)

## Status mesin saat setup awal
| Tool | Status |
|---|---|
| Node.js | v24.11.1 ✅ |
| pnpm | 11.21.0 ✅ |
| git | 2.39.1 ✅ |
| Rust (rustup/cargo) | rustc/cargo 1.100.0, stable-x86_64-pc-windows-msvc, + clippy & rustfmt ✅ (dipasang 2026-11-27) |
| MSVC C++ Build Tools | VS 2022 BuildTools ✅ |
| WebView2 | 158.0.4370.33 ✅ |
| sqlx-cli | dipasang via `cargo install` (cek `sqlx --version`) |

> `winget` tidak tersedia di mesin ini, jadi Rust dipasang dengan `rustup-init.exe` resmi (checksum SHA-256 diverifikasi).
> Setelah instalasi, **buka terminal baru** agar `%USERPROFILE%\.cargo\bin` masuk PATH.

## Prasyarat Tauri 2 (Windows)
1. **Microsoft C++ Build Tools** — https://visualstudio.microsoft.com/visual-cpp-build-tools/ → centang *Desktop development with C++*.
2. **WebView2** — sudah terpasang di Windows 10 (1803+) dan 11.
3. **Rust** (pastikan toolchain **MSVC** sebagai default host):
   ```powershell
   winget install --id Rustlang.Rustup
   rustup default stable-msvc
   rustup component add clippy rustfmt
   ```
   Buka terminal baru, lalu cek `rustc --version` dan `cargo --version`.
4. **CLI tambahan:**
   ```powershell
   cargo install sqlx-cli --no-default-features --features sqlite,rustls
   ```

## Environment
```powershell
Copy-Item .env.example .env.local
```
`.env.local` hanya untuk konfigurasi **non-rahasia**. Token GitHub/GitLab/AI dimasukkan lewat Settings app dan disimpan di Windows Credential Manager.

## Scaffold Phase 1
Belum dijalankan. Langkah yang direncanakan (verifikasi dengan docs Tauri terbaru saat eksekusi):
1. `pnpm create tauri-app` (template Next.js/TypeScript) atau `create-next-app` + `pnpm tauri init`.
2. Atur `next.config.mjs` dan `tauri.conf.json` sesuai `docs/ARCHITECTURE.md` §2.
3. Tambah Tailwind, shadcn/ui, Framer Motion, Recharts; Rust: sqlx, tokio, serde, thiserror, tracing, keyring, windows.
