# Ketergantungan kontrak

Label di atas setiap layar di FigCraft menunjukkan statusnya: kontrak ada, kandidat, atau menunggu rollout offline.

## K1–K10 yang menyentuh POS

Definisinya tetap di [RD-02](../rd-02/README.md#ketergantungan-kontrak). K2, K6, K7, dan K9 tidak menyentuh alur ini.

| ID | Yang belum tersedia | Layar | Tanpa perubahan backend |
|---|---|---|---|
| K1 | Menjelajah katalog, kategori, dan varian | 2.11–2.13, A12, A14, T6, P4 | Cari, pindai, dan barang terakhir dijual |
| K3 | Harga banyak barang sekaligus | 2.1, 2.7, 2.12 | Harga dimuat bertahap (2.2) |
| K4 | Kode batch untuk kasir | 2.3, 2.3b, 3.1, 3.10 | **Alur batch belum layak pakai.** Yang tersedia hanya kode panjang internal, dan kasir perlu izin baca stok |
| K5 | Memilih batch saat offline | 6.3, 6.17 | Batch dipilih sebelum koneksi putus |
| K8 | Alasan khusus saat stok atau harga berubah | 3.8, 3.9, 4.11 | Muat ulang data, lalu tampilkan pesan umum |
| K10 | Foto produk | 2.11, T6 | Kartu tanpa foto |

**K4 paling mendesak.** Tanpanya, barang dengan batch tidak bisa dijual dengan aman.

## Kandidat requirement baru

Belum disetujui dan belum ada di PRD.

| Kandidat | Layar | Kalau tidak disetujui |
|---|---|---|
| Barang terakhir dijual, disimpan di perangkat | 2.1 | Layar awal kosong dan hanya berisi pencarian |
| Keranjang bertahan saat terkunci atau koneksi putus | 1.6, 6.15 | Pesan "keranjang aman" harus dihapus, dan kasir mengulang dari awal |
| Membatalkan nontunai yang menunggu | 4.8, 5.1 | Penjualan batal terus muncul di Riwayat |
| Menutup nomor yang belum tercatat | 6.11 | Satu-satunya jalan adalah mengirim lagi |
| Nomor penjualan pendek | N4, 4.5, struk | Tampilkan jam dan nominal |
| Jawaban berbeda saat akun terkunci | 1.5 | Hanya pesan "PIN tidak cocok" |
| Pengingat penjualan yang belum pasti setelah aplikasi dibuka lagi | 6.16 | Kasir harus mencarinya di Riwayat |
| Tombol "Uang pas" (D-09) | N1, 4.1 | Kasir mengetik nominal |

## Aturan yang dipertahankan

- **Mengecek hasil tidak mengirim ulang.** Pengiriman ulang memakai nomor dan isi yang sama, sehingga tidak ada penjualan ganda.
- **Penjualan yang ditolak server tidak tercatat sama sekali.** Keranjang tetap ada.
- **Nontunai belum menjadi penjualan** dan belum mengurangi stok sampai kasir menyatakan uang masuk dan mengisi referensi.
- **Diskon** butuh izin dan paling besar seharga barangnya. Tidak ada persetujuan atasan sekali pakai.
- **Penjualan selesai tidak bisa diubah.** Koreksi lewat retur atau pembatalan oleh yang berwenang.
- **Offline** hanya tunai, butuh PIN lagi, dan berlaku setelah rollout disetujui. Penjualan disimpan di perangkat sebelum layar menyebut tersimpan.
- **Perangkat terikat ke satu outlet.** Hanya Owner yang bisa menggantinya.
