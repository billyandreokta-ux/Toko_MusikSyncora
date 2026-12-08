# Syncora — Sistem Penjualan Alat Musik

**Syncora** adalah aplikasi web e-commerce penjualan alat musik berbasis **ASP.NET Core MVC (.NET 8.0)** dan **MySQL** untuk pengelolaan katalog produk, pemesanan pelanggan, pembayaran, garansi, retur, hingga manajemen inventaris admin.

## Tim Pengembang
- **Billyandre Suwandi** (2481024)
- **Sebastian Jordan Girsang** (2481033)

## Fitur Utama
- **Pelanggan:** Eksplorasi katalog instrumen musik, keranjang belanja, manajemen alamat pengiriman, checkout pesanan, pelacakan status pesanan, ulasan produk, klaim garansi, dan pengajuan retur.
- **Admin:** Dashboard ringkasan penjualan, manajemen data master (produk, kategori, merek, supplier, promo, tarif pengiriman), verifikasi pembayaran, pemrosesan pesanan, manajemen stok masuk/keluar, serta laporan penjualan & inventaris.

## Cara Menjalankan Proyek (Lokal)
1. **Persyaratan:**
   - .NET 8.0 SDK / ASP.NET Core Runtime 8.0
   - MySQL / MariaDB
   - Visual Studio 2022 / 2026

2. **Konfigurasi Database:**
   - Buat database `db_toko_musik` beserta user `app_musik` (password: `billy123`) atau sesuaikan *Connection String* di `TokoMusik.Web/appsettings.json`.
   - Import skrip SQL proyek ke dalam database `db_toko_musik`.

3. **Jalankan Aplikasi:**
   - Buka solusi proyek di Visual Studio.
   - Pastikan `TokoMusik.Web` diatur sebagai **Startup Project**.
   - Tekan **F5** untuk menjalankan aplikasi.
