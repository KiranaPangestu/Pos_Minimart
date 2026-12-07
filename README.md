# POS Minimart

Aplikasi kasir (Point of Sale) sederhana untuk minimart, dibuat dengan PHP (PDO) dan MySQL. Repo ini dipakai untuk tugas UAS Web Project, bagian code review.

Ada tiga jenis akun: admin, kasir, dan gudang. Kasir mengurus penjualan, gudang mengurus barang, stok, dan pembelian dari vendor, sedangkan admin bisa membuka semuanya.

## Yang bisa dilakukan

- Login dengan pembagian hak akses per role
- Kasir: cari barang, isi keranjang, hitung PPN dan diskon, cetak struk
- Gudang: kelola data barang, penyesuaian stok, pembelian dari vendor
- Admin: kelola user, kategori, vendor, customer, dan pengaturan toko
- Laporan penjualan dan pembelian per rentang tanggal

## Cara menjalankan

Yang dibutuhkan: PHP 7.4 atau lebih baru, MySQL/MariaDB, dan web server (Apache bawaan XAMPP sudah cukup).

1. Taruh folder proyek ini di `htdocs` (kalau pakai XAMPP), misalnya `htdocs/pos_minimart`.
2. Buat database baru bernama `pos_minimart`.
3. Import file `database/schema.sql` ke database itu lewat phpMyAdmin. Jangan pakai `database/pos_minimart.sql`, itu versi lama dan tidak punya kolom `diskon` di tabel barang.
4. Cek `config/database.php`. Bawaannya user `root` tanpa password, ubah kalau MySQL kamu beda.
5. Buka `http://localhost/pos_minimart/` di browser.

Alternatifnya, buka `install.php` di browser dan biarkan dia membuat database dan tabelnya. Setelah selesai, hapus file itu.

Data barang tidak ikut disertakan, jadi tambahkan sendiri lewat menu Data Barang sebelum mencoba kasir.

## Akun bawaan

| Username | Password | Role |
|----------|----------|------|
| admin    | password | Admin |
| kasir1   | password | Kasir |
| gudang1  | password | Gudang |

Ganti password-nya kalau aplikasi ini dipakai di luar keperluan belajar.

## Hasil code review

Waktu review, saya menemukan beberapa masalah dan memperbaiki tiga yang dampaknya paling besar. Semuanya sudah dites dengan request yang dimanipulasi, sebelum dan sesudah diperbaiki.

1. Harga dan total dipercaya dari browser (`penjualan.php`). Sebelumnya server menyimpan angka yang dikirim klien apa adanya, jadi harga bisa diubah jadi Rp 1 lewat DevTools. Sekarang harga, diskon, PPN, total, dan kembalian dihitung ulang di server dari data database.
2. Stok tidak divalidasi di server (`penjualan.php`). Jumlah melebihi stok bikin stok jadi minus, dan jumlah negatif malah menambah stok. Sekarang jumlah harus bilangan bulat minimal 1 dan stok dicek di dalam transaksi database.
3. Pembelian bisa diselesaikan berkali-kali (`pembelian.php`). Request "complete" yang diulang menambah stok setiap kali. Sekarang status hanya bisa berubah dari pending ke completed satu kali.

Masalah lain yang saya temukan tapi belum diperbaiki:

- `install.php` bisa dibuka tanpa login
- session tidak diregenerasi setelah login
- admin bisa menghapus akunnya sendiri di menu user
- input di-encode dua kali (`htmlspecialchars` di helper dan di model), jadi karakter seperti `&` bisa tampil aneh

## Struktur folder

```
assets/css/     tampilan
config/         konfigurasi dan koneksi database
database/       file SQL
models/         class untuk akses tabel (Barang, Penjualan, User, dll)
*.php           halaman-halaman aplikasi
```
