# Simulasi Rute & Efisiensi Biaya Distribusi — BULOG

Alat simulasi WebGIS berbasis peta OpenStreetMap untuk membantu perencanaan distribusi
bantuan pangan (beras & minyak goreng) dari Gudang BULOG ke titik-titik desa/kelurahan.

## Fitur

1. **Peta interaktif (Leaflet + OpenStreetMap)** — set lokasi Gudang BULOG, tambah titik
   distribusi dengan klik di peta atau input manual koordinat.
2. **Perhitungan rute jalan** via layanan routing OSRM (dengan fallback estimasi jarak
   garis lurus × faktor kelokan jalan bila layanan routing tidak terjangkau).
3. **Analisis biaya per rute** — tarif Rp/km + biaya tetap per pengiriman, dibandingkan
   dengan seluruh alternatif rute yang tersedia, lengkap dengan rincian biaya per opsi.
4. **Rekomendasi analisis** — daftar rute yang berpotensi diganti untuk menghemat biaya,
   diurutkan dari potensi hemat terbesar.
5. **Analisis risiko kerusakan muatan** (beras & minyak goreng) berdasarkan jarak,
   kecepatan rata-rata rute (proksi kualitas jalan), durasi tempuh, dan musim pengiriman.
6. **Perhitungan premi asuransi kargo** yang disarankan untuk dianggarkan/diklaim BULOG,
   disesuaikan dengan tingkat risiko tiap rute.
7. **Optimasi urutan kunjungan multi-titik** (algoritma trip/TSP) untuk skenario satu
   armada mengunjungi banyak titik sekaligus.

## Cara pakai

Buka `simulasi-rute-distribusi-bulog.html` langsung di browser — tidak perlu instalasi,
build step, atau server backend. Semua perhitungan berjalan di sisi klien (JavaScript),
dan layanan routing OSRM diakses langsung dari browser pengguna.

## Deploy ke GitHub Pages (opsional)

```bash
git init
git add simulasi-rute-distribusi-bulog.html README.md
git commit -m "Simulasi rute distribusi BULOG"
git branch -M main
git remote add origin <URL_REPO_ANDA>
git push -u origin main
```

Lalu aktifkan **GitHub Pages** di Settings → Pages → pilih branch `main`, folder `/root`.
File akan dapat diakses di `https://<username>.github.io/<nama-repo>/simulasi-rute-distribusi-bulog.html`.

## Catatan teknis

- Model risiko kerusakan muatan bersifat **estimasi indikatif** berbasis proksi data rute
  (jarak, kecepatan rata-rata, durasi, musim), karena data kondisi jalan riil tidak
  tersedia dari API rute publik gratis. Cocok untuk penyaringan keputusan awal, bukan
  pengganti survei lapangan atau data historis klaim asuransi.
- Jika layanan OSRM publik (`router.project-osrm.org`) tidak terjangkau dari jaringan
  Anda, alat otomatis beralih ke mode estimasi jarak garis lurus × faktor kelokan jalan
  (dapat diubah di sidebar), dan seluruh angka ditandai `(estimasi)`.
- Untuk penggunaan produksi berskala besar, disarankan meng-host instance OSRM sendiri
  agar tidak terkena rate limit server demo publik.
