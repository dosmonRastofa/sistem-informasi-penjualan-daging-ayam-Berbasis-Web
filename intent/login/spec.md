# Spec: Login dan Pembatasan Akses Peran

- **Intent:** [intent.md](intent.md)
- **Status:** disetujui
- **Disetujui oleh:** Zakaria Ilham, 29 Desember 2026

## Rujukan rancangan

Gambar di `design/` tetap dipakai sebagai rujukan awal dari template dan tidak digambar ulang sekarang. Penyesuaian ke web **Daging Ayam Berkah** dan peran **admin, kasir, pemilik** mengikuti dokumen ini.

| Jenis | Gambar | Bagian yang dipakai |
|---|---|---|
| Use case | [use-case.jpg](../../design/use-case/use-case.jpg) | Aktor dan relasi use case `Login`, `Dashboard`, `Logout`, serta navigasi menu (disesuaikan dari *Super Admin / Administrator / Kasir* menjadi *admin / kasir / pemilik*, dan dari aplikasi Android menjadi web) |
| ERD | [erd.png](../../design/erd/erd.png) | Tabel `user` (`idgroup` sebagai satu-satunya sumber peran), `group`, dan `transaction_group` (`iduser`, `createdby`) untuk pencatatan pelaku transaksi. Tabel `user_group` tidak dipakai. |
| Sequence | [01-login.jpg](../../design/sequence/01-login.jpg) | Alur autentikasi: pengguna → halaman login → pemeriksaan data pengguna → validasi → dashboard (disesuaikan ke web dan peran *admin, kasir, pemilik*) |
| Mockup | [01-login.png](../../design/mockup/01-login.png) | Elemen layar login: logo, judul diganti menjadi **Login — Daging Ayam Berkah**, input `Username`, input `Password`, area pesan kesalahan, dan tombol `Login` (diadaptasi ke tampilan web responsif, bukan bingkai ponsel Android) |

## Alur utama

### A. Login berhasil (diadaptasi dari sequence diagram untuk web)

1. Pengguna yang belum login membuka halaman web sistem; jika alamat yang dituju bukan halaman login, sistem mengarahkannya ke halaman login.
2. Pengguna melihat halaman login berbasis web berjudul **Login — Daging Ayam Berkah** yang menampilkan logo, input **Username**, input **Password** (tersembunyi/masking), area pesan kesalahan (saat ada penolakan), dan tombol **Login**.
3. Pengguna mengisi username dan password lalu menekan tombol **Login**.
4. Sistem memvalidasi bahwa kedua isian tidak kosong, mencari akun pengguna berdasarkan username unik, memastikan akun berstatus `aktif`, dan memverifikasi password terhadap nilai terenkripsi (hash).
5. Jika valid, sistem membuat sesi login yang menyimpan identitas pengguna dan satu perannya (`admin`, `kasir`, atau `pemilik` dari `user.idgroup`). Sesi berakhir otomatis setelah **30 menit tidak aktif**.
6. Sistem mengarahkan pengguna ke halaman dashboard sesuai perannya:
   - **admin** → dashboard admin dengan menu penuh (produk, stok, harga, transaksi, laporan, akun pengguna).
   - **kasir** → dashboard kasir dengan menu terbatas (transaksi penjualan, lihat stok dan harga produk, cetak nota).
   - **pemilik** → dashboard pemilik dengan menu pemantauan (dashboard, laporan penjualan, lihat stok).
7. Saat kasir melakukan transaksi penjualan, sistem mencatat identitas kasir yang sedang login sebagai pelaku transaksi.

### B. Logout

1. Pengguna yang sedang login memilih aksi **Logout**.
2. Sistem mengakhiri sesi login pengguna secara penuh.
3. Sistem mengarahkan pengguna kembali ke halaman login.
4. Halaman terproteksi tidak dapat dibuka kembali melalui tombol *Back* di browser tanpa login ulang.

### C. Pembatasan akses halaman per peran

1. Setiap kali pengguna meminta halaman selain halaman login (termasuk mengetik URL secara langsung), sistem memeriksa status sesi login dan batas tidak aktif 30 menit terlebih dahulu.
2. Jika pengguna sudah login dan sesinya masih aktif, sistem memeriksa apakah peran pengguna diizinkan membuka halaman tersebut.
3. Jika diizinkan, halaman dan menu yang sesuai peran ditampilkan.
4. Jika tidak diizinkan, sistem menampilkan halaman **"Akses Ditolak"** tanpa menampilkan isi maupun data halaman tersebut.

## Alur gagal

- **Username atau password kosong:** Sistem menolak proses login, menampilkan pesan peringatan pada halaman login, dan pengguna tetap berada di halaman login.
- **Username tidak ditemukan atau password salah:** Sistem menolak proses login, menampilkan pesan kesalahan umum (tidak membocorkan apakah username atau password yang salah), dan pengguna tetap berada di halaman login tanpa membuat sesi.
- **Akun berstatus `nonaktif`:** Sistem menolak proses login tanpa membuat sesi, menampilkan pesan bahwa akun tidak aktif dan pengguna diminta menghubungi admin, lalu pengguna tetap berada di halaman login.
- **Belum login atau sesi berakhir (30 menit tidak aktif) saat mengakses halaman lain:** Sistem menolak akses halaman tersebut dan mengarahkan pengguna ke halaman login.
- **Sudah login tetapi mengakses halaman di luar hak akses peran (termasuk mengetik URL langsung):** Sistem menolak akses dan menampilkan halaman **"Akses Ditolak"** (bukan dialihkan diam-diam ke dashboard), tanpa menampilkan isi maupun data halaman yang diminta.
- **Menekan tombol *Back* di browser setelah logout:** Sistem tidak boleh menampilkan ulang konten halaman terproteksi dari cache/riwayat; pengguna harus diminta login ulang.
- **Koneksi ke server atau basis data gagal:** Sistem tidak membuat sesi login, menampilkan pesan kegagalan yang ramah pengguna, dan pengguna tetap berada di halaman login.

## Data

| Isian di layar / data sistem | Tabel dan kolom di ERD | Aturan |
|---|---|---|
| Input `Username` | `user.username` (`varchar(200)`) | Wajib diisi dan **wajib unik**; dipakai untuk mencari akun pengguna. |
| Input `Password` | `user.password` (`varchar(300)`) | Wajib diisi; ditampilkan tersamar di layar; tidak boleh disimpan atau dibandingkan sebagai teks biasa (wajib memakai hash); panjang **minimal 8 karakter** saat pembuatan atau reset password oleh admin. |
| Tombol `Login` | — | Memicu validasi input dan autentikasi. |
| Logo dan judul halaman | — | Judul halaman adalah **Login — Daging Ayam Berkah** (bukan `Login Administrator`), dipakai bersama oleh peran `admin`, `kasir`, dan `pemilik`. |
| Area pesan kesalahan | — | Wajib ada pada halaman login untuk menampilkan peringatan isian kosong, login gagal, atau akun nonaktif. |
| Identitas pengguna (sesi) | `user.iduser` (`int(11)`), `user.name` (`varchar(200)`) | Disimpan di sesi setelah login berhasil; sesi berakhir setelah **30 menit tidak aktif**. Dipakai untuk tampilan pengguna dan pencatatan pelaku transaksi. |
| Status akun | `user.status` (`enum('nonaktif','aktif')`) | Hanya akun berstatus `aktif` yang boleh login. Akun `nonaktif` ditolak dengan pesan hubungi admin. |
| Peran pengguna | `user.idgroup` (`int(11)`) → `group.group_name` (`varchar(200)`) | Satu akun hanya memiliki satu peran: `admin`, `kasir`, atau `pemilik`. Tabel `user_group` **tidak dipakai**. |
| Identitas kasir pada transaksi | `transaction_group.iduser` (`int(11)`), `transaction_group.createdby` (`varchar(200)`) | Diisi otomatis dari akun kasir yang sedang login saat transaksi dibuat. |
| Kolom yang tidak dipakai fitur login | `user.email`, `transaction_group.session`, tabel `user_group` | `user.email` tidak dipakai untuk login; `transaction_group.session` bukan sesi login web; `user_group` tidak dipakai. |

## Kriteria penerimaan

| Kode | Kondisi atau aksi | Hasil yang diharapkan |
|---|---|---|
| AC-1 | Pengguna dengan akun **admin** aktif memasukkan username dan password yang benar lalu menekan `Login` | Login berhasil, sesi dibuat dengan peran `admin`, pengguna diarahkan ke dashboard admin, dan menu penuh tampil. |
| AC-2 | Pengguna dengan akun **kasir** aktif memasukkan username dan password yang benar lalu menekan `Login` | Login berhasil, sesi dibuat dengan peran `kasir`, pengguna diarahkan ke dashboard kasir, dan hanya menu kasir (transaksi penjualan, lihat stok/harga, cetak nota) yang tampil. |
| AC-3 | Pengguna dengan akun **pemilik** aktif memasukkan username dan password yang benar lalu menekan `Login` | Login berhasil, sesi dibuat dengan peran `pemilik`, pengguna diarahkan ke dashboard pemilik, dan hanya menu pemantauan (dashboard, laporan penjualan, stok) yang tampil. |
| AC-4 | Pengguna mengosongkan username, password, atau keduanya lalu menekan `Login` | Login ditolak, pesan peringatan tampil, dan pengguna tetap di halaman login tanpa sesi baru. |
| AC-5 | Pengguna memasukkan username tidak terdaftar atau password salah lalu menekan `Login` | Login ditolak, pesan kesalahan umum muncul (tidak menyebut bagian mana yang salah), dan pengguna tetap di halaman login tanpa sesi baru. |
| AC-6 | Pengguna yang belum login mengetik langsung alamat halaman selain halaman login | Akses ditolak dan pengguna diarahkan ke halaman login. |
| AC-7 | Pengguna dengan peran **kasir** mencoba membuka langsung alamat halaman di luar hak aksesnya (misalnya ubah harga, hapus data, kelola akun pengguna, atau laporan keuangan keseluruhan) | Sistem menampilkan halaman **"Akses Ditolak"** dan data halaman tersebut tidak ditampilkan atau diubah. |
| AC-8 | Pengguna dengan peran **pemilik** mencoba membuka langsung alamat halaman input transaksi harian atau kelola akun pengguna | Sistem menampilkan halaman **"Akses Ditolak"** dan pemilik tidak dapat menginput transaksi maupun mengubah data. |
| AC-9 | Pengguna menekan **Logout** | Sesi login berakhir dan pengguna diarahkan ke halaman login. |
| AC-10 | Setelah logout, pengguna menekan tombol *Back* di browser | Halaman sebelumnya yang terproteksi tidak dapat dibuka kembali tanpa login ulang. |
| AC-11 | Data akun pengguna diperiksa pada penyimpanan data | Password tidak tersimpan dalam bentuk teks biasa (tersimpan sebagai hash). |
| AC-12 | Kasir yang sedang login membuat transaksi penjualan (diverifikasi bersama fitur transaksi) | Transaksi tercatat atas nama/ID kasir yang sedang login. |
| AC-13 | Halaman login diperiksa | Judul yang tampil adalah **Login — Daging Ayam Berkah**, tidak ada tautan registrasi mandiri, lupa password email/OTP, maupun tombol login eksternal. |
| AC-14 | Akun berstatus `nonaktif` mencoba login (meskipun username dan password benar) | Login ditolak tanpa membuat sesi, dan muncul pesan bahwa akun tidak aktif serta diminta menghubungi admin. |
| AC-15 | Pengguna tidak aktif selama 30 menit lalu membuka halaman terproteksi atau mengirim permintaan | Sesi dianggap berakhir dan pengguna diarahkan kembali ke halaman login. |
| AC-16 | Admin membuat akun baru atau mengatur ulang password pengguna dengan panjang kurang dari 8 karakter | Sistem menolak penyimpanan password kurang dari 8 karakter (diverifikasi bersama fitur kelola akun pengguna). |

## Perlu perhatian

| Masalah | Keputusan | Diputuskan oleh |
|---|---|---|
| **Domain & platform di gambar `design/`:** `use-case.jpg` berjudul *POS Toko Hard Ground Berbasis Android*, `01-login.png` berupa wireframe ponsel Android, dan `erd.png` memakai prefix `u449499312_poshg`. | Gambar di `design/` tetap dipakai sebagai rujukan awal dari template dan tidak digambar ulang sekarang. Penyesuaian ke web **Daging Ayam Berkah** dan peran `admin`/`kasir`/`pemilik` mengikuti `spec.md` ini. | Zakaria Ilham, 29 Desember 2026 |
| **Perbedaan aktor/peran antar dokumen:** `use-case.jpg` dan `01-login.jpg` memakai *Super Admin, Administrator, Kasir*; `intent.md` memakai *admin, kasir, pemilik*; `README.md` sempat menulis *admin, kurir, pembeli*. | Peran sistem yang benar adalah **admin, kasir, pemilik**. `README.md` diperbaiki menjadi: M Gufron Assafii (`admin`), Septiadi Nugroho (`kasir`), Zakaria Ilham (`pemilik`). | Zakaria Ilham, 29 Desember 2026 |
| **Judul pada mockup `01-login.png`:** Tertulis `Login Administrator`, padahal satu halaman login dipakai oleh *admin, kasir, dan pemilik*. | Judul halaman login ditetapkan menjadi **"Login — Daging Ayam Berkah"**, bukan `Login Administrator`. | Zakaria Ilham, 29 Desember 2026 |
| **Kekurangan pada `01-login.jpg`, diagram Logout, dan mockup pesan error:** Sequence login belum memiliki cabang gagal, belum ada sequence logout, dan mockup belum memuat area pesan error. | Diagram sequence logout dan mockup pesan error tidak dibuat sekarang; alur logout dan pesan error mengikuti `spec.md` ini. | Zakaria Ilham, 29 Desember 2026 |
| **Relasi peran ganda di `erd.png`:** Tabel `user` memiliki kolom `idgroup`, tetapi ERD juga memiliki tabel `user_group`. | Skema peran memakai `user.idgroup` saja; tabel `user_group` tidak dipakai karena satu akun hanya memiliki satu peran. | Zakaria Ilham, 29 Desember 2026 |
| **Keunikan `user.username` tidak terlihat di ERD:** Kolom `username` belum ditandai unik. | `user.username` **wajib unik**. | Zakaria Ilham, 29 Desember 2026 |
| **Perilaku akun `user.status = 'nonaktif'`:** Belum diatur di `intent.md`. | Akun berstatus `nonaktif` ditolak saat login dengan pesan bahwa akun tidak aktif dan diminta menghubungi admin. **AC-14** berlaku. | Zakaria Ilham, 29 Desember 2026 |
| **Tampilan penolakan akses peran:** Dialihkan diam-diam atau halaman penolakan. | Pengguna yang membuka URL di luar hak aksesnya ditampilkan halaman **"Akses Ditolak"**, bukan dialihkan diam-diam. | Zakaria Ilham, 29 Desember 2026 |
| **Kebijakan keamanan iterasi pertama:** Panjang minimal password, timeout sesi, dan batas percobaan gagal. | Password minimal **8 karakter**, sesi login berakhir setelah **30 menit tidak aktif**. Batas percobaan login gagal dikerjakan nanti (diteruskan). | Zakaria Ilham, 29 Desember 2026 |
| **Kolom `user.email` dan `transaction_group.session`:** Belum jelas perannya pada login. | `user.email` tidak dipakai untuk login. `transaction_group.session` bukan sesi login web. | Zakaria Ilham, 29 Desember 2026 |
| **Penulis dan penyetuju dokumen:** Belum terisi. | Penulis intent: **Septiadi Nugroho**. Product owner: **Zakaria Ilham** (menyetujui `intent.md` dan `spec.md` pada 29 Desember 2026). | Zakaria Ilham, 29 Desember 2026 |

## Jawaban untuk pertanyaan terbuka di intent

1. **Perbedaan peran di `README.md` vs `intent.md`:** **Terjawab** — Peran yang benar adalah `admin`, `kasir`, dan `pemilik`. `README.md` sudah diperbaiki menyesuaikan ketiga peran tersebut.
2. **Aturan keamanan tambahan:** **Terjawab sebagian (sisanya diteruskan)** — Iterasi pertama menerapkan password minimal **8 karakter** dan batas tidak aktif sesi **30 menit**. Batas percobaan login gagal **diteruskan** ke iterasi berikutnya.
3. **Pelacakan pelaku perubahan pada data selain transaksi (stok dan harga):** **Diteruskan** — Dikerjakan pada fitur stok dan produk/harga masing-masing.
4. **Siapa yang menjadi *product owner*:** **Terjawab** — Penulis intent adalah **Septiadi Nugroho**, dan *product owner* yang menyetujui `intent.md` serta `spec.md` adalah **Zakaria Ilham** (29 Desember 2026).
