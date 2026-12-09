# 122_API_Deployment

REST API Express.js + Sequelize (PostgreSQL / Supabase) dengan autentikasi JWT yang di-deploy ke Vercel.

## Link Deployment

- **GitHub Repository:** https://github.com/FawwazDzul/122_API_Deployment
- **Vercel URL:** _(akan diisi setelah proses deployment selesai)_

## Endpoint API

### Auth
- `POST /api/register` — Registrasi user baru
- `POST /api/login` — Login user dan mendapatkan JWT Bearer Token

### Komik
- `GET /api/komik` — Menampilkan semua data komik (Public)
- `GET /api/komik/:id` — Menampilkan detail komik berdasarkan ID (Public)
- `POST /api/komik` — Menambahkan komik baru (Memerlukan Bearer Token)
- `PUT /api/komik/:id` — Memperbarui komik berdasarkan ID (Memerlukan Bearer Token)
- `DELETE /api/komik/:id` — Menghapus komik berdasarkan ID (Memerlukan Bearer Token)

## Screenshot Halaman Dashboard Vercel

_(Screenshot dashboard Vercel akan ditambahkan setelah deployment selesai)_

## Screenshot Pengujian API di Postman (URL Vercel)

_(Screenshot hasil pengujian Postman akan ditambahkan setelah pengujian selesai)_
