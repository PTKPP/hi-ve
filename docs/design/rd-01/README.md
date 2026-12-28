# RD-01: eksplorasi visual dan UX Hi-Ve V2

**Status:** menunggu Product Owner memilih arah. Belum ada modul lain yang dikembangkan.

- File desain: [`Hi-Ve-V2-Exploration.figcraft`](../../../Hi-Ve-V2-Exploration.figcraft)
- Papan utama: [`comparison-board.png`](comparison-board.png)
- Perbandingan per layar: [Owner](compare-1-mobile-owner-dashboard.png), [Mobile POS](compare-2-mobile-pos.png), [Tablet POS](compare-3-tablet-landscape-pos.png), [Warehouse](compare-4-mobile-warehouse-task.png), [Desktop](compare-5-desktop-retail-management.png)
- 15 layar individual: folder [`screenshots`](screenshots)

Design Baseline V1 (`Hi-Ve.figcraft`) dan source code tidak diubah.

## Rekomendasi

Pilih **C, Deep Forest & Lime**, sebagai dasar, dengan dua pinjaman dari B:

1. Daftar keputusan Owner yang langsung menampilkan isinya.
2. Pemilih batch dan diskon di baris keranjang yang aktif.

C paling mudah dikenali sebagai Hi-Ve, dan foto produk ikut membantu kasir memilih barang. Risiko utamanya adalah kepadatan. Uji C dengan katalog 100 SKU atau lebih sebelum dikunci.

Pilih A bila kasir hampir selalu memindai barcode. Pilih B bila Owner dan admin desktop adalah pengguna terpenting.

Penilaian ini berasal dari tinjauan desain. Belum ada uji dengan pengguna.

## Perbedaan cara kerja

| Layar | A, Graphite & Amber | B, Indigo & Electric Blue | C, Deep Forest & Lime |
|---|---|---|---|
| Owner Dashboard | Kurva kumulatif terhadap kemarin | Kalimat ringkas, batang per jam, isi keputusan | Satu kartu dan pola jam per outlet |
| Mobile POS | Keranjang dulu, produk di dok bawah | Katalog dulu, keranjang terbuka di bawah | Jumlah diatur langsung pada foto produk |
| Tablet POS | Keypad tunai di panel keranjang | Batch dan diskon di baris aktif | Varian dikelompokkan, kembalian tertulis di tombol |
| Warehouse Task | Satu gambar botol untuk satu unit | Persamaan dikirim = diterima + transit, dengan keypad | Penggeser besar dan pilihan untuk sisa barang |
| Retail Desktop | Matriks stok dan inspektor SKU | Sebaran stok, tangga harga, asal batch | Lokasi sebagai kolom, transfer di bilah aksi |

## Alasan dan trade-off

### A, Graphite & Amber

**Alasan.** Permukaan gelap membuat angka, amber, dan foto produk menonjol. Amber dipakai untuk aksi dan nilai yang perlu dilihat. Di mobile, pencarian, pindai, dan bayar berada dalam jangkauan ibu jari.

**Konsekuensi.**
- Mobile POS hanya menampilkan tiga produk utuh. Kasir yang mencari lewat gambar perlu lebih banyak menggeser.
- Panel tablet padat. Keranjang lebih dari dua SKU perlu digulir atau keypad perlu dilipat.
- Gambar botol per unit perlu bentuk ringkas untuk jumlah di atas sekitar 20.
- Layar gelap perlu diuji di toko yang terang.

### B, Indigo & Electric Blue

**Alasan.** Owner membaca kesimpulan sebelum grafik. Petugas gudang melihat apakah jumlahnya seimbang sebelum posting. Desktop menggabungkan stok, harga, dan asal batch dalam satu konteks.

**Konsekuensi.**
- Warna dan gradiennya paling dekat dengan SaaS lain.
- Keranjang yang terbuka menyisakan dua produk utuh di mobile.
- Pembayaran tablet membutuhkan langkah lanjutan yang belum digambar.
- Warehouse Task memuat elemen paling banyak.

### C, Deep Forest & Lime

**Alasan.** Produk menjadi alat navigasi utama. Varian satu produk dikumpulkan agar kasir memilih ukuran, bukan mencari SKU. Desktop memakai lokasi sebagai kolom supaya ketimpangan stok langsung mengarah ke transfer.

**Konsekuensi.**
- Foto besar mengurangi jumlah produk yang tampil. Katalog panjang memerlukan mode ringkas.
- Tombol `Rp250.000, kembali Rp30.000` selesai dalam satu ketukan. Tombol ini perlu perlindungan dari salah sentuh dan pengiriman ganda.
- Penggeser kurang presisi untuk ratusan unit. Tombol −1, +1, dan pindai tetap wajib.
- Harga dan batch di desktop perlu satu klik tambahan.
- Lime tidak dipakai sebagai warna teks pada latar terang karena kontrasnya rendah.

## Perbandingan yang bisa dihitung

| Ukuran | A | B | C |
|---|---:|---:|---:|
| Ketukan untuk menyelesaikan tunai Rp250.000 di tablet, dari keranjang siap | 2 | belum digambar | 1 |
| Produk utuh di Mobile POS, di luar baris keranjang | 3 | 2 | 2 |
| SKU di Tablet POS tanpa menggulir | 9 | 9 | 9 |
| SKU di Desktop tanpa menggulir | 9 | 9 | 9 |

## Fixture bersama

Semua data adalah simulasi untuk 25 November 2026, 14.26 WIB. Datanya memperluas fixture V1 agar grafik dan tabel dapat dinilai.

| Bagian | Nilai |
|---|---|
| Omzet neto | Rp11.624.000 bruto − Rp316.000 diskon − Rp58.000 retur = **Rp11.250.000** |
| Outlet | Utama Rp4.860.000, Pasar Rp3.920.000, Utara Rp2.470.000 |
| Pembanding | Rp10.040.000 kemarin sampai jam yang sama, naik 12,1% |
| Belum dihitung | UTM-00128, nontunai manual Rp174.000 |
| Keranjang | Randu 250 mL × 2, Kaliandra 500 mL × 1, diskon Rp8.000, total Rp220.000 (sama dengan V1) |
| Warehouse | TRF-UTM-009, dikirim 14, diterima 12, tetap transit 2 |
| Retail | 9 SKU, 4 lokasi, 343 unit |

Nilai bruto dihitung dari harga × unit terjual seluruh SKU. Generator menolak fixture bila total SKU, outlet, atau jam tidak cocok.

## Batas produk yang dipertahankan

- Outlet dan operator selalu terlihat di POS.
- Nontunai tetap manual dan online. Tidak ada gateway pembayaran otomatis.
- Penerimaan gudang hanya tampil dalam keadaan online. Barang yang belum diterima tetap transit.
- Selisih memerlukan alasan dan izin.
- HPP, margin, dan valuasi tidak ditampilkan di layar mana pun.
- Pembayaran yang belum terkonfirmasi tidak masuk omzet.
- Semua layar berada di Hi-Ve App. Landing dan Superadmin tetap terpisah.

## Perlu keputusan atau kontrak baru

| Temuan | Dampak |
|---|---|
| Foto produk belum ada di PRD maupun kontrak Catalog. | Memengaruhi semua arah, terutama C. Perlu keputusan scope dan tampilan cadangan tanpa foto. |
| Kontrak dashboard saat ini memuat total dan kelompok. Data per jam dan pembanding kemarin perlu dikonfirmasi. | Memengaruhi grafik Owner di semua arah. |
| Unit terjual per SKU perlu agregasi laporan. | Memengaruhi kolom Terjual di desktop. |
| Batas stok menipis belum ditetapkan. | Desain memakai filter faktual `Sisa 1–3`, bukan peringatan otomatis. |
| Nominal cepat masih terbuka (D-09). | Rp250.000 dan Rp300.000 hanya contoh. |

## Cakupan pemeriksaan

Yang diperiksa: hasil render layar dan rasio kontras pasangan token utama. Teks pada pasangan yang diuji minimal 4,5:1.

Belum diperiksa: klik prototipe, keyboard, pembaca layar, perangkat fisik, layar 320 px, katalog panjang, keadaan offline, loading, error, dan izin ditolak. Mode terang untuk A serta mode gelap untuk B dan C juga belum dibuat.

Foto produk adalah ilustrasi buatan untuk eksplorasi ini. Logo pada setiap arah adalah usulan sementara. Papan perbandingan memakai gambar statis; layar yang dapat diedit ada di halaman A, B, dan C.
