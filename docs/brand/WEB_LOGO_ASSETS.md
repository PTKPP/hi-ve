# HI-VE — Logo untuk website

Aset website berasal dari `Asset-1.png` dan `Asset-3.png` di arsip resmi `Hi-Ve.7z` yang diberikan pemilik. Palet kedua berasal dari `Asset-2.png` dan `Asset-4.png`. SVG adalah tracing path, bukan master vektor desain.

## Lokasi dan penggunaan

Path: `apps/landing/public/brand/`.

- `logo-light.svg`, `logo-dark.svg`: logo utama charcoal-oranye untuk latar terang dan gelap.
- `mark-light.svg`, `mark-dark.svg`, `favicon.svg`: ikon HI dengan hexagon dan daun.
- `hi-ve-logo-olive-light.svg`, `hi-ve-logo-olive-dark.svg`, `hi-ve-mark-olive-*.svg`: alternatif olive/sage.
- `logo-light.png` dan `logo-dark.png`: fallback PNG transparan, 292 × 118.
- `logo-light-128w.webp` dan `logo-dark-128w.webp`: WebP kecil untuk thumbnail (128 px). Untuk hero/high DPI, gunakan SVG atau ekspor resolusi besar dari paket ZIP.
- `favicon.ico` (16/32 px), `favicon-32.png`, `apple-icon-180.png`: ikon browser dan Apple.

Website `apps/landing/public/index.html` sudah menggunakan logo responsif berbasis `<picture>`, SVG favicon, ICO fallback, dan Apple touch icon. CSS mengimbangi `prefers-color-scheme: dark` agar logo putih/oranye tidak ditampilkan di latar putih.

Proses build landing di `apps/scripts/build-static.mjs` menyalin aset `apps/landing/public/` sehingga tersedia di URL `/brand/`.

## Batas dan QA

- SVG berupa `path`, tidak membutuhkan font atau resource eksternal.
- Palette: charcoal `#4F4A45`; orange `#ED7D31`; teks dark `#F5F5F5`; orange dark `#FF8A2B`.
- Master sumber PNG berukuran 292 × 118; hasil SVG adalah tracing, bukan file master profesional. Untuk keperluan produksi berskala sangat besar, verifikasi dengan desainer.
- Penambahan ini **tidak** mengubah ikon PWA kasir, konfigurasi manifest kasir, aplikasi superadmin, API, atau database.
- Paket lengkap berisi keluaran ukuran besar dan format tambahan tersedia terpisah sebagai ZIP.
