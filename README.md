# ABSENTA - HRIS Frontend Application 🏢⏰

ABSENTA adalah aplikasi frontend untuk **Human Resource Information System (HRIS)** yang dirancang modern, cepat, dan responsif. Aplikasi ini berfokus pada penyediaan antarmuka pengguna (UI/UX) yang intuitif untuk mengelola absensi, pengajuan cuti, data karyawan, dan dashboard analytics internal perusahaan.

Proyek ini dibangun menggunakan **Vue 3** dan **Vite** sebagai repositori khusus untuk sisi **Frontend saja (Client-Side)**.

---

## 🚀 Fitur Utama (Core Features)

Aplikasi ini mencakup modul-modul penting HRIS berikut:

1. **Dashboard Analytics**
   - Ringkasan statistik kehadiran harian, mingguan, dan bulanan.
   - Grafik riwayat absensi karyawan.
   - Widget cuti aktif dan hari libur nasional mendatang.

2. **Sistem Absensi (Attendance Management)**
   - Fitur Masuk (*Clock-In*) dan Pulang (*Clock-Out*) mandiri.
   - Pencatatan waktu nyata (real-time timestamp).
   - Mock integrasi koordinat lokasi/GPS untuk verifikasi area absensi.
   - Riwayat log absensi lengkap dengan status (Tepat Waktu, Terlambat, Absen).

3. **Pengajuan & Manajemen Cuti (Leave Requests)**
   - Formulir pengajuan cuti/izin/sakit secara digital.
   - Pelacakan kuota cuti tahunan yang tersisa.
   - Status pengajuan (*Pending*, *Approved*, *Rejected*).

4. **Direktori Karyawan (Employee Directory)**
   - Daftar profil karyawan dengan fitur pencarian dan penyaringan berdasarkan departemen/divisi.
   - Detail informasi kontak dan jabatan masing-masing karyawan.

5. **Profil Pengguna (User Profile)**
   - Manajemen informasi pribadi karyawan.
   - Riwayat aktivitas personal dan pengaturan akun.

---

## 🛠️ Teknologi yang Digunakan (Tech Stack)

- **Framework:** [Vue 3](https://vuejs.org/) (Composition API dengan `<script setup>`)
- **Build Tool / Bundler:** [Vite](https://vitejs.dev/)
- **State Management:** [Pinia](https://pinia.vuejs.org/) (Rekomendasi untuk manajemen state global)
- **Routing:** [Vue Router](https://router.vuejs.org/) (Untuk navigasi halaman single page application)
- **Styling:** Vanilla CSS / [TailwindCSS](https://tailwindcss.com/) (Menyesuaikan dengan arsitektur UI/UX)
- **Icons:** [Lucide Icons](https://lucide.dev/) / Heroicons

---

## 📦 Struktur Folder (Project Structure)

Berikut adalah struktur folder utama dari proyek ABSENTA:

```text
absenta/
├── public/              # Aset statis publik (favicon, logo, dll)
├── src/
│   ├── assets/          # File CSS global, gambar, dan ilustrasi
│   ├── components/      # Komponen Vue yang dapat digunakan kembali (Reusable UI)
│   │   └── common/      # Komponen dasar seperti Button, Input, Modal, dll
│   ├── router/          # Konfigurasi Vue Router (navigasi)
│   ├── stores/          # Store Pinia untuk manajemen state
│   ├── views/           # Halaman utama aplikasi (Dashboard, Absensi, Profile, dll)
│   ├── App.vue          # Komponen root utama
│   └── main.js          # Entry point aplikasi
├── index.html           # File template HTML utama
├── package.json         # Konfigurasi dependensi dan skrip npm
└── vite.config.js       # Konfigurasi Vite compiler
```

---

## 💻 Cara Instalasi & Menjalankan Aplikasi

Pastikan Anda sudah menginstal [Node.js](https://nodejs.org/) di komputer Anda (Direkomendasikan Versi LTS).

### 1. Kloning Repositori
Jika repositori ini di-host di Git, klon terlebih dahulu:
```bash
git clone https://github.com/username/absenta.git
cd absenta
```

### 2. Instalasi Dependensi
Jalankan perintah berikut untuk menginstal semua library/dependensi yang dibutuhkan:
```bash
npm install
```

### 3. Jalankan Mode Pengembangan (Local Dev Server)
Jalankan aplikasi di lingkungan lokal:
```bash
npm run dev
```
Setelah dijalankan, buka peramban (browser) dan akses alamat local yang tertera di terminal (biasanya `http://localhost:5173`).

### 4. Build untuk Produksi (Production Build)
Untuk mengompilasi dan mengoptimalkan kode untuk tahap produksi:
```bash
npm run build
```
Hasil build akan berada di dalam folder `dist/` dan siap di-deploy ke server static hosting (seperti Vercel, Netlify, atau GitHub Pages).

### 5. Preview Hasil Build
Untuk melihat pratinjau hasil build produksi secara lokal sebelum di-deploy:
```bash
npm run preview
```

---

## 🔌 Integrasi API (Mocking & Integration Guide)

Karena aplikasi ini berfokus pada **sisi Frontend saja**, semua interaksi data saat ini dapat menggunakan:
- **Mock Data:** Data lokal JSON yang didefinisikan di dalam store Pinia atau komponen.
- **Local Storage:** Untuk menyimpan state sementara (misal status Clock-In/Clock-Out) agar tidak hilang saat halaman di-refresh.
- **REST API Integration:** Untuk menghubungkannya ke Backend HRIS di masa mendatang, Anda dapat menggunakan library seperti [Axios](https://axios-http.com/) dengan memperbarui base URL API pada file konfigurasi environment `.env`.

---

## 📝 Lisensi

Proyek ini dibuat untuk kebutuhan internal sistem HRIS ABSENTA. Hak Cipta dilindungi.
