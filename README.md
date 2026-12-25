# B26 Money

Aplikasi pencatat keuangan pribadi berbasis web (PWA), dibuat dengan HTML, CSS, dan JavaScript tanpa backend.

## Fitur
- Dashboard saldo, pemasukan, pengeluaran, dan grafik arus kas
- Tambah, edit, hapus, cari, dan filter transaksi
- Anggaran bulanan per kategori
- Target tabungan
- Ekspor laporan CSV
- Backup dan pemulihan data JSON
- Bisa dipasang di perangkat (PWA) dan cache dasar untuk akses offline setelah kunjungan pertama

## Jalankan lokal
Buka `index.html` di browser. Untuk menguji fitur PWA/service worker, jalankan melalui server lokal atau GitHub Pages (service worker membutuhkan HTTPS/localhost).

## Publikasikan dengan GitHub Pages
1. Buat repository baru bernama `b26-money` di GitHub.
2. Upload seluruh isi folder ini ke root repository (pastikan `index.html` berada di root).
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main`, folder `/(root)`, lalu tekan **Save**.
6. Tunggu proses deployment selesai. Tautan situs akan muncul pada halaman Pages, biasanya berbentuk `https://USERNAME.github.io/b26-money/`.

Dokumentasi resmi: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Pasang di Android
1. Buka URL GitHub Pages B26 Money menggunakan Chrome.
2. Buka menu browser.
3. Pilih **Install app** atau **Tambahkan ke layar utama** jika tersedia.

## Penyimpanan & privasi
Transaksi disimpan di `localStorage` browser pada perangkat yang digunakan. Data tidak dikirim ke server dan tidak otomatis tersinkron ke perangkat lain. Jika data browser/cache dihapus, data aplikasi bisa hilang. Gunakan menu **Backup Data** secara berkala.

## Catatan
Ini adalah aplikasi lokal untuk pencatatan pribadi, bukan layanan perbankan. Tidak ada login, sinkronisasi cloud, koneksi rekening, atau pemrosesan pembayaran.
