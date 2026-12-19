# webinova

Aplikasi web berbasis **Vue 3 + Vite + TypeScript** dengan backend **PocketBase**.

## Struktur

- `web/` — frontend Vue 3 (Vite)
- `pocketbase/` — server PocketBase lokal (`pocketbase.exe`, data di `pb_data/`)

## Menjalankan

1. Backend PocketBase:

   ```powershell
   cd pocketbase
   .\pocketbase.exe serve
   ```

   Buka admin UI di http://127.0.0.1:8090/_/ dan buat akun admin pertama.

2. Frontend (terminal lain):

   ```powershell
   cd web
   npm install
   npm run dev
   ```

   Buka http://localhost:5173.

Konfigurasi URL PocketBase lewat `web/.env` (contoh di `web/.env.example`).
