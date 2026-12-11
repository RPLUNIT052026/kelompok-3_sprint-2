# Test Execution Log — Closet Girls ThriftShop (Sprint 4)

Lingkungan uji: Web aplikasi **Closet Girls** (`https://rplunit052026.github.io/kelompok-3_sprint-2/`) pada browser desktop.

| ID | Modul | Status | Hasil Aktual | Bukti |
|---|---|---|---|---|
| `TC-01` | Navigasi & Header | `PASS` | Menu `Koleksi`, `Mix & Match`, `Tentang`, `Cara pesan`, sapaan `Hai, queen` + `Keluar`, dan tombol `Keranjang` tampil dan berjalan baik. | Screenshot tampilan beranda & bagian halaman (`Testing/dokumentasi/`) |
| `TC-02` | Hero & Katalog Koleksi | `PASS` | *Hero* *"Baju bekas, gaya baru!"*, *countdown*, filter kategori & ukuran, serta kartu item *thrift* tampil jelas. | Screenshot katalog & produk (`Testing/dokumentasi/`) |
| `TC-03` | Mix & Match | `PASS` | Fitur *Mix & Match* menampilkan padanan atasan & bawahan beserta `Total outfit` (`Rp155.000` pada contoh uji) dan tombol aksi. | Screenshot *Mix & Match* (`Testing/dokumentasi/`) |
| `TC-04` | Keranjang & Struk Thrift | `PASS` | Keranjang menampilkan 2 item (`Kemeja Biru + Outer Stripe` `Rp70.000` dan `Jeans Wide Leg Highwaist` `Rp85.000`), tombol hapus `x`, `STRUK THRIFT` (`2 pcs`, `Subtotal Rp155.000`, `Ongkir dihitung admin`, `TOTAL* Rp155.000`), catatan reservasi, dan tombol `Checkout`. | Screenshot keranjang & struk (`Testing/dokumentasi/`) |
| `TC-05` | Form Checkout | `PASS` | Halaman/form `Checkout` menampilkan ringkasan item & subtotal (`Rp155.000`), input `Nama penerima`, `Nomor WhatsApp`, `Alamat lengkap`, pilihan `Cara bayar` (`E-wallet (DANA/OVO/GoPay)`), serta tombol `Kembali` dan `Kirim pesanan`. | Screenshot form *checkout* (`Testing/dokumentasi/`) |
| `TC-06` | Konfirmasi Pesan WhatsApp | `PASS` | Setelah `Kirim pesanan`, tampilan konfirmasi menampilkan tujuan WhatsApp, format pesan otomatis (`Pesanan baru CG7135960 ...`), rincian item, subtotal, metode bayar, nama, dan WhatsApp pembeli, serta tombol `Buka aplikasi` dan `Lanjutkan ke WhatsApp Web`. | Screenshot konfirmasi WhatsApp (`Testing/dokumentasi/`) |
| `TC-07` | Tentang, Cara Pesan & FAQ | `PASS` | Bagian *Tentang Closet Girls*, *Kata-kata thrift*, *Kamus thrift*, *Kenapa thrift*, *Cara pesan*, dan *Pertanyaan umum* tampil rapi dan berjalan baik. | Screenshot informasi & FAQ (`Testing/dokumentasi/`) |

## Ringkasan Hasil
- Total skenario: `7`
- `PASS`: `7`
- `FAIL`: `0`
- `BLOCKED`: `0`
