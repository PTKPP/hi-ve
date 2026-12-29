# RD-03.1: laporan validasi

Pemeriksaan dijalankan pada file akhir: 4.108 teks dan 2.042 instance di halaman V2.

## Kontras

| Pemeriksaan | Pasangan token | Hasil |
|---|---:|---|
| Teks minimal 4,5:1 | 122 | Semua lolos, terendah 4,64:1 |
| Grafis dan batas kontrol minimal 3:1, tanpa pasangan antarseri grafik | 42 | Semua lolos, terendah 3,03:1 |

Tombol oranye di atas putih hanya 2,4:1. Tombol tetap dikenali dari labelnya yang 8,0:1, jadi tidak bergantung pada batas isinya. Lime RD-03 lebih rendah lagi, 1,3:1.

## Hierarki

![Hierarki dan buta warna](board-5-hierarki-buta-warna.png)

- **Tanpa warna dan diburamkan**, tombol utama pada POS, tablet, dan gudang tetap terbaca sebagai satu blok lebar.
- **Pada Owner Dashboard**, omzet dan tombol **Setujui** tetap paling menonjol.
- **Pada Light**, tombol arang punya kontras lebih kuat daripada oranye. Oranye menang lewat warna dan ukuran, sehingga tombol arang sebaiknya tidak diletakkan tepat di samping aksi utama.

## Status dan buta warna

Angka adalah jarak warna (OKLab × 100) untuk teks dan ikon. Di bawah 8 berarti sulit dibedakan dari warnanya saja.

| Pasangan terdekat | Umum | Protanopia | Deuteranopia |
|---|---:|---:|---:|
| Info dan menunggu, Light | 16,7 | 8,8 | 5,7 |
| Peringatan dan gagal, Light | 17,4 | 8,2 | 3,4 |
| Berhasil dan peringatan, Light | 12,0 | 5,1 | 6,3 |
| Info dan menunggu, Dark | 12,0 | 4,6 | 2,9 |
| Berhasil dan gagal, Dark | – | 12,1 | 2,1 |

Tanda – berarti bukan pasangan terdekat. Latar status lebih berdekatan lagi, sehingga status wajib tampil dengan ikon dan teks.

## Grafik

Lima seri lolos pemeriksaan kecerahan, kepekatan, buta warna, dan kontras terhadap kartu, di Light dan Dark.

Kecerahan dua seri pertama masih berdekatan: 2,7:1 di Light dan 1,3:1 di Dark. Pada cetakan hitam putih atau layar abu keduanya sulit dibedakan. Batangnya dipisah celah, diberi legenda, dan angkanya ada di tabel laporan.

## Kenyamanan jangka panjang

| Ukuran | RD-03 | RD-03.1 |
|---|---:|---:|
| Kecerahan rata-rata layar Light | 53–85% | 53–87% |
| Kecerahan rata-rata layar Dark | 7–8% | 4–9% |
| Luas aksen terbesar pada satu layar | 7,7% | 6,1% |

- Teks Dark memakai `#E9EAED` (15,7:1), bukan putih murni (18,9:1), untuk mengurangi silau.
- Angka ini hanya indikator. Kenyamanan sesungguhnya harus diuji dengan kasir dan petugas gudang selama satu shift.

## Struktur dan komponen

| Pemeriksaan | Diperiksa | Temuan |
|---|---:|---:|
| Teks berangka memakai `tnum` | 2.267 | 0 |
| Teks menyimpang dari style V2 | 4.108 | 0 |
| Teks diubah langsung, bukan lewat properti | 4.108 | 0 |
| Nilai properti sama dengan teks yang tampil | 2.589 | 0 |
| Nilai di kode handoff sama dengan teks yang tampil | 1.683 | 0 |
| Nama properti dengan tipe berbeda | 67 nama | 0 |
| Harga pecah baris | 619 | 0 |
| Harga dibulatkan di layar | 619 | 0 |
| Target aksi di bawah 48 px | 656 | 0 |
| Warna tanpa variabel, selain ilustrasi produk | Semua | 0 |

Pemeriksaan ini juga dicoba pada salinan yang sengaja dirusak dan menangkap kesalahannya. Baris tabel desktop 36 px tidak termasuk pemeriksaan target.

Audit FigCraft memberi 12 temuan tinggi, semuanya area gulir seperti pada RD-03.

## Perubahan komponen

Pustaka sekarang berisi 49 komponen, 257 varian, dan 45 ikon.

| Komponen | Perubahan |
|---|---|
| `Brand/Logo` | Baru. Varian `Wordmark` dan `Icon` |
| `Core/Status` | Tambah `Warning` dan `Info` |
| `Core/Banner` | Tambah `Warning`. `Info` dan `Pending` punya warna sendiri, `Offline` berisi padat |
| `Icon/info`, `Icon/error` | Baru |
| `POS/Product card`, `POS/Product tile` | Harga netral, stepper netral, warna keranjang sendiri |
| `Core/Product media` | Alas foto, inisial netral |
| `POS/Commit button` | `Ready` menjadi oranye |
| `POS/Outcome` | `Completed` hijau, bukan warna brand. Dua keadaan menunggu menjadi ungu |
| `Retail/Stock cell` | `Few left` menjadi peringatan dengan jalur kuning |

Properti komponen lain sama dengan [RD-03](../rd-03/components.md).

## File lain

- `Hi-Ve.figcraft` V1 identik dengan `BASELINE.md`.
- Delapan halaman RD-01 dan RD-02 identik dengan sebelumnya.
- PRD, backend, database, dan source code tidak disentuh.

## Belum diperiksa

- Kasir, petugas gudang, atau Owner sebagai penguji
- Perangkat fisik, silau, dan layar murah yang menggeser warna oranye
- Pembaca layar, navigasi keyboard, dan pembesaran teks 200%
- Implementasi di kode
