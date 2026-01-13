# UAS-PEMROGRAMAN-WEB
# Aplikasi Manajemen Sewa Kendaraan (Web Based)
# Nama: ARYA ZHALNA NUGRAHA
# NIM: 312410371

Aplikasi berbasis web sederhana untuk membantu operasional UMKM Rental Mobil. Aplikasi ini dirancang untuk mendigitalkan pencatatan manual, mengelola stok armada secara otomatis, dan menghitung denda keterlambatan dengan akurat.

[cite_start]Dibuat untuk memenuhi tugas **Ujian Akhir Semester (UAS)** Mata Kuliah Bisnis Elektronik[cite: 1, 4].

## 📸 Tampilan Aplikasi
<img width="1905" height="853" alt="Screenshot 2026-01-12 013214" src="https://github.com/user-attachments/assets/53dd55ce-991e-4133-9d0c-8c17249d8582" />

## Fitur Utama
<img width="1860" height="859" alt="Screenshot 2026-01-12 013235" src="https://github.com/user-attachments/assets/f42a0339-f1c6-438e-82b0-7c322d5b2211" />
<img width="1833" height="852" alt="Screenshot 2026-01-12 013246" src="https://github.com/user-attachments/assets/e195067a-1a23-42d5-a8f2-5893d7b65e19" />
<img width="1859" height="736" alt="Screenshot 2026-01-12 013306" src="https://github.com/user-attachments/assets/3c49f4d8-044c-4171-a76c-975b421a55dd" />

1.  **Manajemen Data (CRUD):**
    * **Master Kendaraan:** Tambah, Edit, Hapus data mobil (termasuk tarif sewa).
    * **Master Pelanggan:** Pengelolaan data penyewa.
2.  **Transaksi & Sirkulasi:**
    * **Penyewaan:** Input transaksi sewa baru.
    * **Pengelolaan Stok Otomatis:** Status mobil berubah otomatis menjadi "Disewa" saat transaksi dibuat, dan kembali "Tersedia" saat dikembalikan.
    * **Pengembalian & Denda:** Perhitungan selisih hari dan nominal denda secara otomatis jika pengembalian terlambat.
3.  **Laporan Sederhana:**
    * Menampilkan riwayat transaksi yang sedang berjalan maupun yang sudah selesai.
4.  **Keamanan:**
    * Login Admin dengan sesi (*session*) yang aman.

## Teknologi yang Digunakan

* **Bahasa Pemrograman:** PHP (Native)
* **Database:** MySQL / MariaDB
* **Frontend:** HTML, CSS (Glassmorphism UI Style)
* **Server Lokal:** XAMPP (Apache)

## Cara Instalasi (Localhost)

Ikuti langkah-langkah berikut untuk menjalankan aplikasi di komputer Anda:

### 1. Persiapan Database
1.  Buka **XAMPP Control Panel** dan nyalakan **Apache** & **MySQL**.
2.  Buka browser dan akses `http://localhost/phpmyadmin`.
3.  Buat database baru dengan nama **`sewa_kendaraan`**.
4.  Import file `sewa_kendaraan.sql` yang ada di dalam folder `database/` (jika ada) atau jalankan *query* SQL pembuatan tabel manual.

### 2. Konfigurasi Proyek
1.  Copy folder proyek ini ke dalam direktori `htdocs` (biasanya di `C:/xampp/htdocs/sewa`).
2.  Buka file `koneksi.php` dan pastikan konfigurasi sesuai:
    ```php
    $host = "localhost";
    $user = "root";
    $pass = "";
    $db   = "sewa_kendaraan";
    ```

### 3. Menjalankan Aplikasi
1.  Buka browser dan kunjungi: `http://localhost/sewa`
2.  Anda akan diarahkan ke halaman Login.
3.  Gunakan akun default berikut untuk masuk:
    * **Username:** `admin`
    * **Password:** `admin`

## Cara Hosting (InfinityFree / 000webhost)

Jika ingin mengonlinekan website ini:
1.  Upload semua file PHP ke folder `public_html` atau `htdocs` di File Manager hosting.
2.  Buat database MySQL di panel hosting dan Import file SQL.
3.  **PENTING:** Edit file `koneksi.php` menyesuaikan dengan *Credential* dari hosting (Host, User, Pass, dan Nama DB biasanya berbeda dengan localhost).

## Struktur Folder

```text
/sewa_kendaraan
├── index.php           # Halaman Utama / Dashboard
├── login.php           # Halaman Login
├── cek_login.php       # Proses autentikasi
├── koneksi.php         # Konfigurasi database
├── style.css           # Desain tampilan (Glassmorphism)
├── tambah_mobil.php    # Fitur tambah armada
├── hapus_mobil.php     # Fitur hapus armada
├── proses_sewa.php     # Logic penyimpanan transaksi
├── laporan.php         # Halaman riwayat & pengembalian
└── logout.php          # Proses keluar sistem
