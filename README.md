# 122_API_Deployment

REST API Express.js + Sequelize (PostgreSQL / Supabase) dengan autentikasi JWT yang di-deploy ke Vercel.

## Link Pengumpulan

- **GitHub Repository:** https://github.com/FawwazDzul/122_API_Deployment
- **Vercel Deployment URL:** https://122-api-deployment.vercel.app
- **Contoh Endpoint Live:** https://122-api-deployment.vercel.app/api/komik

## Endpoint API

### Auth
- `POST /api/register` — Registrasi user baru (`{ "email", "password" }`)
- `POST /api/login` — Login user dan mendapatkan JWT Bearer Token (`{ "email", "password" }`)

### Komik
- `GET /api/komik` — Menampilkan semua data komik (Public)
- `GET /api/komik/:id` — Menampilkan detail komik berdasarkan ID (Public)
- `POST /api/komik` — Menambahkan komik baru (Bearer Token)
- `PUT /api/komik/:id` — Memperbarui komik berdasarkan ID (Bearer Token)
- `DELETE /api/komik/:id` — Menghapus komik berdasarkan ID (Bearer Token)

## Screenshot Halaman Dashboard Vercel

![Dashboard Vercel](./screenshots/vercel-dashboard.png)

## Screenshot Pengujian API di Postman (URL Vercel)

### 1. Register (`POST https://122-api-deployment.vercel.app/api/register`)
<!-- Tambahkan screenshot Postman Register di sini -->

### 2. Login (`POST https://122-api-deployment.vercel.app/api/login`)
<!-- Tambahkan screenshot Postman Login di sini -->

### 3. Get All Komik (`GET https://122-api-deployment.vercel.app/api/komik`)
<!-- Tambahkan screenshot Postman Get All Komik di sini -->

### 4. Create Komik (`POST https://122-api-deployment.vercel.app/api/komik`)
<!-- Tambahkan screenshot Postman Create Komik di sini -->

### 5. Update Komik (`PUT https://122-api-deployment.vercel.app/api/komik/:id`)
<!-- Tambahkan screenshot Postman Update Komik di sini -->

### 6. Delete Komik (`DELETE https://122-api-deployment.vercel.app/api/komik/:id`)
<!-- Tambahkan screenshot Postman Delete Komik di sini -->
