# Master Test Cases — Closet Girls ThriftShop (Sprint 4)

| ID | Modul | Skenario Pengujian | Ekspektasi Hasil |
|---|---|---|---|
| `TC-01` | Navigasi & Header | Klik menu `Koleksi`, `Mix & Match`, `Tentang`, `Cara pesan`, cek status sesi (`Hai, queen` / `Keluar`), dan tombol `Keranjang` | Navigasi/gulir ke bagian atau halaman tujuan berjalan lancar dan *header* tampil rapi. |
| `TC-02` | Hero & Katalog Koleksi | Periksa bagian *hero*, *countdown*, filter kategori & ukuran, serta kartu produk *thrift* | Informasi produk (ukuran, kondisi, harga `Rp...`, favorit, tambah ke keranjang) tampil jelas dan responsif. |
| `TC-03` | Mix & Match | Padukan atasan dan bawahan lalu cek total *outfit* | Atasan dan bawahan tampil berdampingan serta `Total outfit` terhitung sesuai item terpilih. |
| `TC-04` | Keranjang & Struk Thrift | Buka `Keranjang` dengan item terpilih lalu cek daftar barang, tombol `x`, dan `STRUK THRIFT` | Barang tampil lengkap, jumlah pcs dan subtotal/total terhitung benar, ongkir tertera dihitung admin, dan tombol `Checkout` tampil. |
| `TC-05` | Form Checkout | Lanjut ke `Checkout`, cek ringkasan item & subtotal, isi `Nama penerima`, `Nomor WhatsApp`, `Alamat lengkap`, dan `Cara bayar` | Ringkasan item & subtotal cocok dengan keranjang, seluruh field input berfungsi, dan tombol `Kembali` serta `Kirim pesanan` tersedia. |
| `TC-06` | Konfirmasi Pesan WhatsApp | Klik `Kirim pesanan` lalu periksa ringkasan pesan dan tombol WhatsApp | Kode pesanan (`CG...`), daftar item, subtotal, metode pembayaran, nama, dan WhatsApp tampil di *preview* pesan beserta tombol `Buka aplikasi` dan `Lanjutkan ke WhatsApp Web`. |
| `TC-07` | Tentang, Cara Pesan & FAQ | Tinjau *Tentang Closet Girls*, *Kamus thrift*, *Kenapa thrift*, *Cara pesan*, dan *Pertanyaan umum* | Seluruh bagian informasi tampil lengkap dan daftar pertanyaan umum dapat dibuka/diinteraksikan. |
