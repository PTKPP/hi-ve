# RD-03: pustaka komponen V2

Semua komponen adalah komponen native di halaman `V2 · Komponen`. Nama properti konsisten: satu nama selalu berarti satu tipe. Teks pada instance diubah lewat properti, bukan dengan mengetik di lapisannya.

## Dasar

![Dasar](library/lib-Core.png)

| Komponen | Kegunaan | Varian | Properti |
|---|---|---|---|
| `Core/Button` | Aksi berlabel. Tinggi mengikuti V2 Density dan tidak pernah di bawah 48 px. | **Kind:** Primary, Strong, Quiet, Soft, Danger<br>**State:** Default, Hover, Pressed, Focus, Disabled, Loading | Icon (ya/tidak), Icon glyph (tukar), Label (teks) |
| `Core/Icon button` | Aksi ikon 48 px. Accessible name wajib diisi untuk pembaca layar. | **Kind:** Surface, Outline, Primary<br>**State:** Default, Hover, Pressed, Focus, Disabled | Icon glyph (tukar), Accessible name (teks) |
| `Core/Field` | Isian teks. Label selalu terlihat, pesan error berada di bawah isian. | **State:** Default, Focus, Filled, Error, Disabled | Label (teks), Icon (ya/tidak), Icon glyph (tukar), Value (teks), Help (teks), Show help (ya/tidak) |
| `Core/Search field` | Cari dan pindai. Accessible name menggantikan label yang tidak terlihat. | **State:** Default, Focus, Filled | Value (teks), Accessible name (teks) |
| `Core/Filter chip` | Penyaring. Yang terpilih memakai isi gelap dan tanda centang. | **Selected:** No, Yes<br>**State:** Default, Hover, Focus, Disabled | Label (teks) |
| `Core/Segment` | Satu pilihan di dalam pengalih, misalnya Tunai atau Nontunai. | **Selected:** No, Yes<br>**State:** Default, Focus, Disabled | Label (teks) |
| `Core/Stepper` | Ubah jumlah. Area tiap tombol 48 px. Jumlah menerima desimal untuk kg dan L. | **Tone:** Context, Primary<br>**State:** Default, Minimum, Maximum, Disabled, Focus | Quantity (teks), Accessible name (teks) |
| `Core/Key` | Tombol papan angka. Tinggi mengikuti kepadatan, minimum 48 px. | **Kind:** Digit, Action, Backspace<br>**State:** Default, Pressed, Focus, Disabled | Label (teks), Accessible name (teks) |
| `Core/Status` | Status dengan ikon dan teks. Warna tidak pernah menjadi satu-satunya tanda. | **Tone:** Online, Offline, Pending, Unknown, Success, Failed, Neutral | Label (teks) |
| `Core/Banner` | Pesan sistem dengan tindakan lanjut. Unknown memakai garis putus, bukan warna error. | **Tone:** Info, Pending, Offline, Unknown, Partial, Failed | Title (teks), Body (teks), Show body (ya/tidak), Show action (ya/tidak) |
| `Core/Nav item` | Tujuan navigasi bawah. | **State:** Default, Current, Focus | Icon glyph (tukar), Label (teks) |
| `Core/Skeleton` | Penanda muat. Bentuknya sama dengan isi yang ditunggu. | **Shape:** Line, Block, Round | – |
| `Core/Empty state` | Kosong, gagal, tanpa izin, dan belum aktif dibedakan lewat ikon serta kalimat. | **Kind:** Empty, Failed, Denied, Not entitled | Title (teks), Body (teks), Show action (ya/tidak) |
| `Core/Choice` | Pilihan tunggal beserta akibatnya. | **Selected:** No, Yes<br>**State:** Default, Focus, Disabled | Title (teks), Body (teks) |
| `Core/Quantity badge` | Jumlah dalam bentuk tetes dari logo. | – | Quantity (teks) |
| `Core/Product media` | Foto opsional. Tanpa foto, inisial menggantikan gambar tanpa membuat data tampak rusak. | **Kind:** Photo, Initials | Photo (tukar), Initials (teks) |
| `Core/Device bar` | Bilah status perangkat untuk mockup. | – | Time (teks) |
| `Core/Sheet header` | Kepala sheet dengan tombol tutup. | – | Title (teks), Body (teks) |
| `Core/Nav tab` | Tujuan navigasi atas untuk desktop. | **State:** Default, Hover, Current, Focus | Label (teks) |

## POS

![POS](library/lib-POS.png)

| Komponen | Kegunaan | Varian | Properti |
|---|---|---|---|
| `POS/Product card` | Kartu produk. Seluruh kartu menambah satu. Harga ditulis lengkap. | **Media:** Photo, Initials, None<br>**State:** Default, Pressed, Focus, In cart, Unavailable | Name (teks), Variant (teks), Price (teks), Reason (teks) |
| `POS/Product tile` | Ubin ringkas untuk katalog 128+ SKU. Harga tetap lengkap, tanpa "rb" atau "jt". | **State:** Default, Pressed, Focus, In cart, Unavailable | Name (teks), Variant (teks), Price (teks), Reason (teks) |
| `POS/Variant option` | Satu varian dari produk yang punya banyak varian. | **State:** Default, Selected, Focus, Unavailable | Label (teks), Price (teks), Reason (teks) |
| `POS/Batch option` | Batch dengan jumlah tersedia. Kode batch untuk kasir bergantung pada K4. | **State:** Default, Selected, Insufficient, Focus, Disabled | Batch code (teks), Available (teks) |
| `POS/Discount control` | Diskon baris. Tanpa izin, isian terkunci dan alasannya terlihat. | **State:** Empty, Applied, Over limit, Locked | Value (teks), Reason (teks) |
| `POS/Cart line` | Baris keranjang. Batch dan diskon hanya terbuka pada baris aktif. | **State:** Summary, Active, Needs batch, Insufficient | Name (teks), Detail (teks), Subtotal (teks), Show batch (ya/tidak), More batches (ya/tidak), Show discount (ya/tidak), Reason (teks) |
| `POS/Order total` | Subtotal, diskon, dan total. Length=Long dipakai mulai Rp1 miliar atau pada 320 px. | **Length:** Regular, Long | Subtotal (teks), Show discount (ya/tidak), Discount (teks), Total (teks) |
| `POS/Pay bar` | Bayar dan pindai di jangkauan ibu jari. | **State:** Empty, Ready, Needs batch, Offline | Summary (teks), Detail (teks), Reason (teks) |
| `POS/Cash summary` | Total, uang diterima, dan kembalian. Kembalian baru muncul setelah uang cukup. | **State:** Waiting, Enough, Short<br>**Length:** Regular, Long | Total (teks), Received (teks), Change (teks), Shortfall (teks) |
| `POS/Commit button` | Satu-satunya tombol yang mencatat penjualan. Terkunci sampai uang cukup dan tidak mengirim dua kali. | **State:** Locked, Ready, Posting, Check status | Label (teks), Reason (teks) |
| `POS/Outcome` | Hasil transaksi. Hanya Completed yang berarti server sudah mencatat. | **Result:** Completed, Saved locally, Awaiting confirmation, Unknown, Failed | Body (teks), Show change (ya/tidak), Change (teks), Show total (ya/tidak), Total (teks) |

## Gudang

![Gudang](library/lib-Warehouse.png)

| Komponen | Kegunaan | Varian | Properti |
|---|---|---|---|
| `Warehouse/Task header` | Tugas, dokumen, barang, dan langkah yang sedang dikerjakan. | **Step:** 1, 2, 3 | Title (teks), Document (teks), Name (teks), Batch code (teks), Route (teks) |
| `Warehouse/Quantity equation` | Dikirim selalu sama dengan diterima ditambah sisa. | **State:** Match, Remaining, Over | Sent (teks), Received (teks), Difference label (teks), Difference (teks) |
| `Warehouse/Unit cell` | Satu sel untuk satu pcs. Pakai sampai 20 pcs, lalu ganti ke Progress bar. | **State:** Counted, Remaining, Discrepancy | – |
| `Warehouse/Progress bar` | Progres untuk jumlah di atas 20 atau satuan kg, g, L, dan mL. Lebar isi diikat ke data. | – | Label (teks) |
| `Warehouse/Scan feedback` | Hasil pindai terakhir. Getar dan suara melengkapi teks, tidak menggantikannya. | **Result:** Match, Wrong SKU, Unrecognized, Over | Title (teks) |
| `Warehouse/Operation step` | Satu operasi server per baris, sehingga gagal sebagian selalu terlihat. | **State:** Done, Posting, Failed, Unknown, Not started | Title (teks), Body (teks) |

## Retail

![Retail](library/lib-Retail.png)

| Komponen | Kegunaan | Varian | Properti |
|---|---|---|---|
| `Retail/Stock cell` | Stok satu SKU di satu lokasi. Kosong dan gagal dimuat dibedakan dengan kata. | **State:** Available, Few left, Out, Failed, Loading | Quantity (teks) |
| `Retail/Location header` | Kepala kolom lokasi. Tanda panah menunjukkan urutan aktif. | **State:** Ready, Sorted, Failed, Loading | Name (teks), Value (teks) |
| `Retail/Product row` | Bagian tetap di kiri tabel. Digabung dengan Stock cell sebanyak jumlah lokasi. | **State:** Default, Hover, Selected, Focus | Name (teks), Variant (teks), Price (teks), Total (teks) |
| `Retail/Transfer plan` | Rencana transfer dengan hasil di kedua lokasi sebelum draf dibuat. | **State:** Ready, Over stock | From (teks), From result (teks), To (teks), To result (teks), Reason (teks) |

## Laporan

![Laporan](library/lib-Reports.png)

| Komponen | Kegunaan | Varian | Properti |
|---|---|---|---|
| `Reports/Metric hero` | Angka utama laporan. Data lama dan data sebagian selalu diberi label. | **State:** Ready, Loading, Stale, Partial<br>**Length:** Regular, Long | Label (teks), Value (teks), Comparison (teks), As of (teks), Reason (teks) |
| `Reports/Delta` | Perubahan dengan arah, tanda, dan angka. | **Direction:** Up, Down, Flat, No baseline | Value (teks) |
| `Reports/Outlet bar` | Tunai dan nontunai per outlet. Lebar batang diikat ke data saat implementasi. | **State:** Ready, Loading, Failed | Name (teks), Value (teks), Reason (teks) |
| `Reports/Row` | Baris tabel laporan dengan angka rata kanan. | **Kind:** Header, Data, Total | Label (teks), Column 1 (teks), Column 2 (teks), Column 3 (teks), Column 4 (teks), Show column 4 (ya/tidak), Column 5 (teks), Show column 5 (ya/tidak) |

## Owner Decision Center

![Owner Decision Center](library/lib-Owner.png)

| Komponen | Kegunaan | Varian | Properti |
|---|---|---|---|
| `Owner/Business header` | Usaha, cakupan data, dan rentang. | – | Show logo (ya/tidak), Name (teks), Scope (teks) |
| `Owner/Impact strip` | Akibat keputusan dalam angka sebelum dan sesudah. | – | Impact (teks), Reason (teks) |
| `Owner/Decision card` | Keputusan yang bisa diambil. Adjustment punya Tolak; Return dan Non-cash tidak, sesuai kontrak (K7). | **Kind:** Adjustment, Return, Non-cash<br>**State:** Ready, Posting, Done, Failed, Unknown, Offline | Title (teks), Body (teks) |
| `Owner/Decision row` | Keputusan berikutnya dalam bentuk ringkas. | **State:** Default, Focus, Done | Title (teks), Body (teks), Action (teks) |

## Ikon dan foto

![Ikon](library/lib-ikon.png)

Ada 43 ikon pada grid 24 px. Foto produk memakai komponen `Photo/*` yang bisa ditukar. Ilustrasi lintas industri hanya contoh, bukan aset produksi.

## Aturan pakai

- **Batch dan diskon** hanya terbuka pada baris keranjang yang aktif. `Show batch` dimatikan untuk produk tanpa batch
- **Tombol selesai** (`POS/Commit button`) adalah satu-satunya tombol yang mencatat penjualan. Tombol terkunci sampai uang cukup, lalu terkunci lagi saat mengirim
- **Belum pasti** memakai ikon tanya dan garis putus, bukan warna merah. Aksinya **Cek status**, bukan **Coba lagi**
- **Gagal sebagian** memakai satu `Warehouse/Operation step` untuk setiap operasi server. Hanya operasi yang gagal yang bisa diulang
- **Kalimat keamanan** seperti "Jangan ulangi penjualan ini" bukan properti, supaya tidak tertukar antarkeadaan
- **Tanpa foto:** `Media=Initials` untuk katalog campuran, `Media=None` bila seluruh katalog tidak berfoto
- **Unit cell** dipakai sampai 20 pcs. Di atas itu, atau untuk kg dan L, pakai `Progress bar`
- **Tabel lokasi** menampilkan paling banyak 6 kolom pada lebar 1440 px. Lokasi lain dipilih lewat tombol **6 dari 8 lokasi**
- Komponen tombol ikon wajib mengisi `Accessible name`
