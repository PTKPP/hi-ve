# RD-03: spesifikasi token V2

Sumber nilai adalah koleksi variabel berawalan `V2` di `Hi-Ve-V2-Exploration.figcraft`. Token V1 di `Hi-Ve.figcraft` tidak berubah. Kolom V1 menunjukkan token lama yang sepadan, sebagai bahan migrasi bila V2 disetujui.

## Cara token tersusun

| Koleksi | Mode | Isi |
|---|---|---|
| V2 Palette | Value | 54 warna mentah. Tidak dipakai langsung di komponen |
| V2 Color | Light, Dark | Warna semantik |
| V2 Context | Base, Panel | Warna yang mengikuti permukaan: kartu biasa atau panel hutan |
| V2 Icon tone | 13 mode | Warna goresan ikon |
| V2 Density | Compact, Comfortable, Touch | Tinggi, padding, dan ukuran huruf produk |
| V2 Scale | Value | Ruang, radius, ukuran, dan durasi |

Komponen memakai `ctx/*` untuk permukaan dan teks, lalu `color/*` untuk aksi dan status. Panel keranjang cukup mengganti mode `V2 Context` menjadi `Panel`. Tidak ada varian komponen khusus panel.

## Warna semantik

| Token | CSS | Light | Dark | V1 | Kegunaan |
|---|---|---|---|---|---|
| `color/bg/canvas` | `--hv2-bg-canvas` | #EEF2E6 | #0A1712 | `color/bg/canvas` | Latar layar |
| `color/bg/surface` | `--hv2-bg-surface` | #FFFFFF | #13261D | `color/bg/surface` | Kartu, sheet, tabel |
| `color/bg/sunken` | `--hv2-bg-sunken` | #EEF2E6 | #1D362B | Baru | Area di dalam kartu |
| `color/bg/panel` | `--hv2-bg-panel` | #0D2E23 | #1A3B2D | `color/brand/primary` | Panel hutan: header, keranjang, pay bar |
| `color/bg/panel-raised` | `--hv2-bg-panel-raised` | #1A4637 | #264E3D | Baru | Kartu di atas panel |
| `color/bg/panel-strong` | `--hv2-bg-panel-strong` | #2C5E4C | #325F4B | Baru | Kontrol di atas panel |
| `color/text/primary` | `--hv2-text-primary` | #0F231B | #F0F5EA | `color/text/primary` | Judul, isi, nominal |
| `color/text/secondary` | `--hv2-text-secondary` | #50635A | #A9BDB2 | `color/text/secondary` | Metadata |
| `color/text/on-panel` | `--hv2-text-on-panel` | #FFFFFF | #F6FAF1 | `color/text/on-brand` | Teks di panel |
| `color/text/on-panel-muted` | `--hv2-text-on-panel-muted` | #BFD3C8 | #BFD3C8 | `color/text/on-brand-muted` | Metadata di panel |
| `color/action/primary` | `--hv2-action-primary` | #C5F04A | #C5F04A | `color/brand/accent` | Aksi utama, isi lime |
| `color/action/primary-hover` | `--hv2-action-primary-hover` | #B2DF32 | #D5F67E | Baru | Hover |
| `color/action/primary-pressed` | `--hv2-action-primary-pressed` | #9CC81F | #B2DF32 | Baru | Tekan |
| `color/text/on-primary` | `--hv2-text-on-primary` | #0D2E23 | #0D2E23 | `color/text/on-accent` | Teks di atas lime |
| `color/action/strong` | `--hv2-action-strong` | #0D2E23 | #C5F04A | Baru | Aksi utama di latar terang |
| `color/action/strong-hover` | `--hv2-action-strong-hover` | #1A4637 | #D5F67E | Baru | Hover |
| `color/action/strong-pressed` | `--hv2-action-strong-pressed` | #2C5E4C | #B2DF32 | Baru | Tekan |
| `color/text/on-strong` | `--hv2-text-on-strong` | #FFFFFF | #0D2E23 | Baru | Teks di aksi kuat |
| `color/action/danger` | `--hv2-action-danger` | #AE3F1A | #FFA583 | `color/control/destructive` | Aksi yang membuang data |
| `color/action/danger-hover` | `--hv2-action-danger-hover` | #923313 | #FFBEA4 | Baru | Hover |
| `color/action/danger-pressed` | `--hv2-action-danger-pressed` | #77290F | #FFA583 | Baru | Tekan |
| `color/text/on-danger` | `--hv2-text-on-danger` | #FFFFFF | #33130A | `color/text/on-destructive` | Teks di aksi bahaya |
| `color/selected/bg` | `--hv2-selected-bg` | #E6F7BD | #2C4522 | Baru | Pilihan aktif |
| `color/selected/text` | `--hv2-selected-text` | #0D2E23 | #E2F8AE | Baru | Teks pilihan aktif |
| `color/border/subtle` | `--hv2-border-subtle` | #D3DCC9 | #2B463A | `color/border/subtle` | Pemisah nonkontrol |
| `color/control/outline` | `--hv2-control-outline` | #6C8176 | #7E978A | `color/control/outline` | Batas kontrol |
| `color/control/outline-on-panel` | `--hv2-control-outline-on-panel` | #8FB0A0 | #8FB0A0 | Baru | Batas kontrol di panel |
| `color/control/disabled` | `--hv2-control-disabled` | #DCE3D4 | #22392E | Baru | Isi nonaktif |
| `color/text/on-disabled` | `--hv2-text-on-disabled` | #50635A | #A9BDB2 | Baru | Teks nonaktif, tetap terbaca |
| `color/control/focus` | `--hv2-control-focus` | #0D2E23 | #C5F04A | `color/control/focus` | Cincin fokus |
| `color/status/success` | `--hv2-status-success` | #0F5C46 | #9AE3C0 | `color/status/success` | Berhasil, online |
| `color/status/success-bg` | `--hv2-status-success-bg` | #D9F1E4 | #173F31 | `color/status/success-bg` | Latar berhasil |
| `color/status/warning` | `--hv2-status-warning` | #714600 | #FFD582 | `color/status/warning` | Menunggu, offline, belum pasti |
| `color/status/warning-bg` | `--hv2-status-warning-bg` | #FFF0CF | #3D3012 | `color/status/warning-bg` | Latar menunggu |
| `color/status/warning-accent` | `--hv2-status-warning-accent` | #FFC658 | #FFC658 | Baru | Tanda honey |
| `color/status/danger` | `--hv2-status-danger` | #AE3F1A | #FFA583 | `color/status/danger` | Gagal, kosong |
| `color/status/danger-bg` | `--hv2-status-danger-bg` | #FBE5DB | #45241A | `color/status/error-bg` | Latar gagal |
| `color/data/1` | `--hv2-data-1` | #2C5E4C | #8FC9AC | Baru | Seri 1 |
| `color/data/2` | `--hv2-data-2` | #6F9A86 | #4F836C | Baru | Seri 2 |
| `color/data/track` | `--hv2-data-track` | #EEF2E6 | #1D362B | Baru | Jalur batang |
| `color/overlay` | `--hv2-overlay` | #07130E, 66% | #07130E, 66% | Baru | Tirai di belakang sheet |
| `color/shadow` | `--hv2-shadow` | #0A1712, 15% | #000000, 50% | Baru | Bayangan elevasi |
| `color/status/danger-on-panel` | `--hv2-status-danger-on-panel` | #FFA583 | #FFA583 | Baru | Gagal di atas panel |

## Warna konteks

| Token | Base | Panel |
|---|---|---|
| `ctx/bg` | `color/bg/surface` | `color/bg/panel` |
| `ctx/raised` | `color/bg/sunken` | `color/bg/panel-raised` |
| `ctx/control` | `color/bg/surface` | `color/bg/panel-strong` |
| `ctx/ink` | `color/text/primary` | `color/text/on-panel` |
| `ctx/muted` | `color/text/secondary` | `color/text/on-panel-muted` |
| `ctx/accent` | `color/text/primary` | `color/action/primary` |
| `ctx/line` | `color/border/subtle` | `color/bg/panel-strong` |
| `ctx/outline` | `color/control/outline` | `color/control/outline-on-panel` |
| `ctx/focus` | `color/control/focus` | `color/action/primary` |
| `ctx/selected` | `color/selected/bg` | `color/bg/panel-strong` |
| `ctx/on-selected` | `color/selected/text` | `color/text/on-panel` |
| `ctx/selected-line` | `color/action/strong` | `color/action/primary` |
| `ctx/disabled` | `color/control/disabled` | `color/bg/panel-raised` |
| `ctx/on-disabled` | `color/text/on-disabled` | `color/text/on-panel-muted` |
| `ctx/warning` | `color/status/warning` | `color/status/warning-accent` |
| `ctx/danger` | `color/status/danger` | `color/status/danger-on-panel` |

## Nada ikon

Mode dipasang pada pembungkus ikon, sehingga warnanya bertahan ketika ikon ditukar.

| Mode | Warna |
|---|---|
| Ink | `ctx/ink` |
| Muted | `ctx/muted` |
| On primary | `color/text/on-primary` |
| On strong | `color/text/on-strong` |
| On danger | `color/text/on-danger` |
| Accent | `ctx/accent` |
| Selected | `ctx/on-selected` |
| Danger | `ctx/danger` |
| Warning | `color/status/warning` |
| Notice | `ctx/warning` |
| Success | `color/status/success` |
| Status danger | `color/status/danger` |
| Disabled | `ctx/on-disabled` |

## Tipografi

Semua style memakai Nunito Sans dengan `font-variant-numeric: tabular-nums`.

| Style | Tebal | Ukuran/baris |
|---|---|---:|
| `V2/Title/36` | ExtraBold | 36/42 |
| `V2/Title/28` | ExtraBold | 28/34 |
| `V2/Title/22` | ExtraBold | 22/28 |
| `V2/Title/18` | ExtraBold | 18/24 |
| `V2/Body/16` | Medium | 16/24 |
| `V2/Body/14` | Medium | 14/20 |
| `V2/Body strong/16` | Bold | 16/24 |
| `V2/Body strong/14` | Bold | 14/20 |
| `V2/Label/16` | ExtraBold | 16/24 |
| `V2/Label/14` | ExtraBold | 14/20 |
| `V2/Label/12` | Bold | 12/16 |
| `V2/Number/56` | Black | 56/64 |
| `V2/Number/40` | Black | 40/48 |
| `V2/Number/28` | ExtraBold | 28/34 |
| `V2/Number/22` | ExtraBold | 22/28 |
| `V2/Number/18` | ExtraBold | 18/24 |
| `V2/Number/16` | ExtraBold | 16/24 |
| `V2/Number/14` | ExtraBold | 14/20 |
| `V2/Density/Name` | ExtraBold | Mengikuti kepadatan |
| `V2/Density/Price` | ExtraBold | Mengikuti kepadatan |

Pada `Density/Name` dan `Density/Price`, ukuran dan tinggi baris juga diikat langsung di lapisan teks. Tanpa ikatan itu, ukuran membeku setelah teks properti diganti (lihat R03 di [validation.md](validation.md)).

## Kepadatan

| Token | Compact | Comfortable | Touch | Kegunaan |
|---|---:|---:|---:|---|
| `density/action-h` | 48 | 52 | 60 | Tinggi aksi operasional. Tidak pernah di bawah 48 |
| `density/key-h` | 48 | 60 | 72 | Tinggi tombol papan angka |
| `density/row-h` | 36 | 52 | 64 | Baris data. 36 hanya untuk pointer di desktop |
| `density/pad-x` | 8 | 12 | 12 | Padding horizontal kartu |
| `density/pad-y` | 8 | 12 | 16 | Padding vertikal kartu |
| `density/gap` | 6 | 8 | 12 | Jarak antar kartu |
| `density/media` | 72 | 88 | 112 | Tinggi area foto |
| `density/tile-min` | 92 | 98 | 112 | Tinggi minimum ubin ringkas, cukup untuk nama dua baris |
| `density/card-min` | 240 | 270 | 312 | Tinggi minimum kartu bermedia, cukup untuk nama dua baris |
| `density/card-text-min` | 160 | 174 | 192 | Tinggi minimum kartu tanpa media |
| `density/name-size` | 14 | 14 | 16 | Ukuran nama produk |
| `density/name-line` | 18 | 20 | 22 | Tinggi baris nama |
| `density/price-size` | 14 | 16 | 18 | Ukuran harga |
| `density/price-line` | 20 | 22 | 24 | Tinggi baris harga |

Comfortable adalah bawaan ponsel. Compact dipakai di 320 px, katalog panjang, dan desktop. Touch untuk tablet kasir dan gudang.

## Ruang, radius, ukuran, gerak

- Ruang: 0, 2, 4, 6, 8, 12, 16, 20, 24, 32, 40, 48
- Radius: 0, 4, 8, 12, 16, 20, 24, 28, 32, pill
- Bentuk tetes: sudut kiri bawah lebih kecil, tiga sudut lain setengah lingkaran. Dipakai untuk inisial produk, jumlah, dan ikon hasil
- Target minimum: 48 px. Ikon: 24 dan 20 px, goresan 1,8 px
- Gerak: 120 ms untuk umpan balik, 240 ms untuk sheet

## Elevasi dan fokus

| Style | Nilai | Pemakaian |
|---|---|---|
| `V2/Elevation/1` | y 1, blur 2 | Kartu di atas kartu |
| `V2/Elevation/2` | y 6, blur 16 | Menu dan pilihan |
| `V2/Elevation/3` | y −8, blur 32 | Sheet dari bawah |
| `V2/Focus` | Cincin 3 px, celah 2 px | Fokus keyboard di semua kontrol |

## Penulisan harga

- Harga POS selalu lengkap. `Rp58.000`, bukan `58 rb`
- Desimal muncul bila ada: `Rp442.937,50`
- Nilai negatif memakai tanda minus di depan: `−Rp8.000`
- Jumlah kolom ditentukan harga terpanjang di katalog aktif, bukan harga yang sedang terlihat. Ponsel 390 px memakai 3 kolom sampai Rp9.999.999, selebihnya 2 kolom. Lebar 320 px selalu 2 kolom
- Bila harga masih tidak muat, kurangi kolom. Jangan bulatkan dan jangan potong
