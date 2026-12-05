# Changelog

## v1.0.0 — Desember 2026

Rilis pertama LaporKampus untuk Final Project Pemrograman Perangkat Bergerak.

### Fitur
- **Autentikasi & Profil:** daftar, masuk, lupa kata sandi, edit profil, keluar, role mahasiswa/admin.
- **Pelaporan Kerusakan:** buat laporan dengan foto (kamera/galeri), kategori, lokasi, dan urgensi; edit & hapus selama status *Menunggu*; halaman *Laporan Saya*.
- **Pemantauan Laporan:** beranda real-time, pencarian, filter status & kategori, urutkan, detail laporan dengan timeline status, dukungan "Saya juga mengalami".
- **Panel Petugas:** ubah status + tanggapan, dashboard statistik laporan.
- Firestore Security Rules berbasis role.

### Perbaikan
- NIM hanya ditampilkan untuk akun mahasiswa, tidak untuk admin.
- Validasi NIM menerima huruf dan angka.
- Label kolom input tidak lagi terpotong garis tepi kotak.

### Pengujian
- 28 skenario black-box testing berhasil di OPPO A5i (Android 14).
- 25 unit test lulus (`flutter test`).
