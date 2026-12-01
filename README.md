# LKP 4B — Integrasi REST API Express.js dengan MongoDB Atlas (Pertemuan 7)

Proyek praktikum **Pertemuan 7** mata kuliah Pemrograman Berbasis Platform (Program Studi S1 Teknik Informatika, Universitas Muhammadiyah Cirebon).

- **Nama:** Fatihatul Ikrimah
- **NIM:** 240511136
- **Kelas:** TI24D

## Cara Install & Menjalankan

1. Salin `.env.example` menjadi `.env` lalu isi `MONGODB_URI` MongoDB Atlas Anda.
2. Install dependensi dan jalankan server:
```bash
npm install
npm run dev
```

Server berjalan di `http://localhost:3000`.

## Endpoint API

Base URL: `http://localhost:3000/api/items`

| Method | Endpoint         | Deskripsi                      |
| :----- | :--------------- | :----------------------------- |
| GET    | `/api/items`     | Ambil semua data item          |
| GET    | `/api/items/:id` | Ambil 1 data item by `_id`     |
| POST   | `/api/items`     | Tambah item baru               |
| PUT    | `/api/items/:id` | Update item berdasarkan `_id`  |
| DELETE | `/api/items/:id` | Hapus item berdasarkan `_id`   |
