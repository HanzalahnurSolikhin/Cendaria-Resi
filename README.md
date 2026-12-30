# Cendaria Resi

Aplikasi browser untuk menyusun enam resi PDF pada satu lembar A4 landscape. File resi diproses di perangkat pengguna.

## Menggunakan aplikasi

Buka `index.html` dengan Chrome atau Edge. Pilih beberapa PDF. Galeri menampilkan halaman pertama tiap file serta jumlah halaman sumber dan perkiraan lembar hasil. Atur margin tiap sisi dalam mm, periksa area potong, lalu tekan **Buat PDF 6 resi per halaman** dan **Unduh PDF**.

Di Android, buka halaman GitHub Pages jika tersedia. Untuk penggunaan offline, unduh `index.html` melalui tombol **Raw** atau **Download raw file** di GitHub, lalu buka file dengan browser yang mendukung HTML lokal. Jika pengelola file hanya menampilkan teks, gunakan menu Buka dengan dan pilih browser. Dukungan pembukaan HTML lokal bergantung pada perangkat.

## Pengaturan cetak

- A4 landscape, margin awal 10 mm pada semua sisi dan dapat diatur per sisi.
- 3 kolom × 2 baris, jarak kotak awal 3 mm.
- Cetak dengan skala 100% dan orientasi landscape.
- Mode otomatis mengambil kiri atas 50% × 68% untuk PDF mendatar, sesuai contoh Shopee. Untuk format lain, atur potongan sendiri dan periksa pratinjau.
- Isi PDF ditempatkan langsung tanpa rasterisasi. Ketajaman gambar yang sudah tertanam mengikuti kualitas PDF sumber.

## Pengembangan

Gunakan Node.js dan jalankan `npm ci`, lalu `node build.cjs` untuk membangun ulang `index.html` dari `template.html`. Pustaka PDF disertakan dalam hasil build agar aplikasi dapat berjalan tanpa koneksi setelah dimuat.

## GitHub Pages

Di Settings → Pages, pilih Deploy from a branch, branch main dan folder / (root). Setelah deployment selesai, buka URL yang ditampilkan GitHub Pages.

