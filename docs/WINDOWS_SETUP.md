# STP-UB System — Setup di Windows

Panduan instalasi & menjalankan projek di Windows 10/11.

> Semua perintah di bawah dijalankan di **PowerShell** (atau Command Prompt).
> Bagian khusus `bash` ditandai eksplisit untuk Git Bash / WSL.

---

## 1. Prasyarat (sekali pasang)

| Tool         | Versi minimum | Cara install                                                                 |
| ------------ | ------------- | ---------------------------------------------------------------------------- |
| Git          | 2.40+         | https://git-scm.com/download/win                                             |
| Node.js LTS  | 20.x atau 22  | https://nodejs.org/ (installer Windows)                                      |
| PostgreSQL   | 15+           | https://www.postgresql.org/download/windows/ (pilih EnterpriseDB installer)  |
| pgAdmin 4    | (opsional)    | Sudah include di installer PostgreSQL                                        |

Setelah install, buka **PowerShell baru** lalu cek:

```powershell
node -v       # mis. v22.7.0
npm -v        # mis. 10.8.x
git --version
psql --version
```

> Kalau `psql` tidak dikenal, tambah `C:\Program Files\PostgreSQL\<versi>\bin` ke PATH (System → Environment Variables → Path → Edit).

---

## 2. Clone Repository

```powershell
cd C:\Projects                       # atau folder pilihan kamu
git clone <REPO_URL> stp-ub-system
cd stp-ub-system
```

Struktur top-level:

```
stp-ub-system/
├── backend/      # Express + TypeScript API
├── frontend/     # React + Vite
├── database/     # SQL schema + migrations + seeds
├── docs/         # API.md + WINDOWS_SETUP.md (file ini)
└── kst-integration/   # Kontrak API KST
```

---

## 3. Setup Database

### 3.1 Buat Database

Buka **SQL Shell (psql)** dari Start Menu (atau pgAdmin). Login sebagai user `postgres`.

```sql
CREATE DATABASE stp_ub_db;
```

> Catat password user `postgres` yang kamu set saat install. Akan dipakai di langkah berikutnya.

### 3.2 Cek Port PostgreSQL

Default Postgres Windows pakai port **5432**. Untuk pastikan:

```powershell
# di PowerShell
Get-Service postgresql*       # status harus Running
Get-NetTCPConnection -LocalPort 5432 -ErrorAction SilentlyContinue
```

Kalau Postgres pakai port lain (mis. 5433), catat — akan di-set di `.env`.

---

## 4. Konfigurasi Backend

### 4.1 Install Dependencies

```powershell
cd backend
npm install
```

### 4.2 Buat File `.env`

Buat file `backend\.env` dengan isi berikut. Ganti `DB_PASSWORD` sesuai password Postgres kamu.

```env
PORT=5000

DB_USER=postgres
DB_HOST=localhost
DB_NAME=stp_ub_db
DB_PASSWORD=your_postgres_password_here
DB_PORT=5432

# Auth
JWT_SECRET=ubah-saya-untuk-production
JWT_REFRESH_SECRET=ubah-saya-untuk-refresh
JWT_ACCESS_TTL=900
JWT_REFRESH_TTL=604800

# KST identity
KST_IDENTIFIER=kst_jatikerto

# CORS
FRONTEND_ORIGIN=http://localhost:5173

# Cookie (set true kalau pakai HTTPS)
COOKIE_SECURE=false
```

> **Tips PowerShell:** kalau password mengandung karakter khusus (`$`, `&`, `!`), tetap simpan apa adanya di `.env`. File `.env` tidak melalui shell expansion.

### 4.3 Bootstrap Database

Bootstrap akan **buat schema → run migration → load dummy data → buat akun admin default**.

```powershell
npm run db:bootstrap
```

Output yang diharapkan:

```
→ applying schema 000_schema_init.sql
  schema ok ✓
Found 1 migration file(s).
→ 001_kst_compat.sql ... ok
✅ Migrations complete.
→ seed 001_dummy.sql ... ok
✅ Default admin ready. username=admin password=admin123
```

> Kalau gagal koneksi (`ECONNREFUSED`), cek: service Postgres jalan, port di `.env` benar, password benar.

### 4.4 Jalankan Backend

```powershell
npm run dev
```

Output:
```
Server running on port 5000
✅ PostgreSQL Connected
```

Test cepat (di PowerShell baru):
```powershell
curl http://localhost:5000/api/health
```

> Untuk production build:
> ```powershell
> npm run build
> npm run start
> ```

---

## 5. Konfigurasi Frontend

Buka **PowerShell baru** (jangan tutup terminal backend).

### 5.1 Install Dependencies

```powershell
cd C:\Projects\stp-ub-system\frontend
npm install
```

### 5.2 (Opsional) Override URL Backend

Default frontend memanggil `http://localhost:5000/api`. Kalau backend dipindah, buat file `frontend\.env`:

```env
VITE_API_BASE=http://localhost:5000/api
```

### 5.3 Jalankan Frontend

```powershell
npm run dev
```

Buka browser: **http://localhost:5173**

- **Halaman publik:** http://localhost:5173/
- **Login admin:** http://localhost:5173/admin/login (atau klik tombol "Masuk ↗" di navbar)
  - Username: `admin`
  - Password: `admin123`

> Production build:
> ```powershell
> npm run build         # output ke folder dist/
> npm run preview       # serve dist/ untuk preview
> ```

---

## 6. Skrip yang Tersedia

### Backend

```powershell
npm run dev              # development server (auto-reload)
npm run build            # compile TS ke dist/
npm run start            # run hasil build
npm run db:bootstrap     # init schema + migrate + seed (sekali pakai)
npm run db:migrate       # apply migrations baru
npm run db:seed          # re-seed dummy data + admin
npm run db:reset         # migrate + seed (tanpa reset schema)
```

### Frontend

```powershell
npm run dev              # vite dev server
npm run build            # production build
npm run preview          # preview hasil build
npm run lint             # eslint
```

---

## 7. Smoke Test (Verifikasi CRUD Penuh)

Skrip otomatis untuk verifikasi semua endpoint.

### Opsi A — Git Bash (paling mudah di Windows)

Git for Windows include Git Bash. Dari folder root projek:

```bash
# di Git Bash
cd /c/Projects/stp-ub-system
bash backend/scripts/test-all.sh
```

### Opsi B — WSL

```bash
wsl
cd /mnt/c/Projects/stp-ub-system
bash backend/scripts/test-all.sh
```

### Opsi C — PowerShell (manual)

Lihat dokumentasi `docs/API.md` § Smoke Test, atau test endpoint satu-satu via `curl` / `Invoke-WebRequest`.

Output sukses:

```
== Summary ==
  Passed: 53 / 53
  Failed: 0 / 53

All tests passed.
```

---

## 8. Troubleshooting

### Error: `ECONNREFUSED 127.0.0.1:5432`
- Service PostgreSQL tidak jalan. Buka **Services** (`services.msc`) → cari `postgresql-x64-…` → Start.
- Atau port di `.env` salah.

### Error: `password authentication failed for user "postgres"`
- Update `DB_PASSWORD` di `backend\.env`.
- Test login manual:
  ```powershell
  psql -U postgres -h localhost -d stp_ub_db
  ```

### Port 5000 atau 5173 sudah dipakai
- Backend: ubah `PORT` di `backend\.env`.
- Frontend: jalankan `npm run dev -- --port 5174`.

### CORS error di browser
- Pastikan `FRONTEND_ORIGIN` di `backend\.env` cocok dengan URL frontend yang aktif.
- Restart backend setelah ubah `.env`.

### `npm run dev` hang setelah file edit
- Clear `node_modules\.cache` lalu coba lagi.
- Pastikan tidak ada file lock dari editor lain.

### Permission denied saat `chmod +x` di Windows
- `chmod` tidak relevan di Windows NTFS. Skrip `.sh` cukup dijalankan via `bash script.sh`.

### Karakter khusus di password Postgres
- Simpan apa adanya di `.env`, jangan di-escape.
- Jangan dibungkus quote (`"..."`).

### Cookie refresh_token tidak terkirim
- Pastikan frontend dan backend ada di origin yang sama (`localhost`).
- `COOKIE_SECURE=false` saat HTTP (development).
- `withCredentials: true` (frontend sudah otomatis dari `services/api.ts`).

---

## 9. Checklist Cepat Setelah Setup

- [ ] `psql -U postgres -d stp_ub_db -c "SELECT COUNT(*) FROM pertanian"` returns angka > 0
- [ ] `curl http://localhost:5000/api/health` → `{"response":{"status":"ok"}}`
- [ ] Login `admin / admin123` di http://localhost:5173/admin/login berhasil
- [ ] Halaman `/admin/pertanian` muncul tabel + bisa Tambah/Edit/Hapus
- [ ] Halaman publik `/` menampilkan tabel pertanian/peternakan/akademik dari API

---

## 10. Layanan Produksi (Opsional)

### 10.1 Backend sebagai Windows Service

Pakai [`node-windows`](https://github.com/coreybutler/node-windows) atau jalankan via `pm2`:

```powershell
npm i -g pm2 pm2-windows-startup
cd backend
npm run build
pm2 start dist\index.js --name stp-backend
pm2 save
pm2-startup install
```

### 10.2 Frontend Static Hosting

Build hasil `npm run build` ada di `frontend\dist\`. Serve dengan IIS, nginx, atau hosting static apa pun.
Pastikan reverse proxy / config rewrite mengarahkan semua route ke `index.html` (SPA).

---

## 11. Lokasi File Penting

| File                                               | Fungsi                                              |
| -------------------------------------------------- | --------------------------------------------------- |
| `backend\.env`                                     | Konfigurasi runtime (DB, JWT, CORS)                 |
| `backend\src\index.ts`                             | Entry point Express                                 |
| `backend\src\config\db.ts`                         | Pool PostgreSQL                                     |
| `database\000_schema_init.sql`                     | Schema awal (di-load `db:bootstrap`)                |
| `database\migrations\*.sql`                        | Migrations urut (semua idempotent)                  |
| `database\seeds\*.sql`                             | Seed data + dummy admin                             |
| `frontend\src\main.tsx`                            | Entry React                                         |
| `frontend\src\routes\AppRoutes.tsx`                | Routing (publik + admin)                            |
| `frontend\src\admin-site\context\AuthContext.tsx`  | State auth + auto refresh                           |
| `frontend\src\services\api.ts`                     | Fetch wrapper                                       |
| `docs\API.md`                                      | Dokumentasi endpoint lengkap                        |
