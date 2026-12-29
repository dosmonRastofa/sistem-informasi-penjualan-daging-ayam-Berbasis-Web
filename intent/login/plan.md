# Plan: Login dan Pembatasan Akses Peran

- **Dibuat dari:** [intent.md](intent.md) dan [spec.md](spec.md)
- **Status:** disetujui
- **Disetujui oleh:** Septiadi Nugroho, 29 Desember 2026

> **Catatan:** Repositori saat ini belum memiliki kode sumber aplikasi maupun basis data. Rencana ini memakai PHP, MySQL/MariaDB (bawaan **XAMPP di Windows**), HTML, CSS, JavaScript, dan **Bootstrap melalui CDN** (tanpa framework tambahan, tanpa PHPUnit, tanpa Composer). Versi PHP dan MySQL/MariaDB yang terpasang akan dicatat saat tahap implementasi.

## File yang berubah

| File | Baru atau diubah | Isinya |
|---|---|---|
| `.gitignore` | diubah | Menambahkan `config/database.php` dan file akun uji lokal (`database/*.local.sql` / skrip lokal) agar kredensial basis data maupun akun uji tidak ikut ter-commit |
| `database/schema.sql` | baru | Definisi database `db_daging_ayam_berkah` dan tabel `group`, `user` (dengan `username` `UNIQUE`, `password` untuk hash, `status` `enum('nonaktif','aktif')`, `idgroup` FK ke `group`, tanpa `user_group`), serta struktur minimal `transaction_group` (`iduser`, `createdby`) hanya bila diperlukan untuk rujukan relasi |
| `database/seed.sql` | baru | **Hanya** berisi data awal 3 peran pada tabel `group` (`admin`, `kasir`, `pemilik`). **Tidak** memuat akun maupun password contoh |
| `config/database.example.php` | baru | Contoh konfigurasi koneksi PDO MySQL untuk `db_daging_ayam_berkah` tanpa kredensial asli |
| `config/database.php` | baru (tidak di-commit) | Konfigurasi koneksi PDO MySQL lokal (salinan dari `.example.php`) |
| `config/app.php` | baru | Konstanta aplikasi: nama usaha (`Daging Ayam Berkah`), judul login (`Login — Daging Ayam Berkah`), batas waktu sesi tidak aktif (`1800` detik / 30 menit), dan panjang minimal password (`8` karakter) |
| `includes/auth.php` | baru | Fungsi autentikasi, sesi & CSRF: `start_secure_session()`, `csrf_token()`, `verify_csrf_token()`, `attempt_login()`, `logout_user()`, `check_session_timeout()`, `require_login()`, `require_role()`, `current_user()`, dan `validate_new_password()` |
| `includes/helpers.php` | baru | Helper umum: escape output HTML (`e()`), pemetaan dashboard per peran, daftar menu berdasarkan peran, dan header anti-cache (`send_no_cache_headers()`) |
| `includes/layout_header.php` | baru | Header HTML responsif dengan **Bootstrap CDN**, navbar/sidebar yang menyesuaikan peran yang sedang login, serta form tombol **Logout (`POST` + CSRF)** |
| `includes/layout_footer.php` | baru | Footer HTML dan pemuatan JS **Bootstrap CDN** |
| `assets/css/style.css` | baru | Gaya tambahan untuk halaman login, dashboard, dan halaman Akses Ditolak |
| `assets/js/login.js` | baru | Validasi dasar sisi klien untuk isian kosong (sebagai pelengkap validasi server) dan toggle tampil/sembunyi password (opsional) |
| `public/index.php` | baru | Pintu masuk root: mengarahkan ke halaman login jika belum login, atau ke dashboard sesuai peran jika sudah login |
| `public/login.php` | baru | Halaman login web berjudul **Login — Daging Ayam Berkah** (logo, input `Username`, input `Password`, area pesan kesalahan/peringatan, tombol `Login`) tanpa tautan registrasi, lupa password email/OTP, maupun login eksternal |
| `public/logout.php` | baru | Endpoint logout: hanya memproses request **`POST`** dengan token **CSRF** yang valid, mengakhiri sesi, menghapus cookie sesi, dan mengarahkan kembali ke `public/login.php` |
| `public/akses_ditolak.php` | baru | Halaman **"Akses Ditolak"** dengan tombol kembali ke dashboard sesuai peran pengguna |
| `public/dashboard_admin.php` | baru | Kerangka dashboard peran `admin` (menu penuh: produk, stok, harga, transaksi, laporan, akun pengguna) |
| `public/dashboard_kasir.php` | baru | Kerangka dashboard peran `kasir` (menu: transaksi penjualan, lihat stok & harga produk, cetak nota) |
| `public/dashboard_pemilik.php` | baru | Kerangka dashboard peran `pemilik` (menu: dashboard, laporan penjualan, lihat stok) |
| `public/kelola_pengguna.php` | baru *(stub)* | Halaman stub terproteksi khusus `admin` untuk menguji pembatasan akses `AC-7` dan `AC-8` sebelum fitur kelola pengguna dibangun |
| `public/kelola_harga.php` | baru *(stub)* | Halaman stub terproteksi khusus `admin` untuk menguji pembatasan akses `kasir` (`AC-7`) |
| `public/laporan_keuangan.php` | baru *(stub)* | Halaman stub terproteksi khusus `admin` dan `pemilik` untuk menguji pembatasan akses `kasir` (`AC-7`) |
| `public/transaksi.php` | baru *(stub)* | Halaman stub terproteksi khusus `admin` dan `kasir` untuk menguji pembatasan akses `pemilik` (`AC-8`) |
| `tests/auth_test.php` | baru | Skrip test otomatis **PHP CLI** (tanpa PHPUnit dan tanpa Composer) untuk menguji logika autentikasi, pembatasan peran, logout `POST` + CSRF, timeout 30 menit, akun `nonaktif`, hashing password, validasi password minimal 8 karakter, serta helper identitas kasir |

## Urutan kerja

1. **Catat versi lingkungan & tulis test terlebih dahulu:** Catat versi PHP dan MySQL/MariaDB bawaan XAMPP yang terpasang, lalu buat `tests/auth_test.php` (PHP CLI) yang mencakup kriteria `AC-1`–`AC-16` dan pastikan test gagal sebelum kode ditulis.
2. **Siapkan skema basis data dan data peran:** Tulis `database/schema.sql` (`db_daging_ayam_berkah`) dan `database/seed.sql` (**hanya** 3 peran: `admin`, `kasir`, `pemilik`), lalu jalankan pada MySQL lokal. Akun uji (`admin`, `kasir`, `pemilik`, dan `nonaktif`) dibuat **secara lokal saja** di luar Git (tidak di-commit).
3. **Konfigurasi koneksi dan konstanta aplikasi:** Perbarui `.gitignore`, buat `config/database.example.php`, `config/database.php` (lokal), dan `config/app.php`.
4. **Bangun logika autentikasi, sesi, CSRF, dan pembatasan peran:** Tulis `includes/helpers.php` dan `includes/auth.php` (prepared statements PDO, `password_verify()`, `password_hash()`, `session_regenerate_id(true)`, token CSRF untuk logout `POST`, timeout 30 menit tidak aktif, header `Cache-Control: no-store`, dan fungsi `validate_new_password()`).
5. **Bangun halaman login, logout, dan akses ditolak:** Buat `public/index.php`, `public/login.php`, `public/logout.php` (`POST` + CSRF), `public/akses_ditolak.php`, `assets/css/style.css`, dan `assets/js/login.js`.
6. **Bangun layout Bootstrap CDN dan kerangka dashboard/halaman stub:** Buat `includes/layout_header.php` (memuat tombol logout sebagai form `POST` + CSRF), `includes/layout_footer.php`, `public/dashboard_admin.php`, `public/dashboard_kasir.php`, `public/dashboard_pemilik.php`, serta halaman stub (`kelola_pengguna.php`, `kelola_harga.php`, `laporan_keuangan.php`, `transaksi.php`).
7. **Jalankan test otomatis dan uji manual di browser:** Pastikan seluruh test di `tests/auth_test.php` lulus tanpa mengubah test demi meluluskan kode, lalu lakukan verifikasi browser (screenshot tampilan, ketik URL langsung, logout `POST` + tombol *Back*, dan cek isi kolom password di MySQL).
8. **Review kode:** Lakukan pemeriksaan perubahan mengikuti [REVIEW.md](../../REVIEW.md) sebelum commit kode.

## Risiko

| Risiko | Cara mengatasinya |
|---|---|
| **SQL injection** pada query pencarian `username` | Wajib memakai prepared statements PDO pada seluruh query; tidak pernah merangkai string SQL dari input pengguna. |
| **Password tersimpan teks biasa atau tidak aman** | Gunakan `password_hash()` saat membuat akun lokal dan `password_verify()` saat login; tolak password `< 8` karakter di `validate_new_password()`. |
| **Password contoh / akun uji tersebar di repo** | `database/seed.sql` hanya berisi 3 peran (`admin`, `kasir`, `pemilik`). Semua akun uji dibuat lokal saja dan tidak di-commit (`.gitignore` mengecualikan `database/*.local.sql`). |
| **Logout terpicu lewat CSRF (`GET`)** | Endpoint `public/logout.php` hanya menerima metode `POST` dengan token CSRF valid dari form tombol Logout. |
| **Pembatasan akses hanya disembunyikan di menu (UI)** | Panggil `require_login()` dan `require_role([...])` di bagian paling atas setiap file PHP halaman terproteksi sehingga akses lewat URL langsung tetap menghasilkan halaman **"Akses Ditolak"**. |
| **Halaman terproteksi tetap muncul saat tombol *Back* ditekan setelah logout** | Kirim header `Cache-Control: no-store, no-cache, must-revalidate, max-age=0` dan `Pragma: no-cache` pada setiap halaman terproteksi, serta hapus data sesi dan cookie sesi saat logout. |
| **Session fixation setelah login** | Panggil `session_regenerate_id(true)` segera setelah kredensial terverifikasi valid. |
| **Username ganda** | Terapkan constraint `UNIQUE` pada kolom `user.username` di `database/schema.sql`. |
| **Kredensial basis data ikut ter-commit** | Simpan hanya `config/database.example.php` di Git dan masukkan `config/database.php` ke `.gitignore`. |
| **Pengujian timeout 30 menit lambat atau terlewat** | Gunakan konstanta terpusat di `config/app.php` dan uji dengan memundurkan waktu `last_activity` pada `tests/auth_test.php` (selain uji sesi aktif). |
| **Fitur Transaksi & Kelola Akun Pengguna belum dibangun** | Sediakan helper `current_user()`/`validate_new_password()` serta halaman stub terproteksi; verifikasi ujung-ke-ujung `AC-12` dan `AC-16` dilengkapi kembali ketika kedua fitur tersebut dibuat. |
| **XSS pada pesan error dan nama pengguna** | Escape seluruh output dinamis (nama pengguna, pesan) dengan `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` melalui helper `e()`. |

## Bukti

| Kriteria | Bukti |
|---|---|
| AC-1 | Test otomatis di `tests/auth_test.php` + uji manual & screenshot dashboard `admin` (menu penuh tampil) |
| AC-2 | Test otomatis di `tests/auth_test.php` + uji manual & screenshot dashboard `kasir` (hanya menu kasir tampil) |
| AC-3 | Test otomatis di `tests/auth_test.php` + uji manual & screenshot dashboard `pemilik` (hanya menu pemantauan tampil) |
| AC-4 | Test otomatis di `tests/auth_test.php` + uji manual & screenshot pesan peringatan saat username/password kosong |
| AC-5 | Test otomatis di `tests/auth_test.php` + uji manual & screenshot pesan kesalahan umum saat username salah atau password salah |
| AC-6 | Test otomatis permintaan tanpa sesi + uji manual mengetik langsung URL halaman terproteksi → diarahkan ke `public/login.php` |
| AC-7 | Uji manual & screenshot saat `kasir` mengetik langsung URL stub `kelola_harga.php`, `kelola_pengguna.php`, dan `laporan_keuangan.php` → tampil halaman **"Akses Ditolak"** |
| AC-8 | Uji manual & screenshot saat `pemilik` mengetik langsung URL stub `transaksi.php` dan `kelola_pengguna.php` → tampil halaman **"Akses Ditolak"** |
| AC-9 | Test otomatis logout `POST` + validasi CSRF (serta penolakan `GET`/CSRF tidak valid) + uji manual klik tombol **Logout** → sesi terhapus dan diarahkan ke `public/login.php` |
| AC-10 | Uji manual di browser: setelah logout, tekan tombol *Back* → halaman terproteksi tidak terbuka tanpa login ulang (dilengkapi bukti header `Cache-Control: no-store`) |
| AC-11 | Test otomatis & hasil query `SELECT username, password FROM user;` yang menunjukkan nilai password berupa hash, bukan teks biasa |
| AC-12 | Test unit helper `current_user()` untuk pencatatan `iduser`/`createdby` transaksi *(verifikasi penuh dengan tabel `transaction_group` dilakukan saat fitur Transaksi selesai)* |
| AC-13 | Screenshot halaman `public/login.php` menunjukkan judul **Login — Daging Ayam Berkah** dan tidak adanya tautan registrasi, lupa password email/OTP, atau login eksternal |
| AC-14 | Test otomatis dengan akun uji lokal `status = 'nonaktif'` + uji manual & screenshot pesan bahwa akun tidak aktif dan diminta menghubungi admin |
| AC-15 | Test otomatis dengan simulasi `last_activity` > 1800 detik + uji manual verifikasi pengalihan ke `public/login.php` |
| AC-16 | Test otomatis `validate_new_password()` menolak input `< 8` karakter *(verifikasi penuh lewat form admin dilakukan saat fitur Kelola Akun Pengguna selesai)* |

## Keputusan teknis yang disetujui

1. **Lingkungan lokal:** XAMPP di Windows (Apache + MySQL/MariaDB bawaan XAMPP). Versi PHP dan MySQL/MariaDB yang terpasang dicatat saat implementasi.
2. **Nama database lokal:** `db_daging_ayam_berkah`.
3. **Sumber Bootstrap:** Dimuat lewat CDN.
4. **Alat pengujian otomatis:** Skrip PHP CLI `tests/auth_test.php` (tanpa PHPUnit dan tanpa Composer).
5. **Halaman stub & cakupan `AC-12`/`AC-16`:** Halaman stub dipakai untuk menguji `AC-7` dan `AC-8`. `AC-12` dan `AC-16` diuji di level helper pada fitur login, lalu diverifikasi penuh saat fitur Transaksi dan Kelola Akun Pengguna selesai.
6. **Metode logout:** Form tombol `POST` dengan perlindungan CSRF, bukan link `GET` biasa.
7. **Keamanan data awal:** `database/seed.sql` hanya berisi data awal 3 peran (`admin`, `kasir`, `pemilik`). Akun uji (`admin`, `kasir`, `pemilik`, `nonaktif`) dibuat lokal saja dan tidak di-commit.
8. **Programmer penyetuju:** **Septiadi Nugroho** (29 Desember 2026).
