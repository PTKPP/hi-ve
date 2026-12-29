# RD-04A: pengalaman POS

**Status:** menunggu UX review dan persetujuan Product Owner. RD-04B belum dimulai.

**Rekomendasi: alur ini layak dibawa ke uji pengguna, belum ke pengembangan penuh.** Penjualan tunai, koreksi keranjang, dan pemulihan setelah koneksi putus sudah lengkap sebagai prototipe. Belum ada kasir sungguhan yang mencobanya.

![Kasir baru: penjualan pertama](board-1-kasir-baru.png)

## Cara mencoba

Unduh [`prototype/prototipe-pos.html`](prototype/prototipe-pos.html) lalu buka di browser. File ini berjalan tanpa internet dan tanpa FigCraft. Layar pertama berisi 14 skenario.

Prototipe ini rangkaian layar, bukan aplikasi. Mengetuk satu tombol angka langsung mengisi seluruh nilai, dan layar tidak bisa digulir. Tombol yang tidak termasuk skenario tidak bereaksi.

## Isi

| Hasil | Lokasi |
|---|---|
| File desain | [`Hi-Ve-V2-Exploration.figcraft`](../../../Hi-Ve-V2-Exploration.figcraft), tiga halaman yang namanya memuat `RD-04A` |
| Temuan UX | [findings.md](findings.md) |
| Walkthrough kasir baru dan berpengalaman | [walkthrough.md](walkthrough.md) |
| Validasi dan matriks tugas | [validation.md](validation.md) |
| Ketergantungan kontrak dan kandidat requirement | [contract-dependencies.md](contract-dependencies.md) |
| Komponen baru | [komponen-pos.png](komponen-pos.png), 18 komponen |
| Papan per tugas | [Koreksi](board-2-koreksi.png), [nontunai](board-3-nontunai.png), [koneksi](board-4-koneksi.png), [belum pasti](board-5-belum-pasti.png) |
| Papan per ukuran | [Tablet dan desktop](board-7-adaptif.png), [ponsel dan Dark](board-8-ponsel-dan-dark.png) |
| Semua 123 layar | [`screenshots`](screenshots) |

## Yang berubah dari RD-03.1

![Sebelum dan sesudah](board-6-sebelum-sesudah.png)

- **Outlet, kasir, dan status koneksi selalu di atas**, termasuk saat keranjang, pembayaran, dan struk terbuka.
- **Semua aksi punya nama.** Pindai, Menu, Diskon, dan Ganti batch tidak lagi berupa ikon saja atau area tanpa tanda.
- **Batch ditanya saat barang ditambahkan**, dengan petunjuk mencocokkan kode di kemasan. Barang dengan satu batch dipilihkan otomatis.
- **Menambah dan menghapus bisa diurungkan**, jadi tidak perlu dialog konfirmasi.
- **Pembayaran mengikuti urutan kerja kasir:** total, uang diterima, kembalian. Tombol terakhir menyebut akibatnya.
- **Hasil dibedakan menurut yang benar-benar diketahui:** selesai, tersimpan di perangkat, menunggu uang, belum pasti, belum tercatat, tidak tercatat, dan gagal disimpan.
- **Istilah diganti.** "SKU" menjadi "kode" atau "jenis barang", dan "Status belum pasti" menjadi "Belum pasti tercatat".

Warna, huruf, dan logo RD-03.1 tetap. Komponen lama tidak diubah. Komponen baru memakai nama sendiri dan akan menggantikan yang lama kalau disetujui.

## Alasan dan trade-off

| Keputusan | Alasan | Yang dikorbankan |
|---|---|---|
| Layar awal berisi barang terakhir dijual, tanpa foto | Bisa dibangun tanpa menunggu K1 dan K10 | Barang yang jarang dijual harus dicari |
| Batch ditanya langsung, bukan saat bayar | Barangnya masih di tangan kasir | Satu ketukan tambahan pada barang dengan beberapa batch |
| Pindaian berikutnya memakai batch yang sama | Pindai berturut-turut tetap cepat | Batch bisa keliru kalau kemasannya campur. Kodenya selalu ditampilkan |
| Hapus tanpa konfirmasi, dengan Urungkan | Koreksi lebih cepat | Kasir harus melihat pesan sebelum hilang |
| Tombol Bayar tidak memuat nominal | Total sudah tampil di dekatnya, dan nominal panjang tetap muat | Berbeda dari RD-03.1 |
| Nontunai memakai tiga langkah tertulis | Kasir baru tahu Hi-Ve tidak memeriksa bank | Layar lebih padat bagi kasir berpengalaman |
| Keranjang tablet dan desktop selalu terbuka | Tidak ada pindah layar sebelum bayar | Katalog lebih sempit |
| Harga miliaran memakai lebar dua kolom di mode ringkas | Nominal tidak dipotong atau dibulatkan | Grid sedikit tidak rata untuk barang itu |

## Keputusan yang dibutuhkan

1. **Apakah alur POS ini disetujui untuk uji pengguna?** Saran: 5 kasir baru dan 3 kasir berpengalaman, memakai prototipe ini.
2. **Bolehkah kembalian ditahan saat hasil belum pasti?** Desain menahannya sampai jelas. Ini masih terbuka sejak RD-02.
3. **Bagaimana penjualan nontunai yang batal ditutup?** Kontrak belum punya cara membatalkannya, jadi penjualan itu akan terus muncul di Riwayat.
4. **Bolehkah keranjang bertahan saat aplikasi terkunci?** Desain menyimpannya untuk kasir yang sama. Aplikasi sekarang mengosongkannya.
5. **Apakah penjualan perlu nomor pendek?** `UTM-00127` hanya contoh. Sistem saat ini hanya punya kode panjang yang sulit dibacakan.
6. **Apakah tombol "Uang pas" disetujui (D-09)?**
7. **Bolehkah kasir menjelajah katalog tanpa mencari (K1)?** Layarnya tersedia sebagai kandidat.

## Batasan

- Alur offline tetap menunggu rollout offline disetujui. Layar 6.15 menunjukkan keadaan saat offline belum aktif.
- K1–K10 tidak berubah. Aturan bisnis tidak diubah.
- V1, PRD, backend, database, dan source code tidak disentuh.
