# Design — Laundry EVA

> **Dokumen rancangan desain sistem**  
> Rancangan ini dipisahkan dari PRD dan menggunakan materi desain/mockup yang terdapat pada dokumen yang diunggah.  
> **Framework UI:** Bootstrap 5.

## 1. Tujuan Desain

Rancangan antarmuka Sistem Informasi Kasir Laundry Berbasis Web dibuat untuk mendukung proses login, dashboard, pengelolaan pelanggan, layanan, transaksi, detail transaksi, pembayaran, laporan, dan pengelolaan admin.

## 2. Konsep Visual

Desain pada dokumen sumber menampilkan pola **dashboard admin** dengan:
- sidebar navigasi di sisi kiri;
- area konten utama di sisi kanan;
- kartu informasi/ringkasan;
- tabel data;
- tombol aksi untuk tambah, ubah, lihat detail, dan hapus;
- status transaksi/cucian menggunakan label yang mudah dibedakan;
- grafik pada dashboard;
- halaman login sebagai pintu masuk sistem.

Pada halaman antarmuka yang ditampilkan di dokumen sumber, terdapat rancangan untuk **Login, Dashboard, Data Pelanggan, Data Layanan, Transaksi, Detail Transaksi, Pembayaran, Laporan, dan Kelola Admin**.

## 3. Struktur Navigasi

```text
Login
  │
  └── Dashboard
       ├── Data Pelanggan
       ├── Data Layanan
       ├── Transaksi
       │    └── Detail Transaksi
       ├── Pembayaran
       ├── Laporan
       └── Kelola Admin
```

## 4. Layout Utama

Struktur halaman menggunakan konsep Bootstrap 5:

```html
<!doctype html>
<html lang="id">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laundry EVA</title>

    <link
        href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
        rel="stylesheet">
</head>

<body>
    <div class="container-fluid">
        <div class="row">
            <!-- Sidebar -->
            <aside class="col-md-3 col-lg-2 d-md-block bg-dark min-vh-100 p-3">
                <h4 class="text-white">Laundry EVA</h4>

                <nav class="nav flex-column">
                    <a class="nav-link text-white" href="#">Dashboard</a>
                    <a class="nav-link text-white" href="#">Pelanggan</a>
                    <a class="nav-link text-white" href="#">Layanan</a>
                    <a class="nav-link text-white" href="#">Transaksi</a>
                    <a class="nav-link text-white" href="#">Pembayaran</a>
                    <a class="nav-link text-white" href="#">Laporan</a>
                    <a class="nav-link text-white" href="#">Kelola Admin</a>
                </nav>
            </aside>

            <!-- Konten -->
            <main class="col-md-9 ms-sm-auto col-lg-10 px-md-4 py-4">
                <h1 class="h2">Dashboard</h1>
                <!-- konten halaman -->
            </main>
        </div>
    </div>

    <script
        src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js">
    </script>
</body>
</html>
```

## 5. Halaman Login

### Tujuan
Menyediakan autentikasi admin/kasir sebelum masuk ke sistem.

### Komponen
- Logo/nama Laundry EVA.
- Input username/email.
- Input password.
- Tombol **Login**.
- Pesan kesalahan jika data tidak benar.

```html
<div class="container">
    <div class="row justify-content-center align-items-center min-vh-100">
        <div class="col-md-5 col-lg-4">
            <div class="card shadow-sm">
                <div class="card-body p-4">
                    <h3 class="text-center mb-4">Laundry EVA</h3>

                    <form>
                        <div class="mb-3">
                            <label class="form-label">Username</label>
                            <input type="text"
                                   class="form-control"
                                   placeholder="Masukkan username">
                        </div>

                        <div class="mb-3">
                            <label class="form-label">Password</label>
                            <input type="password"
                                   class="form-control"
                                   placeholder="Masukkan password">
                        </div>

                        <button class="btn btn-primary w-100">
                            Login
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>
```

## 6. Dashboard

Dashboard menjadi halaman utama setelah login.

### Komponen
- Ringkasan transaksi.
- Ringkasan pelanggan.
- Ringkasan pendapatan.
- Status cucian.
- Grafik transaksi/pendapatan.
- Navigasi sidebar.

Contoh struktur kartu Bootstrap 5:

```html
<div class="row g-3 mb-4">
    <div class="col-md-3">
        <div class="card shadow-sm">
            <div class="card-body">
                <h6>Total Pelanggan</h6>
                <h3>120</h3>
            </div>
        </div>
    </div>

    <div class="col-md-3">
        <div class="card shadow-sm">
            <div class="card-body">
                <h6>Total Transaksi</h6>
                <h3>250</h3>
            </div>
        </div>
    </div>

    <div class="col-md-3">
        <div class="card shadow-sm">
            <div class="card-body">
                <h6>Proses</h6>
                <h3>35</h3>
            </div>
        </div>
    </div>

    <div class="col-md-3">
        <div class="card shadow-sm">
            <div class="card-body">
                <h6>Pendapatan</h6>
                <h3>Rp5.000.000</h3>
            </div>
        </div>
    </div>
</div>
```

## 7. Data Pelanggan

### Komponen
- Judul halaman.
- Tombol **Tambah Pelanggan**.
- Kolom pencarian.
- Tabel pelanggan.
- Aksi lihat, edit, dan hapus.

```html
<div class="d-flex justify-content-between align-items-center mb-3">
    <h2>Data Pelanggan</h2>
    <button class="btn btn-primary">Tambah Pelanggan</button>
</div>

<div class="table-responsive">
    <table class="table table-bordered table-hover align-middle">
        <thead class="table-light">
            <tr>
                <th>ID</th>
                <th>Nama</th>
                <th>No. Telepon</th>
                <th>Alamat</th>
                <th>Aksi</th>
            </tr>
        </thead>
        <tbody>
            <!-- data pelanggan -->
        </tbody>
    </table>
</div>
```

## 8. Data Layanan

### Komponen
- Daftar jenis layanan.
- Harga.
- Satuan.
- Tombol tambah/edit/hapus.

Contoh tabel:

```html
<table class="table table-striped">
    <thead>
        <tr>
            <th>ID</th>
            <th>Nama Layanan</th>
            <th>Harga</th>
            <th>Satuan</th>
            <th>Aksi</th>
        </tr>
    </thead>
</table>
```

## 9. Transaksi Laundry

Form transaksi mengikuti kebutuhan sistem: pelanggan, tanggal masuk, berat cucian, dan jenis layanan.

```html
<form>
    <div class="row g-3">
        <div class="col-md-6">
            <label class="form-label">Pelanggan</label>
            <select class="form-select">
                <option>Pilih pelanggan</option>
            </select>
        </div>

        <div class="col-md-6">
            <label class="form-label">Tanggal Masuk</label>
            <input type="date" class="form-control">
        </div>

        <div class="col-md-6">
            <label class="form-label">Berat Cucian (kg)</label>
            <input type="number" class="form-control">
        </div>

        <div class="col-md-6">
            <label class="form-label">Jenis Layanan</label>
            <select class="form-select">
                <option>Pilih layanan</option>
            </select>
        </div>

        <div class="col-12">
            <button class="btn btn-success">Simpan Transaksi</button>
        </div>
    </div>
</form>
```

## 10. Perhitungan Biaya

Antarmuka transaksi menampilkan total biaya yang dihitung sistem berdasarkan berat cucian dan tarif layanan.

```html
<div class="card mt-4">
    <div class="card-body">
        <div class="d-flex justify-content-between">
            <span>Total Biaya</span>
            <strong>Rp0</strong>
        </div>
    </div>
</div>
```

## 11. Detail Transaksi

Halaman detail menampilkan:
- nomor transaksi;
- pelanggan;
- tanggal;
- jenis layanan;
- berat/jumlah;
- harga;
- subtotal;
- total biaya;
- status cucian;
- status pembayaran.

Status dapat ditampilkan dengan Bootstrap Badge:

```html
<span class="badge text-bg-warning">Proses</span>
<span class="badge text-bg-success">Selesai</span>
<span class="badge text-bg-secondary">Sudah Diambil</span>
```

## 12. Pembayaran

Halaman pembayaran menyediakan informasi transaksi dan pencatatan jumlah uang yang dibayarkan.

```html
<div class="card">
    <div class="card-body">
        <h5>Pembayaran</h5>

        <div class="mb-3">
            <label class="form-label">Jumlah Bayar</label>
            <input type="number" class="form-control">
        </div>

        <div class="mb-3">
            <label class="form-label">Metode Pembayaran</label>
            <select class="form-select">
                <option>Tunai</option>
                <option>Transfer</option>
            </select>
        </div>

        <button class="btn btn-success">
            Simpan Pembayaran
        </button>
    </div>
</div>
```

## 13. Laporan

Laporan dirancang untuk menampilkan transaksi dan pendapatan berdasarkan periode tertentu.

Komponen:
- tanggal awal;
- tanggal akhir;
- jenis laporan;
- tombol filter;
- tabel hasil laporan;
- tombol cetak.

```html
<div class="row g-3 align-items-end mb-4">
    <div class="col-md-4">
        <label class="form-label">Tanggal Awal</label>
        <input type="date" class="form-control">
    </div>

    <div class="col-md-4">
        <label class="form-label">Tanggal Akhir</label>
        <input type="date" class="form-control">
    </div>

    <div class="col-md-4">
        <button class="btn btn-primary">
            Tampilkan Laporan
        </button>
    </div>
</div>
```

## 14. Kelola Admin

Halaman ini digunakan untuk mengelola akun admin/kasir.

Kolom yang relevan:
- ID admin.
- Nama.
- Username.
- Password/status akun.
- Aksi.

Data password tidak ditampilkan dalam bentuk teks biasa.

## 15. Responsif

Bootstrap 5 digunakan agar antarmuka dapat menyesuaikan ukuran layar.

Contoh pola responsif:
- `container-fluid` untuk area utama.
- `row` dan `col-*` untuk grid.
- `table-responsive` untuk tabel.
- `d-md-block` pada sidebar.
- `w-100` untuk tombol pada area kecil.

## 16. Komponen Bootstrap 5 yang Digunakan

| Komponen | Penggunaan |
|---|---|
| Navbar/Sidebar | Navigasi sistem |
| Card | Ringkasan dashboard |
| Button | Aksi pengguna |
| Form Control | Input data |
| Select | Pemilihan layanan/pelanggan |
| Table | Data pelanggan, layanan, transaksi, laporan |
| Badge | Status cucian/pembayaran |
| Alert | Informasi/error |
| Modal | Form tambah/edit jika diperlukan |
| Pagination | Navigasi data dalam jumlah banyak |
| Grid | Layout responsif |

## 17. Prinsip UI

1. Navigasi konsisten pada setiap halaman.
2. Informasi utama dashboard dibuat ringkas.
3. Form menggunakan label yang jelas.
4. Tabel menggunakan struktur kolom yang mudah dipahami.
5. Status transaksi ditampilkan secara jelas.
6. Tombol aksi menggunakan ukuran dan posisi yang konsisten.
7. Layout harus tetap dapat digunakan pada laptop maupun perangkat dengan layar lebih kecil.

## 18. Pemetaan Desain ke Kebutuhan

| Kebutuhan | Implementasi desain |
|---|---|
| KF-01 Login | Halaman Login |
| KF-02 Data pelanggan | Halaman Data Pelanggan |
| KF-03 Transaksi | Form Transaksi |
| KF-04 Perhitungan biaya | Ringkasan total biaya pada transaksi/detail |
| KF-05 Pembayaran | Halaman Pembayaran |
| KF-06 Status cucian | Badge/status pada transaksi |
| KF-07 Riwayat & nota | Halaman transaksi/detail |
| KF-08 Laporan | Halaman Laporan |
| KF-09 Pencarian | Search/filter pada data |
| KNF-02 Keamanan | Form login dan pembatasan akses |
| KNF-03 Kegunaan | Layout dashboard dan komponen Bootstrap 5 |
| KNF-05 Kompatibilitas | HTML responsif berbasis Bootstrap 5 |

## 19. Catatan Sumber Desain

Dokumen sumber yang tersedia di percakapan memuat rancangan visual pada bagian **Kebutuhan Antarmuka Eksternal**, termasuk sembilan tampilan: Login, Dashboard, Data Pelanggan, Data Layanan, Transaksi, Detail Transaksi, Pembayaran, Laporan, dan Kelola Admin. Dokumen tersebut juga memuat diagram konteks pada bagian Perspektif Produk.

**Catatan penting:** dua file yang terunggah ternyata memiliki **nama berbeda tetapi isi dan ukuran file sama-sama DOCX dan byte-for-byte identik**. Tidak ada file PDF terpisah yang dapat saya verifikasi sebagai `Design.pdf`. Karena itu, dokumen `design.md` ini tidak mengarang isi Design.pdf; rancangan didasarkan pada materi desain yang memang tersedia di file yang diunggah, lalu ditata dalam format Markdown dan Bootstrap 5.
