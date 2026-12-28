# Web Admin Kasir Penjualan

Aplikasi Sistem Informasi Kasir Berbasis Web (Rakab Mercon) yang digunakan untuk membantu pengelolaan aktivitas penjualan, mulai dari pengelolaan data makanan, penambahan stok makanan, pelanggan, pesanan, transaksi, hingga laporan keuangan.

## Fitur Utama

- **Login & Logout:** Autentikasi pengguna untuk mengakses sistem.
- **Dashboard:** Halaman utama admin.
- **Data Makanan:** Mengelola informasi dan data makanan.
- **Data Pelanggan:** Mengelola data pelanggan.
- **Data Pesanan:** Mengelola pesanan pelanggan.
- **Data Transaksi:** Mengelola dan memantau transaksi penjualan.
- **Data Uang:** Mengelola data keuangan.
- **Export Laporan:** Mengunduh laporan makanan, pelanggan, pesanan, transaksi, dan keuangan.

## Teknologi yang Digunakan

- PHP
- MySQL
- HTML
- CSS
- JavaScript

## Screenshots
<table>
  <tr>
    <td><img src="https://github.com/putriiqlimaaa/Web-Admin-Kasir-Penjualan/blob/55c3822aec38859b5e82fb7785a07ba6ab5ac706/assets/login.jpg?raw=true" width="250"></td>
    <td><img src="https://github.com/putriiqlimaaa/Web-Admin-Kasir-Penjualan/blob/88758524b8be4dbde6795bb26771895023f34a60/assets/laporan%20data%20makanan.jpg?raw=true" width="250"></td>
    <td><img src="https://github.com/putriiqlimaaa/Web-Admin-Kasir-Penjualan/blob/ea5458fb682bd41725e0c96df6201fb9f394f2b0/assets/pelanggan.jpg?raw=true" width="250"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/putriiqlimaaa/Web-Admin-Kasir-Penjualan/blob/ea5458fb682bd41725e0c96df6201fb9f394f2b0/assets/pesanan.jpg?raw=true" width="250"></td>
    <td><img src="https://github.com/putriiqlimaaa/Web-Admin-Kasir-Penjualan/blob/ea5458fb682bd41725e0c96df6201fb9f394f2b0/assets/data%20pesanan.jpg?raw=true" width="250"></td>
    <td><img src="https://github.com/putriiqlimaaa/Web-Admin-Kasir-Penjualan/blob/ea5458fb682bd41725e0c96df6201fb9f394f2b0/assets/data%20penambahan%20makanan.jpg?raw=true" width="250"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/putriiqlimaaa/Web-Admin-Kasir-Penjualan/blob/ea5458fb682bd41725e0c96df6201fb9f394f2b0/assets/transaksi.jpg?raw=true" width="250"></td>
    <td><img src="https://github.com/putriiqlimaaa/Web-Admin-Kasir-Penjualan/blob/e4f4c1815e5cbb161f2e9ea789ea8bc6526822d7/assets/laporan%20uang.jpg?raw=true" width="250"></td>
  </tr>
</table>


## Struktur Project

```text
Web-Admin-Kasir-Penjualan/
├── assets/
├── css/
├── js/
├── ceklogin.php
├── datamakanan.php
├── export.php
├── exportpelanggan.php
├── exportpesanan.php
├── exporttransaksi.php
├── exportuang.php
├── function.php
├── index.php
├── login.php
├── logout.php
├── masuk.php
├── pelanggan.php
├── pesanan.php
├── rakab.sql
├── transaksi.php
├── uang.php
└── view.php
```

## Instalasi dan Menjalankan Project

1. Clone repository:

   ```bash
   git clone https://github.com/putriiqlimaaa/Web-Admin-Kasir-Penjualan.git
   ```

2. Pindahkan folder project ke direktori `htdocs` pada XAMPP.

3. Jalankan Apache dan MySQL melalui XAMPP Control Panel.

4. Buka phpMyAdmin melalui browser:

   ```text
   http://localhost/phpmyadmin
   ```

5. Buat database dan import file `rakab.sql`.

6. Sesuaikan konfigurasi koneksi database pada file project jika diperlukan.

7. Jalankan aplikasi melalui browser:

   ```text
   http://localhost/
   ```

## Database

Database menggunakan MySQL dengan file SQL bernama `rakab.sql` yang tersedia di repository.

## Developer

**Putri Iqlima**

GitHub: [@putriiqlimaaa](https://github.com/putriiqlimaaa)

---

*Web-Based Cashier Information System Development.*
