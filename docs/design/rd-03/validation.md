# RD-03: laporan validasi

Pemeriksaan dijalankan pada empat halaman V2 di file akhir: 3.766 teks dan 1.821 instance.

## Hasil

| Pemeriksaan | Diperiksa | Temuan |
|---|---:|---:|
| Teks berangka memakai `tnum` | 2.051 | 0 |
| Teks memakai text style V2 | 3.766 | 0 |
| Ukuran huruf menyimpang dari style | 3.766 | 0 |
| Teks diubah langsung, bukan lewat properti | 3.766 | 0 |
| Nilai properti sama dengan teks yang tampil | 2.341 | 0 |
| Nilai di kode handoff sama dengan teks yang tampil | 1.463 | 0 |
| Nama properti dengan tipe berbeda | 66 nama | 0 |
| Harga dibulatkan (`rb`, `jt`) di layar | 591 harga | 0 |
| Harga pecah ke baris kedua | 591 | 0 |
| Target aksi di bawah 48 px | 618 | 0 |
| Teks keluar dari komponennya | 3.766 | 0 |
| Tombol ikon tanpa accessible name | Semua | 0 |
| Padding dan jarak tanpa variabel | 4.235 frame | 0 |
| Kontras teks minimal 4,5:1 | 100 pasangan token | 0, terendah 4,65:1 |
| Kontras grafis minimal 3:1 | 32 pasangan token | 2, lihat di bawah |

Pemeriksaan `tnum`, properti, pembulatan, harga pecah, dan target juga dicoba pada salinan yang sengaja dirusak. Semuanya menangkap kesalahan itu.

Pemeriksaan target mencakup 16 jenis komponen yang bisa ditekan. Baris tabel desktop 36 px tidak termasuk.

## Regresi UI-07

| ID | Masalah lama | Pencegahan di V2 |
|---|---|---|
| R01 | Memasang style menghapus `tnum` di 586 lapisan | `tnum` disimpan di dalam setiap text style |
| R02 | 15 instance diubah lewat teks, sehingga kode handoff membawa label lama | Semua teks instance diisi lewat properti |
| R03 | **Baru ditemukan di RD-03.** Mengganti teks properti membekukan ukuran huruf yang mengikuti kepadatan | Ukuran dan tinggi baris diikat langsung di lapisan teks |

## Uji ketahanan

| Kondisi | Layar | Hasil |
|---|---|---|
| 160 SKU lintas industri | U13, U03, D12 | Semua harga lengkap. Nama panjang dipotong setelah 2 baris |
| 128 SKU, 3 kolom | D05 | Harga muat sampai Rp9.999.999 |
| 48 varian | U07, U08 | Dikelompokkan per warna, dengan pencarian. 36 varian digambar, 12 sisanya tidak |
| Rp1.284.750.000 per produk | U11, U13, U14 | Muat di kartu dua kolom pada 390 px, dan pada 320 px dengan Compact |
| Total sampai Rp1.112.845.750.000 | U14 | Muat dengan `Length=Long` |
| 320 × 640 px | U01–U07 | Papan angka utuh tanpa gulir pada pembayaran dan gudang. Batch menumpuk ke bawah |
| kg dengan 3 desimal | U10, U14 | Jumlah, bilah progres, dan `Rp442.937,50` tampil benar |
| 4 dan 8 lokasi | D13, U12 | 4 kolom nyaman. Untuk 8 lokasi, 6 ditampilkan dan sisanya dipilih |
| Satu lokasi gagal dimuat | U12, D03 | Total diberi tanda `+` atau keterangan, tidak diam-diam berkurang |
| Tiga kepadatan | U15 | Teks, foto, dan tombol ikut berubah |
| Dark, kartu dan panel | U16, D02, D12 | Fokus, status, dan pilihan tetap terbedakan |

## Temuan yang diterima

- **Dua warna data berdampingan hanya 2,36:1 di Light dan 2,32:1 di Dark.** Batang tunai dan nontunai karena itu dipisah celah dan diberi legenda. Jangan memakai warna saja untuk membedakannya.
- **Audit FigCraft memberi 11 temuan tinggi, semuanya area gulir.** Isi memang melewati bingkai dan sudah diberi gulir native.
- **Audit juga menandai radius pil, jarak 6 px, garis tepi, dan huruf tebal.** Preset bawaannya memakai grid 4 px dan garis tipis. Nilai V2 disengaja, dan garis kontrol yang lebih tipis akan gagal kontras 3:1.
- **Kode batch yang panjang bisa turun ke baris kedua** (U14). Kodenya tidak dipotong.
- **Isian "Diterima" di layar gudang belum menjadi komponen** (D09, U06). Bingkainya memakai token, tetapi perlu dijadikan komponen bila dipakai di layar lain.
- **Kode handoff induk tidak memuat isi komponen di dalamnya.** Contohnya, label **Bayar** berada pada instance Button di dalam Pay bar dan harus dibaca di sana.

## File lain

- `Hi-Ve.figcraft` V1 identik dengan `BASELINE.md`.
- Delapan halaman RD-01 dan RD-02 identik dengan sebelum RD-03.
- PRD, backend, database, dan source code tidak disentuh.

## Belum diperiksa

- Uji dengan kasir, petugas gudang, atau Owner
- Perangkat fisik, silau, sarung tangan, dan pemindai barcode
- Pembaca layar dan navigasi keyboard. Desain baru menetapkan label dan tampilan fokus
- Pembesaran teks 200%
- Lebar selain 320, 390, 1180, dan 1440 px
- Implementasi di kode
