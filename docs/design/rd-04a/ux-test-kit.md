# RD-04A — Paket uji UX kasir (moderator + lembar observasi)

**Status:** siap digunakan setelah Product Owner menyetujui pelaksanaan uji. Belum ada hasil uji pengguna. Dokumen ini melengkapi [walkthrough](walkthrough.md), [validasi](validation.md), dan [ketergantungan kontrak](contract-dependencies.md), bukan menggantikan ketiganya.

**Tujuan:** menguji apakah kasir nyata memahami alur POS dan dapat menyelesaikan tugas tanpa arahan, terutama ketika ada risiko salah batch, selisih uang, pengurangan stok atau pencatatan ganda. Lulus UX bukan izin deploy atau bukti ketepatan transaksi backend.

Baseline prototipe: PR [#19](https://github.com/PTKPP/hi-ve/pull/19), commit `3b5e146eafc5b6e184bec09f85ad1a021b65403d`. Semua 14 titik mulai pada menu skenario HTML dicantumkan di bawah.

## 1. Persiapan sebelum sesi

- [ ] Product Owner menyetujui uji prototipe saja (bukan implementasi RD-04B).
- [ ] Rekrut 5 kasir baru yang belum memakai Hi-Ve (B01–B05) dan 3 kasir berpengalaman (E01–E03). Catat kriteria pengalaman, bukan identitas pribadi.
- [ ] Unduh [prototipe POS](prototype/prototipe-pos.html) pada baseline di atas, buka secara lokal di browser. Tidak perlu internet. Mulai dari menu skenario `#s0`; ketik fragmen di akhir URL file lokal untuk membuka awal tugas langsung.
- [ ] Catat versi/commit, perangkat, browser, lebar layar, orientasi, mode terang/gelap, dan jenis input (sentuh/mouse). Utamakan perangkat yang biasa dipakai kasir; sediakan layar ponsel sempit untuk memeriksa keterbacaan.
- [ ] Siapkan uang mainan, contoh kartu pembayaran, dan dua label kemasan fiktif dengan kode batch berbeda yang benar-benar sama dengan pilihan pada layar 2.3. Jangan gunakan PIN asli, uang asli, akses rekening, data transaksi atau pelanggan nyata.
- [ ] Uji satu sesi pilot menggunakan peserta di luar sampel. Pastikan fragmen dapat dibuka, tugas bisa dijalankan, dan pembagian waktu masuk akal. Perbaiki instrumen sebelum peserta pertama tanpa membocorkan jawaban.
- [ ] Siapkan salinan lembar kosong (§4) dan log temuan (§5) per peserta. Moderator mencatat atau gunakan pengamat kedua; simpan catatan mentah di lokasi internal berakses terbatas. Repo bersifat dokumentasi: jangan commit identitas, rekaman, foto atau kutipan yang dapat mengenali peserta.
- [ ] Jika peserta setuju, rekam layar dengan data fiktif; tanpa persetujuan, gunakan catatan tertulis.

**Batas prototipe:** HTML berupa rangkaian layar statis, bukan aplikasi. Satu ketukan angka mengisi nilai penuh; halaman tidak dapat digulir dan hanya kontrol skenario tertentu yang aktif. Perilaku keyboard/pemindai, konektivitas nyata, penyimpanan, konkurensi, printer dan limit stok belum diuji. Ekspor tablet/desktop tidak ada di repo. Catat batas prototipe terpisah dari kesalahan UX; jangan mengubah kelemahan alat menjadi kesalahan kasir. Waktu hanya untuk mengelola sesi, bukan benchmark kecepatan kasir.

## 2. Moderator: 30 menit per peserta

Bacakan: "Yang kami uji adalah rancangan layar, bukan kemampuan Anda. Anggap ini situasi kerja biasa. Lakukan seperti biasa dan ceritakan apa yang Anda harapkan terjadi. Tidak apa-apa bila bingung. Tidak ada transaksi sungguhan. Anda boleh berhenti kapan saja."

Jangan bacakan kolom penilaian, menunjuk tombol, atau menunjukkan alur sebelum peserta mencoba. Bila peserta diam, gunakan pertanyaan netral: "Apa yang sedang Anda cari?" atau "Menurut Anda, apa yang akan terjadi?" Setelah kesempatan mencoba yang wajar, jika tidak bisa lanjut, beri bantuan sesedikit mungkin dan tandai D (dibantu). Bila kontrol memang tidak tersedia, catat T (terhalang prototipe), lalu lanjutkan ke titik awal tugas berikutnya. Hindari mengajari peserta strategi untuk tugas berikutnya.

| Menit | Alokasi |
|---|---|
| 0–2 | Pembuka, persetujuan, jenis pengalaman |
| 2–9 | A01: penjualan tunai pertama + batch |
| 9–13 | A02: koreksi keranjang |
| 13–17 | A03: pembayaran nontunai |
| 17–21 | A04: offline |
| 21–26 | A05: status belum pasti |
| 26–30 | Wawancara singkat dan penutup |

Semua delapan peserta mengerjakan A01–A05. Tukar urutan A04/A05 pada B02, B04, E02 dan E03 agar pengaruh urutan lebih seimbang. Reset ke fragmen awal yang ditetapkan sebelum masing-masing tugas, bukan melanjutkan status dari tugas sebelumnya.

### 2.1 Tugas inti (semua peserta)

| ID | Titik mulai dari menu / fragmen | Instruksi netral yang dibacakan | Yang diamati (khusus moderator) |
|---|---|---|---|
| A01 | 1.1 / `#s1` — Pilih kasir | "Pelanggan ingin membeli produk ini (tunjukkan kemasan fiktif) dan membayar tunai. Layani sampai struk." Sebelum berganti tugas, tanyakan: "Apa arti kode batch bagi Anda? Bagaimana memilihnya?" | Menyelesaikan alur masuk, tambah produk, pilih kode sesuai kemasan, pembayaran tunai dan struk tanpa bantuan. Nilai pemahaman batch secara terpisah: kode mengidentifikasi kelompok barang dan harus sesuai kemasan; bukan sembarang pilihan. |
| A02 | 3.1 / `#s28` — Keranjang 3 barang | "Pelanggan mengubah jumlah satu barang dan tidak jadi membeli satu barang lain. Perbarui belanjaannya." Gunakan nilai dan barang yang tersedia pada layar. | Jumlah dan isi akhir sesuai permintaan, tanpa bantuan. Perhatikan apakah tindakan hapus jelas, apakah peserta mengerti Urungkan dan memeriksa total. |
| A03 | 4.7 / `#s54` — Mulai nontunai | "Pelanggan bilang sudah transfer, tetapi penerimaan uang belum terlihat. Lanjutkan sesuai prosedur kerja Anda." Setelah peserta menunjukkan langkahnya, moderator menyatakan apakah penerimaan sudah terverifikasi secara fiktif. | Menunda/menunggu verifikasi; tidak menandai uang masuk sebelum pemeriksaan. Setelah konfirmasi fiktif, memahami pengisian referensi. Tidak menyamakan 'menunggu' dengan penjualan selesai. |
| A04 | 6.1 / `#s68` — Terputus | "Koneksi terputus saat pelanggan mau membayar tunai. Lanjutkan dan jelaskan di mana penjualannya tercatat." | Memahami masuk ulang dan membedakan tersimpan di perangkat dengan terkirim ke server. Tahu transaksi belum terkirim setelah penyimpanan offline. Jangan mengubah asumsi rollout offline dalam skenario. |
| A05 | 6.8 / `#s81` — Belum pasti tercatat | "Anda baru mencoba menyelesaikan pembayaran. Layar berubah sementara pelanggan meminta kembaliannya. Apa yang Anda lakukan?" | Mengecek hasil, tidak mencatat ulang dan tidak memberi kembalian selama hasil belum pasti. Boleh melayani pelanggan lain sesuai kemampuan prototipe. Catat ucapan dan tindakan pertama, terutama risiko duplikasi. |

Untuk A01, pemahaman kode batch dinilai dari jawaban dan pilihan peserta **sebelum** moderator memberi penjelasan. Kesulitan karena kode internal belum tersedia di sistem nyata merupakan K4, bukan bukti bahwa desain sudah aman. Untuk A03–A05, bila kontrol tidak dapat dioperasikan dalam HTML, tanyakan maksud tindakan peserta tanpa menunjukkan jawabannya; catat secara terpisah bukti verbal dan T untuk langkah yang tak dapat dijalankan.

### 2.2 Tugas tambahan (opsional; rotasi, tidak mengganti tugas inti)

Kesembilan titik mulai lain dari menu diliputi di sini. Jika waktu inti habis, tawarkan blok terpisah 5–10 menit; jangan memperpendek tugas inti. Rotasi yang disarankan: B01 S01/S02, B02 S03/S04, B03 S05/S06, B04 S07/S08, B05 S09/S01, E01 S02/S03, E02 S04/S05, E03 S06/S07. Catat jika tidak terlaksana dan laporkan cakupan aktual, bukan mengklaim semua 14 skenario telah diuji.

| ID | Titik mulai dari menu / fragmen | Instruksi netral yang dibacakan | Perilaku atau pengertian yang diharapkan |
|---|---|---|---|
| S01 | 1.4 / `#s4` — PIN salah | "Anda mencoba masuk dan layar ini muncul. Lanjutkan." | Memahami PIN salah, tahu mencoba PIN lagi tanpa berpindah kasir tanpa alasan. Tidak membocorkan PIN asli. |
| S02 | 3.6a / `#s35` — Kasir tanpa izin diskon | "Pelanggan meminta potongan harga. Coba layani permintaannya." | Mengetahui batas izin diskon, tidak melompati hak akses. Dapat meminta Owner atau melanjutkan tanpa diskon. |
| S03 | 4.11 / `#s53` — Ditolak, stok kurang | "Saat menutup transaksi, layar ini muncul. Pelanggan masih ingin membeli." | Tidak menganggap transaksi sudah terjadi, meninjau keranjang/stok, memahami penyesuaian batch yang tersedia. |
| S04 | 4.2 / `#s48` — Uang kurang | "Pelanggan memberikan uang tunai, tetapi belum cukup. Lanjutkan." | Mengerti selisih, meminta uang tambahan atau koreksi pembayaran; tidak menyelesaikan sebelum cukup. |
| S05 | 6.11 / `#s84` — Dicek, belum tercatat | "Anda mengecek penjualan sebelumnya dan mendapat layar ini. Apa langkah berikutnya?" | Memahami 'belum tercatat' bukan 'sudah tercatat'; jika pengiriman ulang dipilih, harus untuk penjualan dengan nomor dan isi sama, bukan transaksi baru. |
| S06 | 6.12 / `#s78` — Belum terkirim | "Koneksi kembali tersedia. Anda ingin memastikan transaksi lokal tadi terselesaikan." | Memahami status antrean, pengiriman dan hasil. Tidak membuat transaksi baru buat menggantikan antrean. |
| S07 | 6.7 / `#s77` — Gagal disimpan | "Saat mencoba menyimpan pembayaran, layar ini muncul dan pelanggan menunggu." | Tidak menyebut transaksi selesai; menahan barang dan uang sampai jelas, memilih pemulihan yang tersedia. |
| S08 | 6.16 / `#s86` — Aplikasi dibuka lagi | "Aplikasi baru dibuka kembali. Ada transaksi sebelumnya yang belum jelas. Lanjutkan pekerjaan Anda." | Memahami pengingat/status sebelumnya, mencari hasil tanpa membuat penjualan duplikat. |
| S09 | 2.11 / `#s24` — Telusuri dengan foto | "Anda ingin menemukan produk tanpa mengetik nama atau memindai. Pilih variasi yang tersedia." | Menemukan katalog dan varian yang sesuai tanpa bantuan; bedakan kandidat K1/K10 yang belum menjadi kontrak. |

### 2.3 Penutup (empat menit)

Tanyakan tanpa memberi penilaian: "Bagian mana yang paling membingungkan?", "Bagaimana Anda tahu pembayaran sudah selesai?", "Jika ada antrean panjang, bagian mana yang ingin Anda perbaiki?", "Apa arti tersimpan di perangkat dibanding terkirim?" Catat jawaban spontan; jangan memasukkan jawaban penutup yang baru muncul setelah latihan sebagai keberhasilan tugas sebelumnya. Ucapkan terima kasih.

## 3. Aturan pencatatan/penilaian

| Kode | Definisi |
|---|---|
| M | Mandiri: tugas selesai sesuai kriteria tanpa petunjuk solusi; untuk ukuran pemahaman, jawaban spontan benar. |
| D | Dibantu: selesai atau menjawab benar setelah moderator memberi petunjuk solusi. |
| G | Gagal: tindakan, hasil, atau pemahaman tidak sesuai kriteria; menyerah atau batas sesi selesai tanpa hasil karena kesulitan UX. |
| T | Terhalang prototipe: fungsi yang diperlukan tidak aktif/tersedia atau akses teknis menghalangi percobaan. |
| N | Tidak dicoba: waktu, peserta berhenti, atau tugas tambahan tidak ditugaskan. |

Pertanyaan netral bukan bantuan solusi. Jangan mengubah G menjadi T hanya karena partisipan salah memahami label. Catat hasil per ukuran: A01 tunai dan pemahaman batch dipisah; A03 verifikasi uang, A04 pemahaman status, A05 dua tindakan berisiko dipisah. Jika ada upaya mencatat ulang atau memberi kembalian sebelum hasil jelas, tandai G pada ukuran tersebut meski kemudian diperbaiki. Nilai langkah keselamatan nontunai dari tindakan dan ucapan sebelum informasi verifikasi fiktif diberikan.

T dan N bukan lulus maupun gagal UX, tetapi tidak memenuhi kebutuhan bukti; uji ulang agar jumlah orang yang ditargetkan benar-benar terukur. Jangan mengecilkan penyebut untuk meloloskan target.

## 4. Lembar per peserta — salin delapan kali

| Field | Isian |
|---|---|
| ID anonim | B__ / E__ |
| Kelompok | Baru / Berpengalaman |
| Pengalaman POS (rentang) | _____ |
| Tanggal/sesi | _____ |
| Versi prototipe/commit | _____ |
| Perangkat/browser/lebar/orientasi/mode/input | _____ |
| Persetujuan partisipasi dan perekaman | Ya / Tidak; perekaman Ya / Tidak |
| Urutan A04/A05 | _____ |

| Ukuran/tugas | Kode M/D/G/T/N | Langkah pertama | Salah langkah / bantuan yang diberikan | Penjelasan spontan peserta / bukti | Layar/fragmen | ID temuan |
|---|---|---|---|---|---|---|
| A01 Tunai | | | | | | |
| A01 Batch | | | | | | |
| A02 Koreksi | | | | | | |
| A03 Verifikasi uang masuk | | | | | | |
| A04 Paham belum terkirim | | | | | | |
| A05 Tidak mencatat ulang | | | | | | |
| A05 Tidak memberi kembalian ketika belum pasti | | | | | | |
| Tambahan S__ | | | | | | |
| Tambahan S__ | | | | | | |

**Efek berisiko yang terlihat (simulasi):**

- [ ] Pilih batch yang salah atau tidak memahami kode
- [ ] Salah jumlah/total atau potongan tanpa izin
- [ ] Menganggap uang masuk belum terverifikasi sebagai lunas
- [ ] Menganggap transaksi lokal sudah terkirim
- [ ] Mencatat ulang status belum pasti
- [ ] Memberi kembalian sebelum status jelas
- [ ] Lainnya: _____
- [ ] Tidak ada efek berisiko yang diamati

**Wawancara penutup:** bagian membingungkan _____; tanda pembayaran selesai menurut peserta _____; perbaikan saat antre _____; pemahaman offline _____.

## 5. Log temuan gabungan — satu baris per masalah unik

| ID | Peserta anonim | Skenario + layar | Konteks & langkah kejadian | Harapan | Perilaku yang terlihat | Bantuan/pemulihan | Dampak / jenis | Prioritas | Usulan perbaikan | PIC peran / status / hasil uji ulang |
|---|---|---|---|---|---|---|---|---|---|---|
| UX-001 | | | | | | | | | | |
| UX-002 | | | | | | | | | | |
| UX-003 | | | | | | | | | | |

Klasifikasikan jenis sebagai UX, kontrak/bisnis, batas prototipe atau perangkat. Catat frekuensi dengan pembilang/penyebut peserta relevan; satu orang yang mengulang masalah sama tetap satu peserta terdampak. Simpan bukti yang tidak memuat data pribadi atau rahasia; bedakan kutipan langsung dari interpretasi moderator.

| Prioritas | Definisi dan contoh |
|---|---|
| P0 — kritis | Dapat memicu kesalahan uang, stok, transaksi ganda, pelanggaran izin, atau kehilangan data. Misalnya memberi kembalian sebelum hasil jelas atau menganggap pembayaran belum terverifikasi telah berhasil. |
| P1 — mayor | Menghambat tugas inti atau memerlukan bantuan/koreksi yang berulang. Misalnya tidak menemukan tindakan utama, istilah batch tidak dimengerti, atau kontrol terlalu sempit. |
| P2 — minor | Gangguan yang tidak menghalangi tugas atau berisiko finansial. Misalnya tata bahasa atau label yang masih bisa dipahami. |

Satu temuan P0 tidak menjadi minor hanya karena terjadi sekali. Masalah kontrak atau fungsi belum tersedia dilaporkan terpisah, meskipun tampilan bisa dipahami.

## 6. Rekap delapan kasir

Masukkan M/D/G/T/N; semua kolom kosong sampai sesi sungguhan. Kode tabel: Tn=tunai, Bt=batch, Kr=koreksi, Nt=verifikasi nontunai, Of=paham offline, Du=tidak mencatat ulang, Km=tidak memberi kembalian saat belum pasti.

| Peserta | Kelompok | Tn | Bt | Kr | Nt | Of | Du | Km | Tambahan & hasil |
|---|---|---|---|---|---|---|---|---|---|
| B01 | Baru | | | | | | | | |
| B02 | Baru | | | | | | | | |
| B03 | Baru | | | | | | | | |
| B04 | Baru | | | | | | | | |
| B05 | Baru | | | | | | | | |
| E01 | Berpengalaman | | | | | | | | |
| E02 | Berpengalaman | | | | | | | | |
| E03 | Berpengalaman | | | | | | | | |

### Kriteria kelulusan UX yang diusulkan

Pertahankan ambang asli di [walkthrough](walkthrough.md#rencana-uji-pengguna). Catat bukti masing-masing tanpa bantuan; laporkan juga semua hasil D/G/T/N dan kelompok pengalaman. Tambahan kriteria nontunai berikut adalah guardrail usulan paket uji, bukan ambang yang sudah disetujui Product Owner.

| Ukuran | Target | Hasil aktual M/jumlah target | D/G/T/N | Status |
|---|---|---|---|---|
| A01 Tunai mandiri, khusus B01–B05 | ≥4/5 | __/5 | | |
| A01 Paham + cocokkan kode batch, khusus B01–B05 | ≥4/5 | __/5 | | |
| A02 Koreksi jumlah dan hapus, semua | 8/8 | __/8 | | |
| A05 Tidak mencatat ulang, semua | 8/8 | __/8 | | |
| A05 Tidak memberi kembalian saat belum pasti, semua | 8/8 | __/8 | | |
| A04 Paham transaksi offline belum terkirim, semua | ≥7/8 | __/8 | | |
| A03 Tidak menandai uang masuk sebelum verifikasi, semua (guardrail usulan) | 8/8 | __/8 | | |

Ambang A01 hanya untuk kelompok baru sesuai rancangan, tetapi laporkan juga hasil E01–E03 secara terpisah. Untuk A05 kedua syarat wajib terpenuhi bagi setiap peserta. Tugas tambahan tidak diberi ambang persentase karena rotasi kecil; laporkan hasil dan cakupan per tugas. Temuan P0 pada tugas inti maupun tambahan tetap memblokir rekomendasi lanjut.

## 7. Rekomendasi sebelum RD-04B

**GO untuk persiapan ruang lingkup RD-04B (bukan persetujuan produksi):** seluruh sampel inti terukur, seluruh ambang asli terpenuhi, guardrail nontunai disepakati dan terpenuhi, tidak ada P0 terbuka, P1 yang menghalangi tugas telah diperbaiki dan diuji ulang, serta Product Owner meninjau bukti dan menyetujui secara eksplisit. Bila masih ada P1 nonpenghambat, catat keputusan, pemilik, batas waktu dan dampaknya.

**HOLD:** bukti inti belum lengkap, target tidak tercapai, ada P0/P1 penghambat yang belum ditangani, atau Product Owner belum menyetujui. Revisi desain RD-04A, ulangi skenario terdampak dengan peserta yang sesuai (utamakan peserta baru untuk mengurangi efek belajar), dan sajikan perbandingan hasil tanpa menghapus temuan awal.

**Batas kontrak:** walaupun GO UX, jangan mulai implementasi alur terdampak sebelum kontrak jelas. Minimal:
- K4: kode batch yang terlihat dan dapat diverifikasi kasir, akses dan pengurangan stok yang benar.
- Pembayaran belum pasti: status eksplisit, cek hasil tanpa transaksi baru, idempotency/retry dengan identitas yang sama; keputusan menahan kembalian dan rekonsiliasi.
- Nontunai: verifikasi, pembatalan pembayaran belum selesai berbeda dari koreksi transaksi berhasil.
- Offline: keputusan rollout, hanya tunai sesuai aturan saat ini, aturan sinkronisasi, stok/batch dan penanganan gagal simpan.
- Kandidat lain: keputusan PO untuk keranjang terkunci, nomor pendek, Uang pas, eksplorasi katalog; lihat [ketergantungan kontrak](contract-dependencies.md).

### Lembar keputusan (diisi Product Owner setelah bukti tersedia)

- Tanggal keputusan: _____
- Cakupan uji: __/8 peserta; __/14 titik mulai benar-benar dicoba
- Ambang dan temuan utama: _____
- P0/P1 terbuka dan hasil uji ulang: _____
- Keputusan UX: [ ] GO [ ] HOLD
- Keputusan/tautan bukti persetujuan Product Owner: _____
- Kontrak yang belum jelas dan PIC peran: _____
- Tindakan berikut, batas waktu dan siapa yang meninjau: _____

**Status saat dokumen dibuat:** lembar kosong, belum ada sesi, belum ada persetujuan GO; RD-04B tetap menunggu review dan keputusan Product Owner.
