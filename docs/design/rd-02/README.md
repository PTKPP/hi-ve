# RD-02: validasi UX Hybrid

**Status:** menunggu persetujuan Product Owner atas kualitas visual dan UX. RD-03 belum dimulai.

Hybrid memakai visual **C, Deep Forest & Lime**, arsitektur UX dari **B**, dan kepadatan kerja dari **A**. Eksplorasi A, B, dan C tetap ada di file yang sama dan tidak berubah.

- File desain: [`Hi-Ve-V2-Exploration.figcraft`](../../../Hi-Ve-V2-Exploration.figcraft), halaman `H · Hybrid`, `H · Papan dan walkthrough`, dan `H · Komponen`
- Papan: [lima layar Light dan Dark](board-1-hybrid.png), [A/B/C dan Hybrid](board-2-abc-hybrid.png), [keadaan representatif](board-3-states.png)
- Walkthrough: [Owner](walkthrough-1-owner.png), [POS mobile](walkthrough-2-pos-mobile.png), [POS offline](walkthrough-2b-pos-offline.png), [Tablet](walkthrough-3-tablet.png), [Gudang](walkthrough-4-gudang.png), [Desktop](walkthrough-5-desktop.png)
- 48 layar individual: folder [`screenshots`](screenshots)

## Keputusan yang dibutuhkan

1. **Apakah kualitas visual dan UX Hybrid disetujui sebagai dasar RD-03?**
2. **Apakah kasir boleh menjelajah katalog tanpa mencari?** API kasir saat ini hanya mendukung pencarian. Tanpa endpoint baru, layar awal POS berisi pencarian, pindai, dan produk yang terakhir dipakai (K1).
3. **Apakah daftar keputusan Owner masuk scope?** Aksi setujui sudah ada, tetapi API belum bisa mendaftar dokumen yang menunggu (K2).
4. **Apa yang dilakukan kasir dengan uang kembalian saat server belum menjawab?** Desain menyarankan menahannya sampai status jelas (H3.6).

Foto produk tidak perlu diputuskan sekarang. Mobile POS berfungsi tanpa foto.

## Yang berubah per layar

### Owner Dashboard

Keputusan muncul tepat setelah omzet. Koreksi stok dapat disetujui atau ditolak di kartu karena dampaknya pendek: 12 menjadi 11. Retur dibuka dulu karena uang harus dikembalikan.

Grafik per jam, jumlah transaksi, dan waktu transaksi terakhir dari RD-01 dihapus karena tidak ada di kontrak. Gantinya adalah batang tunai dan nontunai per outlet, dengan penanda kemarin.

**Trade-off:** Owner kehilangan pola jam ramai. Ringkasan juga lebih pendek bila keputusan sedang banyak.

### Mobile POS

| Tampilan | Produk utuh terlihat | Cocok untuk |
|---|---:|---|
| Dengan foto (H2.1) | 4 | Kasir baru, katalog kecil |
| Tanpa foto (H2.2) | 9 | Bawaan yang aman bila foto tidak tersedia |
| Ringkas, 128 SKU (H2.3) | 14 | Katalog panjang dan kasir terlatih |

Pada katalog panjang, pencarian dan pindai tetap menjadi jalur utama. Penggeser huruf membantu bila kasir hanya ingat awal nama.

**Trade-off:** tampilan ringkas membulatkan harga menjadi `58 rb`. Harga lengkap muncul di keranjang.

### Tablet POS

Keranjang pindah ke kanan. Hanya baris aktif yang membuka batch dan diskon. Pada keranjang panjang, baris yang bermasalah naik ke atas dan total tetap terlihat.

Pembayaran memisahkan angka di kiri dari tombol selesai di kanan. Tombol selesai nonaktif sampai uang diisi, jadi ketukan ganda pada **Bayar** tidak mencatat penjualan. Bila server tidak menjawab, kasir memeriksa nomor yang sama.

**Trade-off:** tunai Rp250.000 perlu 3 ketukan dari keranjang siap. Di RD-01, A perlu 2 dan C perlu 1. Tambahan ketukan ini adalah harga untuk mencegah salah catat.

### Mobile Warehouse

Petugas mengetik jumlah atau memindai per botol. Persamaan `14 = 12 + 2` dan sel botol menunjukkan sisa. Nasib sisa barang ditentukan sebelum posting, dengan transit sebagai bawaan.

Penerimaan dan selisih adalah dua operasi terpisah di backend. Karena itu ada keadaan ketika 12 botol sudah masuk tetapi selisih gagal dicatat (H4.9). Petugas hanya mengulang selisihnya.

**Trade-off:** ada satu layar tambahan sebelum posting. Sel botol perlu diganti bilah biasa untuk jumlah di atas sekitar 20.

### Desktop Retail Management

Lokasi menjadi kolom sehingga stok timpang langsung terlihat. Baris yang dibuka menampilkan batch di setiap lokasi dan rencana transfer tepat di bawahnya. Mode rapat memuat 19 SKU, sebelumnya 9.

Kolom Terjual dari RD-01 dihapus karena API belum punya agregasi per SKU.

**Trade-off:** desain ini nyaman untuk 4 lokasi. Lebih dari sekitar 6 lokasi memerlukan pemilih kolom atau gulir horizontal.

## Keadaan yang digambar

| | Dark | 320 px | Offline | Loading | Kosong | Gagal | Tanpa izin | Konten panjang |
|---|---|---|---|---|---|---|---|---|
| Owner | H1.3 | H1.4 | H1.7 | H1.5 | H1.6 | – | H1.8 | – |
| Mobile POS | H2.6 | H2.7 | H2.8, H2.12, H2.10 | – | H2.9 | – | – | H2.3 |
| Tablet POS | H3.5 | – | – | – | – | H3.6, H3.7 | H3.8 | H3.2 |
| Warehouse | H4.6 | H4.7 | H4.8 | – | – | H4.9 | H4.10 | – |
| Desktop | H5.3 | – | – | H5.4 | H5.6 | H5.5 | H5.7 | H5.2 |

Tanda – berarti belum digambar. H5.7 menunjukkan entitlement yang belum aktif, bukan izin pengguna.

## Ketergantungan kontrak

Diperiksa terhadap kode dan dokumen backend di branch ini. "Belum ada" berarti tidak ditemukan pada route atau payload yang tersedia.

| ID | Kebutuhan desain | Kontrak saat ini | Layar | Jika tidak dibuat |
|---|---|---|---|---|
| K1 | Kasir menjelajah katalog, kategori, dan pengelompokan produk | `items/search` wajib memakai kata kunci, maksimal 50 hasil, tanpa kategori dan tanpa ID produk | H2.1–H2.3, H3.1, H3.2 | Mulai dari pencarian, pindai, dan produk terakhir |
| K2 | Daftar retur dan koreksi stok yang menunggu | Belum ada. Setujui dan tolak memerlukan ID dokumen | H1.1, H1.2 | Hanya nontunai tertunda yang bisa didaftar |
| K3 | Harga untuk banyak SKU sekaligus | Harga kasir dibaca satu per SKU | H2.1–H2.3, H3.2 | Harga dimuat bertahap |
| K4 | Kode batch yang bisa dibaca kasir | Saldo operator memberi `batch_id`. Kode lot hanya ada di laporan Owner | H2.4, H3.1, H4.1 | Kasir hanya melihat UUID, tidak layak pakai |
| K5 | Pilihan batch saat offline | Daftar batch perlu API aktif. SKU berbatch tetap wajib memakai batch | H2.8 | SKU berbatch hanya bisa dijual bila batch dipilih sebelum putus |
| K6 | Daftar dan detail transfer untuk petugas | Laporan transfer hanya untuk Owner dan tidak memuat SKU atau batch | H4.1–H4.11 | Petugas tidak bisa membuka tugas dari aplikasi |
| K7 | Menolak permintaan retur | Hanya ada setujui. Koreksi stok punya tolak | H1.2 | Tombolnya **Nanti**, bukan **Tolak** |
| K8 | Alasan spesifik saat batch tidak cukup | Kekurangan stok dan konflik lain dapat sama-sama menjadi `STATE_CONFLICT` | H3.7 | Aplikasi memuat ulang saldo lalu menyimpulkan |
| K9 | Tabel stok per lokasi, dengan urutan dan filter | Laporan mengembalikan 50 baris per halaman menurut lokasi, SKU, batch, dan bucket | H5.1, H5.2, H5.5 | Aplikasi memuat semua halaman dan menyusunnya sendiri |
| K10 | Foto produk | Belum ada di PRD dan Catalog | Semua yang berfoto | Pakai tampilan tanpa foto |

### Sudah didukung kontrak

- Omzet neto, bruto, diskon, retur, pembayaran tertunda, serta kelompok outlet dan metode.
- Pembanding kemarin, lewat permintaan dashboard kedua dengan rentang waktu sendiri. Angka kemarin memakai status pembayaran dan retur saat dibaca.
- Setujui dan tolak koreksi stok, setujui retur, draf transfer, penerimaan sebagian, dan selisih dengan alasan.
- Riwayat harga per outlet untuk Owner.

### Perlu diperhatikan

- Owner tidak bisa mengonfirmasi pembayaran nontunai. Route konfirmasi hanya untuk operator, jadi aksinya **Lihat**.
- Kasir Offline belum aktif pada binary standar. H2.8, H2.10, dan H2.12 mengikuti kebijakan Phase 06 dan tetap menunggu rollout Phase 08.
- Nominal cepat Rp250.000 dan Rp300.000 hanya contoh. Keputusannya masih terbuka di D-09.
- Batas stok menipis belum ada. Desain memakai filter faktual `Sisa 1–3`.

## Aturan yang dipertahankan

- Offline hanya untuk tunai. Transaksi lokal ditulis "Belum diterima server" dan tidak masuk omzet.
- Diskon, selisih, dan persetujuan mengikuti izin. Tombol yang tidak bisa dipakai menyebutkan alasannya.
- Posting gudang hanya online. Barang yang belum ada tetap transit.
- Barang selisih tidak masuk stok jual sampai diselesaikan petugas berizin.
- HPP, margin, dan valuasi tidak tampil.
- Landing dan Superadmin tidak disentuh.

## Fixture

Data inti RD-01 dipakai kembali tanpa perubahan: omzet Rp11.250.000, keranjang Rp220.000 dengan diskon Rp8.000, UTM-00128 Rp174.000, dan TRF-UTM-009 dengan 14 dikirim, 12 diterima, 2 transit.

Tambahan simulasi:

- Omzet per metode: tunai Rp7.310.000, nontunai Rp3.940.000. Kemarin per outlet berjumlah Rp10.040.000.
- Batch per lokasi untuk Randu 250 mL dan batch `KL-261115-A` untuk Kaliandra 500 mL.
- 119 SKU tambahan untuk katalog 128 SKU, dan keranjang uji 12 SKU senilai Rp1.765.000.
- H4.5, H4.9, H4.10, dan H4.11 adalah skenario alternatif untuk 2 botol yang sama. Fixture utama tetap 2 transit.

Generator menolak total outlet, metode, persentase, atau batch yang tidak cocok.

## Pemeriksaan

| Pemeriksaan | Hasil |
|---|---|
| Halaman RD-01 (papan, A, B, C, komponen) sebelum dan sesudah | Identik |
| SHA-256 `Hi-Ve.figcraft` terhadap BASELINE.md | Sama |
| 31 pasangan warna teks, Light dan Dark | Minimal 4,5:1 |
| Warna grafis dan batas kontrol | Minimal 3:1, kecuali batang tunai dan nontunai yang bersebelahan (2,4:1). Keduanya dipisah celah dan legenda |
| Audit FigCraft halaman Hybrid | 0 berat, 1 sedang, 824 ringan. Tidak ada temuan kontras. Temuan sedang: 26 ukuran huruf, perlu dirapikan menjadi skala tetap sebelum handoff |

Prototipe punya 39 tautan dan 8 titik mulai, tetapi **belum diuji klik**. Belum diperiksa juga: pengguna nyata, perangkat fisik, keyboard, pembaca layar, dan pembesaran teks. Tiga nilai "produk utuh terlihat" dihitung dari gambar 390 × 844.

Alur nontunai manual, hasil setelah draf transfer dibuat, dan orientasi tablet tegak belum digambar.
