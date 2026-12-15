# SaveBite — Perancangan Lengkap Website
## Marketplace Surplus Pangan Layak Konsumsi

**Versi:** 3.0 (Perancangan Final dengan Chat & Fitur Tambahan)  
**Status:** Design Blueprint Final  
**Stack:** Laravel 11, PHP 8.2+, MySQL 8, Bootstrap 5.3, Blade, Chart.js, Leaflet

---

## 1. Visi, Misi, dan Tujuan

### 1.1 Visi
Menjadi platform terpercaya di Indonesia untuk menyelamatkan surplus pangan layak konsumsi dari bisnis kuliner dan menyalurkannya ke konsumen dengan harga terjangkau.

### 1.2 Misi
- Mengurangi *food waste* dari sektor restoran, hotel, katering, bakery, minimarket, dan acara.
- Memberi seller mitra saluran penjualan tambahan untuk stok berlebih.
- Memberi buyer akses makanan berkualitas dengan harga diskon.
- Menyediakan data dan rekomendasi bagi seller untuk memperbaiki kualitas layanan.
- Menjaga standar keamanan pangan dan transparansi.

### 1.3 Tujuan Terukur (6 Bulan Pertama)
- 100 seller terverifikasi aktif.
- 5.000 order selesai.
- 10 ton makanan terselamatkan.
- Rating rata-rata platform $\ge 4,3$.
- *Dispute rate* $< 3\%$.
- *Repeat buyer rate* $\ge 30\%$.

---

## 2. Aktor dan Persona

### 2.1 Aktor

| Aktor | Deskripsi |
|---|---|
| **Guest** | Pengunjung belum login; bisa melihat katalog dan detail listing |
| **Buyer** | Pengguna terdaftar yang memesan dan mengambil makanan |
| **Seller** | Pemilik/operator bisnis kuliner yang menjual surplus |
| **Seller Staff** | Karyawan seller dengan akses terbatas (Fase 2) |
| **Admin** | Operator platform: verifikasi, moderasi, dispute, laporan |
| **Super Admin** | Admin dengan akses penuh termasuk manajemen admin lain |
| **Customer Service** | Role khusus handling dispute dan chat (Fase 2) |

### 2.2 Persona Buyer
- **Mahasiswa Rani (21):** Budget ketat, cari makan malam diskon dekat kos, pickup cepat, *mobile-first*.
- **Pekerja Budi (29):** Sibuk, cari *lunch* dekat kantor, butuh info *allergen* dan halal jelas.
- **Ibu Sari (38):** Beli untuk keluarga, butuh porsi besar, cek rating seller dan review.

### 2.3 Persona Seller
- **Restoran Padang Pak Joko:** Surplus nasi dan lauk menjelang tutup.
- **Hotel Bintang 4:** Sisa *buffet breakfast* yang belum tersentuh, butuh pickup terkontrol.
- **Bakery Roti Manis:** Roti hari ini yang tidak terjual.
- **Katering Acara:** Kelebihan porsi setelah acara.

### 2.4 Persona Admin
- **Admin Operasional:** Verifikasi seller, moderasi listing/review, *handling* dispute.
- **Admin Analitik:** Pantau metrik platform, dampak, tren review.

---

## 3. Fitur Lengkap

### 3.1 Fitur Buyer

| Kode | Fitur | Prioritas |
|---|---|---|
| B-01 | Registrasi & login (email + Google OAuth) | MVP |
| B-02 | Verifikasi email | MVP |
| B-03 | Homepage dengan listing unggulan & terdekat | MVP |
| B-04 | Pencarian & filter (lokasi, radius, kategori, harga, pickup time, halal, allergen, rating) | MVP |
| B-05 | Sort (terdekat, rating, diskon, segera expired) | MVP |
| B-06 | Detail listing (foto, deskripsi, seller, rating, maps, pickup window, best before, allergen, halal) | MVP |
| B-07 | Favorit / wishlist | MVP |
| B-08 | Keranjang dan checkout | MVP |
| B-09 | Pembayaran (Midtrans/Xendit: transfer, e-wallet, QRIS) | MVP |
| B-10 | Kode/QR pickup | MVP |
| B-11 | Riwayat order & status | MVP |
| B-12 | Notifikasi email + in-app | MVP |
| B-13 | Review terverifikasi (rating + aspek + teks + foto) | MVP |
| B-14 | Edit/hapus review sendiri (dalam 24 jam) | MVP |
| B-15 | Buka dispute dengan bukti | MVP |
| B-16 | Profil & alamat pickup tersimpan | MVP |
| B-17 | Q&A publik di halaman listing | MVP |
| B-18 | Pengingat pickup (email + in-app) | MVP |
| B-19 | Poin dampak pribadi (kg terselamatkan, $\text{CO}_2$) | MVP |
| B-20 | Add to calendar pickup | MVP |
| B-21 | Follow seller | Fase 2 |
| B-22 | Notifikasi listing baru di sekitar | Fase 2 |
| B-23 | Chat terbatas di order aktif | Fase 2 |
| B-24 | Notifikasi WhatsApp | Fase 2 |
| B-25 | Voucher & kode promo | Fase 2 |
| B-26 | Surprise bag / mystery box | Fase 2 |
| B-27 | Bundling / paket hemat | Fase 2 |
| B-28 | Pre-order | Fase 2 |
| B-29 | Waitlist listing sold out | Fase 2 |
| B-30 | Dynamic pricing / auto-discount | Fase 2 |
| B-31 | Group order / split bill | Fase 3 |
| B-32 | Subscription box | Fase 3 |
| B-33 | Full chat buyer-seller | Fase 3 |
| B-34 | Leaderboard buyer hijau | Fase 3 |
| B-35 | Sertifikat digital dampak | Fase 3 |
| B-36 | Gamifikasi (badge, streak, misi) | Fase 3 |
| B-37 | Program donasi ke panti/food bank | Fase 3 |
| B-38 | Referral | Fase 3 |
| B-39 | Loyalty / poin | Fase 3 |

### 3.2 Fitur Seller

| Kode | Fitur | Prioritas |
|---|---|---|
| S-01 | Registrasi seller + verifikasi dokumen | MVP |
| S-02 | Onboarding wizard (profil -> dokumen -> rekening) | MVP |
| S-03 | Dashboard penjualan (hari ini, 7 hari, 30 hari) | MVP |
| S-04 | CRUD listing surplus | MVP |
| S-05 | Upload multiple foto listing | MVP |
| S-06 | Atur stok, harga normal, harga diskon, pickup window | MVP |
| S-07 | Checklist kualitas wajib sebelum listing aktif | MVP |
| S-08 | Status listing (`draft`/`active`/`sold_out`/`expired`/`hidden`) | MVP |
| S-09 | Verifikasi pickup via QR / kode manual | MVP |
| S-10 | Daftar order masuk dan status | MVP |
| S-11 | Lihat review dan balas review | MVP |
| S-12 | Dashboard analisis review (rating, tren, sentimen, aspek, keyword) | MVP |
| S-13 | Kartu rekomendasi actionable | MVP |
| S-14 | Laporan penjualan & dampak (kg terselamatkan, $\text{CO}_2$) | MVP |
| S-15 | Notifikasi email + in-app | MVP |
| S-16 | Q&A publik di listing (jawab pertanyaan buyer) | MVP |
| S-17 | Pengaturan rekening pencairan | MVP |
| S-18 | Template listing | Fase 2 |
| S-19 | Bulk upload / import CSV | Fase 2 |
| S-20 | Multi-staff seller | Fase 2 |
| S-21 | Kalender pickup dan jam operasional | Fase 2 |
| S-22 | Badge pencapaian seller | Fase 2 |
| S-23 | Analytics lanjutan (listing tercepat terjual, jam tersibuk, forecast surplus) | Fase 2 |
| S-24 | Chat terbatas di order aktif | Fase 2 |
| S-25 | Notifikasi WhatsApp | Fase 2 |
| S-26 | Laporan ESG untuk seller korporat (ekspor PDF) | Fase 2 |
| S-27 | Promosi listing (featured) | Fase 3 |
| S-28 | Integrasi POS | Fase 3 |
| S-29 | Full chat buyer-seller | Fase 3 |
| S-30 | Verifikasi seller bertingkat (level 1–3) | Fase 2 |

### 3.3 Fitur Admin

| Kode | Fitur | Prioritas |
|---|---|---|
| A-01 | Login admin dengan 2FA | MVP |
| A-02 | Verifikasi seller (approve/reject/suspend) | MVP |
| A-03 | Manajemen user & seller | MVP |
| A-04 | Moderasi listing (approve/hide/delete) | MVP |
| A-05 | Moderasi review (publish/reject) | MVP |
| A-06 | Manajemen order & status override (dengan alasan) | MVP |
| A-07 | Manajemen dispute (putuskan refund) | MVP |
| A-08 | Refund manual & catat payout seller | MVP |
| A-09 | Laporan transaksi harian/bulanan | MVP |
| A-10 | Laporan dampak (kg terselamatkan, $\text{CO}_2$) | MVP |
| A-11 | Dashboard agregat review seluruh platform | MVP |
| A-12 | Daftar seller dengan rating/sentimen rendah | MVP |
| A-13 | Audit log semua aksi admin | MVP |
| A-14 | Kelola kategori & konten | MVP |
| A-15 | Konfigurasi komisi & aturan platform | MVP |
| A-16 | Manajemen admin lain (super admin) | MVP |
| A-17 | Ekspor laporan CSV/Excel | MVP |
| A-18 | Rekonsiliasi payment gateway | MVP |
| A-19 | Moderasi Q&A publik | MVP |
| A-20 | Broadcast notifikasi ke seller/buyer | Fase 2 |
| A-21 | Moderasi chat (report abuse) | Fase 2 |
| A-22 | Manajemen voucher/promo | Fase 2 |
| A-23 | Manajemen program donasi | Fase 3 |
| A-24 | Manajemen loyalty & referral | Fase 3 |
| A-25 | Customer service dashboard | Fase 2 |

---

## 4. Fitur Chat — Keputusan Perancangan

### 4.1 Prinsip
Chat buyer-seller **TIDAK** dimasukkan sebagai *full chat* bebas di MVP. Alasannya: butuh *real-time* (WebSocket/polling), moderasi, anti-spam, dan tanggung jawab hukum jika terjadi kesepakatan di luar order.

### 4.2 Tiga Tingkat Chat

**Tingkat 1 — Q&A Publik di halaman listing (MVP)**
- Buyer tanya di halaman listing, seller jawab.
- Semua orang bisa lihat jawabannya.
- Mengurangi pertanyaan berulang.
- Admin bisa moderasi.
- Field: `listing_questions`, `listing_answers`.
- Status: `published`, `hidden`, `rejected`.

**Tingkat 2 — Chat terbatas di order aktif (Fase 2)**
- Chat hanya terbuka setelah pembayaran sukses sampai pickup selesai.
- Isi hanya koordinasi pickup (contoh: *"saya telat 10 menit"*, *"saya tunggu di lobi"*).
- Terikat pada `order_id`.
- Tersimpan, bisa dimoderasi.
- Field: `order_messages`.

**Tingkat 3 — Full chat buyer-seller (Fase 3)**
- Chat bebas kapan saja.
- Wajib ada: *report abuse*, moderasi admin, disclaimer bahwa kesepakatan di chat di luar tanggung jawab platform kecuali tercatat di order.
- Field: `conversations`, `messages`.

### 4.3 Alternatif Chat yang Aman di MVP
- Tombol cepat *"Tanya soal halal"*, *"Tanya soal allergen"*, *"Tanya porsi"* yang mengirim pertanyaan terstruktur.
- Seller jawab dengan pilihan, bukan ketik bebas.
- Jawaban otomatis tersimpan sebagai Q&A publik.

---

## 5. Alur Utama Sistem

### 5.1 Buyer — Order & Pickup
```text
[Guest] Lihat katalog
-> [Buyer] Login/Register -> Verifikasi email
-> Cari & filter listing -> Pilih listing -> Detail listing
-> Tambah ke keranjang / langsung checkout
-> Pilih pickup slot -> Konfirmasi order -> Setuju disclaimer
-> Pilih metode bayar -> Redirect payment gateway
-> [Bayar] -> Webhook sukses -> Order status: paid
-> Terima notifikasi + kode/QR pickup
-> Datang ke lokasi pada pickup window
-> Seller scan QR / input kode -> Verifikasi
-> Order status: completed
-> Buyer terima notifikasi selesai
-> Buyer beri review (dalam 7 hari)
-> Sistem analisis review -> dashboard seller
```

### 5.2 Seller — Listing & Pickup
```text
[Seller] Registrasi -> Isi profil usaha -> Upload dokumen
-> [Admin] Verifikasi -> Status: verified
-> Seller buat listing -> Isi checklist kualitas -> Publish
-> Listing aktif -> Terlihat buyer
-> [Order masuk] -> Notifikasi seller
-> [Buyer bayar] -> Order: paid -> Seller siapkan
-> Buyer datang -> Seller scan QR / input kode
-> Konfirmasi pickup -> Order: completed
-> Seller lihat review masuk -> Balas review
-> Seller lihat dashboard analitik & rekomendasi
```

### 5.3 Dispute Flow
```text
Buyer buka dispute (<= 24 jam setelah pickup)
-> Upload bukti (foto, deskripsi)
-> Status dispute: open -> Notifikasi seller
-> Seller balas (<= 48 jam) -> Status: seller_responded
-> Admin review -> Putuskan:
   - Refund penuh
   - Refund sebagian
   - Tolak
   - Eskalasi
-> Status: resolved_*
-> Refund diproses manual
-> Audit log tercatat
```

### 5.4 Seller Verification Flow
```text
Seller register
-> Isi data usaha (nama, jenis, alamat, PIC)
-> Upload dokumen (NIB/izin, foto tempat, KTP PIC)
-> Submit -> Status: pending
-> Admin review dokumen
-> Approve -> Status: verified (bisa buat listing)
   atau
-> Reject -> Status: rejected (dengan alasan, bisa ajukan ulang)
```

---

## 6. Sitemap dan Inventaris Halaman

### 6.1 Halaman Publik

| URL | Halaman |
|---|---|
| `/` | Homepage |
| `/listings` | Katalog dengan filter & sort |
| `/listings/{slug}` | Detail listing + Q&A publik |
| `/sellers/{slug}` | Profil seller publik |
| `/about` | Tentang platform |
| `/how-it-works` | Cara kerja |
| `/terms` | Syarat & ketentuan |
| `/privacy` | Kebijakan privasi |
| `/food-safety` | Kebijakan keamanan pangan |
| `/contact` | Kontak |

### 6.2 Halaman Buyer

| URL | Halaman |
|---|---|
| `/register`, `/login` | Auth |
| `/email/verify` | Verifikasi email |
| `/dashboard` | Dashboard buyer + poin dampak |
| `/favorites` | Favorit |
| `/cart` | Keranjang |
| `/checkout` | Checkout |
| `/orders` | Riwayat order |
| `/orders/{id}` | Detail order + kode pickup + chat order |
| `/orders/{id}/review` | Form review |
| `/orders/{id}/dispute` | Form dispute |
| `/notifications` | Notifikasi in-app |
| `/profile` | Profil & alamat |
| `/profile/security` | Keamanan akun |
| `/impact` | Halaman dampak pribadi |

### 6.3 Halaman Seller

| URL | Halaman |
|---|---|
| `/seller/onboarding` | Wizard pendaftaran |
| `/seller/dashboard` | Dashboard penjualan |
| `/seller/listings` | Daftar listing |
| `/seller/listings/create` | Form buat listing |
| `/seller/listings/{id}/edit` | Form edit listing |
| `/seller/orders` | Order masuk |
| `/seller/orders/{id}` | Detail order + chat order |
| `/seller/pickup/verify` | Halaman verifikasi QR/kode |
| `/seller/reviews` | Daftar review |
| `/seller/analytics` | Dashboard analisis review |
| `/seller/analytics/recommendations` | Kartu rekomendasi |
| `/seller/impact` | Laporan dampak |
| `/seller/qa` | Q&A publik |
| `/seller/settings/payout` | Rekening pencairan |

### 6.4 Halaman Admin

| URL | Halaman |
|---|---|
| `/admin/dashboard` | Dashboard admin |
| `/admin/sellers` | Daftar seller & verifikasi |
| `/admin/sellers/{id}` | Detail seller |
| `/admin/users` | Manajemen user |
| `/admin/listings` | Moderasi listing |
| `/admin/reviews` | Moderasi review |
| `/admin/qa` | Moderasi Q&A publik |
| `/admin/orders` | Manajemen order |
| `/admin/disputes` | Manajemen dispute |
| `/admin/disputes/{id}` | Detail dispute |
| `/admin/refunds` | Refund & payout |
| `/admin/reports/transactions` | Laporan transaksi |
| `/admin/reports/impact` | Laporan dampak |
| `/admin/reports/reviews` | Dashboard agregat review |
| `/admin/audit-logs` | Audit log |
| `/admin/categories` | Kelola kategori |
| `/admin/content` | Kelola konten |
| `/admin/settings` | Konfigurasi platform |
| `/admin/admins` | Manajemen admin |
| `/admin/reconciliation` | Rekonsiliasi payment |

---

## 7. Aturan Bisnis Wajib

### 7.1 Stok, Listing, dan Order
- Stok di-reserve saat pembayaran dimulai.
- Stok dilepas jika pembayaran expired (default 15 menit).
- Listing otomatis expired setelah pickup window lewat.
- Payment webhook idempotent untuk mencegah order dobel.
- Anti-overselling: *row lock* (`SELECT ... FOR UPDATE`) saat reserve stok.
- Seller hanya bisa batalkan order sebelum pickup window, dengan alasan wajib.
- Buyer bisa batalkan selama status masih `pending_payment`.
- No-show buyer: order tetap `completed` setelah toleransi 30 menit, tidak bisa refund, tercatat di riwayat.
- State machine order:

```text
pending_payment -> paid -> ready_for_pickup -> completed
cancelled
expired
refunded
disputed
```

### 7.2 Verifikasi Seller dan Keamanan Pangan
- Checklist kualitas wajib sebelum listing aktif: bukan sisa piring, belum expired, dikemas aman, disimpan di suhu sesuai, tidak ada tanda basi, allergen dicantumkan, halal/non-halal dicantumkan.
- Dokumen verifikasi: NIB/izin usaha, foto tempat, kontak PIC.
- Status halal/non-halal dan allergen wajib.
- *Best before* / *consume before* dan pickup window wajib.
- Buyer wajib setuju disclaimer sebelum checkout.
- Platform tidak klaim "100% aman"; gunakan "layak konsumsi sesuai checklist dan batas waktu".
- Sanksi seller melanggar: peringatan -> suspend -> ban.
- Audit log mencatat semua perubahan status seller.

### 7.3 Payment, Refund, Payout, dan Dispute
- Refund penuh atau sebagian.
- MVP: refund manual oleh admin.
- Settlement ke seller manual di MVP, otomatis di fase berikutnya.
- Komisi platform default 10% dari harga diskon.
- Dispute flow: buyer buka ($\le 24$ jam), seller balas ($\le 48$ jam), admin putuskan ($\le 3$ hari kerja).
- Audit trail untuk refund dan dispute.
- Rekonsiliasi payment gateway harian.

### 7.4 Pickup Lifecycle
- Kode/QR pickup sekali pakai, punya expiry.
- Seller konfirmasi pickup.
- Buyer terlambat: toleransi 30 menit.
- Buyer no-show: order `completed` setelah toleransi.
- Seller tutup lebih awal: refund penuh.
- Pickup window lewat tengah malam: berdasarkan tanggal pickup tercatat.
- QR gagal: verifikasi manual dengan kode 6 digit.

### 7.5 Notifikasi dan Event Sistem
- Channel: email, in-app, WhatsApp (Fase 2), push notification (Fase 2).
- Trigger: order dibuat, pembayaran sukses, siap pickup, pickup selesai, refund, dispute, review baru, review dibalas, seller diverifikasi, listing expired, pengingat pickup, Q&A baru.
- Template notifikasi.
- Queue untuk email.
- Riwayat notifikasi di dashboard.

### 7.6 Analisis Review dan Rekomendasi
- Aspek: kualitas/kesegaran, kesesuaian deskripsi, kemasan, pickup, harga.
- Skor sentimen dengan threshold positif/netral/negatif.
- Lexicon Bahasa Indonesia untuk MVP (bukan AI API).
- Rekomendasi punya prioritas dan status: `new`, `read`, `done`, `dismissed`.
- Seller hanya lihat data miliknya.
- Review wajib *verified purchase*, satu order satu review.
- Moderasi review dan anti-fake review (email verification, rate limit, order ID, status order).

### 7.7 Admin dan Audit Trail
- Role permission matrix: buyer, seller, admin, super admin.
- Moderasi listing, review, Q&A.
- Manajemen user dan seller.
- Laporan transaksi dan dampak.
- Audit log untuk refund, ban seller, hapus review, semua aksi admin.
- Kategori dan konten.

### 7.8 Search, Discovery, dan Maps
- Filter lokasi/radius, pickup time, kategori, harga, halal, allergen, rating.
- Sort: terdekat, rating, diskon, segera expired.
- Ketersediaan *real-time*.
- Maps hanya untuk lokasi pickup (bukan delivery).

### 7.9 Security, Privacy, dan Non-Functional
- CSRF, XSS, SQL injection protection.
- Rate limiting login dan review.
- Password hashing, email verification.
- 2FA untuk admin.
- Masking data pribadi buyer.
- Backup database manual.
- `.env.example`, runbook deployment manual.
- Logging error.
- Responsive dan accessibility dasar.
- ToS, privacy policy, food safety disclaimer.

### 7.10 Testing dan Data Demo
- Test dasar per modul.
- Seeder demo: seller, listing, order, review.
- UAT scenario: buyer order, seller pickup, review, admin dispute, Q&A publik, chat order.
- Checklist rilis manual.

---

## 8. Modul Analisis Review dan Rekomendasi Seller

### 8.1 Input
- Review terverifikasi dari buyer.
- Rating keseluruhan ($1-5$).
- Rating aspek: kualitas, kesesuaian, kemasan, pickup, harga ($1-5$).
- Teks review.
- Foto opsional.
- Data order dan listing terkait.

### 8.2 Proses
- *Cleaning* teks (*lowercase*, hapus tanda baca, *stopword removal*).
- *Sentiment analysis*: positif, netral, negatif.
- *Aspect-based sentiment*.
- Ekstraksi keyword frekuen (top 10 per periode).
- Agregasi per seller, per listing, per periode (7 hari, 30 hari).
- Tren rating dan sentimen.
- Deteksi seller dengan rating rendah atau keluhan berulang.
- Generate rekomendasi.

**MVP:** Rule-based/lexicon Bahasa Indonesia. **AI API:** Fase berikutnya.

### 8.3 Output untuk Seller
- Rating rata-rata & distribusi rating ($1-5$).
- Tren rating 7/30 hari.
- Persentase sentimen positif/netral/negatif.
- Skor rata-rata per aspek.
- Top 5 keyword positif & negatif.
- Review terbaru & yang perlu dibalas.
- Kartu rekomendasi actionable.

**Contoh rekomendasi:**
- *"Keluhan kemasan meningkat 3 minggu terakhir -> perbaiki kemasan."*
- *"Aspek pickup negatif -> perjelas jam pickup atau tambah slot."*
- *"Kualitas positif tinggi -> tampilkan sebagai highlight listing."*
- *"Review belum dibalas > 24 jam -> balas review dalam 24 jam."*
- *"Listing X sering sold out -> tambah stok atau buka slot baru."*
- *"Rating < 3 selama 7 hari -> tinjau ulang kualitas & checklist."*

### 8.4 Output untuk Admin
- Agregasi review seluruh platform.
- Daftar seller dengan rating/sentimen rendah.
- Review yang perlu moderasi.
- Keyword keluhan global.
- Rekomendasi intervensi: coaching seller, perbaikan checklist kualitas, atau moderasi listing.

### 8.5 Aturan Review
- *Verified purchase*.
- Satu order = satu review.
- Review bisa dimoderasi: `pending`, `published`, `rejected`.
- Seller bisa membalas review (satu balasan per review).
- Anti-fake review: email verification, rate limiting, order ID, status order.
- Seller hanya melihat review dan analisis miliknya.
- Data pribadi buyer tidak ditampilkan (masking: `"Budi S."`).
- Rekomendasi bersifat saran, bukan klaim otomatis.

---

## 9. Data Model Utama

### 9.1 Tabel Inti
`users`, `roles`, `permissions`, `seller_profiles`, `categories`, `listings`, `listing_images`, `orders`, `order_items`, `payments`, `pickup_codes`, `reviews`, `review_photos`, `review_replies`, `disputes`, `notifications`, `impact_logs`, `favorites`, `audit_logs`.

### 9.2 Tabel Analitik
- `review_aspects`: `review_id`, `aspect`, `score`, `sentiment`
- `review_analyses`: `review_id`, `sentiment`, `keywords`, `processed_at`
- `seller_insights_daily`: `seller_id`, `date`, `avg_rating`, `positive_rate`, `negative_rate`, `top_aspect`, `top_keyword`
- `seller_recommendations`: `seller_id`, `type`, `message`, `priority`, `status`, `generated_at`

### 9.3 Tabel Chat
- `listing_questions`: `id`, `listing_id`, `buyer_id`, `question`, `status`, `created_at`
- `listing_answers`: `id`, `question_id`, `seller_id`, `answer`, `created_at`
- `order_messages` (Fase 2): `id`, `order_id`, `sender_id`, `sender_role`, `message`, `read_at`, `created_at`
- `conversations` (Fase 3): `id`, `buyer_id`, `seller_id`, `last_message_at`
- `messages` (Fase 3): `id`, `conversation_id`, `sender_id`, `message`, `read_at`, `created_at`

### 9.4 Tabel Fitur Tambahan
- `vouchers` (Fase 2): `id`, `code`, `type`, `value`, `seller_id`, `listing_id`, `min_purchase`, `max_discount`, `valid_from`, `valid_to`, `quota`, `used_count`
- `surprise_bags` (Fase 2): `id`, `seller_id`, `name`, `description`, `original_value`, `price`, `quota`, `pickup_window_start`, `pickup_window_end`
- `waitlists` (Fase 2): `id`, `listing_id`, `buyer_id`, `notified_at`
- `follows` (Fase 2): `id`, `buyer_id`, `seller_id`
- `badges` (Fase 2): `id`, `user_id`, `badge_type`, `earned_at`
- `impact_logs`: `id`, `buyer_id`, `seller_id`, `order_id`, `weight_kg`, `co2_saved_kg`, `created_at`
- `donations` (Fase 3): `id`, `seller_id`, `food_bank_id`, `weight_kg`, `status`
- `subscriptions` (Fase 3): `id`, `buyer_id`, `seller_id`, `plan`, `status`, `next_delivery`
- `referrals` (Fase 3): `id`, `referrer_id`, `referee_id`, `reward_status`

### 9.5 Daftar Status
- **Order:** `pending_payment`, `paid`, `ready_for_pickup`, `completed`, `cancelled`, `expired`, `refunded`, `disputed`
- **Listing:** `draft`, `active`, `sold_out`, `expired`, `hidden`
- **Review:** `pending`, `published`, `rejected`
- **Seller:** `pending`, `verified`, `rejected`, `suspended`
- **Rekomendasi:** `new`, `read`, `done`, `dismissed`
- **Dispute:** `open`, `seller_responded`, `resolved_refund_full`, `resolved_refund_partial`, `rejected`, `escalated`
- **Q&A:** `published`, `hidden`, `rejected`
- **Voucher:** `active`, `expired`, `depleted`

---

## 10. Tech Stack

- **Backend:** Laravel 11, PHP 8.2+
- **Database:** MySQL 8
- **Frontend:** Bootstrap 5.3, Blade components
- **Auth & Role:** Laravel Breeze, Spatie Laravel Permission
- **Payment Gateway:** Midtrans / Xendit
- **Maps:** Leaflet + OpenStreetMap
- **QR Pickup:** `simple-qrcode`
- **Grafik:** Chart.js
- **Notifikasi:** Email + In-App (WhatsApp di Fase 2)
- **Queue:** Database / Redis
- **Storage:** Local / S3
- **Testing:** PHPUnit / Pest
- **Deployment:** Manual ke VPS / hosting

---

## 11. Jobdesk 4 Developer — Semua Ngoding

| Developer | Fokus Koding | Modul |
|---|---|---|
| **Dev 1** | Backend Core & Database | Auth, role/permission, seller profile, kategori, listing, order state machine, review terverifikasi, reserve stok, audit log, query analitik, Q&A publik |
| **Dev 2** | Frontend Bootstrap | Semua view Blade, komponen Bootstrap, form, Chart.js, dashboard buyer/seller/admin, halaman review, halaman Q&A, halaman chat order |
| **Dev 3** | Transaksi & Integrasi Marketplace | Payment gateway, QR pickup, maps, notifikasi email/in-app, impact calculator, dispute/refund, rekonsiliasi, chat order (Fase 2) |
| **Dev 4** | Analitik Review & Rekomendasi | Sentiment analysis, aspect extraction, keyword extraction, agregasi, engine rekomendasi, laporan agregat admin, test modul analitik |

### 11.1 Aturan Kerja Tim
- Semua developer menulis kode.
- Semua commit ke branch fitur masing-masing.
- Semua buka pull request.
- Semua melakukan *code review* silang.
- Testing dasar dilakukan masing-masing developer.
- Deployment akhir dilakukan bersama secara manual.
- Q&A publik dan chat order dimiliki bersama: Dev 1 (backend), Dev 2 (UI), Dev 3 (integrasi order), Dev 4 (moderasi/analitik jika relevan).

### 11.2 Pembagian Modul Chat
- **Dev 1:** Tabel `listing_questions`, `listing_answers`, `order_messages`, policy akses, validasi.
- **Dev 2:** UI Q&A di halaman listing, UI chat order di detail order, UI moderasi Q&A admin.
- **Dev 3:** Integrasi chat order dengan lifecycle order, notifikasi pesan baru.
- **Dev 4:** Analitik pertanyaan/keluhan yang sering muncul di Q&A (Fase 2).

---

## 12. Roadmap 8 Minggu

| Minggu | Fokus | Owner Utama |
|---|---|---|
| **1–2** | Setup Laravel, auth, role, database, UI dasar, seller profile | Dev 1, Dev 2 |
| **3–4** | Listing seller, katalog buyer, detail listing, order dasar, reserve stok, Q&A publik | Dev 1, Dev 2 |
| **5–6** | Payment, QR pickup, review terverifikasi, dashboard seller dasar, pengingat pickup | Dev 1, Dev 2, Dev 3 |
| **7** | Analisis review, rekomendasi seller, admin moderation, dispute, audit log | Dev 1, Dev 2, Dev 3, Dev 4 |
| **8** | Testing, UAT, deploy manual, dokumentasi, demo | Semua |

---

## 13. Prioritas Fitur

### 13.1 MVP (Wajib)
1. State machine order + reserve stok + anti-overselling.
2. Seller verification + checklist kualitas.
3. Payment + refund manual + dispute.
4. QR pickup sekali pakai.
5. Review verified purchase + moderasi + balas review.
6. Analisis review rule-based + engine rekomendasi.
7. Admin moderation + audit log.
8. Email + in-app notification.
9. Q&A publik di listing.
10. Pengingat pickup.
11. Poin dampak buyer.
12. Security dasar + ToS/disclaimer.
13. Seeder demo + UAT scenario.
14. Search, filter, maps dasar.

### 13.2 Fase 2 (Setelah MVP Stabil)
1. Chat terbatas di order aktif.
2. Notifikasi WhatsApp.
3. Voucher & kode promo.
4. Surprise bag / mystery box.
5. Bundling / paket hemat.
6. Pre-order.
7. Waitlist listing sold out.
8. Dynamic pricing / auto-discount.
9. Follow seller.
10. Notifikasi listing baru di sekitar.
11. Template listing.
12. Bulk upload / import CSV.
13. Multi-staff seller.
14. Kalender pickup & jam operasional.
15. Badge pencapaian seller.
16. Analytics lanjutan seller (forecast surplus).
17. Laporan ESG seller (ekspor PDF).
18. Verifikasi seller bertingkat.
19. Customer service dashboard.
20. Moderasi chat.

### 13.3 Fase 3 (Ekspansi)
1. Full chat buyer-seller.
2. Group order / split bill.
3. Subscription box.
4. Leaderboard buyer hijau.
5. Sertifikat digital dampak.
6. Gamifikasi (badge, streak, misi).
7. Program donasi ke panti/food bank.
8. Referral.
9. Loyalty / poin.
10. Promosi listing (featured).
11. Integrasi POS.

### 13.4 Yang Tidak Dibuat di MVP
- Delivery.
- Full chat *real-time*.
- AI API untuk sentimen.
- Payout otomatis.
- Loyalty dan subscription.
- Integrasi POS.
- Asuransi makanan.
- PWA / mobile app native.
- API publik.

---

## 14. Definition of Done
- Fitur berjalan di staging/local.
- Validasi server-side ada.
- Test dasar modul ada.
- Responsive Bootstrap.
- Tidak ada data pribadi bocor.
- Code review selesai.
- Dokumentasi singkat tersedia.
- Bisa didemokan untuk buyer, seller, dan admin.

---

## 15. Metrik Sukses
- Jumlah kg makanan terselamatkan.
- Jumlah order selesai.
- Seller aktif dan listing aktif.
- Repeat buyer.
- Rating rata-rata dan dispute rate.
- Waktu rata-rata listing terjual sebelum expired.
- Persentase review yang dibalas seller.
- Persentase rekomendasi yang ditindaklanjuti.
- No-show rate buyer.
- Q&A response rate seller.

---

## 16. Non-Goals Perancangan
- Tidak ada role WhatsApp khusus di MVP (WhatsApp adalah channel notifikasi di Fase 2, bukan role).
- Tidak ada role DevOps khusus (deployment manual bersama).
- Tidak ada role QA terpisah (testing melekat ke developer).
- Tidak ada role PM terpisah.
- Tidak ada delivery di MVP.
- Tidak ada full chat buyer-seller di MVP.
- Tidak ada payout otomatis di MVP.
- Tidak ada AI API untuk sentimen di MVP.
- Tidak ada subscription, loyalty, referral, donasi di MVP.