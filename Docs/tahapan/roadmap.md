# ROADMAP PENGEMBANGAN & PEMBAGIAN TUGAS PROYEK CAMHUB

> **Nama Proyek:** CamHub — Platform Marketplace & Rental Kamera Terintegrasi  
> **Periode Pengerjaan:** 15 September 2026 – 10 November 2026 (8 Minggu / 57 Hari)  
> **Teknologi:** Strict Modular Native PHP MVC (PDO) & MySQL InnoDB  
> **Status Akhir:** 100% Selesai & Terverifikasi (15 Test Suites — 147 / 147 PASS)  

---

## 1. Struktur Tim & Pemetaan Peran (PM, FE, BE)

| Peran Utama | Anggota Tim | Tanggung Jawab Inti |
|---|---|---|
| **PM (Project Manager / Product Owner)** | **Yogi Ario Pratama** | Perencanaan scope & WBS, penjadwalan sprint, penyusunan aturan arsitektur (*Decision Log*), review UI/UX, koordinasi antar-divisi, serta finalisasi dokumentasi & presentasi sidang. |
| **BE (Backend, Database & Security Engineer)** | **Muhammad Regieyanto** *(Backend & DB Architect)*<br>**Ivan Farrel Nanda Kristanto** *(Routing & Security)* | Perancangan skema DB 23 tabel relasional, PDO Singleton, Router native & Middleware RBAC, Business Services (Booking Anti-Overlap, Escrow ACID, Consignment, KYC, Reporting), serta Security Hardening. |
| **FE (Frontend, UI/UX & QA Verification)** | **Krisna Mukti** *(FE/UI & QA Coordinator)*<br>*(Kolaborasi UI/UX bersama **Yogi Ario Pratama**)* | Desain 9 prototype UI/UX, konversi tampilan PHP MVC presisi 1:1, CSS Design System, kalkulator sewa JS, grafik dashboard, Universal Dark/Light Theme Engine, serta eksekusi 147 skenario pengujian. |

---

## 2. Visualisasi Alur Waktu Proyek (Timeline)

```mermaid
flowchart LR
    F1["Fase 1: Inisiasi & MVC<br/>(15 - 21 Sep 2026)"] --> F2["Fase 2: Database & Auth<br/>(22 - 29 Sep 2026)"]
    F2 --> F3["Fase 3: KYC & Katalog Publik<br/>(30 Sep - 08 Okt 2026)"]
    F3 --> F4["Fase 4: Mitra & Booking Sewa<br/>(09 - 18 Okt 2026)"]
    F4 --> F5["Fase 5: Jual Beli & Titip Jual<br/>(19 - 26 Okt 2026)"]
    F5 --> F6["Fase 6: Escrow, Admin & Laporan<br/>(27 Okt - 02 Nov 2026)"]
    F6 --> F7["Fase 7: Concurrency & Hardening<br/>(03 - 04 Nov 2026)"]
    F7 --> F8["Fase 8: Bugfix, Theme Engine & Buku<br/>(04 - 10 Nov 2026)"]
```

---

## 3. Rincian Roadmap Pengerjaan & Pembagian Tugas (15 September – 10 November 2026)

### Fase 1: Inisiasi Proyek, Desain Prototype & Fondasi MVC (Tahap 00 – 01)
- **Periode:** **15 September – 21 September 2026** (Minggu 1)
- **Target Output:** Repositori Git, struktur folder MVC native, Router Clean URL, dan 9 aset desain prototype UI/UX.
- **Pembagian Tugas:**
  - **PM:**
    - Menyusun *Project Charter*, memecah kebutuhan sistem ke dalam 13 tahapan (*Work Breakdown Structure*).
    - Menetapkan kebijakan *Strict Modular Native PHP* tanpa framework pihak ketiga (`DEC-001`) dan model branching Git (`main`, `develop`, `tahap/*`).
  - **BE:**
    - Mengisolasi *document root* ke direktori `public/` menggunakan `.htaccess` untuk keamanan file `.env` dan `app/`.
    - Membangun core engine `App\Core\Router`, `Controller`, `View`, serta helper `env()`, `base_url()`, dan `csrf_field()`.
  - **FE:**
    - Merancang 9 prototype antarmuka di folder `template/` dengan standar palet warna Royal Blue (`#2563eb`) dan Deep Slate (`#0b192e`).
    - Menyiapkan struktur layout dasar, tipografi *Plus Jakarta Sans*, dan komponen CSS global.

---

### Fase 2: Perancangan Basis Data Relasional & Sistem Autentikasi (Tahap 02 – 03)
- **Periode:** **22 September – 29 September 2026** (Minggu 2)
- **Target Output:** 23 tabel InnoDB relasional, skrip migrasi otomatis, serta login/register multi-peran yang aman.
- **Pembagian Tugas:**
  - **PM:**
    - Memvalidasi ERD dan relasi antar-entitas (users, stores, products, bookings, escrow, audit_logs).
    - Menyetujui kebutuhan akses cepat akun demo (`admin:admin`, `user:user`, `mitra:mitra`) untuk kemudahan demonstrasi.
  - **BE:**
    - Menyusun DDL `database/schema.sql` dan eksekutor CLI `database/migrate.php` dengan koneksi `PDO Singleton`.
    - Membangun `AuthService` (hashing `PASSWORD_BCRYPT`, login multi-identifier via username/email/No. HP, serta mitigasi *session fixation* via `session_regenerate_id(true)`).
    - Membangun pipeline middleware berjenjang: `GuestMiddleware`, `AuthMiddleware`, dan `RoleMiddleware` (RBAC).
  - **FE:**
    - Mengimplementasikan halaman `login.php` dan `register.php` presisi 1:1 terhadap prototype, lengkap dengan tombol 1-klik demo login.

---

### Fase 3: Profil Pelanggan, Verifikasi Identitas KYC & Katalog Publik (Tahap 04 – 05)
- **Periode:** **30 September – 08 Oktober 2026** (Minggu 3 – Awal Minggu 4)
- **Target Output:** Modul unggah KTP/swafoto terproteksi dan website publik lengkap dengan filter katalog dinamis.
- **Pembagian Tugas:**
  - **PM:**
    - Menetapkan standar keamanan dokumen identitas KYC (validasi MIME, batas 2MB, satu pengajuan `pending` per pengguna).
    - Merumuskan pengalaman pencarian pengguna di halaman publik.
  - **BE:**
    - Membangun `KycService` dan `CustomerProfileController` (pengecekan MIME type `finfo`, penamaan file acak kriptografis `random_bytes(16)`).
    - Membangun `CatalogRepository` dengan *dynamic query builder* berbasis *prepared statement* (filter kategori, rentang harga, kota, dan status ketersediaan).
  - **FE:**
    - Membangun halaman profil pelanggan, form unggah KYC multi-step (kartu panduan foto KTP & dropzone), dan halaman status KYC.
    - Membangun beranda publik (`home.php`), katalog kamera (`catalog.php`), serta halaman detail kamera (`product_detail.php`).

---

### Fase 4: Dashboard Mitra Lapak & Mesin Penyewaan Anti-Overlap (Tahap 06 – 07)
- **Periode:** **09 Oktober – 18 Oktober 2026** (Akhir Minggu 4 – Minggu 5)
- **Target Output:** Manajemen inventaris serial number fisik untuk toko mitra dan alur pemesanan sewa kamera anti-bentrok jadwal.
- **Pembagian Tugas:**
  - **PM:**
    - Mengesahkan arsitektur pemisahan induk produk (`products`) dan unit fisik bernomor seri (`product_units`).
    - Menetapkan aturan perhitungan tarif sewa + biaya administrasi rekening bersama escrow Rp 5.000.
  - **BE:**
    - Membangun `PartnerService` dengan proteksi kepemilikan toko Anti-IDOR (`store_id` verification).
    - Membangun `RentalCalculatorService` (validasi tarif sisi server) dan `BookingRepository` dengan algoritma pengecekan rentang tanggal bertubrukan untuk mencegah *double-booking*.
  - **FE:**
    - Membangun Dashboard Mitra (`partner/dashboard.php`) lengkap dengan metrik saldo, produk, dan manajemen nomor seri unit fisik.
    - Membangun kalkulator durasi & estimasi biaya sewa interaktif (Vanilla JS) serta halaman riwayat sewa pelanggan.

---

### Fase 5: Marketplace Jual Beli Kamera, Titip Jual & Dashboard Admin (Tahap 08 – 09)
- **Periode:** **19 Oktober – 26 Oktober 2026** (Minggu 6)
- **Target Output:** Transaksi beli unit baru/bekas, modul konsinyasi titip jual (komisi 10%), serta perombakan Dashboard Super Admin.
- **Pembagian Tugas:**
  - **PM:**
    - Merumuskan arsitektur *Dual-Purpose Escrow* agar satu tabel rekening bersama melayani sewa sekaligus jual beli.
    - Mengawasi kesesuaian desain Dashboard Super Admin dan siklus konsinyasi (`submitted` → `inspected` → `approved` → `listed` → `sold`).
  - **BE:**
    - Memodifikasi tabel `escrow_transactions` (`booking_id` nullable + `sales_order_id`), membangun `SalesService` dan `ConsignmentService`.
    - Membangun `AdminDashboardController` untuk agregasi metrik statistik 7 hari terakhir dan pencatatan komisi toko 10%.
  - **FE:**
    - Membangun tab *Jual Beli Saya*, form & daftar *Titip Jual Saya* (pelanggan), serta panel *Kelola Titip Jual* (mitra).
    - Merombak tampilan `admin/dashboard.php` (Sidebar Navy `#0c192c`, 4 kartu metrik 2x2, dan Bar Chart 7 Hari Terakhir `#2563eb`).

---

### Fase 6: Siklus Dana Escrow, Kendali Super Admin & Pelaporan (Tahap 10 – 12)
- **Periode:** **27 Oktober – 02 November 2026** (Minggu 7)
- **Target Output:** Siklus penyelesaian dana Escrow, arbitrasi sengketa, verifikasi KYC admin, denda, notifikasi in-app, serta laporan & cetak nota.
- **Pembagian Tugas:**
  - **PM:**
    - Mengaudit alur penyelesaian sengketa (`force-release` ke mitra vs `force-refund` ke pelanggan), aturan denda operasional (`late_return`, `damage`, `missing_accessory`), dan format cetak invoice resmi.
  - **BE:**
    - Membangun `EscrowService` (`held` → `released` / `refunded` / `disputed`) dan `partner_withdrawals` (min. Rp 50.000).
    - Membangun `AdminService` (approve/reject KYC, penerbitan denda, suspend/aktivasi user dengan proteksi Root Admin ID 1).
    - Membangun `NotificationService` (pemicu event otomatis) dan `ReportService` (GTV, pendapatan bersih platform, ekspor CSV berstandar UTF-8 BOM, dan nota cetak Anti-IDOR).
  - **FE:**
    - Membangun seluruh halaman kendali admin (`transactions.php`, `kyc.php`, `schedule.php`, `fines.php`, `reports.php`, `settings.php`).
    - Membangun halaman pusat notifikasi (`/notifikasi`) dan template halaman cetak nota/invoice resmi.

---

### Fase 7: Uji Konkurensi, Production Hardening & Persiapan Sidang (Tahap 13)
- **Periode:** **03 November – 04 November 2026** (Awal Minggu 8)
- **Target Output:** Ketahanan sistem terhadap *race condition*, proteksi keamanan produksi, panduan deployment, dan naskah sidang.
- **Pembagian Tugas:**
  - **PM:**
    - Menyusun panduan deployment `Docs/DEPLOYMENT.md`, naskah roleplay sidang 4 anggota (`Docs/buku/13 Tahap 13.md`), serta mengaudit kelengkapan `Docs/Task_Status.md`.
  - **BE:**
    - Mengimplementasikan *Pessimistic Locking* (`SELECT ... FOR UPDATE`) dalam transaksi ACID pada alokasi unit sewa.
    - Menginjeksi 5 HTTP Security Headers global di `public/index.php`, menambahkan *Rate Limiter* login (maks. 5x/menit), halaman `errors/500.php`, dan `.htaccess` pemblokir eksekusi PHP di `public/uploads/`.
  - **FE & QA:**
    - Mengeksekusi seluruh suite pengujian otomatis dan simulasi uji beban 5 transaksi konkuren sekaligus.
    - Memverifikasi tampilan seluruh halaman di browser sebelum rilis awal.

---

### Fase 8: Stabilisasi Pasca-Uji, Universal Theme Engine & Finalisasi Buku (Branch `fix`)
- **Periode:** **04 November – 10 November 2026** (Akhir Minggu 8 — *Finish Terakhir*)
- **Target Output:** Nol bug UI/UX & database, tema Gelap/Terang seragam di semua role, audit trail *human-readable*, dan kompilasi `Docs/buku/full.md`.
- **Pembagian Tugas:**
  - **PM:**
    - Menetapkan kebijakan *Zero Icon Policy* pada navigasi & header, menstandarisasi label tombol `Keluar`, mencatat seluruh temuan di `Docs/error/` & `Docs/Decision_Log.md` (`DEC-039` s.d. `DEC-046`), serta menginstruksikan penggabungan buku panduan (`Docs/buku/full.md`).
  - **BE:**
    - Memperbaiki ENUM `sales_orders.order_status` (`'completed'`), memperbaiki variabel `$kycStatus` pada `CustomerProfileController`.
    - Menambahkan validasi eksistensi `booking_id` sebelum insert denda + helper `AdminRepository::getRecentRentalBookings()` untuk dropdown riil di form denda (`DEC-045`).
    - Membangun helper global `format_audit_changes()` di `app/Helpers/functions.php` untuk mengubah JSON mentah log audit menjadi *human-readable chips* (`DEC-046`).
  - **FE:**
    - Mengharmoniskan sidebar kiri 260px (*sticky*) pada seluruh sub-halaman pelanggan (`orders.php`, `consignment_*`, `kyc*`, `profile.php`, `notifications.php`) dan menghapus celah footer sidebar.
    - Menerapkan **Universal Dark/Light Theme Engine** (Dark Mode bawaan) lengkap dengan tombol toggle berikon SVG dinamis Matahari/Bulan pada navbar publik, pelanggan, mitra, dan 7 halaman admin.
    - Memperbaiki kontras hero Dark Mode di `home.php`, menghilangkan sisa emotikon (`👥`, `🛡️`, `⚖️`, `🏦`, `📊`), serta memformat tampilan audit log.
  - **QA:**
    - Melakukan verifikasi visual langsung via Chrome DevTools di seluruh halaman terdampak (Dark & Light Mode, form denda, audit chips).
    - Menjalankan master regression suite `php tests/run_all.php` dengan hasil akhir **147 / 147 PASS (100% Sukses Hijau)**.

---

## 4. Ringkasan Capaian Akhir Proyek

| Metrik Proyek | Capaian |
|---|---|
| **Durasi Pengerjaan Total** | 15 September 2026 – 10 November 2026 (57 Hari / 8 Minggu) |
| **Total Tahapan & Modul** | 14 Fase Dokumen (Tahap 00 – 13) + Fase Stabilisasi & Theme Engine |
| **Jumlah Keputusan Arsitektur** | 46 Keputusan Tercatat (`DEC-001` s.d. `DEC-046`) |
| **Hasil Pengujian Otomatis** | **15 Test Suites — 147 / 147 Test Cases PASS (100% Hijau)** |
| **Status Deployment & Git** | Terintegrasi penuh dengan GitHub (`origin/fix` & `origin/main`) |
