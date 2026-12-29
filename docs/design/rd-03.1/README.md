# RD-03.1: penyelarasan brand dan warna

**Status:** menunggu persetujuan Product Owner. RD-04A belum dimulai.

**Rekomendasi: palet ini siap menjadi baseline visual V2.** Syaratnya, oranye dibatasi satu blok besar per layar dan teks di atas oranye tetap gelap. Uji pemakaian satu shift penuh masih diperlukan sebelum rilis.

![Sebelum dan sesudah, mobile](board-1-sebelum-sesudah-mobile.png)

## Isi

| Hasil | Lokasi |
|---|---|
| File desain | [`Hi-Ve-V2-Exploration.figcraft`](../../../Hi-Ve-V2-Exploration.figcraft), halaman berawalan `V2 ·` |
| Spesifikasi palet dan aturan oranye | [palette.md](palette.md) |
| Spesifikasi token | [tokens.md](tokens.md) |
| Sebelum dan sesudah | [Mobile](board-1-sebelum-sesudah-mobile.png), [tablet dan desktop](board-2-sebelum-sesudah-lebar.png) |
| Lima layar dalam Dark | [board-3-dark.png](board-3-dark.png) |
| Dampak oranye yang terlalu dominan | [board-4-dominasi-oranye.png](board-4-dominasi-oranye.png) |
| Validasi | [validation.md](validation.md) |
| Semua layar dan komponen | [`screenshots`](screenshots), [`library`](library) |

## Yang berubah

- **Hijau hutan menjadi arang, lime menjadi oranye logo.** Latar memakai `#F5F5F5` dan `#0F1115`.
- **Logo resmi terpasang** di kepala Owner dan navigasi desktop, menggantikan huruf H sementara.
- **Enam status dipisah.** Di RD-03, menunggu, offline, dan peringatan memakai satu warna kuning.
- **Stok 1–3 sekarang peringatan, bukan gagal.** Merah hanya untuk stok kosong.
- **Aksi yang melanjutkan transaksi atau tugas selalu oranye.** Bayar, Selesaikan, dan Periksa sebelumnya bergantian antara lime dan hijau tua.
- **Foto produk mendapat alas terang.** Pengisi daya hitam hampir hilang di kartu gelap.

UX, tipografi, dan tata letak tetap. Dari 5.638 lapisan yang dibandingkan pada 30 layar (tanpa logo dan goresan ikon), 102 bergeser: isi stepper sejauh 2 px, dan navigasi desktop karena logo lebih lebar dari teks lama.

## Temuan UX

1. **Teks putih di atas oranye tidak cukup terbaca.** Kontrasnya 2,4:1, padahal minimal 4,5:1. Mockup logo memakai kombinasi ini pada menu **Kasir**. V2 memakai teks gelap, 8,0:1.
2. **Oranye mudah tertukar dengan peringatan dan bahaya.** Peringatan digeser ke kuning dan gagal ke merah murni. Garis pilihan dan fokus dibuat netral.
3. **Warna saja tidak cukup untuk enam status.** Bagi pengguna buta warna merah-hijau, beberapa pasang hampir sama. Setiap status karena itu punya ikon dan teks sendiri. Ikon gagal diganti agar tidak sama dengan peringatan.
4. **Pada Dark, tombol putih mengalahkan tombol oranye.** Tombol kuat selain aksi utama diturunkan ke abu terang.
5. **Foto madu berwarna mirip oranye brand.** Ini alasan tambahan untuk tidak memakai oranye pada kartu produk.

## Trade-off

![Dampak oranye dominan](board-4-dominasi-oranye.png)

Gambar kiri mengganti lime dengan oranye apa adanya.

| Layar | Lime RD-03 | Oranye apa adanya | Rekomendasi |
|---|---:|---:|---:|
| Mobile POS | 7,7% | 7,7% | 4,3% |
| Tablet POS | 3,4% | 3,5% | 1,7% |
| Owner Dashboard | 0,8% | 0,8% | 0,3% |
| Desktop Retail | 1,4% | 1,4% | 1,3% |
| Warehouse Mobile | 0,9% | 0,9% | 5,6% |

- **Bila oranye dominan:** setiap kartu di keranjang menambah stepper dan harga oranye, sekitar 2% layar per kartu. Tombol **Bayar** lalu bersaing dengan isi katalog.
- **Bila oranye dibatasi:** katalog lebih tenang, tetapi kehadiran brand lebih kecil. Pada Owner Dashboard, oranye hanya tampil di logo, lencana, dan navigasi.
- **Gudang justru naik** karena tombol **Periksa** kini oranye. Tombol pindai menjadi garis tepi supaya hanya ada satu blok.
- **Panel arang lebih netral dari hijau hutan.** Karakter V2 sekarang bergantung pada bentuk, panel, dan logo, bukan pada warna latar.

## Yang perlu diselesaikan soal logo

- **Nilai warna berbeda.** File `Asset-1.png` memakai `#ED7D31` dan `#4F4A45`, sedangkan brief memakai `#FF8A2B` dan `#4B4B4B`. V2 mengikuti brief.
- **Belum ada file vektor.** Logo di V2 dijiplak dari PNG selebar 292 px. Cukup untuk ukuran aplikasi, tetapi perlu diganti dengan SVG asli sebelum produksi.
- **Versi putih untuk Dark mengikuti mockup**, karena tidak ada file terpisah.
- **Ada versi hijau** (`Asset-2.png` dan `Asset-4.png`) yang tidak dipakai.
- **Ikon PWA di kode masih huruf H kuning di atas hijau.** Tidak diubah karena source code di luar lingkup.
- **Bentuk tetes pada lencana dan inisial** berasal dari logo sementara. Logo resmi memakai heksagon dan daun. Bentuknya dipertahankan karena tahap ini hanya menyelaraskan warna.

## Keputusan yang dibutuhkan

1. **Apakah palet ini disetujui sebagai baseline visual V2?**
2. **Oranye mana yang resmi, `#FF8A2B` atau `#ED7D31`?** Saran: `#FF8A2B`, sesuai brief dan mockup. Mohon kirim SVG aslinya.
3. **Apakah versi logo hijau masih dipakai?**

Ketergantungan kontrak K1–K10 dan pertanyaan RD-03 yang belum dijawab [tetap berlaku](../rd-03/README.md).
