# EDRA Trader

Aplikasi Android EDRA Trader untuk memantau sinyal BTCUSDT 5 menit, paper trading, dan Binance Predict.

## Unduh

Versi terbaru tersedia di halaman Releases.

## Panduan install & update

1. Unduh hanya dari GitHub resmi Anseltsmreall/edra-trader halaman
   Releases, atau lewat tombol update di aplikasi. Jangan install
   dari sumber lain.
2. Bila muncul "Aplikasi diblokir" atau Play Protect "Aplikasi
   berbahaya": ini peringatan umum untuk aplikasi yang diinstall
   di luar Play Store. Ketuk "Detail selengkapnya" / "More
   details", lalu "Tetap install" / "Install anyway" bila
   tombolnya tersedia. Jangan matikan Play Protect permanen.
   Bila tombol tetap install tidak ada, batalkan dan laporkan
   dengan screenshot.
3. Bila diminta izin install aplikasi tidak dikenal untuk EDRA
   Trader, Chrome, atau file manager, izinkan hanya untuk
   aplikasi sumber unduhan itu.
4. Update menimpa versi lama: data, API, dan riwayat tidak
   terhapus. Jangan uninstall dulu.
5. Verifikasi resmi: package com.ansel.edra, status tanda tangan
   Resmi di Atur > Tentang, dan SHA-256 APK di halaman release
   cocok dengan manifest update. Bila sumber atau nama aplikasi
   beda, jangan install.
6. Sesudah install, buka aplikasi dan cek versi di Atur >
   Tentang.

## Disclaimer

Bukan nasihat keuangan. Trading dan prediction market berisiko kehilangan modal. Hasil backtest dan paper trading tidak menjamin hasil live. Lakukan riset sendiri (DYOR) dan tanggung risiko keputusan Anda.

## Versi 2.35

Data candle dikunci ke Binance global saja, tanpa fallback Binance US. WebSocket hanya memakai endpoint Binance global dan REST klines hanya data-api.binance.vision/api.binance.com. Bila Binance global gagal atau putus, aplikasi menampilkan data tidak tersedia dan reconnect ke Binance global; sinyal tidak dinilai dari data venue lain atau seri campuran. Beranda dan Grafik menampilkan label Binance global, log mencatat sumber/reconnect tanpa kredensial. Strategi, Terus Trade, cooldown t+13 permanen, guard menit pertama, share maks 0,52, anti-dobel, fill verification, PnL Binance, pair USDT/IDR, dialog update rincian dan ukuran, kredensial, LIVE/API, custom size margin, riwayat, kalender, notifikasi, dan order live tidak berubah.

## Versi 2.34

Perbaikan sumber data candle: aplikasi tidak lagi mencampur riwayat Binance global dengan candle WebSocket Binance US. Volume kedua pasar tidak sebanding dan pencampuran itu bisa membuat sinyal valid hilang menjadi NO TRADE. Sekarang satu seri keputusan sinyal berasal dari satu venue konsisten; Binance global diutamakan, Binance US hanya fallback utuh, dan bila venue berubah riwayat venue baru dimuat ulang sebelum sinyal dinilai. Beranda menampilkan sumber Binance global atau Binance US cadangan, log mencatat perubahan venue. Strategi, Terus Trade, cooldown t+13 permanen, guard menit pertama, share maks 0,52, anti-dobel, fill verification, PnL Binance, pair USDT/IDR, dialog update rincian dan ukuran, kredensial, LIVE/API, custom size margin, riwayat, kalender, notifikasi, dan order live tidak berubah.

## Versi 2.33

Perbaikan deteksi sinyal di batas candle: bila candle sinyal sudah tutup tetapi candle target belum tersedia di data, aplikasi tidak lagi mengunci penilaian. Tick candle target pertama dan REST cepat menilai ulang segera, tick pemantau berjalan di thread khusus, dan wake lock singkat menjaga boundary candle. Kartu sinyal terblokir kini menampilkan jam deteksi dan sumbernya, dan log lokal mencatat waktu deteksi/order tanpa kredensial. Guard menit pertama, share maks 0,52, cooldown t+13 permanen, anti-dobel, strategi, pair USDT/IDR, dialog update rincian dan ukuran, mode LIVE/PAPER, API full auto, kredensial, riwayat, dan order live tidak berubah.

## Versi 2.32

Dialog cek update sekarang menampilkan rincian aplikasi dengan jelas: nama EDRA Trader, versi terpasang, versi terbaru, ukuran APK update, rincian perubahan, dan SHA-256 lengkap yang tampil rapi tanpa terpotong. Metadata update kini memuat ukuran APK; manifest lama tanpa ukuran tetap dibaca dan ditampilkan jujur sebagai ukuran belum tersedia. Tombol Buka tautan, Tutup, dan Unduh & install tetap sama. Pair USDT/IDR, strategi Default/Terus Trade, cooldown t+13 permanen, guard share maks 0,52, mode LIVE/PAPER, API full auto, kredensial, riwayat, dan order live tidak berubah.

## Versi 2.31

Pair USDT/IDR ditambahkan di Beranda: kartu kurs USDT/IDR dari data publik Binance, diperbarui berkala selama aplikasi tampil, lengkap dengan waktu update. Saldo asli Prediction dan PnL live sekarang juga menampilkan estimasi rupiah di bawah angka USDT. Bila kurs gagal dimuat, aplikasi menampilkan kurs terakhir yang valid dengan waktunya atau keterangan kurs USDT/IDR belum tersedia; angka USDT tetap jalan. Hanya tampilan kurs, bukan pair trading baru: strategi Default/Terus Trade, cooldown t+13 permanen, guard share maks 0,52, mode LIVE/PAPER, API full auto, kredensial, riwayat, dan order live tidak berubah.

## Versi 2.30

Fitur quote riset tren dihapus atas permintaan pengguna: kartu Quote Riset Tren di tab Riwayat dan saklar Catat quote riset tren di Atur > Strategi dibuang, pencatatan quote momentum awal candle berhenti, dan data catatan quote lama dibersihkan otomatis. Kredensial, mode LIVE/PAPER, API full auto, strategi Default/Terus Trade, custom size margin, riwayat margin/order, cooldown t+13 permanen, guard share maks 0,52, dan order live tidak berubah.

## Versi 2.29

Fitur riset follow tren: catat quote share tanpa order. Saat momentum awal candle mencapai 0,5 ATR di menit pertama atau 0,75 ATR di menit kedua, aplikasi hanya membaca quote share Binance dan mencatat harganya, untuk membuktikan apakah share masih terjangkau sesudah gerakan awal. Tidak ada margin dipasang dari fitur ini. Saklarnya di Atur > Strategi (menyala sesudah update, bisa dimatikan), hasilnya di kartu Quote Riset Tren tab Riwayat: jumlah catatan, rata-rata harga share, persen quote <=0,52, dan winrate arah. Strategi Default/Terus Trade, cooldown t+13 permanen, guard share maks 0,52, dan order live tidak berubah.

## Versi 2.28

Kegagalan sementara tidak lagi mematikan mode LIVE dan API full auto: sinyal yang terlambat lewat menit pertama, harga share di atas cutoff 0,52, saldo kurang, posisi/order aktif, market belum siap, atau jaringan terganggu sebelum order hanya melewati sinyal itu; sinyal berikutnya tetap jalan. Hanya masalah tes koneksi/kredensial/IP-izin/API-key/wallet-SAS yang mengembalikan PAPER dan mematikan API. Deteksi candle tutup dipercepat di batas 5 menit (cek data tiap 5 detik di awal candle baru, WebSocket diam >15 detik diganti cek cadangan). Strategi, cooldown t+13 permanen, guard share 0,52, dan jendela menit pertama tidak berubah.

## Versi 2.27

Mode Server dihapus: aplikasi kembali HP saja. Menu, alamat/token, dan notifikasi server dibuang; pengaturan server lama dibersihkan otomatis. Strategi, guard, order, dan notifikasi live HP tidak berubah.

## Versi 2.22

Semua tulisan lama di aplikasi, notifikasi, pengaturan, dan changelog diganti menjadi margin (misalnya Paper 3 margin, Margin LIVE tercatat, custom size margin). Logika strategi, guard, dan order tidak berubah.

## Versi 2.21

Disclaimer sekarang tampil di atas changelog di Atur > Tentang. Link Telegram resmi ditambahkan di Atur > Tentang: channel t.me/edratrader dan grup diskusi & laporan t.me/edratraderdiskusi. Custom size margin di Atur > Strategi: stake paper dan live 0,1-100 USDT, default tetap 1 USDT; order live ditolak bila saldo Prediction kurang dari stake, guard share maks 0,52 tidak berubah dan amountOut/minReceive diskalakan mengikuti stake. Mode arah Dua arah (default), Hanya NAIK, atau Hanya TURUN berlaku paper dan live. Batas rugi harian dan target untung harian live (hari WIB, default mati): bila PnL live hari itu mencapai batas/target, margin live berhenti hari itu dengan notifikasi dan status jelas; paper tetap jalan. Strategi Default Babuku, cooldown t+13 permanen, verifikasi fill, PnL data Binance, dan Riwayat Order Binance tidak berubah.

## Versi 2.20

Cooldown t+13 kembali menjadi pengaman bawaan tetap: saklar Cooldown di Atur > Strategi dihapus dan cooldown selalu berlaku untuk paper dan live; pengaturan lama diabaikan. Koreksi PnL live: semua margin live yang fill-nya belum terverifikasi Binance, termasuk yang sudah settle, diverifikasi ulang ke riwayat order Binance; yang terbukti gagal fill ditandai GAGAL dan dikeluarkan dari hitungan margin/PnL/kalender, yang belum pasti ditandai BELUM TERVERIFIKASI dan tidak dihitung sampai pasti. PnL live dihitung dari data order/history Binance (share dan USDT terisi nyata) dengan label sumber di Beranda. Riwayat Order Binance baru di tab Riwayat dengan tombol refresh, hanya dibaca tanpa menampilkan kredensial.

## Versi 2.19

Cooldown t+13 sekarang bisa diaktifkan/dinonaktifkan di Atur > Strategi, default tetap aktif. Bila dinonaktifkan, sinyal berikutnya boleh langsung candle berikutnya yang memenuhi syarat (paper dan live); satu margin berjalan, anti-dobel per candle, jeda 24 candle setelah 2 kalah searah, cap Default, dan guard API/share maks 0,52 tetap berlaku. Status cooldown tampil di label strategi Beranda dan Atur. Cek update diperbaiki agar tidak membaca manifest lama dari cache.

## Versi 2.18

Perbaikan penting: margin live hanya dicatat dan dinotifikasi terpasang bila fill order terkonfirmasi di Binance. Order gagal fill ditandai GAGAL, tidak dihitung berjalan/PnL, dan tidak mematikan API full auto. Order yang statusnya belum pasti ditandai BELUM TERVERIFIKASI, tidak dihitung, tidak di-settle, dan diverifikasi ulang berkala.

## Versi 2.17

Sinyal saat mode LIVE tidak lagi tercatat sebagai paper di Riwayat: hanya margin live yang tampil, paper lama tetap ada, aturan cooldown/cap/jeda tetap sama. Notifikasi hasil margin live baru: terpasang (arah, stake, share, jam target WIB), menang/kalah (share dan PnL), dan tidak terpasang bila order API gagal. Paper tidak memicu notifikasi ini; alarm sinyal tetap.

## Versi 2.16

Kalender PnL diperbaiki menjadi Kalender PnL Live: hanya menghitung PnL margin LIVE tercatat. Sel tanggal, warna, ringkasan bulan, detail tanggal, menang/kalah, winrate, dan hari terbaik/terburuk semuanya live saja; paper tidak ikut angka kalender. Filter Semua/Paper/Live di kalender dihapus. Riwayat di luar kalender tetap paper + live dengan filter seperti sebelumnya. Strategi, live, API, dan kunci aplikasi tidak diubah.

## Versi 2.15

Kalender PnL baru di tab Riwayat: kalender bulan berjalan bisa pindah bulan, PnL tiap tanggal hijau/merah menurut waktu WIB, tanda hari ini dan margin berjalan, filter Semua/Paper/Live, ringkasan bulan (PnL paper/live/total, menang-kalah, winrate, hari hijau/merah, hari terbaik/terburuk), dan detail lengkap tiap tanggal berisi jumlah margin, menang/kalah/berjalan, winrate, PnL paper/live/total, margin terbaik/terburuk, rentetan terpanjang, dan daftar margin hari itu. Data hanya dari riwayat paper + live tercatat aplikasi. Strategi, live, API, dan kunci aplikasi tidak diubah.

## Versi 2.14

Panduan install & update ditambahkan di Atur > Tentang, termasuk langkah menghadapi peringatan Play Protect "Aplikasi berbahaya" saat install di luar Play Store: ketuk Detail selengkapnya lalu Tetap install bila tersedia, jangan matikan Play Protect permanen. Ringkasannya juga tampil di dialog update. Strategi, live, API, dan kunci aplikasi tidak diubah.

## Versi 2.13

Icon aplikasi baru petir kuning, splash screen logo baru, dan kunci aplikasi opsional memakai PIN/pola/sidik jari bawaan HP. Kunci bisa diaktifkan/dinonaktifkan di Atur > Keamanan, default mati sesudah update; mengaktifkan dan menonaktifkan wajib verifikasi dulu. Monitor sinyal dan API full auto tetap jalan di latar belakang saat tampilan terkunci.

## Versi 2.12

Menu Kontrol Live dihapus dari Atur, tombol Buka Binance Predict di
Beranda dihapus, dan aturan maksimal 10 margin per seri dihapus. Live
mengikuti sinyal EDRA selama mode LIVE/API full auto menyala, stake
tetap 1 USDT dan pengaman API lain tetap berlaku. Warna watermark
di layar diganti kuning.

## Versi 2.11

Tampilan Riwayat baru: kartu ringkasan winrate, PnL paper, dan
jumlah menang/kalah dari riwayat paper + live yang tercatat
aplikasi, dengan filter Semua, Paper, Live, Menang, dan Kalah.
Setiap baris berlabel Paper/Live, arah, jam WIB, dan PnL; garis
hijau menang, merah kalah, kuning berjalan. Margin live yang
dieksekusi lewat API aplikasi tercatat di riwayat dan bisa disaring
lewat filter Live; klik manual Chrome tidak diklaim tercatat. Menu
Atur ringkas berkelompok bisa dibuka/dilipat: Strategi (Default
terkunci), Full Auto API, Kontrol Live, Alarm, Tentang, dan Log
terakhir. Semua kontrol lama tetap ada.

## Versi 2.10

Kotak peringatan pada kartu Full Auto dihapus tanpa teks pengganti;
form API key/secret/wallet dan tombol-tombol tetap ada. Label pilihan
strategi "Aturan Babuku" diganti "Default" (maks. 2 NAIK + 2 TURUN
per hari UTC, reset 07:00 WIB); "Terus Trade" tetap tanpa cap harian.

## Versi 2.9

Ceklist tampilan: tombol Screenshot + Watermark dihapus dari Grafik
dan Atur; watermark kecil nama aplikasi + tanggal + waktu WIB tetap
selalu terlihat di layar sehingga screenshot sistem tetap
berwatermark. Kartu Log terakhir diperkecil (maksimal 3 baris log
terakhir, teks dan padding lebih rapat). Teks aturan EDRA di menu
Atur dihapus, teks aturan Babuku diringkas mengikuti pilihan aktif,
dan teks isi langsung di aplikasi pada kartu Full Auto dihapus.

## Versi 2.8

Deteksi update otomatis: aplikasi mengecek versi terbaru di latar
belakang saat dibuka/kembali ke Beranda, paling sering sekali per
6 jam. Bila ada versi lebih baru, popup "Perlu update ke versi
terbaru" muncul di Beranda dengan tombol UNDUH dan INGATKAN NANTI.
INGATKAN NANTI menunda popup versi itu selama 24 jam; versi yang
lebih baru tetap ditampilkan. Tombol UNDUH memakai unduh & install
dalam aplikasi dengan verifikasi SHA-256 sebelum install. Bila sudah
versi terbaru atau cek gagal/offline, tidak ada popup.

## Versi 2.7

Perbaikan unduh update dalam aplikasi: pengalihan asset GitHub
(release-assets.githubusercontent.com) kini diizinkan, jadi tombol
UNDUH & INSTALL tidak lagi terblokir saat GitHub mengalihkan
unduhan. Host lain tetap diblokir, HTTP/userinfo/port aneh tetap
ditolak, dan SHA-256 tetap diverifikasi sebelum install.

## Versi 2.6

Kartu History Predict 5 menit kini hanya di tab Grafik, tidak double
di Beranda. Isi lengkapnya tetap sama: 20 candle terakhir yang sudah
tutup (hijau = Naik, merah = Turun, abu-abu = sama), jam candle WIB,
legenda, hitungan hijau/merah, dan candle berjalan ditandai terpisah.

## Versi 2.5

Update bisa diunduh langsung di dalam aplikasi: tombol
UNDUH & INSTALL di dialog cek update mengunduh APK dengan progres
persen dan MB (bisa dibatalkan), memverifikasi SHA-256 file terhadap
manifest sebelum install (tidak cocok = file dihapus, install
dibatalkan), lalu membuka installer Android langsung tanpa browser.
Android tetap mewajibkan pengguna menekan Install/Update di installer
sistem dan memberi izin "Install aplikasi tidak dikenal" untuk
EDRA Trader bila belum; install diam-diam tidak bisa untuk aplikasi
biasa. Tidak ada unduhan/install tanpa pengguna menekan tombolnya.

## Versi 2.4

History Predict 5 menit (20 candle terakhir yang sudah tutup: hijau =
Naik, merah = Turun, abu-abu = sama, lengkap jam candle WIB dan
hitungan hijau/merah; candle berjalan ditandai terpisah, belum final)
di tab Grafik dan ringkas di Beranda. Watermark nama aplikasi +
tanggal + waktu WIB selalu terlihat kecil di layar sehingga
screenshot sistem ikut memuatnya, plus tombol Screenshot + Watermark
yang menyimpan gambar berwatermark besar ke galeri
Pictures/EDRA Trader.
