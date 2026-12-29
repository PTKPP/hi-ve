# RD-03.1: spesifikasi token warna

Nilai diambil dari koleksi variabel `V2 Palette`, `V2 Color`, dan `V2 Context` di `Hi-Ve-V2-Exploration.figcraft`. Token tipografi, ruang, radius, elevasi, dan kepadatan tidak berubah, lihat [RD-03](../rd-03/tokens.md).

Kolom RD-03 berisi nilai lama (Light / Dark). Tanda – berarti token baru.

## Brand

| Token | CSS | Light | Dark | RD-03 | Kegunaan |
|---|---|---|---|---|---|
| `color/brand/accent` | `--hv2-brand-accent` | #FF8A2B | #FF8A2B | – | Oranye logo. Heksagon, daun, dan aksi utama |
| `color/brand/ink` | `--hv2-brand-ink` | #4B4B4B | #F5F5F5 | – | Huruf logo |
| `color/brand/text` | `--hv2-brand-text` | #A84B00 | #FF8A2B | – | Oranye yang aman untuk teks. Oranye logo hanya 2,4:1 di atas putih |

## Permukaan

| Token | CSS | Light | Dark | RD-03 | Kegunaan |
|---|---|---|---|---|---|
| `color/bg/canvas` | `--hv2-bg-canvas` | #F5F5F5 | #0F1115 | #EEF2E6 / #0A1712 | Latar layar |
| `color/bg/surface` | `--hv2-bg-surface` | #FFFFFF | #181B21 | #FFFFFF / #13261D | Kartu, sheet, tabel |
| `color/bg/sunken` | `--hv2-bg-sunken` | #F5F5F5 | #22262E | #EEF2E6 / #1D362B | Area di dalam kartu |
| `color/bg/placeholder-on-panel` | `--hv2-bg-placeholder-on-panel` | #5B606B | #5B606B | – | Inisial di atas panel atau kartu dalam keranjang |
| `color/bg/placeholder` | `--hv2-bg-placeholder` | #E9EAED | #2A2F38 | – | Inisial pengganti foto produk |
| `color/bg/photo` | `--hv2-bg-photo` | #FFFFFF | #A8ADB7 | – | Alas foto produk, supaya barang gelap tetap terlihat |
| `color/bg/in-cart` | `--hv2-bg-in-cart` | #1F2329 | #383D46 | – | Kartu produk yang sudah masuk keranjang |
| `color/bg/panel` | `--hv2-bg-panel` | #1F2329 | #22262E | #0D2E23 / #1A3B2D | Panel arang: header, keranjang, pay bar |
| `color/bg/panel-raised` | `--hv2-bg-panel-raised` | #2A2F38 | #2A2F38 | #1A4637 / #264E3D | Kartu di atas panel |
| `color/bg/panel-strong` | `--hv2-bg-panel-strong` | #383D46 | #383D46 | #2C5E4C / #325F4B | Kontrol di atas panel |
| `color/overlay` | `--hv2-overlay` | #0B0D10, 66% | #0B0D10, 66% | #07130E, 66% / #07130E, 66% | Tirai di belakang sheet |
| `color/shadow` | `--hv2-shadow` | #0F1115, 15% | #000000, 50% | #0A1712, 15% / #000000, 50% | Bayangan elevasi |

## Teks dan netral

| Token | CSS | Light | Dark | RD-03 | Kegunaan |
|---|---|---|---|---|---|
| `color/text/primary` | `--hv2-text-primary` | #1F2329 | #E9EAED | #0F231B / #F0F5EA | Judul, isi, nominal |
| `color/text/secondary` | `--hv2-text-secondary` | #4B4B4B | #A8ADB7 | #50635A / #A9BDB2 | Metadata |
| `color/text/on-panel` | `--hv2-text-on-panel` | #FFFFFF | #F5F5F5 | #FFFFFF / #F6FAF1 | Teks di panel |
| `color/text/on-panel-muted` | `--hv2-text-on-panel-muted` | #C6C9CF | #C6C9CF | #BFD3C8 / #BFD3C8 | Metadata di panel |
| `color/text/on-primary` | `--hv2-text-on-primary` | #0F1115 | #0F1115 | #0D2E23 / #0D2E23 | Teks di atas oranye. Putih hanya 2,4:1 |
| `color/text/on-strong` | `--hv2-text-on-strong` | #FFFFFF | #0F1115 | #FFFFFF / #0D2E23 | Teks di aksi kuat |
| `color/text/on-danger` | `--hv2-text-on-danger` | #FFFFFF | #33090F | #FFFFFF / #33130A | Teks di aksi bahaya |
| `color/border/subtle` | `--hv2-border-subtle` | #DCDEE2 | #343943 | #D3DCC9 / #2B463A | Pemisah nonkontrol |
| `color/text/on-disabled` | `--hv2-text-on-disabled` | #5B606B | #A8ADB7 | #50635A / #A9BDB2 | Teks nonaktif, tetap terbaca |

## Interaksi dan fokus

| Token | CSS | Light | Dark | RD-03 | Kegunaan |
|---|---|---|---|---|---|
| `color/action/primary` | `--hv2-action-primary` | #FF8A2B | #FF8A2B | #C5F04A / #C5F04A | Satu aksi utama per layar |
| `color/action/primary-hover` | `--hv2-action-primary-hover` | #F27A17 | #FFA75E | #B2DF32 / #D5F67E | Hover |
| `color/action/primary-pressed` | `--hv2-action-primary-pressed` | #DB6A0B | #F27A17 | #9CC81F / #B2DF32 | Tekan |
| `color/action/strong` | `--hv2-action-strong` | #1F2329 | #C6C9CF | #0D2E23 / #C5F04A | Aksi penting tanpa oranye, kebalikan latar |
| `color/action/strong-hover` | `--hv2-action-strong-hover` | #383D46 | #DCDEE2 | #1A4637 / #D5F67E | Hover |
| `color/action/strong-pressed` | `--hv2-action-strong-pressed` | #4B4B4B | #A8ADB7 | #2C5E4C / #B2DF32 | Tekan |
| `color/action/danger` | `--hv2-action-danger` | #B8152E | #FF9BA4 | #AE3F1A / #FFA583 | Aksi yang membuang data |
| `color/action/danger-hover` | `--hv2-action-danger-hover` | #981025 | #FFBCC2 | #923313 / #FFBEA4 | Hover |
| `color/action/danger-pressed` | `--hv2-action-danger-pressed` | #7A0B1C | #FF9BA4 | #77290F / #FFA583 | Tekan |
| `color/selected/bg` | `--hv2-selected-bg` | #FFE8D6 | #38281C | #E6F7BD / #2C4522 | Pilihan aktif |
| `color/selected/text` | `--hv2-selected-text` | #1F2329 | #FFD3B0 | #0D2E23 / #E2F8AE | Teks pilihan aktif |
| `color/selected/line` | `--hv2-selected-line` | #1F2329 | #E9EAED | – | Garis pilihan aktif. Netral agar tidak tertukar dengan garis bahaya atau peringatan |
| `color/control/outline` | `--hv2-control-outline` | #757A84 | #8B919C | #6C8176 / #7E978A | Batas kontrol |
| `color/control/outline-on-panel` | `--hv2-control-outline-on-panel` | #A8ADB7 | #A8ADB7 | #8FB0A0 / #8FB0A0 | Batas kontrol di panel |
| `color/control/disabled` | `--hv2-control-disabled` | #E9EAED | #22262E | #DCE3D4 / #22392E | Isi nonaktif |
| `color/control/focus` | `--hv2-control-focus` | #0F1115 | #FFFFFF | #0D2E23 / #C5F04A | Cincin fokus. Tidak memakai oranye |

## Status

| Token | CSS | Light | Dark | RD-03 | Kegunaan |
|---|---|---|---|---|---|
| `color/status/success` | `--hv2-status-success` | #0B6B3E | #7EDCA9 | #0F5C46 / #9AE3C0 | Berhasil, online |
| `color/status/success-bg` | `--hv2-status-success-bg` | #DDF3E5 | #143524 | #D9F1E4 / #173F31 | Latar berhasil |
| `color/status/warning` | `--hv2-status-warning` | #765800 | #FFE07A | #714600 / #FFD582 | Perlu tindakan: batch kosong, stok menipis, gagal sebagian |
| `color/status/warning-bg` | `--hv2-status-warning-bg` | #FFF3B5 | #38310F | #FFF0CF / #3D3012 | Latar peringatan |
| `color/status/warning-accent` | `--hv2-status-warning-accent` | #FFD433 | #FFD433 | #FFC658 / #FFC658 | Peringatan di atas panel |
| `color/status/danger` | `--hv2-status-danger` | #B8152E | #FF9BA4 | #AE3F1A / #FFA583 | Gagal, kosong |
| `color/status/danger-bg` | `--hv2-status-danger-bg` | #FDE3E6 | #451A20 | #FBE5DB / #45241A | Latar gagal |
| `color/status/info` | `--hv2-status-info` | #0B5CAD | #93C5FF | – | Keterangan tanpa tindakan |
| `color/status/info-bg` | `--hv2-status-info-bg` | #E0EDFB | #15304D | – | Latar keterangan |
| `color/status/pending` | `--hv2-status-pending` | #7A2E8E | #E2A8F0 | – | Belum final: menunggu konfirmasi atau kirim |
| `color/status/pending-bg` | `--hv2-status-pending-bg` | #F3E3F8 | #3D2145 | – | Latar menunggu |
| `color/status/offline` | `--hv2-status-offline` | #FFFFFF | #FFFFFF | – | Teks dan ikon offline |
| `color/status/offline-bg` | `--hv2-status-offline-bg` | #4B4B4B | #5B606B | – | Offline. Abu padat, satu-satunya status dengan isi gelap |
| `color/status/danger-on-panel` | `--hv2-status-danger-on-panel` | #FF9BA4 | #FF9BA4 | #FFA583 / #FFA583 | Gagal di atas panel |

## Grafik

| Token | CSS | Light | Dark | RD-03 | Kegunaan |
|---|---|---|---|---|---|
| `color/data/quantity` | `--hv2-data-quantity` | #5B606B | #A8ADB7 | – | Jumlah tunggal: batang stok, sel unit, progres |
| `color/data/1` | `--hv2-data-1` | #1F4F8F | #5B9BF0 | #2C5E4C / #8FC9AC | Seri 1 |
| `color/data/2` | `--hv2-data-2` | #1FA3B0 | #0E9690 | #6F9A86 / #4F836C | Seri 2 |
| `color/data/3` | `--hv2-data-3` | #7D57C9 | #A584EE | – | Seri 3 |
| `color/data/4` | `--hv2-data-4` | #B88600 | #C08D14 | – | Seri 4 |
| `color/data/5` | `--hv2-data-5` | #CF4F8A | #DF6A9F | – | Seri 5 |
| `color/data/track` | `--hv2-data-track` | #E9EAED | #2A2F38 | #EEF2E6 / #1D362B | Jalur batang |

## Warna konteks

`Base` untuk kartu dan latar, `Panel` untuk permukaan arang. `ctx/accent` dari RD-03 dihapus dan diganti `ctx/brand`, supaya oranye tidak lagi dipakai untuk harga dan total.

| Token | Base | Panel |
|---|---|---|
| `ctx/bg` | `color/bg/surface` | `color/bg/panel` |
| `ctx/raised` | `color/bg/sunken` | `color/bg/panel-raised` |
| `ctx/control` | `color/bg/surface` | `color/bg/panel-strong` |
| `ctx/placeholder` | `color/bg/placeholder` | `color/bg/placeholder-on-panel` |
| `ctx/ink` | `color/text/primary` | `color/text/on-panel` |
| `ctx/muted` | `color/text/secondary` | `color/text/on-panel-muted` |
| `ctx/brand` | `color/brand/text` | `color/brand/accent` |
| `ctx/logo` | `color/brand/ink` | `color/text/on-panel` |
| `ctx/line` | `color/border/subtle` | `color/bg/panel-strong` |
| `ctx/outline` | `color/control/outline` | `color/control/outline-on-panel` |
| `ctx/focus` | `color/control/focus` | `color/text/on-panel` |
| `ctx/selected` | `color/selected/bg` | `color/bg/panel-strong` |
| `ctx/on-selected` | `color/selected/text` | `color/text/on-panel` |
| `ctx/selected-line` | `color/selected/line` | `color/text/on-panel` |
| `ctx/disabled` | `color/control/disabled` | `color/bg/panel-raised` |
| `ctx/on-disabled` | `color/text/on-disabled` | `color/text/on-panel-muted` |
| `ctx/warning` | `color/status/warning` | `color/status/warning-accent` |
| `ctx/danger` | `color/status/danger` | `color/status/danger-on-panel` |

## Nada ikon

| Mode | Warna |
|---|---|
| Ink | `ctx/ink` |
| Muted | `ctx/muted` |
| Brand | `ctx/brand` |
| On primary | `color/text/on-primary` |
| On strong | `color/text/on-strong` |
| On danger | `color/text/on-danger` |
| Selected | `ctx/on-selected` |
| Danger | `ctx/danger` |
| Notice | `ctx/warning` |
| Disabled | `ctx/on-disabled` |
| Success | `color/status/success` |
| Warning | `color/status/warning` |
| Status danger | `color/status/danger` |
| Info | `color/status/info` |
| Pending | `color/status/pending` |
| Offline | `color/status/offline` |
