# Cognitive walkthrough

Ini simulasi oleh perancang yang membayangkan dua jenis kasir. **Bukan hasil uji pengguna.** Penilaian "ya" berarti tidak ditemukan alasan kuat untuk gagal, bukan bukti bahwa kasir berhasil.

Empat pertanyaan di setiap langkah:

- **Tujuan:** apakah langkah ini sesuai dengan yang ingin dilakukan kasir?
- **Terlihat:** apakah tombolnya mudah ditemukan?
- **Akibat:** apakah jelas apa yang akan terjadi?
- **Umpan balik:** apakah hasilnya terlihat?

## Kasir baru: penjualan pertama

Belum pernah memakai Hi-Ve dan tidak diberi petunjuk. Papan: [board-1](board-1-kasir-baru.png).

| Langkah | Layar | Tujuan | Terlihat | Akibat | Umpan balik | Catatan |
|---|---|:---:|:---:|:---:|:---:|---|
| Pilih nama | 1.1 | Ya | Ya | Ya | Ya | Outlet terlihat sebelum masuk |
| Ketik PIN | 1.2, 1.3 | Ya | Ya | Sebagian | Ya | PIN terkirim sendiri. Kasir mungkin mencari tombol masuk |
| Tambah barang | 2.1 | Ya | Ya | Ya | Ya | |
| Pilih batch | 2.3 | **Sebagian** | Ya | Ya | Ya | Kasir baru mungkin belum tahu apa itu batch. Petunjuknya menyebut kemasan |
| Tambah jumlah | 2.4 | Ya | Ya | Ya | Ya | |
| Periksa keranjang | 3.1 | Ya | Ya | Ya | Ya | Boleh dilewati |
| Isi uang | N1 | Ya | Ya | Ya | Ya | Tombol terkunci menyebut alasannya |
| Selesaikan | N2 | Ya | Ya | Ya | Ya | Akibat tertulis di bawah tombol |
| Beri kembalian | N4 | Ya | Ya | Ya | Ya | Ditulis sebagai perintah |

**Risiko terbesar: istilah batch.** Ini perlu diperhatikan pertama kali saat uji pengguna.

## Kasir berpengalaman: cepat dan berulang

Keranjang 2 Madu Randu dan 1 Madu Kaliandra, uang Rp250.000, setelah masuk. Hitungan ketukan dari desain:

| Aksi | Ketukan |
|---|---:|
| Tambah Randu, pilih batch, tambah satu lagi | 3 |
| Tambah Kaliandra (batch dipilih otomatis) | 1 |
| Bayar | 1 |
| Ketik 250.000 (`2` `5` `0` `000`) | 4 |
| Selesaikan | 1 |
| Penjualan baru | 1 |
| **Jumlah** | **11** |

Keranjang tidak wajib dibuka. Waktu pengerjaan belum diukur.

| Kebutuhan | Dukungan | Catatan |
|---|---|---|
| Memindai banyak barang | Kamera tetap terbuka, hasil terakhir tertulis | Batch terakhir dipakai lagi (C5) |
| Memakai keyboard | Pintasan terlihat di desktop | Belum diuji (C8) |
| Melihat banyak barang | Mode ringkas, 3 kolom di ponsel, 6 di desktop | Menunggu K1 |
| Melayani sambil menunggu | **Layani pelanggan lain dulu** | Berlaku untuk nontunai dan hasil belum pasti |

## Skenario pemulihan

| Skenario | Kasir baru | Kasir berpengalaman | Titik yang masih ragu |
|---|---|---|---|
| Koreksi keranjang (3.2, 3.3) | Jumlah 1 menampilkan ikon hapus | Urungkan lebih cepat dari dialog | Berapa lama pesan Urungkan perlu tampil |
| Varian (2.13) | Ukuran dikelompokkan per warna | Satu ketukan menambah satu | Menunggu K1 |
| Diskon tanpa izin (3.6) | Tahu harus meminta Owner | Bisa lanjut tanpa diskon | Tidak ada izin sekali pakai di kontrak |
| Uang kurang (4.2) | Selisih langsung terlihat | Tidak ada langkah tambahan | |
| Stok batch habis (4.11, 3.8, 3.10) | Satu tombol mengambil sisanya | Tidak perlu menghitung | Nama barang butuh K8 |
| Nontunai (4.7–4.10) | Langkah di luar aplikasi ditulis | Bisa ditunda | Kasir bisa menekan **Uang sudah masuk** tanpa memeriksa |
| Koneksi putus (6.1–6.6) | Keranjang aman, langkah berikutnya jelas | Lanjut setelah PIN | Perbedaan "Terputus" dan "Offline" |
| Belum pasti (6.8–6.11) | Diminta tidak mencatat ulang | Bisa melayani pelanggan lain | Pelanggan mungkin tidak mau menunggu kembalian |
| Gagal disimpan (6.7) | Diminta menahan barang dan uang | Bisa mencoba lagi | Perangkat penuh sulit diatasi saat antre |

## Rencana uji pengguna

Belum dilakukan. Usulan: 5 kasir baru dan 3 kasir berpengalaman, masing-masing 30 menit dengan prototipe HTML.

| Tugas | Ukuran | Target usulan |
|---|---|---|
| Penjualan tunai pertama tanpa petunjuk | Selesai tanpa bantuan | Minimal 4 dari 5 |
| Menjelaskan arti "Pilih kode batch" | Jawaban benar | Minimal 4 dari 5 |
| Mengoreksi jumlah dan menghapus barang | Selesai tanpa bantuan | Semua |
| Hasil belum pasti | Tidak mencatat ulang dan tidak memberi kembalian | Semua |
| Jualan offline | Bisa menjelaskan bahwa penjualan belum terkirim | Minimal 7 dari 8 |
