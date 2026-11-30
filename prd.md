# Product Requirements Document (PRD)
## SmartBus — Sistem Informasi Pemesanan Tiket dan Operasional Terminal Ngabang

| Informasi | Keterangan |
|---|---|
| Nama proyek | SmartBus |
| Kode dokumen | PRD-SB-001 |
| Versi | 1.0 |
| Tanggal dokumen acuan | 19 Oktober 2026 |
| Tim | Kelompok 9 |
| Penyusun pada template | Fernandes Saka dan Fakhrullah Riski Yuliansyah |
| Mata kuliah | Rekayasa Web |
| Dosen | Rudy Hartono, M.Kom. |
| Program studi | Sistem Informasi |
| Status | Draf untuk ditinjau |

> **Catatan sumber dan kelengkapan:** PRD ini disusun dari template *RDH_2026_Template-Dokumen-RE-SRS.docx* dan rancangan layar *design web kelompok 9.pdf*. Template SRS masih berisi sejumlah placeholder dan tidak memuat hasil wawancara, kuesioner, persetujuan, atau angka target kualitas yang telah disahkan. Karena itu, bagian yang diturunkan dari rancangan layar dinyatakan sebagai kebutuhan rancangan; hal yang belum didukung dokumen ditandai **Perlu konfirmasi**, bukan dianggap sebagai fakta hasil elisitasi.

---

## Riwayat Perubahan

| Versi | Tanggal | Penulis | Deskripsi |
|---|---|---|---|
| 0.1 | 30-11-2026 | Kelompok 9 | Draf awal PRD berdasarkan template SRS dan rancangan antarmuka |
| 1.0 | — | — | Menunggu tinjauan dan persetujuan |

## 1. Pendahuluan

### 1.1 Tujuan Dokumen
Dokumen ini menjelaskan tujuan produk, ruang lingkup, pemangku kepentingan, kebutuhan fungsional dan non-fungsional, serta kriteria penerimaan SmartBus. Dokumen menjadi acuan bagi pengembang, penguji, anggota tim, dan dosen dalam membangun serta mengevaluasi aplikasi web.

### 1.2 Ruang Lingkup Produk

**Nama produk:** SmartBus — Sistem Informasi Pemesanan Tiket dan Operasional Terminal Ngabang.

**Fungsi dalam cakupan:**
1. Autentikasi pengguna berdasarkan peran.
2. Pencarian jadwal, pemilihan kursi, pemesanan dan pembayaran tiket.
3. Penerbitan dan penampilan e-tiket.
4. Pengelolaan armada bus dan jadwal keberangkatan.
5. Operasional loket, pemantauan peron, pengelolaan operator, serta laporan terminal.

**Di luar lingkup / belum ditunjukkan dalam sumber:** pelacakan GPS bus, aplikasi native Android/iOS, integrasi akuntansi, pengelolaan penggajian, dan integrasi API pembayaran tertentu. Fitur-fitur ini tidak dinyatakan sebagai bagian produk sampai disepakati.

**Manfaat yang dituju:** menyatukan proses pemesanan tiket dan pengelolaan operasional Terminal Ngabang dalam satu ruang kerja, membantu pelanggan mencari perjalanan dan memperoleh tiket, serta membantu petugas dan pengelola memantau aktivitas terminal.

### 1.3 Definisi, Akronim, dan Singkatan

| Istilah | Definisi |
|---|---|
| SRS | Software Requirements Specification |
| PRD | Product Requirements Document |
| SmartBus | Nama sistem pemesanan tiket dan operasional Terminal Ngabang |
| E-tiket | Tiket elektronik yang menampilkan rincian perjalanan dan kode booking |
| Kode booking | Kode identifikasi pemesanan |
| Peron | Area tempat bus menaikkan atau menurunkan penumpang |
| Operator | Perusahaan otobus yang terdaftar pada terminal |
| MoSCoW | Metode prioritas Must, Should, Could, Won't |
| KF | Kebutuhan Fungsional |
| KNF | Kebutuhan Non-Fungsional |

### 1.4 Referensi
- *RDH_2026_Template-Dokumen-RE-SRS.docx*, template Requirements Engineering / SRS, mengacu pada ISO/IEC/IEEE 29148:2018.
- *design web kelompok 9.pdf*, rancangan antarmuka SmartBus Terminal Ngabang, 13 halaman.
- Bootstrap 5 sebagai framework CSS yang diminta untuk implementasi antarmuka.

### 1.5 Gambaran Isi
Bab 2 menjelaskan latar belakang dan stakeholder; bab 3 mencatat status elisitasi; bab 4 menjelaskan sistem dan hak akses; bab 5 menjabarkan antarmuka; bab 6 dan 7 memuat kebutuhan fungsional dan non-fungsional; bab 8 memuat prioritas dan risiko; bab 9–10 menjelaskan validasi serta pengelolaan perubahan.

## 2. Latar Belakang dan Analisis Stakeholder

### 2.1 Latar Belakang Masalah
Rancangan SmartBus menggambarkan layanan tiket dan operasional Terminal Ngabang melalui beberapa area: halaman pelanggan untuk mencari perjalanan, memilih kursi, membayar dan melihat e-tiket; halaman petugas loket untuk pemesanan cepat serta verifikasi; halaman admin untuk mengelola bus dan jadwal; serta halaman pengelola terminal untuk memantau peron, operator, dan laporan. Rancangan tersebut mengarah pada kebutuhan satu sistem web yang menyatukan aktivitas-aktivitas tersebut. Dokumen sumber tidak menyertakan uraian observasi kondisi berjalan atau bukti masalah lapangan, sehingga detail proses manual dan akar masalah perlu dikonfirmasi kepada pihak terminal.

### 2.2 Kebutuhan Bisnis

| ID | Kebutuhan bisnis | Indikator keberhasilan yang diusulkan |
|---|---|---|
| KB-01 | Pelanggan dapat menemukan jadwal dan melakukan pemesanan tiket melalui web. | Alur pencarian sampai pemesanan dapat diselesaikan pada pengujian penerimaan. |
| KB-02 | Pelanggan dapat memilih kursi, menyelesaikan pembayaran, dan mengakses e-tiket. | Status pemesanan dan pembayaran tampil konsisten pada halaman pesanan/e-tiket. |
| KB-03 | Admin dapat mengelola data bus dan jadwal keberangkatan. | Data bus dan jadwal yang ditambah/diubah tampil pada daftar terkait. |
| KB-04 | Petugas loket dapat membantu pemesanan serta memverifikasi pembayaran dan mencetak tiket. | Petugas dapat mencari jadwal, memverifikasi kode booking, dan menjalankan proses cetak pada skenario uji. |
| KB-05 | Pengelola dapat memantau peron, operator, aktivitas keberangkatan, dan laporan. | Informasi operasional tampil pada halaman pengelola dan dapat diperbarui sesuai hak akses. |

*Indikator di atas merupakan kriteria usulan untuk pengujian, bukan hasil pengukuran aktual.*

### 2.3 Daftar Stakeholder

| Stakeholder | Peran | Kepentingan | Pengaruh | Pelibatan yang diperlukan |
|---|---|---|---|---|
| Pelanggan | Pengguna layanan tiket | Mencari perjalanan, memilih kursi, membayar, melihat e-tiket | Sedang | Uji alur/prototipe dan umpan balik |
| Petugas loket | Melayani transaksi di loket | Pemesanan cepat, verifikasi pembayaran, cetak tiket | Tinggi | Wawancara dan uji penerimaan |
| Pengelola terminal | Mengawasi operasional terminal | Memantau peron, operator, keberangkatan dan laporan | Tinggi | Wawancara, review dashboard |
| Admin sistem | Mengelola data dan akses sistem | Mengelola bus, jadwal dan akun sesuai kewenangan | Tinggi | Review kebutuhan dan uji fungsi |
| Operator bus | Penyedia layanan armada | Informasi armada, rute dan jadwal yang benar | Sedang | Konfirmasi data operasional |

*Daftar peran diadaptasi dari peran dan menu yang tampak pada rancangan. Bentuk pelibatan di atas adalah rencana; belum ada bukti pelaksanaan elisitasi di dokumen sumber.*

### 2.4 Profil Pengguna (Persona)

| Atribut | Persona 1 — Pelanggan | Persona 2 — Petugas loket |
|---|---|---|
| Peran | Pengguna yang membeli tiket | Petugas layanan terminal |
| Literasi digital | Belum ditentukan | Belum ditentukan |
| Perangkat utama | Peramban pada perangkat pengguna; detail belum ditentukan | Komputer/laptop loket (inferensi dari rancangan dashboard) |
| Tujuan | Menemukan jadwal, memilih kursi, membayar dan menunjukkan e-tiket | Membantu pemesanan, memverifikasi pembayaran dan mencetak tiket |
| Kendala | Ketersediaan kursi dan batas waktu penahanan kursi perlu jelas | Ketepatan kode booking dan status pembayaran perlu terjaga |

### 2.5 Catatan Elisitasi
Template SRS menyediakan metode wawancara, kuesioner, observasi/studi dokumen, tetapi file yang diberikan tidak berisi tanggal, responden, transkrip, hasil survei, atau ringkasan temuan yang terisi.

| Teknik | Status berdasarkan berkas |
|---|---|
| Wawancara | Belum ada bukti/hasil pada dokumen |
| Kuesioner | Belum ada bukti/hasil pada dokumen |
| Studi dokumen | Tersedia: template SRS dan rancangan UI 13 halaman |
| Observasi | Belum ada bukti/hasil pada dokumen |

Temuan yang dapat diturunkan dari rancangan UI: tersedia alur pelanggan dari beranda sampai e-tiket; terdapat dashboard admin untuk data bus dan jadwal; terdapat ruang kerja petugas loket; serta dashboard pengelola dengan modul peron, operator dan laporan.

## 3. Deskripsi Umum Sistem

### 3.1 Perspektif Produk
SmartBus dirancang sebagai aplikasi web untuk layanan tiket dan operasional Terminal Ngabang. Sistem memiliki antarmuka pelanggan dan ruang kerja internal berdasarkan peran. Rancangan tidak menjelaskan arsitektur backend, layanan eksternal, atau basis data yang dipakai.

### 3.2 Fungsi Utama
- Login dan pemilihan/otorisasi peran.
- Pencarian perjalanan berdasarkan asal, tujuan, dan tanggal.
- Pemilihan kursi serta pengisian data penumpang.
- Pemilihan metode pembayaran dan penampilan status pesanan.
- Penerbitan e-tiket berkode booking.
- Pengelolaan bus dan jadwal oleh admin.
- Pemesanan cepat, verifikasi pembayaran, dan cetak tiket oleh petugas loket.
- Monitoring ringkasan terminal, peron, operator, dan laporan oleh pengelola.

### 3.3 Kelas Pengguna dan Hak Akses

| Peran | Deskripsi | Hak akses utama |
|---|---|---|
| Pelanggan | Pengguna layanan perjalanan | Beranda, cari tiket, pilih kursi, pesanan, pembayaran, e-tiket |
| Petugas | Petugas loket | Dashboard loket, cari jadwal, pemesanan cepat, verifikasi pembayaran, cetak tiket |
| Pengelola | Pengelola Terminal Ngabang | Ringkasan, monitoring peron, operator bus, laporan |
| Admin | Administrator sistem/operasional | Dashboard admin, data bus, jadwal |

Hak akses final dan kebijakan pengelolaan akun perlu disahkan pemilik sistem.

### 3.4 Lingkungan Operasi
- Aplikasi berbasis web dan diakses melalui peramban.
- Antarmuka ditargetkan responsif untuk desktop, tablet, dan ponsel.
- Framework CSS implementasi: **Bootstrap 5**.
- Backend, basis data, hosting, versi peramban minimum, dan integrasi layanan belum ditentukan oleh berkas sumber (**Perlu konfirmasi**).

### 3.5 Batasan
| ID | Jenis | Batasan |
|---|---|---|
| BT-01 | Teknologi | Antarmuka web menggunakan Bootstrap 5 sesuai keputusan proyek. |
| BT-02 | Lingkup | Fitur mengikuti halaman dan alur yang tercantum pada rancangan 13 halaman. |
| BT-03 | Integrasi | Penyedia pembayaran, API, dan mekanisme notifikasi belum ditentukan. |
| BT-04 | Data | Angka, tanggal, nama operator, harga dan kode booking pada mockup adalah data contoh, bukan data operasional terverifikasi. |

## 4. Kebutuhan Antarmuka Eksternal

| ID | Jenis | Kebutuhan |
|---|---|---|
| KA-01 | Antarmuka pengguna | Mengikuti rancangan SmartBus: identitas SB/SmartBus, navigasi jelas, layout bersih, dominasi hitam-putih/abu-abu, tabel, kartu ringkasan, formulir dan status. Dibangun responsif dengan Bootstrap 5. |
| KA-02 | Antarmuka perangkat lunak | API/backend, format pertukaran data, dan autentikasi teknis belum dijelaskan; perlu ditetapkan pada desain teknis. |
| KA-03 | Antarmuka perangkat keras | Rancangan petugas memuat aksi cetak tiket. Jenis printer dan dukungan perangkat belum ditentukan. |
| KA-04 | Antarmuka komunikasi | Akses web melalui HTTP/HTTPS; penerapan HTTPS diperlukan pada deployment. Layanan email/WhatsApp tidak ditunjukkan dalam mockup. |

## 5. Kebutuhan Fungsional

Prioritas: **M** = Must, **S** = Should, **C** = Could, **W** = Won't (saat ini). Status seluruh kebutuhan: **Diusulkan**, menunggu validasi stakeholder.

| ID | Modul/Fitur | Pernyataan kebutuhan | Prioritas |
|---|---|---|---|
| KF-01 | Autentikasi | Sistem harus menyediakan halaman masuk dengan identitas pengguna dan kata sandi serta akses sesuai peran. | M |
| KF-02 | Beranda/cari tiket | Sistem harus menyediakan pencarian perjalanan berdasarkan asal, tujuan, dan tanggal keberangkatan. | M |
| KF-03 | Jadwal | Sistem harus menampilkan pilihan perjalanan yang memuat operator, rute, jam, kelas, kursi tersedia, dan harga. | M |
| KF-04 | Pemilihan kursi | Sistem harus menampilkan tata letak kursi dengan status tersedia, dipilih, dan terisi. | M |
| KF-05 | Data penumpang | Sistem harus menerima nama lengkap, nomor telepon, dan email penumpang pada proses pemesanan. | M |
| KF-06 | Penahanan kursi | Sistem harus menampilkan informasi penahanan kursi selama 15 menit sebagaimana rancangan dan melepaskan kursi setelah batas waktu sesuai aturan yang ditetapkan. | M |
| KF-07 | Pembayaran | Sistem harus menampilkan metode transfer bank dan QRIS serta total pembayaran sebelum pengguna membayar. | M |
| KF-08 | E-tiket | Sistem harus menampilkan status pembayaran, rute, waktu, data penumpang, bus, kursi, dan kode booking pada e-tiket. | M |
| KF-09 | Data bus | Admin harus dapat mencari, menambah, mengubah, dan menghapus data bus. | M |
| KF-10 | Jadwal bus | Admin harus dapat mengatur bus, rute, tanggal, jam, dan harga tiket serta melihat daftar jadwal. | M |
| KF-11 | Operasional loket | Petugas harus dapat melakukan pencarian jadwal/pemesanan cepat berdasarkan tujuan dan tanggal. | M |
| KF-12 | Verifikasi dan cetak | Petugas harus dapat memasukkan kode booking untuk verifikasi pembayaran dan menjalankan aksi cetak tiket. | M |
| KF-13 | Dashboard admin | Sistem harus menampilkan ringkasan tiket hari ini, bus aktif, keberangkatan, transaksi, dan daftar keberangkatan berikutnya. | S |
| KF-14 | Dashboard pengelola | Sistem harus menampilkan ringkasan bus, penumpang, keberangkatan, ketepatan waktu, dan status terminal. | S |
| KF-15 | Monitoring peron | Pengelola harus dapat melihat penempatan bus dan status peron serta menjalankan aksi atur peron. | M |
| KF-16 | Operator bus | Pengelola harus dapat mencari, menambah, mengubah, dan menghapus data operator bus. | S |
| KF-17 | Laporan terminal | Pengelola harus dapat melihat rekap penumpang, keberangkatan, operator aktif, indeks layanan, dan aksi unduh laporan. | S |
| KF-18 | Keluar akun | Pengguna internal harus dapat mengakhiri sesi melalui aksi keluar akun. | M |

### 5.1 User Story dan Kriteria Penerimaan

**US-01 — Pemesanan tiket oleh pelanggan**  
Terkait: KF-02 sampai KF-08 · Prioritas: M  
Sebagai pelanggan, saya ingin mencari jadwal, memilih kursi, mengisi data penumpang, dan membayar agar memperoleh e-tiket perjalanan.

Kriteria penerimaan:
1. Given pelanggan berada di beranda, When asal, tujuan, dan tanggal diisi lalu pencarian dijalankan, Then sistem menampilkan jadwal yang sesuai.
2. Given jadwal dipilih, When pelanggan memilih kursi tersedia dan mengisi data penumpang, Then ringkasan pesanan dan total harga ditampilkan.
3. Given pembayaran berhasil dikonfirmasi, When pelanggan membuka e-tiket, Then rincian perjalanan dan kode booking ditampilkan dengan status lunas.

**US-02 — Pengelolaan bus dan jadwal**  
Terkait: KF-09, KF-10 · Prioritas: M  
Sebagai admin, saya ingin mengelola data bus dan jadwal agar informasi keberangkatan dapat ditampilkan kepada pelanggan dan petugas.

Kriteria penerimaan:
1. Given admin membuka Data Bus, When admin menambahkan data bus yang valid, Then data muncul pada daftar bus.
2. Given admin mengisi data jadwal, When tombol simpan dijalankan, Then jadwal tersimpan dan tampil pada daftar jadwal.

**US-03 — Layanan loket**  
Terkait: KF-11, KF-12 · Prioritas: M  
Sebagai petugas loket, saya ingin mencari jadwal, memverifikasi kode booking, dan mencetak tiket agar dapat melayani penumpang.

Kriteria penerimaan:
1. Given petugas membuka ruang kerja loket, When tujuan dan tanggal dipilih lalu pencarian dijalankan, Then sistem menampilkan jadwal yang tersedia.
2. Given kode booking dimasukkan, When verifikasi dilakukan, Then sistem menampilkan hasil verifikasi dan menyediakan aksi cetak sesuai status pesanan.

**US-04 — Pemantauan terminal**  
Terkait: KF-14 sampai KF-17 · Prioritas: S  
Sebagai pengelola, saya ingin memantau keberangkatan, peron, operator, dan laporan agar dapat mengawasi operasional terminal.

Kriteria penerimaan:
1. Given pengelola membuka Monitoring Peron, When data operasional tersedia, Then setiap peron menampilkan bus/rute dan statusnya.
2. Given pengelola membuka Laporan Terminal, When periode laporan dipilih/ditampilkan, Then ringkasan operasional dan aksi unduh tersedia.

### 5.2 Spesifikasi Use Case — UC-01 Pemesanan Tiket
- **Aktor:** Pelanggan.
- **Deskripsi:** Pelanggan melakukan pemesanan perjalanan dari pencarian jadwal hingga mendapatkan e-tiket.
- **Prakondisi:** Pelanggan dapat mengakses halaman SmartBus; jadwal tersedia.
- **Pemicu:** Pelanggan memilih pencarian tiket.
- **Alur utama:**
  1. Pelanggan memasukkan asal, tujuan, dan tanggal keberangkatan.
  2. Sistem menampilkan pilihan jadwal.
  3. Pelanggan memilih perjalanan.
  4. Sistem menampilkan kursi yang tersedia.
  5. Pelanggan memilih kursi dan mengisi data penumpang.
  6. Sistem menampilkan total pembayaran dan batas penahanan kursi.
  7. Pelanggan memilih metode pembayaran dan menyelesaikan pembayaran.
  8. Sistem menampilkan e-tiket dengan kode booking setelah status pembayaran terkonfirmasi.
- **Alur alternatif:** Pelanggan memilih metode pembayaran lain yang tersedia, misalnya QRIS atau transfer bank.
- **Alur pengecualian:** Kursi sudah tidak tersedia atau waktu penahanan 15 menit berakhir; sistem harus meminta pelanggan memilih kursi kembali. Mekanisme teknis konfirmasi pembayaran perlu ditentukan.
- **Pascakondisi:** Pesanan tercatat dan e-tiket dapat diakses apabila pembayaran telah lunas.
- **Aturan bisnis:** Kursi yang dipilih ditahan selama 15 menit sesuai rancangan; satu e-tiket menampilkan kode booking dan data perjalanan.
- **Kebutuhan terkait:** KF-02–KF-08, KNF-01–KNF-06.

### 5.3 Model Data Konseptual (awal)
Entitas berikut diturunkan dari informasi yang tampak pada layar; atribut rinci, kunci, kardinalitas, dan ERD final perlu dirancang pada tahap desain basis data.

| Entitas | Atribut utama yang tersirat | Keterangan |
|---|---|---|
| Pengguna | ID, nama, email/ID pengguna, kata sandi, peran | Akun pelanggan dan pengguna internal |
| Operator | ID operator, nama perusahaan, kontak, status | Perusahaan otobus terdaftar |
| Bus | ID bus, nama/plat, kelas, kapasitas, operator | Armada yang beroperasi |
| Rute | ID rute, asal, tujuan | Jalur perjalanan |
| Jadwal | ID jadwal, bus, rute, tanggal, jam, harga | Keberangkatan bus |
| Kursi | ID kursi, nomor kursi, status, jadwal | Ketersediaan kursi pada perjalanan |
| Penumpang | ID penumpang, nama, telepon, email | Data pemesan/penumpang |
| Pesanan | ID pesanan, kode booking, jadwal, kursi, status | Transaksi pemesanan |
| Pembayaran | ID pembayaran, pesanan, metode, jumlah, status | Pembayaran pesanan |
| Peron | ID peron, nomor, status | Area penempatan bus |
| Penugasan Peron | ID penugasan, peron, bus/jadwal, status | Penempatan bus pada peron |

## 6. Kebutuhan Non-Fungsional

Template SRS meminta KNF terukur. Nilai target berikut adalah **usulan awal untuk disepakati**, bukan angka yang sudah ditetapkan pada sumber.

| ID | Kategori | Pernyataan/target usulan | Cara uji | Prioritas |
|---|---|---|---|---|
| KNF-01 | Kinerja | Halaman utama ditargetkan termuat ≤ 3 detik pada koneksi uji yang disepakati. | Pengukuran browser/Lighthouse pada lingkungan uji | S |
| KNF-02 | Keamanan | Kata sandi disimpan dalam bentuk hash; halaman produksi menggunakan HTTPS; akses dibatasi berdasarkan peran. | Pemeriksaan konfigurasi dan uji akses peran | M |
| KNF-03 | Kegunaan | Alur pencarian dan pemesanan pelanggan dapat diselesaikan tanpa bantuan pada uji tugas yang disepakati. | Uji kegunaan dengan perwakilan pengguna | S |
| KNF-04 | Aksesibilitas | Komponen antarmuka menggunakan label form, kontras yang terbaca, fokus keyboard, dan struktur semantik; target WCAG 2.1 AA perlu diverifikasi. | Audit aksesibilitas | S |
| KNF-05 | Kompatibilitas | Layout responsif pada lebar ponsel, tablet, dan desktop serta diuji pada peramban modern yang disepakati. | Uji lintas ukuran layar/peramban | M |
| KNF-06 | Ketersediaan | Target uptime layanan perlu disepakati sebelum produksi. | Pemantauan layanan | S |
| KNF-07 | Integritas transaksi | Sistem mencegah satu kursi terjual ganda pada jadwal yang sama. | Uji konkurensi pemesanan | M |
| KNF-08 | Privasi | Data pribadi penumpang hanya ditampilkan kepada peran yang berwenang dan digunakan untuk proses pemesanan. | Uji otorisasi dan review pengelolaan data | M |
| KNF-09 | Keterpeliharaan | Kode sumber dikelola dengan version control dan struktur komponen terdokumentasi. | Review repository dan dokumentasi | S |

## 7. Analisis dan Prioritisasi Kebutuhan

### 7.1 Ringkasan MoSCoW

| Prioritas | Kebutuhan |
|---|---|
| Must have | KF-01 sampai KF-12, KF-15, KF-18, KNF-02, KNF-05, KNF-07, KNF-08 |
| Should have | KF-13, KF-14, KF-16, KF-17, KNF-01, KNF-03, KNF-04, KNF-06, KNF-09 |
| Could have | Fitur tambahan yang belum tercantum pada rancangan; perlu persetujuan |
| Won't have (saat ini) | GPS tracking, aplikasi native, dan integrasi lain yang tidak ditampilkan pada rancangan |

### 7.2 Konflik dan Ambiguitas
| No | Isu yang perlu diklarifikasi | Pihak terkait | Resolusi yang diperlukan | ID terdampak |
|---|---|---|---|---|
| 1 | Mockup menampilkan pelanggan dapat memilih peran, sementara hak akses internal harus dibatasi. | Admin, pengelola | Tetapkan alur login dan pemberian peran; pengguna tidak boleh menaikkan hak akses sendiri. | KF-01 |
| 2 | Metode transfer bank dan QRIS ditampilkan, tetapi penyedia dan proses konfirmasi tidak disebutkan. | Admin, petugas, pengelola | Tentukan gateway/konfirmasi manual dan status pembayaran. | KF-07, KF-12 |
| 3 | Kursi ditahan 15 menit, tetapi aturan pelepasan dan kondisi pembayaran terlambat belum dijelaskan. | Pelanggan, admin | Tetapkan waktu server, pelepasan kursi, dan penanganan transaksi tertunda. | KF-04, KF-06 |
| 4 | Aksi cetak tiket tersedia, namun perangkat printer dan format cetak belum ditentukan. | Petugas | Tetapkan format dan perangkat cetak yang didukung. | KF-12, KA-03 |

### 7.3 Risiko Kebutuhan

| Risiko | Dampak | Kemungkinan | Mitigasi |
|---|---|---|---|
| Perubahan kebutuhan setelah implementasi dimulai | Tinggi | Sedang | Review kebutuhan dan catat perubahan dengan CR |
| Ketidaksinkronan status pembayaran dan pesanan | Tinggi | Sedang | Definisikan status transaksi dan lakukan pengujian alur pembayaran |
| Kursi terpesan ganda | Tinggi | Sedang | Validasi ketersediaan secara transaksional di backend |
| Data jadwal/operator tidak akurat | Sedang | Sedang | Validasi input dan tetapkan penanggung jawab data |

## 8. Validasi Kebutuhan
Validasi belum dapat dinyatakan selesai karena sumber tidak menyertakan berita acara review atau persetujuan. Sebelum baseline disahkan, tim perlu memeriksa bahwa setiap kebutuhan disetujui stakeholder, tidak saling bertentangan, realistis, dapat diuji, memiliki ID unik, dan memiliki kriteria yang terukur.

### 8.1 Checklist Validasi
- [ ] Kebutuhan sesuai dengan stakeholder.
- [ ] Tidak ada kebutuhan yang saling bertentangan.
- [ ] Kebutuhan fungsional dan non-fungsional lengkap.
- [ ] Kebutuhan realistis terhadap waktu, teknologi, dan sumber daya.
- [ ] Setiap kebutuhan dapat diuji.
- [ ] Tidak ada istilah ambigu tanpa ukuran.
- [ ] Setiap kebutuhan memiliki ID unik dan dapat dilacak.

### 8.2 Catatan Tinjauan
Belum tersedia pada dokumen sumber. Isi tanggal, metode, peserta, temuan, dan tindak lanjut setelah review/prototipe dilakukan.

### 8.3 Persetujuan
Belum disetujui. Kolom persetujuan yang perlu dilengkapi: pemilik/perwakilan pengguna, ketua tim pengembang, dan dosen pembimbing.

## 9. Manajemen Kebutuhan

### 9.1 Prosedur Perubahan
1. Pengaju mengisi permintaan perubahan.
2. Tim menganalisis dampak pada jadwal, biaya, kebutuhan, dan modul.
3. Pemilik kebutuhan dan ketua tim memutuskan menerima, menolak, atau menunda.
4. Dokumen diperbarui, versi dinaikkan, dan riwayat perubahan dicatat.
5. Anggota tim diberi tahu.

### 9.2 Contoh Formulir Permintaan Perubahan
| Elemen | Isian |
|---|---|
| Nomor | CR-001 |
| Tanggal/pengaju | Diisi saat perubahan diajukan |
| ID terdampak | Diisi sesuai kebutuhan |
| Deskripsi/alasan | Diisi oleh pengaju |
| Analisis dampak | Jadwal, biaya, modul dan pengujian |
| Keputusan | Terima / Tolak / Tunda |
| Pemberi keputusan/tanggal | Diisi setelah review |

### 9.3 Matriks Traceability (ringkas)

| ID kebutuhan | Halaman/modul | Desain terkait | Kasus uji awal |
|---|---|---|---|
| KF-01 | Login | Design: Login | TC-01 |
| KF-02–KF-03 | Beranda/cari tiket | Design: Beranda | TC-02 |
| KF-04–KF-06 | Pilih kursi | Design: Pemesanan kursi | TC-03 |
| KF-07 | Pembayaran | Design: Pembayaran | TC-04 |
| KF-08 | E-tiket | Design: E-Tiket | TC-05 |
| KF-09 | Data bus | Design: Data Bus | TC-06 |
| KF-10 | Jadwal bus | Design: Jadwal Bus | TC-07 |
| KF-11–KF-12 | Loket | Design: Operasional Loket | TC-08 |
| KF-14–KF-15 | Pengelola/peron | Design: Dashboard Pengelola, Monitoring Peron | TC-09 |
| KF-16–KF-17 | Operator/laporan | Design: Operator Bus, Laporan Terminal | TC-10 |

### 9.4 Baseline
Baseline 1.0 ditetapkan setelah kebutuhan ditinjau dan disetujui oleh pihak terkait. Tanggal pengesahan dan cakupan final masih perlu diisi.

## 10. Lampiran dan Catatan
- Lampiran A: Bukti wawancara — belum disediakan.
- Lampiran B: Instrumen/rekap kuesioner — belum disediakan.
- Lampiran C: Rancangan antarmuka — *design web kelompok 9.pdf*.
- Lampiran D: Diagram konteks, use case, activity, dan ERD — belum disediakan secara eksplisit.
- Lampiran E: Sitemap — dapat diturunkan dari navigasi pada rancangan dan perlu disahkan.

## 11. Hal yang Perlu Dikonfirmasi
1. Apakah nama resmi produk ditulis “Smart Bus” atau “SmartBus”?
2. Apakah peran pelanggan, petugas, pengelola, dan admin memiliki mekanisme akun terpisah?
3. Siapa penyedia pembayaran dan bagaimana verifikasi transfer/QRIS dilakukan?
4. Apakah pencetakan tiket dilakukan melalui printer loket tertentu?
5. Backend, basis data, hosting, target performa, uptime, dan peramban minimum apa yang dipilih?
6. Apakah angka pada mockup merupakan data ilustrasi atau data operasional yang benar?

