# Sistem Informasi Penjualan Daging Ayam Berbasis Web

Repo proyek kelompok untuk membangun **Sistem Informasi Penjualan Daging Ayam Berbasis Web** bersama **Antigravity** dengan aturan proyek di [`GEMINI.md`](GEMINI.md).

Alur pengembangan mengikuti [The AI-Native SDLC Playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook): setiap fitur dikerjakan secara berurutan mulai dari `intent.md` → `spec.md` → `plan.md`, lalu test, kode, dan review.

## Informasi Proyek

- **Nama usaha/toko:** daging ayam berkah
- **Mata kuliah / kelas:** rekayasa perangkat lunak
- **Tech stack:** PHP, MySQL, HTML, CSS, JavaScript, Bootstrap
- **Deskripsi singkat:** penjualan daging ayam berbasis web

## Anggota Kelompok

| Nama | NIM | Peran |
|---|---|---|
| M Gufron Assafii | 255211005 | admin |
| Septiadi Nugroho | 255211015 | kasir |
| Zakaria Ilham | 255211009 | pemilik |

## Isi Repo

| Lokasi | Isi |
|---|---|
| [`design/`](design/README.md) | Use case, architecture, ERD, sequence, dan mockup (sesuaikan dengan rancangan proyek kelompok) |
| [`intent/_template/`](intent/_template) | `intent.md`, `spec.md`, dan `plan.md` kosong beserta petunjuk pengisian |
| [`intent/contoh-nota-digital/`](intent/contoh-nota-digital) | Contoh pengisian `intent.md`, `spec.md`, dan `plan.md` dari template |
| [`GEMINI.md`](GEMINI.md) | Aturan proyek yang otomatis dibaca Antigravity |
| [`REVIEW.md`](REVIEW.md) | Aturan review kode |
| [`lessons.md`](lessons.md) | Catatan bug dan pelajarannya |

## Yang Diisi untuk Setiap Fitur

Salin folder `intent/_template/` menjadi `intent/<nama-fitur>/`, lalu kerjakan berurutan. Petunjuk pengisiannya ada di dalam file sebagai komentar `<!-- -->`, jadi buka lewat editor, bukan pratinjau.

| Urutan | File | Pertanyaan yang dijawab | Ditulis oleh | Disetujui oleh |
|---|---|---|---|---|
| 1 | `intent.md` | Apa masalahnya, dan hasil apa yang diinginkan? | Anggota kelompok, dibantu agent | Product owner |
| 2 | `spec.md` | Sistem harus berperilaku seperti apa? | Agent, dari `intent.md` dan `design/` | Product owner |
| 3 | `plan.md` | File apa yang berubah, dan bagaimana membuktikannya? | Agent, dikoreksi programmer | Programmer |
| 4 | Test dan kode | Apakah kriteria di spec terpenuhi? | Agent, diawasi programmer | Test harus lulus |
| 5 | Pull request | Ada bug, celah keamanan, atau yang tidak sesuai spec? | Agent memakai `REVIEW.md` | Teman satu tim |

Product owner adalah anggota tim yang mewakili kebutuhan usaha daging ayam berkah. Perannya boleh bergantian per fitur.

**Jangan menulis kode sebelum `intent.md` dan `spec.md` disetujui.** **Commit setiap file setelah disetujui, sebelum lanjut ke langkah berikutnya.** Riwayat commit menunjukkan apa yang dibuat agent dan apa yang dikoreksi kelompok.

Yang diisi saat ada bug: `lessons.md`.

## Prompt untuk Setiap Langkah

Ganti `nama-fitur` dengan nama folder fitur kelompok.

**1. Intent**

```text
Bantu aku menyusun intent/nama-fitur/intent.md. Ajukan pertanyaan satu per satu
tentang masalah, pengguna, hasil yang diinginkan, batasan, dan ukuran suksesnya.
Jangan menulis file sebelum pertanyaanmu selesai kujawab. Jangan membahas cara membuat kodenya.
```

**2. Spec**

```text
Baca intent/nama-fitur/intent.md dan gambar yang terkait di design/.
Tulis intent/nama-fitur/spec.md mengikuti bagian yang ada di file itu.
Kalau gambar saling bertentangan atau ada yang tidak jelas, tulis di "Perlu perhatian".
Jangan menebak dan jangan menulis kode.
```

**3. Plan**

```text
/plan Baca intent.md dan spec.md di intent/nama-fitur/. Buat rencana berisi file yang berubah,
urutan kerja, risiko, dan bukti. Setelah kusetujui, simpan ke intent/nama-fitur/plan.md.
```

**4. Test dan kode**

```text
Kerjakan intent/nama-fitur/plan.md. Tulis test dari kriteria penerimaan di spec.md lebih dulu,
pastikan gagal, lalu tulis kodenya sampai lulus. Jangan mengubah test supaya lulus.
```

**5. Review**

```text
Review perubahan di branch ini mengikuti REVIEW.md. Jangan mengubah kode.
```
