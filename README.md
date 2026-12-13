# Nama Proyek Web App

Aplikasi web berbasis **React (Vite + Tailwind CSS)** dan **Express.js** dengan dukungan dua peran pengguna: **Konsumen** dan **Mitra**.

## Prasyarat

- [Node.js](https://nodejs.org/) versi 20 (LTS) atau lebih baru
- Git

## Struktur Proyek

```text
├── client/          # Frontend React + Vite + Tailwind CSS
├── server/          # Backend REST API Express.js
└── package.json     # Skrip utama untuk menjalankan client & server bersamaan
```

## Cara Instalasi

1. **Clone repositori ini**
   ```bash
   git clone [https://github.com/username/nama-repo.git](https://github.com/username/nama-repo.git)
   cd nama-repo
   ```

2. **Pasang seluruh dependensi (root, client, dan server)**
   ```bash
   npm run install:all
   ```

3. **Siapkan variabel lingkungan (Environment Variables)**
   Salin file template `.env.example` menjadi `.env` di dalam folder `server/`:
   ```bash
   cp server/.env.example server/.env
   ```
   *(Pengguna Windows PowerShell bisa menyalin file secara manual atau menggunakan `copy server\.env.example server\.env`)*

   Buka `server/.env` dan sesuaikan nilainya jika diperlukan.

## Menjalankan Aplikasi (Development)

Jalankan perintah berikut dari folder root:

```bash
npm run dev
```

- **Frontend (React):** `http://localhost:5173`
- **Backend (Express API):** `http://localhost:5000`
- **Cek status API:** `http://localhost:5000/api/health`