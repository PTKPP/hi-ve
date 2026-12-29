# Validasi

Empat jenis bukti dipisahkan karena bobotnya berbeda.

| Jenis | Status |
|---|---|
| Tinjauan ahli | Selesai, oleh perancang. Lihat [findings.md](findings.md) |
| Simulasi walkthrough | Selesai, oleh perancang. Lihat [walkthrough.md](walkthrough.md) |
| Pemeriksaan otomatis dan pemutaran prototipe | Selesai, hasil di bawah |
| Uji dengan pengguna nyata | **Belum dilakukan** |

## Pemutaran prototipe

Dua file HTML hasil ekspor FigCraft dijalankan di Chrome dengan klik mouse sungguhan pada posisi tombolnya. File tablet dan desktop tidak disertakan di repo, tetapi bisa diekspor dari halaman `V2 · RD-04A Adaptif`.

- **26 dari 26 jalur selesai:** 124 perpindahan layar, 112 di antaranya klik dan 12 otomatis.
- Tidak ada error JavaScript dan tidak ada permintaan jaringan.
- Tidak ada layar buntu di prototipe ponsel. Sembilan layar keadaan (1.5, 2.2, 2.8, 2.10, 2.12, 3.7, 3.9, 3.11, 6.15) tidak terhubung dan hanya bisa dilihat di FigCraft atau folder screenshot.

Hasil ini hanya membuktikan bahwa tombol membawa ke layar yang benar. Pengguliran, animasi tekan, dan keyboard tidak ikut diputar.

## Matriks tugas

| Tugas | Layar | Diputar | Ponsel sempit | Tablet atau desktop | Dark |
|---|---|:---:|:---:|:---:|:---:|
| Masuk dengan PIN | 1.1–1.4 | Ya | 320 | – | Ya |
| Kunci dan lanjutkan | 1.6–1.8 | Ya | – | – | – |
| Cari dan tambah | 2.1–2.7 | Ya | 320, 360 | Ya | Ya |
| Pindai barcode | 2.9 | Ya | – | – | – |
| Varian dan katalog foto (kandidat) | 2.11, 2.13 | Ya | 430 | Tablet tegak | – |
| Pilih dan ganti batch | 2.3, 2.3b, 3.13 | Ya | 320 | – | – |
| Koreksi jumlah, hapus, urungkan | 3.2, 3.3 | Ya | – | – | – |
| Diskon dengan dan tanpa izin | 3.4–3.6 | Ya | 320, 430 | Ya | – |
| Stok batch kurang | 4.11, 3.8, 3.10 | Ya | – | – | Ya |
| Tunai, uang kurang | 4.1–4.6 | Ya | 320, 360 | Ya | Ya |
| Nontunai dan lanjutannya | 4.7–4.10, 5.3–5.6 | Ya | 320 | – | – |
| Riwayat dan struk | 5.1, 5.2 | Ya | 320 | – | Ya |
| Terputus dan offline | 6.1–6.6 | Ya | – | – | Ya |
| Kirim setelah tersambung | 6.12–6.14 | Ya | 320 | – | – |
| Hasil belum pasti | 6.8–6.11 | Ya | 320 | Ya | Ya |
| Gagal menyimpan | 6.7 | Ya | – | – | – |

Tanda "–" berarti layar khusus untuk ukuran atau mode itu tidak dibuat. Kontras semua layar tetap dihitung di Light dan Dark.

## Pemeriksaan desain

| Pemeriksaan | Hasil |
|---|---|
| Kontras teks | 3.457 teks di Light dan 3.457 di Dark, tidak ada yang di bawah batas WCAG AA. Terendah 5,24:1. Teks pada kontrol nonaktif (29 per mode) tidak dihitung |
| Target sentuh | Aksi operasional minimal 48 px. Pengecualian: enam area ketik jumlah di layar 320 px, lebar 17–29 px |
| Angka `tnum` | Semua 2.065 teks berangka |
| Harga | Tidak ada yang dibulatkan atau patah baris, termasuk Rp1.284.750.000 |
| Hitungan rupiah | 43 pemeriksaan subtotal, diskon, total, kembalian, dan struk, semuanya cocok |
| Properti komponen | 2.544 nilai di kode handoff sama dengan yang tampil |
| Warna, jarak, dan gaya teks | Terikat ke token, kecuali ilustrasi foto produk |
| Komponen | 18 baru, 93 varian. Tidak ada properti dengan tipe ganda |
| V1 dan halaman lama V2 | V1 tidak berubah. 13 halaman lama identik dengan RD-03.1 |

Empat penyimpangan sengaja dibuat pada salinan file, yaitu harga dibulatkan, target kecil, warna pucat, dan `tnum` mati. Semuanya terdeteksi. Audit kontras bawaan FigCraft tidak membaca isi komponen, jadi kontras dihitung terpisah.

Audit bawaan juga menandai 30 area yang isinya melebihi bingkai. Semuanya daftar yang memang digulir.

## Belum diperiksa

- Kasir sungguhan, waktu pengerjaan, dan pemakaian satu shift.
- Urutan fokus dan pintasan keyboard. Tampilan fokus tersedia, perilakunya belum.
- Pembaca layar dan pembesaran teks 200%.
- Perangkat fisik, pemindai, printer, dan cahaya luar ruang.
- Perilaku saat dibangun: ketukan ganda, server lambat, dan penyimpanan penuh.
