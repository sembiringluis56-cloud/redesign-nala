NALA COFFEE — VERSI 2
HTML5 / CSS3 / JavaScript, tanpa framework atau proses build.

CARA MENJALANKAN
1. Ekstrak seluruh ZIP, jangan hanya membuka index.html di dalam arsip.
2. Buka folder Nala-Coffee-V2 di Visual Studio Code.
3. Jalankan index.html dengan Live Server atau buka langsung di browser.
4. Internet hanya dibutuhkan untuk Google Fonts dan tautan WhatsApp/email.

ISI
1 beranda panjang, 3 detail produk, 5 artikel. Aset visual lokal berasal dari SVG asli yang diunggah. Desain halaman utama, detail produk dan artikel mengikuti referensi desain yang tersedia; bukan hasil ekspor pixel-perfect. Layout responsif, navigasi sticky, pencarian dan filter, reset pencarian, dialog galeri dengan tombol maju/mundur dan Escape, FAQ, serta formulir penyusun pesan WhatsApp. Formulir menampilkan tautan untuk membuka WhatsApp setelah validasi; tidak menyimpan data dan tidak mengirim pesan otomatis.

PERUBAHAN V2
Menu detail produk disesuaikan dengan desain sumber, ukuran hero dan kartu detail produk diperbaiki, footer dan layout artikel dirapikan, tautan artikel terkait disesuaikan, tampilan mobile diperbaiki, dan interaksi dapat digunakan lewat keyboard. Gambar produk ditampilkan utuh tanpa pola berulang seperti pada hasil render referensi SVG. Teks/komponen dapat diedit melalui HTML dan CSS.

PENGUJIAN
- 9 halaman, 153 tautan internal/anchor, 54 referensi gambar diperiksa.
- Chromium: filter/pencarian kopi, reset, pencarian artikel, filter galeri, dialog foto dan tombol navigasi, Escape, FAQ, menu mobile, pembuatan URL pesan WhatsApp berhasil.
- Beranda diuji pada lebar 320, 390, 768, 1440 px; 8 halaman detail diuji pada 390 dan 1440 px. Tidak ditemukan overflow horizontal atau error JavaScript pada skenario tersebut.
- Pengujian dilakukan dengan HTML/CSS/JS dan gambar yang dimuat langsung ke Chromium (tanpa akses localhost). Navigasi antarfile diverifikasi melalui target tautan, bukan klik lintas halaman di Live Server. Font fallback digunakan pada tes. Layanan WhatsApp/email eksternal tidak diuji.

BATASAN
Belum ada backend, database, checkout, dashboard admin atau pengiriman pesan otomatis. Jumlah katalog dan galeri terbatas pada aset yang tersedia; tidak ada pagination palsu. Isi produk, harga, FAQ, kontak, dan skor kopi tetap perlu dikonfirmasi pemilik sebelum publikasi. Desain dan alur prototype Figma belum dapat diverifikasi identik pada setiap layer atau interaksi. File Figma asli tidak diubah.
