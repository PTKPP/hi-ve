# Temuan UX

Semua temuan berasal dari tinjauan ahli oleh perancang, bukan dari pengguna. Tingkat keparahan memakai skala Nielsen: 4 kritis, 3 besar, 2 kecil, 1 kosmetik.

## A. Temuan pada POS RD-03.1, sudah ditangani

| ID | Tingkat | Lokasi | Bukti | Dampak | Perbaikan di RD-04A |
|---|:---:|---|---|---|---|
| A1 | 4 | Bayar | Tombol **Selesaikan** tidak menyebut bahwa penjualan tidak bisa diubah lagi | Kasir baru bisa menekannya sebelum menerima uang | "Selesaikan penjualan" dengan akibatnya di bawah tombol (4.3) |
| A2 | 4 | Bayar ke hasil | Tidak ada keadaan antara, sehingga ketukan kedua bisa mengenai layar berikutnya | Kembalian terlewat atau penjualan baru terbuka | Tombol mati saat mencatat (4.4). Lihat C1 |
| A3 | 3 | Keranjang | Baris barang yang tertutup tidak memberi tanda bahwa batch dan diskon bisa dibuka | Batch salah tidak dikoreksi | Tombol **Ganti** dan **Diskon** di setiap baris (3.1) |
| A4 | 3 | Batch | Pilihan batch tidak menjelaskan di mana kodenya | Kasir menebak batch | "Cocokkan dengan kode yang tercetak di kemasan" (2.3) |
| A5 | 3 | Jual | Pindai dan kunci hanya ikon | Fungsi utama tidak ditemukan | Semua diberi nama (2.1) |
| A6 | 3 | Jual | Ukuran barang memakai teks paling lemah | 250 mL tertukar dengan 500 mL | Ukuran ditebalkan di bawah nama (2.1) |
| A7 | 3 | Jual | Tidak ada jalan ke riwayat di ponsel | Struk lama dan nontunai tertunda tidak bisa dibuka | Menu kasir (7.1) |
| A8 | 3 | Bayar | Outlet dan kasir tidak terlihat | Salah outlet baru disadari setelah selesai | Selalu di atas (4.1) |
| A9 | 3 | Jual | Tidak ada umpan balik setelah menambah barang selain warna kartu | Barang ganda tidak disadari | Pesan dengan **Urungkan** (2.4) |
| A10 | 2 | Jual, keranjang | Kata "SKU", dan "Tanpa diskon" yang selalu tampil | Beban baca | "Kode", "jenis barang". Diskon hanya muncul kalau ada |
| A11 | 2 | Keranjang | Jumlah hanya bisa diubah satu per satu | Lambat untuk jumlah besar | Ketuk angka untuk mengetik (3.2) |
| A12 | 2 | Hasil | "Kembalian" hanya angka | Kasir baru tidak yakin apa langkah berikutnya | "Berikan kembalian" (4.5) |

## B. Temuan pada rancangan RD-04A sendiri, sudah diperbaiki

| ID | Tingkat | Lokasi | Bukti | Perbaikan |
|---|:---:|---|---|---|
| B1 | 4 | Bayar, 320 × 640 dan 360 × 740 | Baris angka terakhir terpotong | Ukuran pendek memakai tombol 48 dan 52 px (A4, A11) |
| B2 | 3 | Nontunai | "Pastikan uang sudah masuk" tercentang sendiri begitu referensi diketik | Urutan dibalik. Kasir yang menyatakannya lewat tombol (4.9) |
| B3 | 3 | Lanjutan nontunai | Membuka UTM-00128 berakhir di layar UTM-00127 | Setiap transaksi punya lanjutannya sendiri (5.3b, 5.5) |
| B4 | 3 | Keranjang offline | Membuka keranjang kembali ke layar Online | Keranjang offline terpisah (6.17) |
| B5 | 3 | Keranjang 320 px | Tombol Diskon keluar dari kartu, dan harga satuan patah di tengah angka | Tata letak baris disusun ulang (A3, A16) |
| B6 | 2 | Kode batch panjang | Akhiran pembeda terpotong | Kode boleh dua baris |
| B7 | 2 | Ketik jumlah dan diskon | Tombol angka putih di atas putih | Alas abu (3.2, 3.4) |

## C. Masih terbuka

| ID | Tingkat | Lokasi | Dampak | Rekomendasi |
|---|:---:|---|---|---|
| C1 | 3 | Hasil penjualan | Prototipe tidak bisa membuktikan perlindungan ketukan ganda | Saat dibangun, abaikan ketukan selama 600 ms setelah hasil muncul |
| C2 | 3 | Nontunai menunggu | Penjualan yang batal tidak bisa ditutup | Tambahkan pembatalan di kontrak |
| C3 | 3 | Ditolak server | Server tidak menyebut barang mana yang kurang (K8) | Muat ulang saldo, atau tampilkan pesan umum tanpa nama barang |
| C4 | 3 | PIN | Server memberi jawaban sama untuk PIN salah dan akun terkunci | Layar 1.5 menunggu perubahan kontrak. Sementara ini hanya pesan "PIN tidak cocok" yang jujur |
| C5 | 2 | Pindai berturut-turut | Unit dari batch lain ikut memakai batch terakhir | Amati saat uji pengguna |
| C6 | 2 | 320 px | Area ketuk angka jumlah hanya selebar 17–29 px (tinggi 48) | Tombol kurang dan tambah tetap 48 px. Ketik jumlah lewat keranjang pada layar lebih lebar |
| C7 | 2 | Nontunai | Tiga langkah tertulis mungkin mengganggu kasir berpengalaman | Uji apakah perlu bisa diringkas |
| C8 | 2 | Desktop | Pintasan `/`, `F8`, `Esc`, dan `Enter` belum diuji di browser | Periksa bentrok dengan browser dan pemindai USB |
