# Design Document
## SmartBus — Sistem Informasi Pemesanan Tiket dan Operasional Terminal Ngabang

| Informasi | Keterangan |
|---|---|
| Proyek | SmartBus |
| Dokumen | DESIGN-SB-001 |
| Versi | 1.0 |
| Tim | Kelompok 9 |
| Sumber desain | `design web kelompok 9.pdf` (13 halaman) |
| Framework CSS | **Bootstrap 5** |
| Status | Draf rancangan implementasi |

> Dokumen ini menerjemahkan rancangan visual 13 halaman menjadi pedoman implementasi antarmuka. Data seperti tanggal 12 Juni 2025, jumlah tiket, harga, nama operator, dan kode booking yang tampak di mockup diperlakukan sebagai data contoh. Detail backend, basis data, API, autentikasi teknis, dan integrasi pembayaran tidak ditentukan oleh PDF desain.

---

## 1. Tujuan dan Prinsip Desain

SmartBus menyediakan satu antarmuka web untuk pelanggan, petugas loket, pengelola terminal, dan admin. Desain mempertahankan karakter visual pada mockup: minimalis, bersih, dominasi hitam-putih dan abu-abu, garis pembatas tipis, tipografi tegas, serta navigasi sederhana.

Prinsip:
- **Konsisten:** header, identitas SB/SmartBus, gaya tombol, form, dan footer seragam.
- **Responsif:** layout menyesuaikan ponsel, tablet, dan desktop dengan grid Bootstrap 5.
- **Berbasis peran:** menu dan halaman kerja mengikuti peran pengguna.
- **Terbaca:** label form jelas, status tidak hanya dibedakan dengan warna, dan tabel dapat digunakan pada layar kecil.
- **Fokus tugas:** pelanggan diarahkan untuk membeli tiket; petugas untuk melayani transaksi; pengelola untuk memantau terminal; admin untuk mengelola bus dan jadwal.

## 2. Teknologi Antarmuka

### 2.1 Stack yang ditetapkan
- HTML5 untuk struktur.
- CSS3 untuk penyesuaian visual.
- **Bootstrap 5** untuk grid, breakpoint, navbar, card, form, button, table, modal, badge, alert, dan utility classes.
- Bootstrap Icons dapat digunakan sebagai pustaka ikon tambahan; penggunaannya merupakan pilihan implementasi.
- JavaScript untuk interaksi UI seperti toggle kata sandi, pemilihan kursi, modal konfirmasi, dan penghitung waktu penahanan kursi.

### 2.2 Pemasangan Bootstrap 5
Contoh penggunaan CDN Bootstrap 5.3.x (versi minor dapat disesuaikan dengan versi proyek yang dikunci):

```html
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
  rel="stylesheet"
>
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.13.1/font/bootstrap-icons.min.css"
>
<link rel="stylesheet" href="assets/css/style.css">
```

Letakkan script Bootstrap sebelum penutup `</body>`:

```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"></script>
<script src="assets/js/app.js"></script>
```

Untuk lingkungan produksi, versi dependency sebaiknya dikunci dan aset dikelola sesuai kebijakan proyek.

## 3. Design System

### 3.1 Warna
Palet berikut mendekati mockup yang sebagian besar monokrom.

| Token | Nilai | Penggunaan |
|---|---|---|
| `--sb-black` | `#111111` | Tombol utama, sidebar aktif, panel login |
| `--sb-white` | `#FFFFFF` | Latar utama dan kartu |
| `--sb-bg` | `#F5F5F5` | Latar dashboard |
| `--sb-gray-100` | `#F1F1F1` | Permukaan sekunder |
| `--sb-gray-300` | `#D8D8D8` | Border dan garis pemisah |
| `--sb-gray-600` | `#777777` | Teks sekunder |
| `--sb-text` | `#171717` | Teks utama |
| `--sb-success` | `#198754` | Status berhasil/lunas |
| `--sb-warning` | `#B7791F` | Status persiapan/menunggu |
| `--sb-danger` | `#B42318` | Status gagal/masalah |

### 3.2 Tipografi dan bentuk
- Gunakan font sans-serif sistem: `Inter, system-ui, -apple-system, "Segoe UI", sans-serif`.
- Judul halaman tegas dengan ukuran responsif; isi menggunakan ukuran nyaman dibaca.
- Border tipis 1px dan radius kecil–sedang (misalnya 0.25–0.5rem) untuk mempertahankan karakter geometris mockup.
- Tombol utama hitam dengan teks putih; tombol sekunder putih dengan border hitam/abu-abu.
- Hindari bayangan berlebihan; gunakan `shadow-sm` hanya bila membantu hierarki.

### 3.3 Contoh CSS dasar
```css
:root {
  --sb-black: #111111;
  --sb-white: #ffffff;
  --sb-bg: #f5f5f5;
  --sb-gray-100: #f1f1f1;
  --sb-gray-300: #d8d8d8;
  --sb-gray-600: #777777;
  --sb-text: #171717;
}

body {
  color: var(--sb-text);
  background: var(--sb-white);
  font-family: Inter, system-ui, -apple-system, "Segoe UI", sans-serif;
}

.sb-btn-primary {
  color: #fff;
  background: var(--sb-black);
  border: 1px solid var(--sb-black);
  border-radius: .25rem;
}

.sb-btn-primary:hover,
.sb-btn-primary:focus {
  color: #fff;
  background: #333;
  border-color: #333;
}

.sb-card {
  background: #fff;
  border: 1px solid var(--sb-gray-300);
  border-radius: .25rem;
}

.sb-muted {
  color: var(--sb-gray-600);
}

.sb-dashboard {
  min-height: 100vh;
  background: var(--sb-bg);
}
```

## 4. Struktur Navigasi dan Layout

### 4.1 Navigasi pelanggan
Header publik menampilkan logo SmartBus, menu **Beranda**, **Cari Tiket**, **Pesanan**, **E-Tiket**, serta penanda peran. Pada layar kecil menu berubah menjadi Bootstrap navbar toggler/collapse.

### 4.2 Navigasi internal
Area kerja internal menggunakan:
- Header atas dengan logo dan label administrasi/layanan/pengelolaan terminal.
- Sidebar kiri dengan menu sesuai peran.
- Area konten utama.
- Aksi keluar akun di bagian bawah sidebar.

Menu berdasarkan mockup:
- **Admin:** Ringkasan, Data Bus, Jadwal.
- **Petugas:** Loket, Cari Tiket, Pesanan.
- **Pengelola:** Ringkasan, Peron, Operator, Laporan.

### 4.3 Grid Bootstrap
- Gunakan `.container` atau `.container-fluid` sesuai lebar halaman.
- Gunakan `.row` dan `.col-12`, `.col-lg-*` untuk pembagian konten.
- Form pencarian dan kartu jadwal memakai grid yang bertumpuk pada layar kecil.
- Dashboard menggunakan sidebar desktop dan offcanvas pada ponsel.
- Tabel dibungkus `.table-responsive`.

## 5. Spesifikasi Halaman Berdasarkan PDF Desain

### 5.1 Halaman 1 — Login
**Tujuan:** autentikasi pengguna ke ruang kerja SmartBus.

**Komponen:**
- Layout dua kolom: panel branding gelap di kiri dan form putih di kanan.
- Logo SB dan nama SmartBus Terminal Ngabang.
- Headline “Satu akses untuk perjalanan yang lebih teratur.”
- Ringkasan statistik keberangkatan hari ini dan bus aktif (angka pada mockup adalah contoh).
- Form: peran, email/ID pengguna, kata sandi, ingat saya, lupa kata sandi, tombol masuk.
- Tautan bantuan administrator.

**Bootstrap:** `.container-fluid`, `.row`, `.col-lg-6`, `.form-select`, `.form-control`, `.form-check`, `.btn`.

**Responsif:** pada ponsel panel branding dipadatkan/ditumpuk di atas form; form tetap satu kolom.

### 5.2 Halaman 2 — Beranda Pelanggan
**Tujuan:** memperkenalkan layanan dan mencari jadwal.

**Komponen:**
- Navbar publik.
- Hero “Perjalanan nyaman dimulai dari sini.”
- Deskripsi singkat layanan.
- Ilustrasi bus di sisi kanan.
- Form pencarian asal, tujuan, tanggal berangkat, tombol cari tiket.
- Daftar keberangkatan terdekat berupa kartu operator, rute, kelas, jam, kursi tersisa, harga, dan tombol pilih perjalanan.
- Footer berisi identitas sistem dan bantuan.

**Bootstrap:** `.navbar`, `.container`, `.row`, `.col-lg-*`, `.card`, `.form-select`, `.btn`, `.border`.

### 5.3 Halaman 3 — Pemilihan Kursi dan Data Penumpang
**Tujuan:** pelanggan memilih kursi dan memasukkan identitas penumpang.

**Komponen:**
- Judul perjalanan dan informasi operator, jam, kelas, rute, tanggal.
- Panel tata letak kursi dengan penanda depan/setir.
- Status kursi: tersedia, dipilih, terisi.
- Form nama lengkap, nomor telepon, email.
- Informasi kursi ditahan 15 menit.
- Ringkasan kursi dan total pembayaran serta tombol lanjut pembayaran.

**Bootstrap:** `.row`, `.col-lg-6`, `.card`, `.form-control`, `.btn`, `.badge`, `.alert`.

**Interaksi:** kursi tersedia dapat dipilih; kursi terisi tidak dapat dipilih; pilihan aktif memiliki indikator visual dan atribut aksesibilitas. Timer 15 menit harus terhubung dengan aturan backend, bukan hanya hitung mundur di browser.

### 5.4 Halaman 4 — Pembayaran
**Tujuan:** menampilkan ringkasan perjalanan dan metode pembayaran.

**Komponen:**
- Kode booking.
- Kartu ringkasan asal, tujuan, jam, operator, kelas, tanggal, kursi, jumlah penumpang.
- Opsi transfer bank (BRI, BNI, Mandiri pada mockup).
- Opsi QRIS.
- Total pembayaran dan tombol bayar sekarang.

**Bootstrap:** `.card`, `.form-check`, `.list-group`, `.btn`, `.d-flex`.

**Catatan:** bank/QRIS adalah opsi yang ditampilkan pada mockup. Integrasi dan verifikasi pembayaran aktual belum dispesifikasikan.

### 5.5 Halaman 5 — E-Tiket
**Tujuan:** memperlihatkan bukti perjalanan setelah pembayaran lunas.

**Komponen:**
- Judul “Tiket perjalanan Anda”.
- Kartu tiket dengan logo, label lunas, asal/tujuan, jam, penumpang, tanggal, bus, kursi.
- QR/barcode visual dan kode booking.
- Instruksi tiba 30 menit sebelum keberangkatan.

**Bootstrap:** `.card`, `.row`, `.col-*`, `.badge`, `.border-top`, `.border-bottom`.

**Catatan:** QR pada implementasi harus dibangkitkan dari data tiket yang valid; gambar QR di mockup hanya ilustrasi.

### 5.6 Halaman 6 — Dashboard Admin
**Tujuan:** memberi ringkasan operasional dan transaksi kepada admin.

**Komponen:**
- Sidebar Ringkasan, Data Bus, Jadwal.
- Sapaan admin dan tanggal pembaruan.
- Empat kartu statistik: tiket hari ini, bus aktif, keberangkatan, transaksi.
- Daftar keberangkatan berikutnya dan status boarding/terjadwal.
- Ringkasan transaksi berhasil, menunggu, gagal.

**Bootstrap:** `.card`, `.row`, `.col-xl-3`, `.table` atau `.list-group`, `.badge`, progress/chart component bila diperlukan.

### 5.7 Halaman 7 — Data Bus
**Tujuan:** admin mengelola armada.

**Komponen:**
- Sidebar admin.
- Judul Data Bus dan keterangan.
- Input pencarian plat/nama bus.
- Tombol tambah bus.
- Tabel nama/plat, rute/operator, kelas, kapasitas, aksi edit/hapus.

**Bootstrap:** `.form-control`, `.btn`, `.table-responsive`, `.table`, `.modal` untuk form tambah/edit dan konfirmasi hapus.

### 5.8 Halaman 8 — Jadwal Bus
**Tujuan:** admin membuat dan mengelola jadwal.

**Komponen:**
- Form pilih bus, rute, tanggal, jam, harga tiket.
- Tombol simpan jadwal.
- Tabel daftar jadwal berisi operator, rute, waktu/kelas, harga/kapasitas, aksi edit/hapus.

**Bootstrap:** `.card`, `.row`, `.col-md-*`, `.form-select`, `.form-control`, `.table-responsive`, `.btn`.

### 5.9 Halaman 9 — Operasional Loket
**Tujuan:** petugas melayani penumpang dan transaksi loket.

**Komponen:**
- Sidebar Loket, Cari Tiket, Pesanan.
- Informasi loket, shift, terminal.
- Kartu ringkasan tiket dicetak, menunggu bayar, keberangkatan dekat, total penjualan.
- Panel pemesanan cepat: tujuan, tanggal, cari jadwal.
- Panel verifikasi pembayaran: kode booking, tombol verifikasi, cetak tiket.

**Bootstrap:** `.card`, `.row`, `.col-lg-6`, `.form-select`, `.form-control`, `.btn`, `.badge`.

### 5.10 Halaman 10 — Dashboard Pengelola
**Tujuan:** memantau kondisi terminal secara ringkas.

**Komponen:**
- Sidebar Ringkasan, Peron, Operator, Laporan.
- Kartu bus di terminal, penumpang hari ini, keberangkatan, tepat waktu.
- Daftar aktivitas keberangkatan beserta waktu dan peron.
- Status terminal: peron terpakai, petugas aktif, kondisi arus.
- Peringatan operasional.

**Bootstrap:** `.card`, `.row`, `.col-xl-*`, `.list-group`, `.alert`, `.badge`.

### 5.11 Halaman 11 — Monitoring Peron
**Tujuan:** memantau penempatan bus pada peron.

**Komponen:**
- Kartu peron 01–04.
- Nomor peron, status (boarding/persiapan/terjadwal/tersedia), operator, tujuan dan waktu.
- Tombol atur peron pada setiap kartu.

**Bootstrap:** `.row`, `.col-md-6`, `.col-xl-6`, `.card`, `.badge`, `.btn`, `.modal` atau `.offcanvas` untuk pengaturan.

### 5.12 Halaman 12 — Operator Bus
**Tujuan:** mengelola perusahaan otobus terdaftar.

**Komponen:**
- Sidebar pengelola.
- Judul Operator Bus dan deskripsi.
- Pencarian nama perusahaan/kontak.
- Tombol tambah operator.
- Tabel nama operator, jumlah armada, kontak, status, aksi edit/hapus.

**Bootstrap:** `.form-control`, `.btn`, `.table-responsive`, `.table`, `.modal`.

### 5.13 Halaman 13 — Laporan Terminal
**Tujuan:** menyajikan rekap aktivitas terminal.

**Komponen:**
- Periode laporan.
- Kartu total penumpang, keberangkatan, operator aktif, indeks layanan.
- Grafik volume penumpang.
- Tombol unduh laporan.

**Bootstrap:** `.card`, `.row`, `.col-xl-3`, `.btn`, area chart responsif. Library grafik belum ditentukan oleh sumber desain.

## 6. Komponen UI yang Dapat Digunakan Ulang

| Komponen | Fungsi | Bootstrap 5 |
|---|---|---|
| `SbNavbar` | Navigasi pelanggan | `navbar`, `navbar-expand-lg`, `collapse` |
| `SbSidebar` | Navigasi area internal | `nav`, `offcanvas` |
| `SbPageHeader` | Label, judul, deskripsi halaman | typography/utilities |
| `SbStatCard` | Kartu ringkasan angka | `card`, `row`, `col` |
| `SbSearchForm` | Form pencarian | `form-control`, `form-select`, `input-group` |
| `SbDataTable` | Tabel data bus/jadwal/operator | `table`, `table-responsive` |
| `SbStatusBadge` | Status lunas, boarding, tersedia, gagal | `badge`, contextual classes |
| `SbPrimaryButton` | Aksi utama | `btn` |
| `SbSeatButton` | Pilih/status kursi | `btn` + kelas CSS status |
| `SbConfirmModal` | Konfirmasi hapus/aksi | `modal` |
| `SbTicketCard` | Kartu e-tiket | `card`, `border`, grid |

## 7. Status dan Interaksi

### 7.1 Status kursi
- **Tersedia:** tombol aktif dan dapat dipilih.
- **Dipilih:** memiliki penanda visual yang kuat dan `aria-pressed="true"`.
- **Terisi:** nonaktif dan tidak dapat dipilih.

Warna harus dilengkapi teks/ikon atau pola agar status tetap dapat dibedakan tanpa mengandalkan warna saja.

### 7.2 Status perjalanan/peron
Status yang terlihat pada rancangan meliputi Boarding, Persiapan, Terjadwal, Tersedia, Tepat waktu, dan Normal. Status pembayaran meliputi Berhasil/Lunas, Menunggu, dan Gagal.

### 7.3 Validasi form
- Tandai field wajib.
- Tampilkan pesan validasi dekat field terkait.
- Gunakan `required`, tipe input yang sesuai, dan validasi sisi server.
- Beri konfirmasi sebelum penghapusan data.
- Tampilkan keadaan loading, sukses, kosong, dan gagal untuk proses asinkron.

## 8. Responsivitas

| Ukuran | Perilaku |
|---|---|
| Ponsel (<576px) | Navbar collapse; sidebar menjadi offcanvas; kartu bertumpuk; form satu kolom; tabel dapat digulir horizontal; tombol utama lebar penuh bila sesuai. |
| Tablet (≥576px) | Grid dua kolom untuk kartu/form jika ruang cukup; sidebar dapat dipadatkan. |
| Desktop (≥992px) | Navbar penuh; sidebar tetap; dashboard multi-kolom; tabel menampilkan seluruh kolom. |
| Layar lebar (≥1200px) | Konten dibatasi lebar bacanya; dashboard memanfaatkan ruang ekstra tanpa membuat form terlalu lebar. |

## 9. Aksesibilitas dan Keamanan UI
- Setiap input memiliki `<label>` yang terhubung dengan `for` dan `id`.
- Navigasi dan kontrol dapat digunakan dengan keyboard serta memiliki fokus terlihat.
- Gunakan heading secara berurutan.
- Gambar dekoratif memiliki alt kosong; gambar bermakna memiliki alt deskriptif.
- Jangan menyimpan kata sandi atau data pembayaran sensitif di local storage.
- Sembunyikan menu/aksi yang tidak diizinkan dan tetap validasi otorisasi pada backend.
- Jangan mengandalkan tampilan frontend sebagai satu-satunya mekanisme keamanan.

## 10. Struktur Folder Frontend (Usulan)

```text
smartbus/
├── index.html
├── login.html
├── pelanggan/
│   ├── beranda.html
│   ├── pilih-kursi.html
│   ├── pembayaran.html
│   └── e-tiket.html
├── admin/
│   ├── dashboard.html
│   ├── data-bus.html
│   └── jadwal.html
├── petugas/
│   └── loket.html
├── pengelola/
│   ├── dashboard.html
│   ├── peron.html
│   ├── operator.html
│   └── laporan.html
└── assets/
    ├── css/
    │   └── style.css
    ├── js/
    │   └── app.js
    └── img/
        └── ...
```

Struktur tersebut adalah contoh organisasi antarmuka statis. Jika proyek menggunakan framework backend atau frontend tertentu, struktur perlu disesuaikan tanpa mengubah pembagian halaman dan komponen.

## 11. Kriteria Review Desain
- [ ] Seluruh 13 halaman rancangan telah terwakili.
- [ ] Navigasi pelanggan dan menu internal sesuai peran.
- [ ] Komponen menggunakan Bootstrap 5 dan konsisten.
- [ ] Halaman berfungsi pada ponsel, tablet, dan desktop.
- [ ] Tabel, form, tombol, status, dan modal memiliki state yang jelas.
- [ ] Kursi tersedia/dipilih/terisi dapat dibedakan dan dapat diakses.
- [ ] Layout memiliki loading, empty, error, dan success state.
- [ ] Data mockup diganti data dari sistem ketika backend tersedia.
- [ ] Akses setiap peran diuji dan tidak hanya disembunyikan melalui UI.

## 12. Hal Teknis yang Belum Ditentukan
1. Framework backend dan bahasa pemrograman.
2. Database dan skema relasi final.
3. API untuk jadwal, kursi, pesanan, pembayaran, operator, dan peron.
4. Penyedia payment gateway atau prosedur verifikasi manual.
5. Mekanisme QR code e-tiket dan format cetak.
6. Library grafik untuk laporan.
7. Mekanisme autentikasi, reset kata sandi, dan manajemen peran.
8. Versi browser minimum dan target performa.
