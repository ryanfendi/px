# Pixel Studio V6 — GitHub Pages Gratis

Aplikasi editor desain berbasis HTML dengan panel AI lokal ONNX. Paket ini disiapkan untuk GitHub Pages (hosting statis gratis).

## Isi
- `index.html` — aplikasi Pixel Studio V6.
- `manifest.webmanifest` — metadata instalasi PWA.
- `sw.js` — cache app shell agar halaman dapat dibuka offline setelah kunjungan pertama.

## Cara publikasi gratis
1. Buat repository baru di GitHub, misalnya `pixel-studio-v6`.
2. Pilih **Public** dan buat repository kosong.
3. Upload semua file dari folder ini ke root repository (`index.html`, `manifest.webmanifest`, `sw.js`, `README.md`).
4. Buka **Settings → Pages**.
5. Pada **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main`, folder `/(root)`, lalu **Save**.
7. Tunggu proses selesai. URL biasanya `https://USERNAME.github.io/REPOSITORY/`.

## Agar bisa dipakai offline
- Buka URL GitHub Pages sekali ketika online.
- Tunggu service worker selesai mendaftarkan cache.
- Tambahkan ke layar utama dari menu browser jika ingin tampilan seperti aplikasi.
- Setelah app shell tersimpan, halaman dapat dibuka offline.
- Untuk AI, unduh `ort.min.js`, `ort-wasm-simd-threaded.wasm`, dan model ONNX sekali, simpan di perangkat, lalu pilih file tersebut di panel AI. Model sengaja tidak disimpan di repository agar repository ringan dan menghindari batas ukuran GitHub.

## Catatan penting AI
Aplikasi tidak mengunduh model AI otomatis. Pemrosesan AI berjalan lokal hanya setelah runtime dan model ONNX dimuat. Pastikan model yang dipilih cocok dengan adapter tensor di aplikasi. RMBG 1.4 memiliki pembatasan lisensi komersial; periksa lisensi sebelum penggunaan bisnis.

## Batasan
GitHub Pages hanya hosting file statis. Ia bukan server AI dan tidak menjalankan inferensi di server. Seluruh inferensi tetap dilakukan di browser/perangkat pengguna. Service worker hanya menyimpan app shell; file model dipilih lokal oleh pengguna.
