# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Dosen mata kuliah Komputasi Statistik Intensif yang menilai final project, dan penulis project yang memakai website ini untuk presentasi serta demo di kelas. Pembaca paham statistik dan machine learning dasar, membuka website di laptop atau proyektor.

## Product Purpose
Website pendamping laporan final project: membandingkan Random Forest tanpa seleksi, RF-EFI, RF-SA, RF-GA, dan RF hybrid SA-GA pada empat dataset churn telekomunikasi, serta menyediakan simulator SA, GA, dan hybrid yang bisa dijalankan di browser. Berhasil bila dosen dapat menelusuri alur metode, mengubah parameter algoritma maupun parameter Random Forest, dan melihat hasilnya benar-benar berubah.

## Positioning
Satu-satunya tempat di mana proses seleksi variabel dapat diikuti langkah demi langkah (seleksi induk, crossover, mutasi, keputusan SA) dengan data churn asli, berdampingan dengan hasil eksperimen nested CV yang dilaporkan di laporan.

## Operating Context
Static site di GitHub Pages (repo rohviska11-cloud/ksi-seleksi-variabel), tanpa backend. Komputasi simulator berjalan di browser lewat Web Worker dengan Random Forest berbasis histogram buatan sendiri (engine.js). Hasil eksperimen dibaca dari JSON hasil ekspor `tools/export_website_data.py`. Dipakai saat presentasi, sehingga run simulator harus selesai dalam hitungan detik sampai beberapa puluh detik.

## Capabilities and Constraints
- Simulator memakai sampel data (default 1.000 baris), split 70/30 stratified, seed dapat diatur. Angka simulator tidak sama dengan angka eksperimen (sklearn, nested CV 3x3, RF dituning); perbedaan ini harus dinyatakan jujur.
- Parameter Random Forest yang diatur pengguna berlaku untuk model akhir yang menguji subset terbaik, sama untuk GA, SA, dan hybrid. Fitness selama pencarian tetap memakai RF proxy ringan, mengikuti eksperimen (keputusan pengguna 2026-12-06).
- Istilah: "variabel", bukan "fitur". Bahasa Indonesia akademik yang natural.

## Evidence on Hand
Hasil eksperimen asli di `data/*.json` (ringkasan, per fold, log SA/GA, sensitivitas, EDA) dan `Results/` di folder project. Tidak boleh ada angka atau hasil buatan.

## Product Principles
- Angka berasal dari kode atau data eksperimen, bukan dikarang.
- Setiap kontrol yang tampil benar-benar mengubah komputasi.
- Proses algoritma harus bisa dibaca, bukan hanya hasil akhirnya.
- Jujur tentang perbedaan simulator dan eksperimen.
