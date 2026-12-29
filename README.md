#ja-coffee
JA Coffee 
1. Deskripsi Proyek

JA Coffee adalah aplikasi web pemesanan untuk coffee shop yang menyediakan halaman pelanggan serta dashboard admin dan kasir dalam satu sistem.

Melalui website ini, pelanggan dapat melihat daftar menu, memilih produk beserta opsi yang tersedia, menambahkan produk ke keranjang, dan melakukan pemesanan dengan pilihan Take Away atau Dine-in. Pelanggan juga dapat melihat status pesanan dan riwayat transaksi.

Sementara itu, admin dan kasir dapat menggunakan dashboard untuk mengelola pesanan dan membantu proses operasional coffee shop. Admin memiliki hak akses tambahan untuk mengelola produk, kategori, stok, laporan penjualan, serta pengaturan informasi toko.

2. Tujuan Pembuatan

Website JA Coffee dibuat untuk mempermudah proses pemesanan dan pengelolaan operasional coffee shop.

Dengan adanya website ini, pelanggan dapat melihat informasi menu dan melakukan pemesanan secara lebih praktis. Dari sisi pengelola, sistem membantu pencatatan pesanan, pengelolaan produk dan stok, pemantauan transaksi, serta penyusunan laporan penjualan.

Proyek ini juga dikembangkan sebagai bagian dari tugas Ujian Akhir Semester (UAS) sekaligus penerapan materi Pemrograman Web, khususnya penggunaan PHP Native, MySQL, HTML, CSS, dan JavaScript dalam membangun aplikasi web yang memiliki proses pengolahan data.

3. Teknologi yang Digunakan

Teknologi yang digunakan dalam pengembangan JA Coffee meliputi:

- PHP Native – Bahasa pemrograman untuk mengembangkan logika aplikasi.
- MySQL / MariaDB – Sistem manajemen basis data.
- PDO – Digunakan untuk koneksi dan pengolahan database.
- HTML5 – Membuat struktur halaman website.
- CSS3 – Mengatur tampilan dan desain website.
- JavaScript – Menambahkan interaksi dan fungsi dinamis pada website.

4. Cara Instalasi di Localhost

Ikuti langkah-langkah berikut untuk menjalankan JA Coffee di komputer lokal:

1. Pastikan XAMPP atau Laragon sudah terpasang di komputer.
2. Salin folder proyek "ja-coffee" ke dalam folder "htdocs" jika menggunakan XAMPP, atau folder "www" jika menggunakan Laragon.
3. Jalankan Apache dan MySQL melalui XAMPP Control Panel atau Laragon.
4. Buka phpMyAdmin melalui browser.
5. Buat atau pilih database dengan nama "ja_coffee".
6. Import file "database/ja_coffee.sql" melalui phpMyAdmin. File tersebut sudah berisi struktur database dan data contoh.
7. Periksa pengaturan koneksi database pada file "config/database.php".
8. Konfigurasi bawaan database menggunakan:
   - Database: "ja_coffee"
   - Username: "root"
   - Password: kosong
9. Sesuaikan konfigurasi database jika pengaturan MySQL di komputer berbeda.
10. Jika nama folder proyek berbeda dari "ja-coffee", sesuaikan nilai "BASE_URL" pada file "config.php".
11. Buka website melalui browser dengan alamat:

"http://localhost/ja-coffee/"

12. Untuk mengakses halaman administrator, buka:

"http://localhost/ja-coffee/admin/login.php"

5. Akun Demo

Berikut adalah akun demo yang dapat digunakan untuk melakukan pengujian website JA Coffee.

Role| Nama| Email| Password
Administrator| Muh. Reza Ramdan| admin@jaccoffee.id| admin123
Kasir| Reza Cashier| cashier@jaccoffee.id| cashier123
Pelanggan| Reza Customer| customer@gmail.com| cust1234

Catatan: Akun demo di atas digunakan untuk keperluan pengujian fitur dan akses sesuai dengan masing-masing hak pengguna.

6. Struktur Folder

Berikut adalah struktur folder dan file pada proyek JA Coffee:

ja-coffee/
│
├── index.php
├── menu.php
├── product.php
├── cart.php
├── checkout.php
├── order-tracking.php
├── order-history.php
├── profile.php
├── about.php
├── login.php
├── register.php
├── logout.php
├── config.php
│
├── config/
│   └── database.php
│
├── admin/
│   ├── login.php
│   ├── logout.php
│   ├── index.php
│   ├── pos.php
│   ├── orders.php
│   ├── order-action.php
│   ├── menu.php
│   ├── product-form.php
│   ├── categories.php
│   ├── inventory.php
│   ├── customers.php
│   ├── reports.php
│   ├── settings.php
│   ├── help.php
│   └── receipt.php
│
├── api/
│   └── product.php
│
├── includes/
│   ├── bootstrap.php
│   ├── functions.php
│   ├── products.php
│   ├── cart.php
│   ├── orders.php
│   ├── charts.php
│   ├── header.php
│   ├── footer.php
│   ├── admin_header.php
│   ├── admin_footer.php
│   ├── product-card.php
│   └── product-modal.php
│
├── assets/
│   ├── css/
│   │   ├── fonts.css
│   │   ├── variables.css
│   │   ├── reset.css
│   │   ├── global.css
│   │   ├── layout.css
│   │   ├── components.css
│   │   ├── customer.css
│   │   ├── admin.css
│   │   └── responsive.css
│   │
│   ├── js/
│   │   ├── app.js
│   │   ├── customer.js
│   │   ├── pos.js
│   │   ├── admin.js
│   │   └── vendor/
│   │       └── lucide.min.js
│   │
│   ├── fonts/
│   │   ├── Inter.woff2
│   │   └── fonts.css
│   │
│   └── img/
│       ├── logo/
│       ├── favicon/
│       ├── placeholder/
│       ├── products/
│       └── store/
│
├── database/
│   ├── database.sql
│   ├── seed.php
│   ├── seed.sql
│   ├── ja_coffee.sql
│   └── README.md
│
└── uploads/
    ├── .htaccess
    └── products/

Penjelasan Folder Utama

- admin/ – Berisi halaman dashboard administrator dan kasir.
- api/ – Menyediakan endpoint untuk mengambil data produk dalam format JSON.
- assets/ – Menyimpan file CSS, JavaScript, font, dan gambar.
- config/ – Menyimpan konfigurasi koneksi database.
- includes/ – Berisi fungsi bantuan dan komponen yang digunakan bersama oleh aplikasi.
- database/ – Menyimpan struktur database, data contoh, dan panduan database.
- uploads/ – Menyimpan gambar produk yang diunggah melalui dashboard.

Penjelasan File Utama

- "index.php" – Halaman beranda pelanggan.
- "menu.php" – Menampilkan katalog menu.
- "product.php" – Menampilkan detail produk dan pilihan opsi.
- "cart.php" – Mengelola keranjang belanja menggunakan session.
- "checkout.php" – Memproses pemesanan pelanggan.
- "order-tracking.php" – Melacak pesanan berdasarkan kode pesanan.
- "order-history.php" – Menampilkan riwayat pesanan pelanggan.
- "profile.php" – Mengelola profil pelanggan.
- "config.php" – Menyimpan konstanta aplikasi dan konfigurasi session.
- "config/database.php" – Mengatur koneksi database menggunakan PDO.
- "includes/orders.php" – Mengelola proses pemesanan dan perubahan status pesanan.
- "admin/pos.php" – Menyediakan halaman dan endpoint kasir.
- "admin/reports.php" – Menampilkan laporan penjualan.
- "admin/inventory.php" – Mengelola stok bahan.
- "database/ja_coffee.sql" – File database lengkap yang siap diimpor.

7. Database

JA Coffee menggunakan MySQL atau MariaDB sebagai sistem penyimpanan data.

Database utama menggunakan nama "ja_coffee" dan mencakup tabel-tabel untuk mendukung operasional aplikasi, seperti:

- Data pengguna.
- Data pelanggan.
- Data produk.
- Data kategori.
- Data stok bahan.
- Data pesanan.
- Detail pesanan.
- Data pembayaran.
- Riwayat perubahan status pesanan.

Untuk instalasi awal, gunakan file "database/ja_coffee.sql" karena sudah mencakup struktur tabel dan data contoh yang diperlukan untuk pengujian aplikasi.

---

JA Coffee
Coffee, Comfort, and Convenience.
