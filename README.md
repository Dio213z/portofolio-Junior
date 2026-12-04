# Junior Dwi Narko — Berlayar & Belajar

Paket portofolio lengkap bertema laut biru muda yang sederhana. Sudah berisi HTML, CSS, JavaScript, font DejaVu Sans lokal, galeri prestasi, dan konfigurasi Vercel. Tidak perlu ZIP pembaruan lain, instalasi npm, atau CDN.

## Identitas
- Junior Dwi Narko · X RPL 3 · Absen 33
- SD Negeri Trosobo 2
- SMP Negeri 3 Krian
- SMK Krian 1
- HTML & CSS 45%, JavaScript 35%, Python 20%, Java 25%.

Penulisan “NEGRI” pada formulir dinormalisasi menjadi “Negeri”. Angka kemampuan merupakan penilaian diri sesuai formulir.

## Membuka website
Ekstrak seluruh ZIP lalu buka index.html menggunakan browser modern. Alternatif server lokal: `python3 -m http.server 8000`, kemudian buka http://localhost:8000.

## Upload GitHub dan deploy Vercel
1. Buat repository GitHub dan upload semua isi hasil ekstrak ke akar repo. Pastikan index.html tidak berada di dalam subfolder tambahan atau masih berupa ZIP.
2. Import repository tersebut melalui Vercel sebagai project baru.
3. Framework Preset: Other. Root Directory: akar repository.
4. Build Command: `node scripts/build-prestasi.mjs`.
5. Output Directory: `dist`.
6. Deploy. Perintah dan folder output sudah diatur dalam vercel.json; tidak membutuhkan environment variables. Build membutuhkan Node.js 18+ tanpa paket npm tambahan.

Paket belum dipublikasikan ke akun pengguna. Vercel memberikan URL setelah deployment berhasil. Jika memakai project lama, pastikan override Build Command/Output Directory sesuai.

## Foto profil dan kontak
Edit config.js:

```js
window.PORTFOLIO_CONTACT = {
  email: "",
  instagram: ""
};
window.PORTFOLIO_PROFILE = {
  imageUrl: "https://domain-kamu.com/foto-junior.jpg",
  imageAlt: "Foto Junior Dwi Narko",
  objectPosition: "center"
};
```

Ganti URL contoh dengan link gambar langsung yang dapat diakses publik, bukan halaman album atau login. Link HTTPS disarankan. Path lokal juga bisa digunakan, misalnya `assets/foto-junior.jpg`.

Jika URL kosong/gagal, situs mencoba `assets/fotoprofil.png`, `.jpg`, lalu `.jpeg`. Jika semua tidak ada, tampil inisial JN. Gambar dari link memerlukan internet dan izin akses dari penyedianya. Atur `objectPosition: "center top"` jika wajah terpotong di atas.

Isi Instagram dengan username tanpa @. Kontak kosong ditampilkan sebagai “Belum tersedia”. Tidak ada alamat palsu atau formulir yang berpura-pura mengirim pesan.

## Foto prestasi otomatis
Masukkan gambar ke folder **asset** (tanpa s):
- prestasi1.png
- prestasi2.jpg
- prestasi3.jpeg
- dan seterusnya.

Gunakan satu foto per nomor. Saat build Vercel, semua file terdaftar otomatis dan diurutkan numerik; nomor boleh melompat. Commit gambar bersama kode ke GitHub untuk memperbarui website.

Saat membuka HTML langsung, daftar gambar berada di prestasi-data.js. Tambahkan nama file baru ke daftar tersebut, atau jalankan build untuk membuat daftar baru. Untuk galeri dengan nomor melompat di komputer, jalankan `node scripts/build-prestasi.mjs` lalu buka `dist/prestasi.html`.

Folder **assets** menyimpan font/foto profil/favicon; **asset** menyimpan prestasi. Klik gambar di galeri untuk memperbesar, lalu tutup dengan × atau Escape.

## Project yang sudah dikerjakan
- Branding Bara Api — dokumentasi konsep merek.
- Flowchart Kalkulator — dokumentasi percabangan aritmetika.
- Program Input Data Barang — dokumentasi tampilan input barang.

Klik foto atau tautan pada kartu untuk membuka gambar penuh. Foto yang diberikan ditampilkan tanpa dipotong ulang. Ini dokumentasi, bukan aplikasi interaktif.

Galeri memuat sertifikat SoloLearn Introduction to HTML (asli) dan Introduction to CSS (tambahan).

## Desain
Warna biru muda, aksen ombak, foto bulat, dan susunan Profil → Bekal → Karya → Prestasi → Kontak. Mode Laut pagi/Laut malam tersimpan di browser. Navigasi desktop horizontal, mobile memakai menu toggle. Gerakan hanya transisi ringan; reduced motion perangkat dihormati.

Font DejaVu Sans Regular/Bold disertakan di assets/fonts beserta lisensinya. Website tidak membutuhkan Google Fonts.

## Isi paket
index.html, index-en.html, prestasi.html, prestasi-en.html, style.css, common.js, experience.js, config.js, prestasi.js, prestasi-data.js, vercel.json, scripts/build-prestasi.mjs, assets/, asset/.

Folder dist dibuat otomatis oleh build dan tidak disertakan agar tidak menduplikasi berkas sumber.

## Pemeriksaan
Paket revisi diperiksa untuk struktur ZIP, referensi aset lokal, sintaks JavaScript dan build Vercel. Tampilan browser langsung serta deployment Vercel belum diuji.
