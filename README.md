# UAS Pengembangan Web — MEMORA (Sistem Otomasi Perpustakaan)

Paket pengumpulan tugas UAS mata kuliah **Pengembangan Web**.

| | |
|---|---|
| Nama | Muhammad Suyuthi Alkautsar |
| NIM | 12402051050115 |
| Kelas | Semester 5 — A |
| Dosen Pengampu | Muhammad Azwar S.Pd.I, M.Hum |
| Website live | https://biblio.my.id |
| Backend CMS | https://dev-memora-perpus.pantheonsite.io (headless WordPress) |
| Statistik pengunjung | https://statcounter.com/p13382466/?guest=1 |

## Isi repositori

- `SUBMIT_UAS_Muhammad_Suyuthi_Alkautsar_12402051050115.pdf` — dokumen submit final (6 halaman): komentar 5 poin (a–e) + lampiran screenshot bukti performa tertanam.
- `KOMENTAR_SUBMIT_UAS.md` — sumber teks komentar 5 poin (versi web).
- `screenshots/pagespeed-mobile.png` — PageSpeed Insights mobile, 19 Des 2026 12.57.58: Performa 100, Aksesibilitas 93, Praktik Terbaik 96, SEO 100.
- `screenshots/pagespeed-desktop.png` — PageSpeed Insights desktop, laporan sama: Performa 98, Aksesibilitas 77, Praktik Terbaik 96, SEO 82.
- `screenshots/gtmetrix.png` — GTmetrix Grade A: Performance 96%, Structure 100%; LCP 1.3s, TBT 79ms, CLS 0 (Dec 18, 2026 10:57 PM -0700, Seattle).

## Ringkasan proyek

MEMORA adalah sistem otomasi perpustakaan berbasis headless WordPress + SvelteKit + Flowbite Svelte: OPAC publik berstandar RDA/DDC, sirkulasi dua POV (pemustaka & pustakawan) dengan otentikasi JWT, kelola bibliografi/artikel/kontak, profil lembaga, galeri, portofolio, dan widget statistik pengunjung. Tema gelap Obsidian Monochrome; UI bahasa Inggris; dioptimasi untuk performa (font & gambar self-host, cache headers, tanpa script pihak ketiga yang tidak perlu).

Dokumentasi proses & aset pendukung: https://github.com/muaskar029-pixel/agy (folder `uas-pengembangan-web-memora`).

Catatan: statistik session StatCounter (target 70 session) dan testimoni pengunjung menyusul seiring promosi situs berjalan.