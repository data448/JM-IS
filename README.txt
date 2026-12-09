JM-IS v6.8.2 - JURUKUR MAHABOB INTEGRATED SYSTEM
=================================================

Isi zip:
  index.html            App penuh (logo & pembuat PDF dah dibenam di dalam)
  sw.js                 Service worker (jalan tanpa internet, auto update)
  manifest.webmanifest  Nama & ikon app
  icons/                Ikon home screen (logo JM-IS)

REPOSITORY BARU (GitHub Pages)
1. github.com > + > New repository. Nama contoh: jm-is. Public. Create.
2. "uploading an existing file" > seret SEMUA isi zip (termasuk folder icons)
   - pastikan index.html berada terus di halaman utama repo, bukan dalam folder.
3. Commit changes.
4. Settings > Pages > Deploy from a branch > main / (root) > Save.
5. Tunggu tick hijau dalam tab Actions. Link: https://NAMA-GITHUB.github.io/jm-is/

KEMAS KINI SELEPAS INI
Upload index.html dan sw.js > Commit changes.
Tukar APP_VERSION (index.html) dan VERSION (sw.js) setiap kali ada perubahan.

DATA
Data disimpan dalam phone setiap staff. Link baru = app baru = data tak ikut.
Pindah data: app lama > Laporan Harian > Backup data;
             app baru > Laporan Harian > Restore backup.
