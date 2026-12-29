# Intent: Login dan Pembatasan Akses Peran

- **Penulis:** Septiadi Nugroho
- **Status:** disetujui
- **Disetujui oleh:** Zakaria Ilham, 29 Desember 2026

## Masalah

Saat ini pencatatan penjualan di **Daging Ayam Berkah** masih dilakukan secara manual dan belum memiliki pembatasan akses. Tanpa fitur login, siapa pun yang membuka sistem dapat melihat maupun mengubah data penjualan, stok, dan harga. Selain itu, tidak ada pembedaan hak akses antara **admin**, **kasir**, dan **pemilik**, sehingga sulit melacak siapa yang menginput atau mengubah transaksi. Masalah ini diketahui dari pengamatan langsung dan wawancara dengan pemilik usaha.

## Hasil yang diinginkan

Setelah fitur login tersedia, pengguna diharapkan dapat:

1. Masuk ke sistem menggunakan username dan password akun masing-masing.
2. Diarahkan ke halaman dashboard sesuai perannya (**admin**, **kasir**, atau **pemilik**) setelah berhasil login.
3. Melihat menu yang menyesuaikan hak akses peran yang sedang login.
4. Menerima pesan kesalahan dan tetap berada di halaman login jika username atau password salah.
5. Keluar (logout) dari sistem dengan aman.
6. Diarahkan kembali ke halaman login apabila belum login dan mencoba membuka halaman lain.

### Ukuran sukses

Fitur login dianggap berhasil jika:

1. Admin, kasir, dan pemilik masing-masing dapat login dengan akunnya dan masuk ke dashboard sesuai perannya.
2. Menu dan halaman yang tampil sesuai hak akses peran, dan pengguna tidak dapat membuka halaman di luar hak aksesnya meskipun mengetik alamatnya secara langsung.
3. Login dengan password salah ditolak dan memunculkan pesan kesalahan.
4. Pengguna yang belum login tidak dapat mengakses halaman selain halaman login.
5. Logout berhasil mengakhiri sesi, dan tombol kembali pada browser tidak dapat membuka halaman sebelumnya tanpa login ulang.
6. Dalam pemakaian sehari-hari di Daging Ayam Berkah, setiap transaksi tercatat atas nama kasir yang sedang login.

## Pengguna dan sistem yang terdampak

Pengguna fitur login terdiri dari tiga peran:

- **Admin:** memiliki akses penuh ke seluruh sistem, termasuk mengelola data produk, stok, harga, transaksi, laporan, dan akun pengguna.
- **Kasir:** hanya boleh menginput transaksi penjualan, melihat stok dan harga produk, serta mencetak nota. Kasir tidak boleh mengubah harga, menghapus data, mengelola akun pengguna, atau melihat laporan keuangan keseluruhan.
- **Pemilik:** boleh melihat dashboard, laporan penjualan, dan stok untuk memantau usaha, tetapi tidak menginput transaksi harian.

Pengguna yang belum login tidak boleh mengakses halaman apa pun selain halaman login. Fitur ini berdampak pada seluruh halaman sistem (sebagai gerbang masuk dan pembatas hak akses), navigasi/menu per peran, dashboard masing-masing peran, serta pencatatan pelaku pada transaksi.

## Batasan

- Akun pengguna hanya dibuat oleh **admin**; tidak ada registrasi akun mandiri oleh pengguna.
- Tidak ada fitur lupa password lewat email atau OTP; jika pengguna lupa password, admin yang mengatur ulang password-nya.
- Tidak ada login menggunakan akun eksternal seperti Google atau media sosial.
- Password tidak boleh disimpan sebagai teks biasa; harus disimpan dalam bentuk terenkripsi (hash).
- Satu akun hanya memiliki satu peran: **admin**, **kasir**, atau **pemilik**.
- Fitur ini hanya mencakup login, logout, dan pembatasan akses berdasarkan peran. Pengelolaan data produk, stok, dan transaksi dikerjakan pada fitur masing-masing, bukan di dalam fitur login.

## Pertanyaan terbuka

1. Di `README.md`, peran anggota kelompok saat ini tertulis **admin, kurir, dan pembeli**, sedangkan peran pengguna fitur login pada dokumen ini adalah **admin, kasir, dan pemilik**. Perlu dipastikan apakah perbedaan ini memang disengaja (peran kelompok vs peran sistem) atau `README.md` perlu diselaraskan.
2. Apakah perlu aturan keamanan tambahan pada login (misalnya panjang minimal password, batas percobaan login gagal, atau batas waktu sesi otomatis keluar saat tidak aktif)?
3. Selain mencatat kasir pada transaksi penjualan, apakah pelacakan siapa yang mengubah data juga dibutuhkan untuk perubahan stok dan harga pada tahap ini atau pada fitur terpisah?
4. Siapa yang akan bertindak sebagai *product owner* untuk menyetujui dokumen ini?
