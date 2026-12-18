# Aplikasi Absensi Siswa QR — Versi Demo (untuk Sosialisasi)

Demo aplikasi Absensi Siswa QR "Presensi Siswa" **Versi 2.2** untuk
diperkenalkan ke sekolah lain (produk Toko RASA, rasa.web.id). Menu dan
fiturnya sama persis dengan aplikasi sebenarnya, dengan perbedaan:

1. **Satu aplikasi untuk guru + orang tua** — menu beranda dari atas:
   Scan Absensi, Rekap Wali Kelas, Laporan, **Orang Tua**, Koreksi Absensi,
   Pengaturan. (Di aplikasi sebenarnya menu Orang Tua berupa tautan terpisah.)
2. **Data contoh, bukan data asli** — 12 siswa fiktif (VII A, VIII B, IX C;
   NIS 2401–2412) dengan data contoh ringan relatif terhadap hari ini
   (5 hari sekolah terakhir) supaya Rekap, Laporan, dan Orang Tua langsung
   terlihat isinya. Di menu Pengaturan ada tombol **Atur Ulang Data Contoh**
   dan **Kosongkan Data Demo**.
3. **PIN demo (bukan PIN asli)** — menu guru/admin tetap dijaga PIN seperti
   aslinya, tetapi di demo PIN apa saja diterima, yang penting diisi.
   Menu Orang Tua tanpa PIN.
4. **Tanpa cloud** — tidak ada Firebase/Firestore. Semua catatan, jadwal,
   dan audit hanya tersimpan di perangkat yang membuka halaman ini
   (localStorage/IndexedDB demo yang terisolasi) dan tidak pernah dikirim
   ke mana pun. Pengaturan Jadwal hanya berlaku di perangkat ini.
5. **Branding netral** — "Nama Sekolah Anda", tanpa nama/logo sekolah asli.
6. **Keempat mode tampil juga hari Jumat** — kartu Absen Datang, Absen
   Sholat, Berhalangan, dan Absen Pulang muncul dan bisa dipakai di demo
   pada hari biasa dan hari Jumat. Catatan Sholat/Berhalangan hari Jumat
   tampil apa adanya di Rekap, Laporan, dan Orang Tua; siswa tanpa catatan
   tetap netral "—", bukan Tidak Sholat. (Di aplikasi sebenarnya mode
   Sholat/Berhalangan disembunyikan pada hari Jumat.) Bila suatu hari
   diatur **Tanpa Sholat** di Pengaturan Jadwal, yang tampil hanya Absen
   Datang dan Absen Pulang, sama seperti aplikasi sebenarnya. Hari Libur
   tetap memblokir semua mode.
7. **Pilihan kelas sesuai data contoh** — semua filter dan form kelas hanya
   berisi Semua kelas, VII A, VIII B, dan IX C (tiga kelas 12 siswa contoh),
   termasuk kelas siswa pindahan di Kelola Siswa.

## Fitur (sama seperti Versi 2.2)

- Scan 4 mode: Datang, Sholat Dhuhur, Berhalangan, Pulang + CARA CADANGAN;
  daftar Belum Hadir/Belum Pulang bergantian (5 nama terlihat, bergulir).
- Rekap Wali Kelas: Tandai Sakit/Izin, tampilan Harian, saklar Lihat/
  Sembunyikan; siswa sakit/izin/alpa tampil sholat "—", keterangan
  "Tidak Sekolah".
- Laporan: pilihan tanggal; daftar gabungan Sakit/Ijin/Alpa, Tidak Sholat,
  Tidak Absen Pulang; Laporan Kehadiran & Sholat Mingguan/Bulanan/rentang
  dengan kolom jumlah T/S/I/A/B dan ✓/H/×, % bulanan, unduh CSV.
- Orang Tua: pantau kehadiran anak hari ini, ringkasan bulan ini, riwayat
  minggu dan bulan ini.
- Koreksi Absensi: selalu 4 baris (Datang/Sholat Dhuhur/Berhalangan/Pulang)
  + Tambah per baris, Tambah Catatan, Hapus per-mode, audit lokal.
- Pengaturan: kartu siswa + unduh PDF, Pengaturan Jadwal (termasuk Hari
  Libur, Hari Tanpa Sholat, awal waktu Sholat Dhuhur), Kelola Siswa
  (nonaktifkan + tambah siswa pindahan), atur ulang data demo.
- Bekerja offline setelah sekali dimuat (service worker + penyimpanan lokal).

## File

| File | Isi |
|---|---|
| `index.html` | Aplikasi demo (satu halaman, 6 menu) |
| `roster.js` | Daftar 12 siswa contoh (fiktif) |
| `jsQR.min.js` | Pustaka baca QR cadangan (lokal) |
| `qrcode.min.js` | Pustaka gambar QR kartu (lokal) |
| `sw.js` | Service worker — menyimpan app shell di HP |
| `manifest.webmanifest` | Manifest PWA |

Ikon aplikasi (`icon-192.png`, `icon-512.png`) tidak ikut di-repo ini.

## Cara memperbarui demo (penyamaan berikutnya)

Demo diturunkan otomatis dari aplikasi asli, jangan diedit manual:

```
python3 ~/workspace/absensi-split/build.py       # rakit guru/ + ortu/ asli
python3 ~/workspace/absensi-split/build-demo.py  # rakit demo ke staging ini
```

`build-demo.py` membaca `absensi-split/guru/index.html` sebagai basis
(tampilan/fitur sama persis prototipe), mencangkok menu Orang Tua dari
`absensi-split/ortu/index.html`, lalu menerapkan perbedaan demo di atas.
Output guru/ortu asli tidak diubah oleh skrip demo. Setelah build, periksa
staging ini lalu push repo `masgurubudi/absensi-qr`.

Buka: https://masgurubudi.github.io/absensi-qr/
