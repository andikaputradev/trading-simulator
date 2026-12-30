# Trading Simulator

Proyek ini merancang simulator perdagangan historis untuk pembelajaran dan eksperimen yang dapat direplikasi. Tahap saat ini mencakup dokumentasi awal.

## Dokumen utama

- [PRD](docs/PRD.md) menjelaskan tujuan, ruang lingkup, dan kriteria penerimaan.
- [Arsitektur](docs/ARCHITECTURE.md) menjelaskan teknologi, alur data, dan aturan simulasi.
- [Rencana](docs/PLAN.md) menetapkan urutan implementasi dan validasi.
- [Progres](docs/PROGRESS.md) mencatat hasil yang sudah tersedia dan pekerjaan berikutnya.

## Panduan kerja

- Gunakan checkout yang ada. Setiap tugas cloud sudah memiliki lingkungan terisolasi. Buat worktree hanya jika diminta.
- Pelihara keterlacakan antara kriteria penerimaan, keputusan desain, dan rencana pengujian.
- Dalam implementasi mendatang, pisahkan mesin simulasi dari antarmuka, API, dan penyimpanan. Kendalikan waktu lewat jam simulasi.
- Gunakan data sintetis atau data historis berlisensi. Simpan asal, versi, zona waktu, dan cakupan data.
- Catat asumsi eksekusi, biaya, slippage, dan metode evaluasi bersama hasil.
- Saat mengubah dokumen, periksa tautan relatif, konsistensi istilah, dan jalankan `git diff --check`.
