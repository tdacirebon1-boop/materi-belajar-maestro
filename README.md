# Materi Belajar Maestro

Website statis pembelajaran rutin Maestro: 3 jalur, Senin–Sabtu via WhatsApp.

- 08.00 WIB — Keuangan Bisnis
- 08.30 WIB — Menaikkan Closing Rate (WA Sales System)
- 09.00 WIB — Penunjang Konsultan

## Cara kerja harian

1. Jadwal mentor menulis materi hari itu sebagai halaman HTML baru di `materi/` dengan nama `YYYY-MM-DD-<jalur>-<slug>.html`, mengikuti `materi/TEMPLATE.html` dan `style.css`.
2. Jadwal menambahkan 1 baris tautan materi baru di bagian atas daftar `#daftar-materi` pada `index.html`.
3. Kedua file di-push ke repo ini (commit terpisah per materi).
4. Pesan WhatsApp hari itu hanya berisi: sapaan, judul materi, link halaman materi, dan soal latihannya (jawaban tetap dikirim Maestro lewat WhatsApp, tanpa kunci jawaban).
5. Bila push/deploy gagal, jadwal mengirim materi lengkap sebagai teks WhatsApp seperti cara lama, dan mencatat kegagalannya di catatan progres.

Halaman publik disajikan dari repo ini. Contoh angka di semua materi adalah fiktif bertanda [ASUMSI].
