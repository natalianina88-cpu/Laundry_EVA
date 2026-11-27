# PRD — Laundry EVA

> **Product Requirements Document (PRD)**  
> Disusun berdasarkan dokumen **SRS — Laundry EVA, SRS-LE-001, Versi 1.0**.

## 1. Informasi Produk

| Item | Detail |
|---|---|
| Nama proyek | Laundry EVA |
| Kode dokumen | SRS-LE-001 |
| Versi | 1.0 |
| Tanggal | 27/11/2026 |
| Penyusun | Nina, Kalista Lilis |
| Mata kuliah | Rekayasa Web |
| Program studi | Sistem Informasi |
| Status | Draf |

## 2. Tujuan Produk

Sistem Informasi Kasir Laundry Berbasis Web dibuat untuk mempermudah pengelolaan usaha laundry, terutama pencatatan transaksi dan data pelanggan. Sistem membantu perhitungan biaya laundry, pencarian riwayat transaksi, serta pembuatan laporan agar pengelolaan data menjadi lebih efektif, efisien, dan terorganisir.

## 3. Ruang Lingkup

### 3.1 Fitur yang termasuk
1. Mengelola data pelanggan.
2. Mencatat transaksi laundry.
3. Menghitung biaya laundry secara otomatis.
4. Mencatat pembayaran dan status cucian.
5. Membuat laporan transaksi.

### 3.2 Di luar lingkup
1. Pengelolaan stok bahan laundry secara terperinci.
2. Pemesanan layanan antar-jemput laundry.

## 4. Latar Belakang Masalah

Usaha laundry membutuhkan pencatatan data pelanggan dan transaksi secara teratur. Berdasarkan hasil wawancara, pencatatan pada objek studi masih menggunakan buku tulis dan HP. Kondisi tersebut menyulitkan pencarian riwayat transaksi pelanggan dan pengelolaan data secara teratur.

## 5. Kebutuhan Bisnis

| ID | Kebutuhan | Indikator keberhasilan |
|---|---|---|
| KB-01 | Mempermudah pencatatan transaksi, mempercepat pencarian data, mengurangi kesalahan pencatatan, dan membantu pembuatan laporan usaha laundry. | Data pelanggan dan transaksi tersimpan dengan rapi dan mudah ditemukan. |
| KB-02 | Mempermudah pencatatan data pelanggan dan transaksi laundry. | Perhitungan biaya dilakukan otomatis dan mengurangi kesalahan pencatatan. |
| KB-03 | Mempermudah perhitungan biaya dan pencatatan pembayaran laundry. | Riwayat transaksi mudah dicari dan laporan dapat dibuat lebih cepat. |

## 6. Stakeholder dan Pengguna

### 6.1 Stakeholder

| Stakeholder | Peran | Kepentingan | Pengaruh | Keterlibatan |
|---|---|---|---|---|
| Pemilik Laundry | Mengelola usaha dan memantau transaksi | Pengelolaan data, pembayaran, dan laporan | Sedang | Wawancara |
| Pengguna akhir/pemilik/operator | Mencatat transaksi sehari-hari | Pencatatan dan pencarian riwayat transaksi | Sedang | Wawancara dan uji coba |
| Admin | Mengelola data pelanggan dan transaksi | Memastikan data tersimpan dan sistem berjalan baik | Sedang | Diskusi dan pengujian |

### 6.2 Persona

**Persona 1 — Pemilik EVA Laundry sekaligus admin**
- Literasi digital: sedang.
- Perangkat: HP atau laptop.
- Tujuan: mempermudah pencatatan pelanggan, transaksi, pembayaran, dan pencarian riwayat.
- Kendala: pencatatan manual membutuhkan waktu dan menyulitkan pencarian riwayat.

**Persona 2 — Pelanggan laundry**
- Literasi digital: sedang.
- Perangkat: HP untuk berkomunikasi dengan pihak laundry.
- Tujuan: memperoleh pelayanan laundry dan informasi biaya cucian dengan jelas.
- Kendala: perlu menghubungi pemilik laundry untuk mengetahui informasi transaksi atau status cucian.

## 7. Elisitasi

Teknik yang dicatat dalam SRS adalah **wawancara** dengan pemilik laundry pada **09/10/2026**.

Temuan utama:
1. Data pelanggan dan transaksi masih dicatat menggunakan buku tulis dan HP.
2. Pemilik laundry kesulitan mencari riwayat transaksi pelanggan.
3. Dibutuhkan sistem untuk pencatatan transaksi, perhitungan biaya, dan pembayaran laundry.

## 8. Perspektif Produk

Sistem merupakan sistem baru untuk membantu pencatatan transaksi laundry secara digital, pengelolaan pelanggan, perhitungan biaya, pembayaran, serta pencarian riwayat transaksi. Sistem diharapkan menggantikan pencatatan manual menggunakan buku tulis dan HP.

## 9. Peran dan Hak Akses

| Peran | Hak akses utama |
|---|---|
| Pelanggan | Melihat informasi layanan dan harga laundry serta riwayat transaksi jika fitur tersedia. |
| Admin | Mengelola pelanggan, transaksi, pembayaran, status cucian, harga layanan, dan laporan transaksi. |

## 10. Lingkungan Operasi dan Batasan

### Lingkungan
Sistem dijalankan melalui browser seperti Google Chrome menggunakan komputer atau laptop.

### Batasan
- **BT-01 — Teknologi:** membutuhkan browser yang mendukung teknologi web dan basis data yang dikonfigurasi dengan benar.
- **BT-02 — Waktu:** pengembangan disesuaikan dengan batas waktu tugas kuliah.

## 11. Kebutuhan Antarmuka Eksternal

| ID | Jenis | Kebutuhan |
|---|---|---|
| KA-01 | Antarmuka pengguna | Web untuk login, dashboard, pelanggan, layanan, transaksi, pembayaran, status cucian, dan laporan. |
| KA-02 | Antarmuka perangkat lunak | PHP sebagai bahasa pemrograman dan MySQL sebagai database. |
| KA-03 | Antarmuka perangkat keras | Komputer/laptop dengan keyboard, mouse, dan layar. |
| KA-04 | Antarmuka komunikasi | Diakses melalui browser seperti Google Chrome menggunakan alamat web atau server lokal. |

## 12. Kebutuhan Fungsional

| ID | Modul/Fitur | Kebutuhan | Prioritas |
|---|---|---|---|
| KF-01 | Autentikasi | Sistem harus menyediakan login untuk admin atau kasir menggunakan username dan password. | Must |
| KF-02 | Data Pelanggan | Sistem harus dapat menambah, mengubah, melihat, dan menghapus data pelanggan. | Must |
| KF-03 | Transaksi Laundry | Sistem harus dapat mencatat transaksi berdasarkan pelanggan, tanggal masuk, berat cucian, dan jenis layanan. | Must |
| KF-04 | Perhitungan Biaya | Sistem harus menghitung total biaya otomatis berdasarkan berat cucian dan harga per kilogram. | Must |
| KF-05 | Pembayaran | Sistem harus mencatat pembayaran pelanggan dan jumlah uang yang dibayarkan. | Must |
| KF-06 | Status Cucian | Sistem harus menampilkan dan memperbarui status cucian seperti proses, selesai, dan sudah diambil. | Must |
| KF-07 | Riwayat/Bukti Transaksi | Sistem harus menampilkan riwayat berdasarkan nama pelanggan atau nomor transaksi, detail transaksi, dan mencetak nota. | Must |
| KF-08 | Laporan Transaksi | Sistem harus menampilkan laporan transaksi dan pendapatan berdasarkan periode tertentu. | Must |
| KF-09 | Pencarian Data | Sistem harus mencari data pelanggan dan transaksi berdasarkan kata kunci. | Should |

## 13. User Story dan Acceptance Criteria

### US-01 — Mengelola Transaksi Laundry
**Terkait:** KF-01, KF-02  
**Prioritas:** Must Have

> Sebagai kasir, saya ingin mencatat transaksi laundry agar data cucian pelanggan tersimpan dan biaya laundry dapat dihitung dengan benar.

**Acceptance criteria:**
1. Given kasir sudah login, when kasir memasukkan data pelanggan, berat cucian, dan jenis layanan, then sistem menyimpan transaksi dan menghitung total biaya otomatis.
2. Given kasir selesai mengisi formulir transaksi, when tombol **Simpan** ditekan, then sistem menampilkan notifikasi **Transaksi berhasil disimpan**.

### US-02 — Mencatat Pembayaran
**Terkait:** KF-03  
**Prioritas:** Must Have

> Sebagai kasir, saya ingin mencatat pembayaran pelanggan agar status pembayaran laundry dapat diketahui dengan jelas.

**Acceptance criteria:**
1. Given transaksi sudah dibuat, when kasir mencatat pembayaran, then sistem menyimpan pembayaran dan memperbarui status menjadi lunas.
2. Given pembayaran belum dilakukan, when kasir melihat detail transaksi, then sistem menampilkan status belum lunas.

## 14. Use Case

### UC-01 — Login

| Elemen | Spesifikasi |
|---|---|
| Aktor | Admin, Kasir |
| Prakondisi | Admin sudah memiliki akun. |
| Pemicu | Admin membuka halaman login. |
| Alur utama | 1. Membuka halaman login. 2. Memasukkan email dan password. 3. Sistem memvalidasi dan menampilkan halaman utama. |
| Alur alternatif | Jika data login tidak lengkap, sistem meminta admin melengkapinya. |
| Pengecualian | Jika email/password salah, sistem menampilkan pesan kesalahan. |
| Pascakondisi | Admin berhasil masuk. |
| Aturan bisnis | Hanya admin dengan akun terdaftar yang dapat masuk. |
| Kebutuhan terkait | KF-01, KNF-01 |

## 15. Model Data Konseptual

| Entitas | Atribut utama | Fungsi |
|---|---|---|
| Admin/Kasir | id_admin, nama, username, password | Menyimpan data admin/kasir. |
| Pelanggan | id_pelanggan, nama, no_telepon, alamat | Menyimpan informasi pelanggan. |
| Laporan | id_laporan, tanggal_awal, tanggal_akhir, jenis_laporan, id_admin | Menyimpan periode dan jenis laporan. |
| Pembayaran | id_pembayaran, id_transaksi, tanggal_bayar, metode_bayar, jumlah_bayar | Menyimpan informasi pembayaran. |
| Transaksi | id_transaksi, tanggal, total_biaya, status_cucian, status_pembayaran, id_pelanggan, id_admin | Menyimpan transaksi laundry. |
| Detail_transaksi | id_detail, id_transaksi, id_layanan, jumlah, harga, subtotal | Menyimpan rincian layanan. |
| Layanan | id_layanan, nama_layanan, harga, satuan | Menyimpan jenis dan tarif layanan. |

## 16. Kebutuhan Non-Fungsional

| ID | Kategori | Kebutuhan | Prioritas |
|---|---|---|---|
| KNF-01 | Kinerja | Halaman utama maksimal 3 detik pada jaringan normal. | Must |
| KNF-02 | Keamanan | Login username/password dan pembatasan akses berdasarkan peran. | Must |
| KNF-03 | Kegunaan | Antarmuka mudah dipahami admin/kasir. | Must |
| KNF-04 | Aksesibilitas | Perhitungan biaya sesuai berat, jenis layanan, dan tarif. | Must |
| KNF-05 | Kompatibilitas | Dapat diakses pada Chrome dan Edge versi terbaru. | Should |
| KNF-06 | Ketersediaan | Target ketersediaan minimal 95% selama jam operasional. | Should |
| KNF-07 | Skalabilitas | Mampu menangani minimal 10 pengguna bersamaan. | Should |
| KNF-08 | Keterpeliharaan | Kode terstruktur dan mudah diperbaiki. | Should |
| KNF-09 | Privasi & kepatuhan | Akses data dibatasi dan password disimpan dengan hashing. | Must |
| KNF-10 | SEO | Struktur halaman, meta tag, dan loading dioptimalkan agar mudah diindeks Google. | Should |

## 17. Prioritas MoSCoW

- **Must Have:** KF-01, KF-02, KF-03, KF-04, KF-05, KF-06, KF-09, KNF-01, KNF-02, KNF-03, KNF-04, KNF-09.
- **Should Have:** KF-07, KF-08, KNF-05, KNF-06, KNF-07, KNF-08, KNF-10.
- **Could Have:** belum ditentukan.
- **Won't Have:** belum ditentukan.

## 18. Konflik dan Risiko

### Konflik/ambiguitas
1. Belum ditentukan apakah pembayaran harus lunas di awal atau dapat berupa uang muka dan pelunasan saat cucian diambil. Hal ini perlu dikonfirmasi kepada pemilik laundry.
2. Belum ditentukan apakah biaya hanya berdasarkan berat atau juga berbeda menurut jenis layanan. Tarif perlu disepakati sebelum implementasi.

### Risiko
- Perubahan kebutuhan selama pengembangan → mitigasi: diskusi dengan dosen/calon pengguna dan dokumentasi perubahan.
- Kesalahan perhitungan biaya → mitigasi: pengujian dengan beberapa contoh transaksi berdasarkan berat, layanan, dan tarif.

## 19. Validasi dan Manajemen Perubahan

Validasi mencakup kesesuaian kebutuhan dengan stakeholder, konflik, kelengkapan, kelayakan teknis/waktu, keterujian, kejelasan, ID unik, dan traceability.

Prosedur perubahan:
1. Pengaju mengisi formulir perubahan.
2. Tim menganalisis dampak terhadap jadwal, biaya, dan modul.
3. Pemilik bisnis dan ketua tim memutuskan terima/tolak/tunda.
4. Dokumen diperbarui dan riwayat perubahan dicatat.
5. Tim diberi tahu.

## 20. Traceability dan Baseline

Traceability menghubungkan kebutuhan dengan sumber, modul/halaman, desain, dan kasus uji. SRS mencatat contoh hubungan KF-01 dengan `/login` dan Wireframe-1 serta kasus uji TC-01 dan TC-02.

Baseline yang disediakan SRS adalah **Baseline 1**, dengan tanggal/versi dan cakupan yang masih perlu dilengkapi.

## 21. Catatan Sumber

Dokumen sumber menggunakan template SRS dan masih berstatus **Draf**. Beberapa bagian masih berupa placeholder atau belum lengkap; bagian tersebut tidak diisi dengan asumsi baru agar isi PRD tetap sesuai sumber.
