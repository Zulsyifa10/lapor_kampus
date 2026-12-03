# Skenario Pengujian — LaporKampus

Metode: **Black-box testing (pengujian fungsional)** pada perangkat Android + **unit test** (`flutter test`).
Isi kolom *Hasil* setelah diuji: ✅ Berhasil / ❌ Gagal (tulis bug-nya di bagian C).
Total: **28 skenario fungsional** dan **25 unit test** — semuanya ✅ berhasil.

Perangkat uji: OPPO A5i – Android 14

## A. Pengujian Fungsional

| ID | Fitur | Skenario | Hasil yang Diharapkan | Penguji | Hasil |
|----|-------|----------|-----------------------|---------|-------|
| A01 | Daftar | Isi semua data valid lalu tekan **Daftar** | Akun dibuat, dokumen `users/{uid}` muncul di Firestore, masuk ke Beranda | Atikah | ✅ |
| A02 | Daftar | Email sudah terdaftar | Muncul pesan "Email sudah terdaftar" | Atikah | ✅ |
| A03 | Daftar | NIM berisi simbol / sandi < 6 karakter / konfirmasi beda | Muncul pesan validasi di bawah kolom | Atikah | ✅ |
| A04 | Login | Email & sandi benar | Masuk ke Beranda | Jinan | ✅ |
| A05 | Login | Sandi salah | Muncul "Email atau kata sandi salah" | Jinan | ✅ |
| A06 | Lupa sandi | Masukkan email terdaftar | Email reset terkirim, muncul notifikasi | Jinan | ✅ |
| A07 | Profil | Edit nama & NIM | Data berubah di Profil dan Firestore | Atikah | ✅ |
| A08 | Logout | Tekan Keluar → konfirmasi | Kembali ke halaman Login | Atikah | ✅ |
| A09 | Daftar | NIM berisi huruf dan angka (mis. `22A10001`) | Diterima, akun berhasil dibuat | Nadhira | ✅ |
| B01 | Buat laporan | Isi form lengkap + foto galeri → Kirim | Laporan tersimpan status *Menunggu*, muncul di Beranda & Laporan Saya | Nadhira | ✅ |
| B02 | Buat laporan | Ambil foto dari kamera | Foto tampil di pratinjau dan di detail | Nadhira | ✅ |
| B03 | Buat laporan | Judul < 5 karakter / kategori kosong / deskripsi < 10 | Form tidak terkirim, pesan validasi muncul | Nadhira | ✅ |
| B04 | Edit laporan | Pelapor mengubah laporan berstatus *Menunggu* | Perubahan tersimpan dan tampil real-time | Nadhira | ✅ |
| B05 | Edit laporan | Laporan sudah *Diproses* | Tombol Edit & Hapus tidak tampil bagi pelapor | Nadhira | ✅ |
| B06 | Hapus laporan | Pelapor menghapus laporan *Menunggu* | Laporan hilang dari daftar | Nadhira | ✅ |
| B07 | Laporan Saya | Buka tab Aktif & Riwayat | Laporan terpisah sesuai status, ringkasan jumlah benar | Nadhira | ✅ |
| C01 | Beranda | Buka beranda dari 2 HP berbeda, HP-1 membuat laporan | Laporan muncul di HP-2 tanpa refresh | Atikah | ✅ |
| C02 | Pencarian | Ketik "B201" | Hanya laporan yang judul/lokasi/ruang memuat "B201" | Atikah | ✅ |
| C03 | Filter | Pilih chip status *Selesai* lalu kategori *Proyektor* | Daftar sesuai kedua filter | Atikah | ✅ |
| C04 | Urutkan | Pilih "Paling banyak didukung" | Laporan dengan dukungan terbanyak di atas | Atikah | ✅ |
| C05 | Dukungan | Pengguna lain menekan **Saya juga** | Jumlah dukungan +1, tombol berubah jadi *Didukung*; ditekan lagi −1 | Nadhira | ✅ |
| C06 | Dukungan | Pelapor membuka laporannya sendiri | Tombol dukungan non-aktif | Nadhira | ✅ |
| D01 | Akses admin | Akun mahasiswa | Menu Dashboard & tombol Ubah Status tidak tampil | Atikah | ✅ |
| D02 | Ubah status | Admin ubah *Menunggu → Diproses* + tanggapan | Status, tanggapan, dan timeline bertambah; pelapor melihat perubahan real-time | Nadhira | ✅ |
| D03 | Ubah status | Admin ubah ke *Selesai* | Laporan pindah ke tab Riwayat milik pelapor | Nadhira | ✅ |
| D04 | Dashboard | Buka Dashboard Petugas | Angka total/per status/per kategori sesuai data Firestore | Atikah | ✅ |
| D05 | Rules | Mahasiswa mencoba ubah `role` sendiri lewat Rules Playground | Ditolak (permission-denied) | Atikah | ✅ |
| D06 | Profil admin | Buka Profil dan Edit Profil dengan akun admin | Kolom NIM tidak tampil | Nadhira | ✅ |

## B. Unit Test (`flutter test`)

| File | Jumlah Test | Penanggung Jawab | Hasil |
|------|-------------|------------------|-------|
| `test/validators_test.dart` | 12 | Nadhira | ✅ |
| `test/report_model_test.dart` | 5 | Atikah | ✅ |
| `test/ui_helpers_test.dart` | 8 | Jinan | ✅ |

Output terminal `flutter test`: `+25: All tests passed!`

## C. Bug yang Ditemukan & Perbaikan

| No | Minggu | Bug / Kendala | Penyebab | Perbaikan | PJ | Commit |
|----|--------|---------------|----------|-----------|----|--------|
| 1 | 3 | Akun admin (petugas) masih menampilkan kolom NIM di Profil dan Edit Profil | Halaman Profil menampilkan NIM untuk semua role | Kolom NIM hanya ditampilkan untuk akun mahasiswa | Nadhira | [deaa41d](https://github.com/Zulsyifa10/lapor_kampus/commit/deaa41d99b044205f0b99b94d2f2ee349854e60d) |
| 2 | 3 | NIM yang mengandung huruf (mis. `22A10001`) ditolak saat daftar dan edit profil | Validasi NIM hanya menerima angka, keyboard kolom NIM hanya angka | Validasi menerima huruf dan angka (8–15 karakter, tanpa simbol/spasi), keyboard diubah ke teks, unit test disesuaikan | Nadhira | [deaa41d](https://github.com/Zulsyifa10/lapor_kampus/commit/deaa41d99b044205f0b99b94d2f2ee349854e60d) |
| 3 | 4 | Label kolom input (mis. "Nama lengkap", "NIM") terpotong garis tepi kotak, terlihat jelas di jendela Edit Profil | Kolom input memakai gaya *outline* sehingga label menimpa garis tepi | Gaya kolom input diubah menjadi *filled* (kotak putih tanpa garis tepi) di `theme.dart` | Nadhira | [2c56200](https://github.com/Zulsyifa10/lapor_kampus/commit/2c5620080969d879eb1da57a78df1027697fc15a) |
