# RD-03: Hybrid Design System V2

**Status:** menunggu persetujuan Product Owner. RD-04 belum dimulai.

> Warna dan logo di dokumen ini digantikan oleh [RD-03.1](../rd-03.1/README.md). Struktur, tipografi, ruang, dan kepadatan tetap berlaku.

Karakter Deep Forest & Lime, UX dari arah B, dan efisiensi arah A sekarang menjadi token dan komponen native. Setiap layar contoh disusun dari komponen yang sama.

![Layar mobile](board-1-mobile.png)

## Isi

| Hasil | Lokasi |
|---|---|
| File desain | [`Hi-Ve-V2-Exploration.figcraft`](../../../Hi-Ve-V2-Exploration.figcraft), empat halaman berawalan `V2 ·` |
| Pustaka komponen | [components.md](components.md): 48 komponen, 252 varian, 43 ikon |
| Spesifikasi token | [tokens.md](tokens.md) |
| Laporan validasi | [validation.md](validation.md) |
| Layar representatif | [Mobile](board-1-mobile.png), [tablet dan desktop](board-2-tablet-desktop.png) |
| Uji ketahanan | [320 px](board-3-320px.png), sisanya di [`screenshots`](screenshots) dengan awalan `U` |

## Keputusan yang dibutuhkan

1. **Apakah Design System V2 ini disetujui sebagai dasar RD-04?**
2. **Bolehkah target baris tabel desktop tetap 36 px?** Semua aksi operasional minimal 48 px. Baris tabel mode Compact hanya 36 px agar banyak SKU terlihat, dan hanya cocok untuk mouse. Pada tablet, tabel harus memakai Comfortable (52 px) atau Touch (64 px).
3. **Pertanyaan RD-02 masih terbuka:** katalog tanpa pencarian (K1), daftar keputusan Owner (K2), dan kembalian saat server belum menjawab.

## Yang berubah dari RD-02

- **Harga selalu lengkap.** Tampilan ringkas RD-02 menulis `58 rb`. Sekarang `Rp58.000`. Akibatnya, katalog dengan harga di atas Rp9.999.999 turun dari 3 kolom menjadi 2 kolom di ponsel.
- **Ukuran huruf turun dari 26 menjadi 9.**
- **Tiga kepadatan dari satu komponen.** Compact, Comfortable, dan Touch hanya mengganti mode variabel.
- **Panel gelap tanpa varian khusus.** Komponen mengikuti permukaan tempatnya dipasang, di Light maupun Dark.
- **Tidak khusus madu.** Kartu diuji dengan pakaian, bahan bangunan, elektronik, pangan, dan barang tanpa foto.
- **Tabel lokasi dibatasi 6 kolom** pada lebar 1440 px. Lokasi lain dipilih lewat pemilih lokasi.

## Ketergantungan kontrak

K1–K10 dari [RD-02](../rd-02/README.md#ketergantungan-kontrak) tetap berlaku. Komponennya tersedia, tetapi datanya belum tentu.

| ID | Yang belum tersedia | Komponen terkait | Tanpa perubahan backend |
|---|---|---|---|
| K1 | Menjelajah katalog dan kategori | Product card, Product tile, Filter chip | Mulai dari pencarian, pindai, dan produk terakhir |
| K2 | Daftar retur dan koreksi yang menunggu | Decision card, Decision row | Hanya nontunai tertunda yang bisa didaftar |
| K3 | Harga banyak SKU sekaligus | Product card, Product tile | Harga dimuat bertahap |
| K4 | Kode batch untuk kasir | Batch option, Cart line, Task header | Kasir hanya melihat UUID, tidak layak pakai |
| K5 | Pilihan batch saat offline | Cart line `Needs batch` | Batch harus dipilih sebelum koneksi putus |
| K6 | Daftar dan detail transfer untuk petugas | Task header, Quantity equation | Petugas tidak bisa membuka tugas dari aplikasi |
| K7 | Menolak retur | Decision card `Kind=Return` | Varian retur tidak punya tombol **Tolak** |
| K8 | Alasan khusus saat batch kurang | Cart line `Insufficient` | Aplikasi memuat ulang saldo lalu menyimpulkan |
| K9 | Stok per lokasi dengan urutan dan filter | Stock cell, Location header | Aplikasi memuat semua halaman dan menyusunnya sendiri |
| K10 | Foto produk | Product media | Pakai `Media=Initials` atau `Media=None` |

Data pada semua layar adalah simulasi.
