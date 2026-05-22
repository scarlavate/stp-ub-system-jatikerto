# STP-UB System — API Documentation

API ini mengikuti **Kontrak KST Dashboard v0.0.1** (`kst-integration/contract/`).
Backend ini berperan sebagai backend KST tunggal dengan identifier **`kst_jatikerto`**.

- Base URL (dev): `http://localhost:5000/api`
- Format response: standar envelope `{ timestamp, response, error? }`
- Auth: JWT Bearer di header `Authorization`, refresh token di HTTP-only cookie

---

## Daftar Isi

1. [Konvensi Umum](#1-konvensi-umum)
2. [Auth](#2-auth)
3. [Users](#3-users)
4. [Contract](#4-contract)
5. [Data CRUD](#5-data-crud)
6. [Query Agregat](#6-query-agregat)
7. [Public (Tanpa Auth)](#7-public-tanpa-auth)
8. [Health](#8-health)
9. [Error Codes](#9-error-codes)
10. [Smoke Test](#10-smoke-test)

---

## 1. Konvensi Umum

### Response Envelope

Semua endpoint (kecuali `204 No Content`) mengembalikan struktur ini:

```json
{
  "timestamp": "2026-05-21T13:24:18.331Z",
  "response": "<data | null>",
  "error": { "code": 401, "message": "Pesan error" }
}
```

- `timestamp`: ISO 8601 UTC.
- `response`: payload sukses (atau `null` saat error).
- `error`: hanya muncul saat gagal — `code` selaras dengan HTTP status.

### Header Wajib (Endpoint Privat)

```
Authorization: Bearer <ACCESS_TOKEN>
Content-Type:  application/json
```

### Pagination Container (`PageContainer`)

Untuk daftar non-time-based (mis. `/users`).

```json
{
  "offset": 0,
  "limit": 15,
  "hasNext": true,
  "items": [...]
}
```

Batas: `limit ≤ 50`, default `15`.

### Data Container (`DataContainer`)

Endpoint `/data/{path}` dan item dalam `/query`:

```json
{
  "code": "1f0c9d2a-3b4c-6d7e-8f90-aaaaaaaaaa01",
  "createdAt": "2026-05-21T13:00:00.000Z",
  "updatedAt": null,
  "data": { /* payload sesuai TypeDesc */ }
}
```

### Default Admin

```
username: admin
password: admin123
```
*(Dibuat oleh `npm run db:seed`. Ganti setelah login pertama.)*

---

## 2. Auth

### `POST /auth/login`

**Body**
```json
{ "username": "admin", "password": "admin123" }
```

**Response 200**
- Set cookie `refresh_token` (HTTP-only, 7 hari)
- Body:
```json
{
  "timestamp": "...",
  "response": {
    "accessToken": "eyJhbGciOi...",
    "expDate": 1779379282,
    "user": {
      "userid": "424248a9-a646-49b9-98c9-e226c8461ab9",
      "username": "admin",
      "name": "Admin KST Jatikerto",
      "roles": { "kst_jatikerto": ["admin"] },
      "pictureUri": null
    }
  }
}
```

**Errors**
- `400` — username/password kosong
- `401` — kredensial salah

---

### `POST /auth/refresh`

Cookie `refresh_token` wajib dikirim. Browser melakukannya otomatis.

**Response 200** — sama dengan `/auth/login` (token + user; refresh token di-rotate)

**Errors**
- `400` — cookie tidak ditemukan
- `401` — refresh token invalid / sudah dicabut

---

### `POST /auth/logout`

Header `Authorization: Bearer …` + cookie `refresh_token`.

**Response 200**
```json
{ "timestamp": "...", "response": {} }
```

Cookie dihapus, refresh token di-revoke.

---

## 3. Users

> Semua endpoint butuh role `admin` di `roles.kst_jatikerto`.

### `GET /users?offset=0&limit=15`

```json
{
  "response": {
    "offset": 0,
    "limit": 15,
    "hasNext": false,
    "items": [
      {
        "userid": "uuid",
        "username": "admin",
        "name": "Admin KST Jatikerto",
        "roles": { "kst_jatikerto": ["admin"] },
        "pictureUri": null
      }
    ]
  }
}
```

### `GET /users/{userid}`

Single user lookup.

### `POST /users`

```json
{
  "username": "newuser",
  "password": "secret123",
  "name": "Pengguna Baru",
  "roles": { "kst_jatikerto": ["viewer"] },
  "pictureUri": null
}
```

**Response 201** — body sama format dengan `GET /users/{id}`.
**Errors:** `400` invalid body, `409` username sudah dipakai.

### `PUT /users/{userid}`

Partial update. Hanya field yang dikirim yang diubah:

```json
{ "name": "Nama Baru" }
{ "password": "passwordbaru" }
{ "roles": { "kst_jatikerto": ["admin"] } }
```

### `DELETE /users/{userid}`

**Response 204** (no body).

---

## 4. Contract

### `GET /contract?permission=rw`

Mengembalikan kontrak data gabungan sesuai izin user.

**Query**
- `permission`: `r` (hanya read) atau `rw` (default; read + write)

**Response 200**
```json
{
  "response": {
    "version": "0.0.1",
    "contract": [
      {
        "name": "Pertanian",
        "path": "/pertanian/items",
        "code": "1f0c9d2a-3b4c-6d7e-8f90-aaaaaaaaaa01",
        "iconUri": null,
        "description": "Proyeksi panen komoditas pertanian KST Jatikerto.",
        "operations": ["read", "write", "delete"],
        "params": [],
        "dataType": {
          "typeName": "table",
          "columns": [
            { "colIdx": 0, "name": "Komoditas",      "dataType": { "typeName": "text" } },
            { "colIdx": 1, "name": "Luas Usaha (m2)","dataType": { "typeName": "number", "unit": "m2" } }
            // ...
          ]
        }
      }
      // ...5 modul lain
    ]
  }
}
```

### Modul yang Tersedia

| `path`                  | `code` (UUID)                             | Modul              |
| ----------------------- | ----------------------------------------- | ------------------ |
| `/pertanian/items`      | `1f0c9d2a-3b4c-6d7e-8f90-aaaaaaaaaa01`    | Pertanian          |
| `/peternakan/items`     | `1f0c9d2a-3b4c-6d7e-8f90-aaaaaaaaaa02`    | Peternakan         |
| `/konservasi/hewan`     | `1f0c9d2a-3b4c-6d7e-8f90-aaaaaaaaaa03`    | Konservasi Hewan   |
| `/konservasi/tanaman`   | `1f0c9d2a-3b4c-6d7e-8f90-aaaaaaaaaa04`    | Konservasi Tanaman |
| `/akademik/items`       | `1f0c9d2a-3b4c-6d7e-8f90-aaaaaaaaaa05`    | Pelayanan Akademik |
| `/kemitraan/items`      | `1f0c9d2a-3b4c-6d7e-8f90-aaaaaaaaaa06`    | Kemitraan          |

---

## 5. Data CRUD

Path data ditambahkan setelah `/data` — contoh: `GET /data/pertanian/items`.

### `GET /data/{path}`

**Query parameters (table)**
| Key          | Tipe   | Default | Keterangan                                        |
| ------------ | ------ | ------- | ------------------------------------------------- |
| `offset`     | int    | 0       | Posisi awal                                       |
| `limit`      | int    | 15      | Maks 50                                           |
| `search`     | string | ""      | Substring (ILIKE) pada kolom yang ditandai        |
| `search_col` | int[]  | []      | Kirim berulang: `?search_col=0&search_col=2`      |
| `sort_col`   | int    | -1      | -1 = sort by `created_at`                         |
| `sort_order` | enum   | `asc`   | `asc` / `desc`                                    |

**Response 200** — `DataContainer<TablePayload>`:
```json
{
  "response": {
    "code": "1f0c9d2a-...",
    "createdAt": "2026-05-21T13:00:00.000Z",
    "updatedAt": null,
    "data": {
      "typeName": "table",
      "offset": 0,
      "limit": 15,
      "hasNext": true,
      "items": [
        {
          "rowId": "019f1c2d-3b4c-7e5f-8a9b-0c1d2e3f4a5b",
          "createdAt": "2026-01-10T08:30:00.000Z",
          "updatedAt": null,
          "colValues": [
            { "colIdx": 0, "value": "Melon - Golden Aroma" },
            { "colIdx": 1, "value": 700 },
            { "colIdx": 2, "value": 3 }
          ]
        }
      ]
    }
  }
}
```

### `POST /data/{path}` — Insert Row(s)

Tambah satu atau lebih baris. Butuh role `admin`.

```json
{
  "typeName": "table",
  "newValue": [
    {
      "colValues": [
        { "colIdx": 0, "value": "Melon - Golden Aroma" },
        { "colIdx": 1, "value": 700 },
        { "colIdx": 2, "value": 3 },
        { "colIdx": 3, "value": 4 },
        { "colIdx": 4, "value": 1500 },
        { "colIdx": 5, "value": "Kg" },
        { "colIdx": 6, "value": "Komoditas unggulan" }
      ]
    }
  ]
}
```

**Response 200**
```json
{ "response": { "rowIds": ["019f1c2d-3b4c-7e5f-8a9b-0c1d2e3f4a5b"] } }
```

### `PATCH /data/{path}` — Partial Update / Delete

Per kontrak, **partial update** dan **hapus baris** memakai endpoint yang sama.

**Update kolom tertentu:**
```json
{
  "typeName": "table",
  "newValue": [
    {
      "rowId": "019f1c2d-3b4c-7e5f-8a9b-0c1d2e3f4a5b",
      "colValues": [
        { "colIdx": 4, "value": 1800 }
      ]
    }
  ]
}
```

**Hapus row** (set `colValues: null`):
```json
{
  "typeName": "table",
  "newValue": [
    {
      "rowId": "019f1c2d-3b4c-7e5f-8a9b-0c1d2e3f4a5b",
      "colValues": null
    }
  ]
}
```

**Response 200**
```json
{ "response": { "message": "Data berhasil dimodifikasi." } }
```

### Errors (data CRUD)

| Code | Kondisi                                       |
| ---- | --------------------------------------------- |
| 400  | Payload tidak sesuai skema table              |
| 401  | Token tidak ada / invalid                     |
| 403  | User bukan admin                              |
| 404  | Path data atau row tidak ditemukan            |
| 409  | Konflik (mis. duplikat)                       |
| 422  | Payload valid sintaks tapi semantik salah     |

---

## 6. Query Agregat

### `POST /query`

Baca beberapa data sekaligus berdasarkan `code` (UUIDv6).

**Body**
```json
{
  "queries": [
    {
      "code": "1f0c9d2a-3b4c-6d7e-8f90-aaaaaaaaaa01",
      "params": { "offset": 0, "limit": 5 }
    },
    {
      "code": "1f0c9d2a-3b4c-6d7e-8f90-aaaaaaaaaa02",
      "params": { "limit": 10, "search": "Sapi" }
    }
  ]
}
```

**Response 200** — array, satu item per query.
Kalau code tidak dikenali atau query gagal, item itu mengandung `error` (top-level tetap 200):

```json
{
  "response": [
    {
      "code": "1f0c9d2a-...01",
      "createdAt": "...",
      "updatedAt": null,
      "data": { "typeName": "table", "items": [...] }
    },
    {
      "code": "00000000-0000-0000-0000-000000000000",
      "createdAt": "...",
      "updatedAt": null,
      "data": null,
      "error": { "code": 404, "message": "Code tidak dikenali" }
    }
  ]
}
```

**Batasan**
- Maks 80 query per request
- Maks payload 3 MB → `413 Payload Too Large`

---

## 7. Public (Tanpa Auth)

Endpoint ini di luar kontrak formal — tujuan: dipakai halaman publik tanpa JWT.

| Method | Path                          | Deskripsi              |
| ------ | ----------------------------- | ---------------------- |
| GET    | `/public/pertanian`           | List komoditas tani    |
| GET    | `/public/peternakan`          | List komoditas ternak  |
| GET    | `/public/akademik`            | List riset mahasiswa   |
| GET    | `/public/konservasi/hewan`    | List satwa konservasi  |
| GET    | `/public/konservasi/tanaman`  | List tanaman konservasi|

**Query**
- `offset`, `limit`, `search` (substring nama/komoditas)

**Response** — `PageContainer` dengan struktur item disederhanakan (camelCase).

Contoh `/public/pertanian`:
```json
{
  "response": {
    "offset": 0,
    "limit": 15,
    "hasNext": false,
    "items": [
      {
        "komoditas": "Melon - Golden Aroma",
        "luasUsaha": 700,
        "masaTanamBulan": 3,
        "masaTanamPerTahun": 4,
        "proyeksiPanen": 1500,
        "satuan": "Kg",
        "keterangan": ""
      }
    ]
  }
}
```

---

## 8. Health

### `GET /health`

Tanpa auth. Mencoba ping DB.

**200**
```json
{ "response": { "status": "ok" } }
```

**503** — DB tidak terjangkau.

---

## 9. Error Codes

| Code | Nama                  | Kondisi                                           |
| ---- | --------------------- | ------------------------------------------------- |
| 400  | Bad Request           | Body invalid / field kurang                       |
| 401  | Unauthorized          | Token invalid/hilang/kadaluwarsa                  |
| 403  | Forbidden             | Role tidak cukup                                  |
| 404  | Not Found             | Path / resource tidak ada                         |
| 405  | Method Not Allowed    | Method tidak didukung                             |
| 409  | Conflict              | Duplikasi unik                                    |
| 413  | Payload Too Large     | `>3 MB` di `/query`                               |
| 422  | Unprocessable Entity  | Sintaks ok, semantik tidak                        |
| 429  | Too Many Requests     | Rate limit (header `Retry-After`)                 |
| 500  | Internal Server Error | Bug / unhandled                                   |
| 503  | Service Unavailable   | DB down / health check gagal                      |

---

## 10. Smoke Test

Skrip end-to-end ada di `backend/scripts/test-all.sh`.

Jalankan:
```bash
cd backend
npm run dev                        # terminal 1
bash scripts/test-all.sh           # terminal 2 (Linux/macOS/WSL/Git Bash)
```

Akan menjalankan ~50 assertion meliputi:
- Health, login (sukses & gagal), refresh, logout
- 6 modul: GET / POST / PATCH / DELETE
- Aggregate `/query` (sukses + error per-item)
- User CRUD + 409 duplicate
- RBAC: viewer dilarang write & list users
- 5 endpoint public
- Penanganan 404 untuk path tidak dikenal
