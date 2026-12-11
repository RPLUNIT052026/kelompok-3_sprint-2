# Laporan Akhir Sprint 4 — Closet Girls ThriftShop
**System Testing, Validation, Refinement & Demonstration (`Sprint 4`)**

**Repository:** `RPLUNIT052026/kelompok-3_sprint-2` (branch `main`)  
**URL Web:** `https://rplunit052026.github.io/kelompok-3_sprint-2/`  
**Proyek:** Closet Girls ThriftShop (Kelompok 3)

---

## 1. Ringkasan Eksekutif & Pencapaian Sprint 4

**Tujuan Sprint 4** adalah menguji, memvalidasi, serta mendokumentasikan seluruh alur utama aplikasi web **Closet Girls ThriftShop** yang telah di-*hosting* di GitHub Pages—mulai dari beranda dan navigasi, katalog & filter produk *thrift*, *Mix & Match* *outfit*, keranjang belanja & *STRUK THRIFT*, formulir *checkout*, pembuatan format pesanan ke WhatsApp (`CG...`), hingga bagian informasi (*Tentang Closet Girls*, *Kamus thrift*, *Kenapa thrift*, *Cara pesan*) dan *Pertanyaan umum* (FAQ).

### Ringkasan Capaian Utama
- **Pengujian Alur Menyeluruh (`7/7 PASS`):** Seluruh 7 skenario uji utama (`TC-01` s.d. `TC-07`) pada `Sprint 4/test-cases/TEST-CASES-MASTER.md` telah diuji dan dicatat di `Sprint 4/test-results/TEST-EXECUTION-LOG.md` dengan hasil **`7 PASS / 0 FAIL / 0 BLOCKED`**.
- **Validasi Alur Belanja hingga WhatsApp:** Alur penambahan/penghapusan item di keranjang (`2 barang, semuanya 1 of 1`), perhitungan `STRUK THRIFT` (`Subtotal Rp155.000`, `Ongkir dihitung admin`, `TOTAL* Rp155.000`), pengisian data pembeli di *Checkout*, serta pembentukan pesan otomatis (`Pesanan baru CG7135960 ...`) menuju WhatsApp (`Buka aplikasi` / `Lanjutkan ke WhatsApp Web`) berjalan sesuai ekspektasi.
- **Dokumentasi & Panduan Demonstrasi Siap Pakai:** Dokumen rencana Sprint 4, skenario uji, log eksekusi, catatan temuan/konfigurasi (`BUG-REPORT.md`), dan panduan demonstrasi (`DEMO-CHECKLIST.md`) telah disusun agar mudah ditelusuri dan dipresentasikan ulang.
- **Transparansi Konfigurasi & Batasan Sistem:** Nomor WhatsApp tujuan pada layar konfirmasi pesanan (`+62 812-3456-7890`) dicatat sebagai nomor *placeholder* yang akan diganti ke nomor admin resmi, serta batasan alur konfirmasi manual/ongkir oleh admin disampaikan secara jujur.

---

## 2. Evaluasi Kriteria Penerimaan (`AC-01` s.d. `AC-05`)

| ID | Kriteria Penerimaan | Status | Ringkasan Evaluasi & Bukti |
|---|---|---|---|
| **AC-01** | Seluruh alur utama web diuji dan terdokumentasi | **TERPENUHI** *(7/7 PASS)* | Navigasi & *header*, *hero* + *countdown*, katalog & filter, *Mix & Match*, keranjang & *STRUK THRIFT*, *checkout*, *preview* pesan WhatsApp, serta *Tentang/Cara pesan/FAQ* telah diuji dan tercatat di `TEST-EXECUTION-LOG.md`. |
| **AC-02** | Perhitungan subtotal/total & format pesan `CG...` akurat | **TERPENUHI** | Pada skenario uji keranjang dan *checkout*, dua item (`Kemeja Biru + Outer Stripe` `Rp70.000` dan `Jeans Wide Leg Highwaist` `Rp85.000`) menghasilkan subtotal `Rp155.000` dengan keterangan ongkir dihitung admin dan termuat pada teks pesanan `CG7135960`. |
| **AC-03** | Tampilan antarmuka, produk, ikon & navigasi berjalan baik | **TERPENUHI** | Seluruh bagian halaman tampil rapi, kartu produk menampilkan ukuran, kondisi, harga, tombol favorit, dan `Tambah ke keranjang`, serta navigasi dan tombol aksi merespons dengan baik. |
| **AC-04** | Rencana penggantian nomor WA & batasan sistem tercatat | **TERPENUHI** | Nomor *placeholder* `+62 812-3456-7890` tercatat di `BUG-REPORT.md` untuk diganti ke nomor admin resmi, beserta catatan bahwa barang di keranjang belum tereservasi sebelum konfirmasi/checkout dan ongkir dihitung admin. |
| **AC-05** | Dokumentasi Sprint 4 & panduan demo dapat diulang | **TERPENUHI** | Seluruh dokumen Sprint 4 tersusun terstruktur di folder `Sprint 4/` dan `DEMO-CHECKLIST.md` siap dijadikan urutan presentasi. |

---

## 3. Rekapitulasi Hasil Pengujian

| Area / Modul | Kode Uji | Hasil | Ringkasan Temuan |
|---|---|---|---|
| Navigasi, Header & Sesi | `TC-01` | `PASS` | Menu `Koleksi`, `Mix & Match`, `Tentang`, `Cara pesan`, sapaan `Hai, queen` + `Keluar`, dan tombol `Keranjang` tampil dan berfungsi. |
| Hero & Katalog Koleksi | `TC-02` | `PASS` | *Hero* *"Baju bekas, gaya baru!"*, *countdown*, filter kategori & ukuran, serta kartu item *thrift* tampil jelas. |
| Mix & Match | `TC-03` | `PASS` | Pemaduan atasan dan bawahan serta kalkulasi `Total outfit` (`Rp155.000` pada contoh uji) berjalan baik. |
| Keranjang & Struk Thrift | `TC-04` | `PASS` | Daftar item (*1 of 1*), tombol hapus `x`, `STRUK THRIFT` (`2 pcs`, `Subtotal Rp155.000`, `Ongkir dihitung admin`, `TOTAL* Rp155.000`), catatan reservasi, dan tombol `Checkout` tampil sesuai. |
| Form Checkout | `TC-05` | `PASS` | Ringkasan item & subtotal (`Rp155.000`), input `Nama penerima`, `Nomor WhatsApp`, `Alamat lengkap`, `Cara bayar`, serta tombol `Kembali` dan `Kirim pesanan` berfungsi. |
| Integrasi Pesan WhatsApp | `TC-06` | `PASS` | Format pesan otomatis (`Pesanan baru CG7135960 ...`) memuat item, subtotal, metode pembayaran, data pembeli, serta tombol `Buka aplikasi` dan `Lanjutkan ke WhatsApp Web`. |
| Tentang, Cara Pesan & FAQ | `TC-07` | `PASS` | Bagian *Tentang Closet Girls*, *Kata-kata thrift*, *Kamus thrift*, *Kenapa thrift*, 5 langkah *Cara pesan*, dan *Pertanyaan umum* tampil lengkap. |

**Total Eksekusi:** `7` skenario | **`7 PASS / 0 FAIL / 0 BLOCKED`**.

---

## 4. Catatan Temuan, Konfigurasi & Rencana Tindak Lanjut

Tidak ditemukan bug fungsional penghambat pada alur utama yang diuji. Catatan konfigurasi dan penyempurnaan lanjutan dicatat pada `Sprint 4/bug-reports/BUG-REPORT.md`:
- **Penggantian Nomor WhatsApp Admin (`NOTE-01`):** Nomor `+62 812-3456-7890` pada layar konfirmasi WhatsApp masih berupa nomor uji/*placeholder* dan akan diperbarui ke nomor WhatsApp admin resmi **Closet Girls** pada *source code* sebelum/saat operasional penuh.
- **Kebersihan Layar Dokumentasi (`NOTE-02`):** Beberapa *screenshot* pengujian menampilkan *watermark* *"Activate Windows"* di sudut kanan bawah; disarankan memakai layar bersih tanpa *watermark* untuk dokumentasi presentasi final bila diperlukan.

---

## 5. Batasan Sistem & Catatan Operasional

1. **Konfirmasi Pesanan & Perhitungan Ongkir via Admin/WhatsApp:** Aplikasi menghasilkan ringkasan pesanan (`CG...`) beserta tombol untuk membuka WhatsApp (`Buka aplikasi` / `Lanjutkan ke WhatsApp Web`), sedangkan perhitungan ongkos kirim dan konfirmasi akhir transaksi/pembayaran (`Transfer bank`, `E-wallet (DANA/OVO/GoPay)`, `COD`) dilakukan oleh admin.
2. **Ketersediaan Stok Unik (*1 of 1*):** Setiap item *thrift* bersifat *1 of 1* dan barang di dalam keranjang belum dikunci/direservasi secara otomatis sebelum proses konfirmasi/checkout selesai.
3. **Penyimpanan & Hosting Statis:** Aplikasi di-*hosting* sebagai web statis di GitHub Pages (`https://rplunit052026.github.io/kelompok-3_sprint-2/`), sehingga pengelolaan stok dinamis multi-pengguna atau basis data terpusat di luar alur *client-side* saat ini merupakan area pengembangan lanjutan bila dibutuhkan.
