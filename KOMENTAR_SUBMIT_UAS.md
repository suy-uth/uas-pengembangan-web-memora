# TUGAS UAS PENGEMBANGAN WEB — KOMENTAR PROSES & REFLEKSI

Nama: Muhammad Suyuthi Alkautsar
NIM: 12402051050115
Kelas: Semester 5 — A
Mata Kuliah: Pengembangan Web
Dosen Pengampu: Muhammad Azwar S.Pd.I, M.Hum
Proyek: MEMORA — Sistem Otomasi Perpustakaan (https://biblio.my.id)

## a. Alamat URL Website

- Portal publik, OPAC & dashboard pustakawan: https://biblio.my.id
- Backend CMS Headless WordPress: https://dev-memora-perpus.pantheonsite.io
- Statistik pengunjung (StatCounter, akses publik): https://statcounter.com/p13382466/?guest=1
- Dokumentasi proses & aset: https://github.com/muaskar029-pixel/agy

## b. Referensi Website

1. SLiMS — Senayan Library Management System (https://slims.web.id/): referensi struktur modul sistem otomasi perpustakaan terbuka; juga sumber awal data koleksi bibliografi dan sampul buku yang saya kurasi ulang ke standar RDA/DDC.
2. INLISlite Perpustakaan Nasional RI (https://inlislite.perpusnas.go.id/): referensi kelengkapan modul layanan inti perpustakaan (katalogisasi, sirkulasi, keanggotaan).
3. WordPress REST API Handbook (https://developer.wordpress.org/rest-api/) dan dokumentasi SvelteKit (https://svelte.dev/docs/kit): referensi teknis integrasi headless CMS, custom post type bibliografi, komentar pengunjung, dan otentikasi JWT.
4. Referensi praktik yang benar-benar saya tonton/baca selama mengerjakan: beberapa channel YouTube tentang Svelte + WordPress + GraphQL dan tutorial Svelte; dokumentasi W3Schools, Flowbite, dan axios. Sebagian detail teknis juga saya diskusikan dengan AI karena teknologinya cukup maju untuk saya kejar sendiri.

## c. Tujuan Memilih Tema Website dan Peruntukan Website

Saya memilih tema Sistem Otomasi Perpustakaan dengan nama MEMORA karena selaras dengan latar keilmuan saya di Ilmu Perpustakaan dan pengalaman praktik mengelola koleksi. Jujur saja, pilihan ini juga pragmatis: sebelum UAS ini saya sudah beberapa minggu mengerjakan aplikasi web headless WordPress + Svelte, sehingga melanjutkan tema itu membuat beban tugas lebih ringan dan hasilnya lebih matang daripada memulai dari nol.

Peruntukan website mencakup dua fungsi terpadu: (1) portal informasi & edukasi publik — profil lembaga, sejarah, visi-misi, tujuan, struktur organisasi, artikel orisinal, galeri koleksi, portofolio layanan, dan kanal kontak; (2) OPAC live & dashboard otomasi pustakawan — katalog berstandar RDA/DDC, sirkulasi dua arah (pemustaka booking, pustakawan menyetujui/mengembalikan/perpanjang), kelola artikel dan pesan kontak, dilindungi otentikasi JWT.

Tujuan tambahan: Memora saya siapkan sebagai aplikasi sistem otomasi perpustakaan untuk Radova — OS desktop ringan berfokus manajemen informasi yang sedang saya kembangkan (masih tahap pengembangan). Karena Memora berbasis web dan ringan, ia dapat berjalan di OS tersebut melalui browser tanpa instalasi berat.

## d. Proses Pengerjaan

Fondasi proyek ini saya coding manual beberapa minggu sebelum UAS — API JSON WordPress saya konsumsi dengan library axios (JavaScript), frontend Svelte dengan hierarchical routes dan navigasi, serta otentikasi JWT. Ketika brief UAS turun, beban saya lebih ringan karena fondasi itu sudah ada; remake dan penyempurnaannya kali ini saya kerjakan bersama agen AI Antigravity dan Qwen Code sebagai pendamping teknis: implementasi fitur, integrasi REST, perapian UI komponen Flowbite, penulisan draf artikel orisinal, optimasi performa (font & gambar self-host, header cache, penghapusan script analytics placeholder yang tidak terpakai), serta pengecekan kelengkapan terhadap 18 poin rubrik.

Yang saya kendalikan dan uji sendiri: konsep tema dan arsitektur integrasi WordPress–Svelte, kurasi data bibliografi (RDA, DDC, barcode, sampul), isi dan penyuntingan akhir artikel, uji fungsi di browser (sirkulasi dua POV, CRUD, komentar, kontak), keputusan deploy, dan pengujian performa. Hasil uji GTmetrix sudah saya cantumkan pada submit ini; statistik session StatCounter menyusul seiring promosi situs berjalan.

Saya tidak menutupi bahwa AI mempercepat eksekusi, tetapi pemahaman tetap di saya: karena fondasinya saya coding manual, saya bisa memverifikasi dan mengoreksi saran AI yang keliru — termasuk memindahkan analitik ke StatCounter dan menolak perubahan yang melanggar aturan komponen bawaan.

## e. Pesan dan Kesan Mengikuti Kelas Pengembangan Web

Jujur, kelas ini lumayan seru sekaligus tertekan bagi saya: latar belakang saya dulu belajar bahasa Arab, dan sekarang harus belajar coding. Transisinya tidak mudah, tetapi justru karena itu bisa membangun sistem perpustakaan live sendiri terasa pencapaian besar. Pesan saya: semoga ke depan kita bisa banyak memakai library/framework seperti Svelte atau React dalam perkuliahan, agar kami terbiasa dengan teknologi yang dipakai industri.

Terkadang saya merasa bosan di kelas 5A — bukan hanya di mata kuliah ini — karena suasana kelas kurang kondusif dan belum ada environment yang mendukung untuk belajar. Saya menyampaikan ini sebagai masukan, bukan keluhan: materi kuliahnya sendiri sangat berguna, dan saya berharap suasana kelas bisa kita perbaiki bersama.

Terima kasih kepada Bapak Muhammad Azwar atas bimbingan dan ilmunya semester ini. Memora tidak berhenti di ujian: saya lanjutkan sebagai portofolio nyata dan sebagai aplikasi pendamping OS Radova yang sedang saya bangun.

## Lampiran Bukti Performa

- PageSpeed Insights (Lighthouse) MOBILE, laporan 19 Des 2026 12.57.58, https://biblio.my.id/ : Performa 100, Aksesibilitas 93, Praktik Terbaik 96, SEO 100. Screenshot: https://github.com/muaskar029-pixel/agy/blob/main/uas-pengembangan-web-memora/PageSpeed%20Insights%20(1).png
- PageSpeed Insights (Lighthouse) DESKTOP, laporan 19 Des 2026 12.57.58, https://biblio.my.id/ : Performa 98, Aksesibilitas 77, Praktik Terbaik 96, SEO 82. Screenshot: https://github.com/muaskar029-pixel/agy/blob/main/uas-pengembangan-web-memora/PageSpeed%20Insights.png
- Hasil uji GTmetrix: Grade A, Performance 96%, Structure 100%; Web Vitals LCP 1.3s, TBT 79ms, CLS 0. Laporan Fri, Dec 18, 2026 10:57 PM -0700, test server Seattle (Chrome 154, Lighthouse 12.6.1). Screenshot: https://github.com/muaskar029-pixel/agy/blob/main/uas-pengembangan-web-memora/Latest%20Performance%20Report%20for%20https%20biblio.my.id%20GTmetrix.png
- Statistik pengunjung StatCounter (session dan testimoni) menyusul seiring promosi situs berjalan: https://statcounter.com/p13382466/?guest=1