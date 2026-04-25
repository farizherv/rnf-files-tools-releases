# Repo untuk distribusi RNF Files Tools

Digunakan untuk Auto-Updater via GitHub Releases.

## Tentang

Repositori ini berfungsi sebagai pusat distribusi untuk:
- **Rilis Desktop** — Installer `.exe` (Windows) dan `.dmg` (macOS)
- **Auto-Updater** — Infrastruktur pembaruan otomatis melalui Tauri Updater
- **Unduhan Publik** — Terminal unduhan untuk versi terbaru aplikasi

## Penggunaan

Aplikasi RNF Files Tools Desktop secara otomatis memeriksa pembaruan dari repositori ini melalui GitHub Releases API.

### Endpoint yang Digunakan
| Fungsi | URL |
|---|---|
| Cek Versi Terbaru | `https://api.github.com/repos/farizherv/rnf-files-tools-releases/releases/latest` |
| Tauri Auto-Update | `https://github.com/farizherv/rnf-files-tools-releases/releases/latest/download/latest.json` |
| Download Installer | `https://github.com/farizherv/rnf-files-tools-releases/releases/latest/download/` |

## Membuat Release Baru

1. Build aplikasi desktop menggunakan `task desktop:build`
2. Buat release baru di GitHub dengan tag versi (misal: `v2.9.2`)
3. Upload file installer (`.exe`, `.dmg`, `.msi`) sebagai release assets
4. Upload `latest.json` untuk Tauri auto-updater

## Lisensi

Hak Cipta © 2024-2026 RNF. Seluruh hak dilindungi.
