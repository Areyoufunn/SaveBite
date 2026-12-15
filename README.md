# 🍱 SaveBite — Marketplace Surplus Pangan Layak Konsumsi

[![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?style=flat-square&logo=laravel)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=flat-square&logo=php)](https://www.php.net)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat-square&logo=bootstrap&logoColor=white)](https://getbootstrap.com)

**SaveBite** adalah platform web marketplace berbasis *food rescue* yang menghubungkan bisnis kuliner (restoran, hotel, katering, bakery, minimarket, dan kafe) dengan konsumen untuk menyelamatkan **surplus pangan layak konsumsi** dengan harga diskon sebelum melewati batas waktu konsumsi.

> ⚠️ **Prinsip Utama:** SaveBite **bukan** platform untuk menjual sisa makanan dari piring konsumen. Seluruh produk yang dijual adalah **surplus pangan layak konsumsi** (makanan berlebih yang belum tersentuh, disimpan pada suhu aman, dan wajib lolos *checklist* kualitas harian sebelum ditayangkan).

> 📄 **Dokumen Blueprint Teknis:** Untuk rincian lengkap mengenai spesifikasi sistem, aturan bisnis, *state machine*, dan desain database, silakan baca [`PERANCANGAN-SAVEBITE-FINAL.md`](./PERANCANGAN-SAVEBITE-FINAL.md).

---

## 🎯 Latar Belakang & Tujuan

Banyak pelaku usaha kuliner memiliki stok makanan berlebih yang masih sangat layak konsumsi menjelang jam tutup atau setelah acara selesai. Di sisi lain, masyarakat membutuhkan akses makanan berkualitas dengan harga terjangkau. SaveBite hadir sebagai jembatan transaksi dengan target capaian awal:
- **Mengurangi *food waste*** dari sektor komersial dan acara.
- **Memberi pendapatan tambahan** bagi mitra usaha dari stok yang berpotensi terbuang.
- **Menjaga keamanan pangan** melalui verifikasi mitra, informasi *allergen*, status halal/non-halal, dan batas waktu konsumsi (*best before*).
- **Membantu mitra berkembang** melalui analisis ulasan pembeli dan rekomendasi perbaikan otomatis.

---

## 🔄 Bagaimana SaveBite Bekerja?

Alur utama sistem di versi MVP dirancang **Pickup-Only** (diambil langsung oleh pembeli di lokasi mitra):

1. **Verifikasi Mitra:** Seller mendaftar, mengunggah dokumen usaha (NIB/izin, foto tempat), dan diverifikasi oleh Admin.
2. **Publikasi Surplus:** Seller membuat *listing* makanan, mengatur kuota porsi, harga diskon, rentang waktu pengambilan (*pickup window*), serta mengisi *checklist* keamanan pangan.
3. **Pencarian & Checkout:** Buyer mencari makanan terdekat, memeriksa detail (*allergen*, halal, rating), menyetujui *disclaimer* konsumsi, lalu melakukan pembayaran.
4. **Kode/QR Pickup:** Setelah pembayaran berhasil, sistem menerbitkan kode QR dan kode 6 digit unik sekali pakai untuk Buyer.
5. **Pengambilan & Verifikasi:** Buyer datang sesuai *pickup window*, Seller memindai QR / memasukkan kode untuk menyelesaikan pesanan (`completed`).
6. **Ulasan & Rekomendasi Otomatis:** Buyer memberikan *verified review* berbasis aspek. Sistem menganalisis sentimen ulasan (berbasis *lexicon* Bahasa Indonesia) dan menampilkan kartu rekomendasi tindakan di dashboard Seller.
7. **Pencatatan Dampak:** Sistem menghitung berat makanan yang terselamatkan ($\text{kg}$) dan estimasi pengurangan emisi karbon ($\text{CO}_2$).

---

## ✨ Fitur Utama (MVP)

### 🛒 1. Buyer (Pembeli)
- **Eksplorasi & Filter Cerdas:** Pencarian berdasarkan lokasi/radius, kategori makanan, rentang harga, *pickup time*, status halal/non-halal, bebas *allergen*, dan rating.
- **Transparansi Keamanan Pangan:** Informasi jelas mengenai *best before*, cara penyimpanan, komposisi *allergen*, dan lokasi pickup via peta interaktif.
- **Q&A Publik:** Fitur tanya jawab terstruktur di halaman produk (seputar kehalalan, porsi, atau alergen) yang dapat dilihat semua calon pembeli.
- **Checkout Aman Anti-*Overselling*:** Stok langsung di-*reserve* saat proses pembayaran dimulai dan otomatis dilepas jika pembayaran kedaluwarsa.
- **Pickup Terverifikasi & Pengingat:** Mendapatkan kode QR/kode unik serta notifikasi pengingat waktu pengambilan via email dan *in-app*.
- **Ulasan Terverifikasi & Poin Dampak:** Hanya pembeli dengan pesanan berstatus `completed` yang dapat memberi ulasan. Buyer juga dapat memantau total makanan ($\text{kg}$) dan $\text{CO}_2$ yang berhasil diselamatkan.

### 🏪 2. Seller (Mitra Usaha)
- **Onboarding & Verifikasi Usaha:** Pendaftaran terstruktur meliputi profil bisnis, dokumen legalitas, dan rekening pencairan.
- **Manajemen Listing & *Quality Checklist*:** CRUD produk surplus dengan *checklist* wajib sebelum produk berstatus `active`.
- **Verifikasi Pickup Cepat:** Halaman khusus untuk memindai QR pembeli atau input manual kode 6 digit.
- **Dashboard Analitik Review & Rekomendasi:**
  - Grafik tren rating (7/30 hari) dan persentase sentimen (positif, netral, negatif).
  - Skor penilaian per aspek: **Kualitas/Kesegaran, Kesesuaian Deskripsi, Kemasan, Proses Pickup, dan Harga**.
  - **Kartu Rekomendasi Otomatis:** Saran konkret berdasarkan keluhan berulang atau performa listing (misal: *"Keluhan kemasan meningkat $\rightarrow$ perbaiki kemasan"*).
- **Laporan Penjualan & Dampak:** Rekap pendapatan bersih (setelah komisi platform) dan kontribusi *food rescue*.

### 🛡️ 3. Admin (Operator Platform)
- **Verifikasi Mitra & Moderasi Konten:** Menyetujui/menolak pendaftaran Seller, serta memoderasi *listing*, ulasan, dan Q&A publik.
- **Manajemen Dispute & Refund:** Menangani sengketa pesanan lengkap dengan bukti foto dari pembeli, tanggapan penjual, dan eksekusi *refund* manual.
- **Audit Log & Laporan Global:** Pencatatan seluruh aktivitas sensitif admin, rekonsiliasi transaksi, serta pemantauan mitra dengan performa/sentimen rendah.

---

## 📂 Struktur Repositori

```text
tubes/
├── savebite/                      # Aplikasi utama (Laravel 11)
│   ├── app/                       # Models, Controllers, Services, Policies
│   ├── database/                  # Migrations, Seeders, Factories
│   ├── resources/                 # Blade Views, Bootstrap assets, JS
│   ├── routes/                    # Web & Auth routes
│   └── tests/                     # Feature & Unit tests
├── PERANCANGAN-SAVEBITE-FINAL.md  # Blueprint perancangan lengkap (v3.0)
└── README.md                      # Dokumentasi utama proyek
```

---

## 🛠️ Tech Stack

| Komponen | Teknologi |
|---|---|
| **Backend Framework** | Laravel 11 (PHP 8.2+) |
| **Database** | MySQL 8.0 |
| **Frontend & UI** | Bootstrap 5.3, Blade Components, Chart.js |
| **Autentikasi & Role** | Laravel Breeze, Spatie Laravel Permission |
| **Payment Gateway** | Midtrans / Xendit (Transfer, E-Wallet, QRIS) |
| **Peta & Geolokasi** | Leaflet.js + OpenStreetMap |
| **QR Code Generator** | `simple-qrcode` |
| **Notifikasi & Queue** | Email & In-App Notification (Database/Redis Queue) |
| **Testing** | PHPUnit / Pest |

---

## 🚀 Panduan Instalasi & Menjalankan Proyek (Lokal)

Pastikan di perangkat Anda sudah terinstall **PHP $\ge 8.2$**, **Composer**, **MySQL 8**, dan **Node.js & NPM**.

### Langkah 1: Clone Repositori
```bash
git clone https://github.com/USERNAME_KAMU/NAMA_REPO_KAMU.git
cd NAMA_REPO_KAMU/savebite
```

### Langkah 2: Install Dependensi Backend & Frontend
```bash
composer install
npm install
npm run build
```

### Langkah 3: Konfigurasi File Environment (`.env`)
Salin file `.env.example` menjadi `.env`, lalu buat *application key*:
```bash
cp .env.example .env
php artisan key:generate
```
Buka file `.env` dan sesuaikan pengaturan database Anda:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=savebite_db
DB_USERNAME=root
DB_PASSWORD=
```
*(Jangan lupa buat database kosong bernama `savebite_db` di MySQL/phpMyAdmin Anda).*

### Langkah 4: Migrasi Database & Data Demo (Seeder)
Jalankan migrasi tabel beserta data awal (role, kategori, dan akun demo):
```bash
php artisan migrate --seed
php artisan storage:link
```

### Langkah 5: Jalankan Server Pengembangan
```bash
php artisan serve
```
Buka browser dan akses: **`http://127.0.0.1:8000`**

---

## 👨‍💻 Tim Pengembang & Pembagian Tugas

Proyek ini dikembangkan oleh tim beranggotakan 4 orang, di mana seluruh anggota berfokus pada penulisan kode (*full coding*), *cross code-review*, dan pengujian modul masing-masing:

| Anggota | Fokus Bidang | Tanggung Jawab Modul |
|---|---|---|
| **Dev 1** | **Backend Core & Database** | Autentikasi, Role & Permission, Profil Seller, Kategori, CRUD Listing, Order State Machine, Reserve Stok Anti-*Overselling*, Q&A Publik, Audit Log |
| **Dev 2** | **Frontend & UI/UX (Bootstrap)** | Seluruh tampilan Blade, Komponen Bootstrap responsif, Form validasi, Integrasi grafik Chart.js, Dashboard Buyer/Seller/Admin |
| **Dev 3** | **Transaksi & Integrasi** | Integrasi Payment Gateway, Generator & Verifikasi QR Pickup, Peta Leaflet, Notifikasi Email/In-App, Impact Calculator ($\text{kg}$ & $\text{CO}_2$), Alur Dispute & Refund |
| **Dev 4** | **Analitik & Rekomendasi** | *Text Preprocessing*, Analisis Sentimen & Aspek berbasis *Lexicon* Bahasa Indonesia, Ekstraksi Keyword, Engine Rekomendasi Seller, Laporan Agregat Admin |

---

## 🌿 Alur Kerja Git (Workflow Tim)

Agar kolaborasi tetap rapi dan minim konflik saat penggabungan kode:

1. **Tarik pembaruan terbaru dari `main` sebelum mulai bekerja:**
   ```bash
   git checkout main
   git pull origin main
   ```
2. **Buat *branch* baru sesuai fitur yang dikerjakan:**
   ```bash
   git checkout -b feat/nama-fitur-kamu
   ```
   *(Contoh: `feat/listing-crud`, `feat/qr-pickup`, `feat/sentiment-engine`)*
3. **Commit perubahan secara berkala dengan pesan yang jelas:**
   ```bash
   git add .
   git commit -m "feat: menambahkan validasi checklist kualitas pada form listing"
   ```
4. **Push *branch* ke GitHub dan buat *Pull Request* (PR):**
   ```bash
   git push -u origin feat/nama-fitur-kamu
   ```
5. **Code Review & Merge:** Minta minimal 1 anggota tim lain untuk meninjau PR sebelum di-*merge* ke `main`.

---

## 🗺️ Roadmap Pengembangan

- [x] **Fase 1 (MVP):** Katalog & filter surplus, checkout dengan *reserve* stok, payment gateway, QR pickup, Q&A publik, *verified review*, analisis ulasan *rule-based*, dan moderasi admin.
- [ ] **Fase 2 (Stabilisasi & Engagement):** Chat terbatas pada pesanan aktif, notifikasi WhatsApp, voucher promo, *surprise bag*, *waitlist* produk habis, multi-staff seller, dan laporan ESG (PDF).
- [ ] **Fase 3 (Ekspansi):** *Full chat* buyer-seller, *group order*, langganan (*subscription box*), program donasi ke *food bank*, dan sistem loyalitas/poin.