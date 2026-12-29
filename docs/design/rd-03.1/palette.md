# RD-03.1: spesifikasi palet

![Warna semantik](foundations/warna.png)

## Warna inti dari logo

| Warna | Peran | Batas pakai |
|---|---|---|
| `#FF8A2B` | Logo, satu aksi utama, lencana jumlah, lokasi aktif di navigasi | Teks di atasnya harus gelap: `#0F1115` mencapai 8,0:1, putih hanya 2,4:1. Jangan dipakai sebagai teks atau garis di latar terang |
| `#4B4B4B` | Huruf logo, teks sekunder, isi status offline | 8,0:1 di atas `#F5F5F5`. Hanya 2,2:1 di atas `#0F1115`, jadi huruf logo menjadi `#F5F5F5` di Dark dan putih di panel |
| `#F5F5F5` | Latar Light | Kartu di atasnya putih |
| `#0F1115` | Latar Dark, teks di atas oranye, cincin fokus Light | – |

Teks utama Light memakai `#1F2329`, bukan `#4B4B4B`. Harga dan total mendapat kontras 15,8:1, dan `#4B4B4B` tetap terbaca sebagai tingkat kedua.

Oranye untuk teks di latar terang memakai `#A84B00` (5,7:1).

## Aturan oranye

1. Satu blok oranye besar per layar: aksi yang melanjutkan transaksi atau tugas.
2. Di luar itu hanya logo, lencana jumlah, langkah tugas, dan lokasi aktif di navigasi.
3. Tidak untuk harga, total, garis, fokus, status, atau grafik.
4. Aksi penting lain memakai isi netral: arang di Light, abu terang di Dark.

Dua pengecualian: tombol angka berkedip oranye saat ditekan, dan pilihan aktif memakai latar oranye sangat muda (`#FFE8D6`) dengan garis netral.

## Status

| Status | Light, teks / latar | Dark, teks / latar | Ikon | Arti |
|---|---|---|---|---|
| Berhasil | #0B6B3E / #DDF3E5 | #7EDCA9 / #143524 | centang | Server sudah mencatat, atau perangkat online |
| Peringatan | #765800 / #FFF3B5 | #FFE07A / #38310F | segitiga | Perlu tindakan: batch kosong, stok 1–3, gagal sebagian |
| Gagal | #B8152E / #FDE3E6 | #FF9BA4 / #451A20 | silang dalam lingkaran | Tidak tercatat, stok kosong, melebihi batas |
| Info | #0B5CAD / #E0EDFB | #93C5FF / #15304D | i dalam lingkaran | Keterangan tanpa tindakan |
| Menunggu | #7A2E8E / #F3E3F8 | #E2A8F0 / #3D2145 | jam | Belum final: menunggu konfirmasi atau kirim |
| Offline | #FFFFFF / #4B4B4B | #FFFFFF / #5B606B | sinyal dicoret | Koneksi terputus. Satu-satunya status dengan isi padat |

**Belum pasti** tidak memakai warna status. Tandanya garis putus dan ikon tanya, sama seperti RD-03.

## Grafik

| Seri | Light | Dark |
|---|---|---|
| 1 | #1F4F8F | #5B9BF0 |
| 2 | #1FA3B0 | #0E9690 |
| 3 | #7D57C9 | #A584EE |
| 4 | #B88600 | #C08D14 |
| 5 | #CF4F8A | #DF6A9F |

Pakai urutan ini dan jangan menambah seri keenam; gabungkan sisanya menjadi "Lainnya". Jumlah tunggal seperti batang stok memakai netral `color/data/quantity`. Oranye tidak dipakai untuk data.

## Nilai mentah

**Netral:** `25` #F5F5F5, `50` #E9EAED, `100` #DCDEE2, `200` #C6C9CF, `300` #A8ADB7, `400` #8B919C, `500` #757A84, `600` #5B606B, `650` #4B4B4B, `700` #383D46, `750` #343943, `800` #2A2F38, `850` #22262E, `875` #1F2329, `900` #181B21, `950` #0F1115

**Oranye:** `100` #FFE8D6, `200` #FFD3B0, `300` #FFA75E, `400` #FF8A2B, `500` #F27A17, `600` #DB6A0B, `700` #A84B00, `950` #38281C

**Hijau, berhasil:** `700` #0B6B3E, `300` #7EDCA9, `100` #DDF3E5, `950` #143524

**Kuning, peringatan:** `800` #765800, `300` #FFE07A, `400` #FFD433, `100` #FFF3B5, `950` #38310F

**Merah, gagal:** `600` #B8152E, `700` #981025, `800` #7A0B1C, `300` #FF9BA4, `200` #FFBCC2, `100` #FDE3E6, `950` #451A20, `975` #33090F

**Biru, info:** `600` #0B5CAD, `300` #93C5FF, `100` #E0EDFB, `950` #15304D

**Ungu, menunggu:** `600` #7A2E8E, `300` #E2A8F0, `100` #F3E3F8, `950` #3D2145

**Grafik:** `1-light` #1F4F8F, `1-dark` #5B9BF0, `2-light` #1FA3B0, `2-dark` #0E9690, `3-light` #7D57C9, `3-dark` #A584EE, `4-light` #B88600, `4-dark` #C08D14, `5-light` #CF4F8A, `5-dark` #DF6A9F

Ada juga `white` dan tiga warna transparan untuk tirai dan bayangan. Seluruhnya 63 nilai.
