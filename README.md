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

## Versi 2.37

Cutoff quote share live disesuaikan atas persetujuan Ansel sesudah hitungan EV: quote sampai 0,55 diterima, di atas 0,55 ditolak. amountOut minimal menjadi 1,70x stake dan minReceive minimal 1,65x stake, diskalakan konsisten dengan cutoff 0,55 serta fee/slippage wajar, agar quote 0,53-0,55 benar-benar bisa masuk. Strategi Default/Terus Trade, cooldown t+13 permanen, guard menit pertama, anti-dobel, fill verification, PnL Binance, pair USDT/IDR, kredensial, LIVE/API, custom size margin, riwayat, kalender, notifikasi, dan order live lain tidak berubah.
