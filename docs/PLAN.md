# Rencana Pengembangan

1. **Siapkan data.** Tetapkan skema OHLCV, kalender bursa, dan aturan aksi korporasi. Buat fixture sintetis dengan hasil yang bisa dihitung manual.
2. **Bangun mesin.** Implementasikan jam simulasi, siklus order, biaya, dan ledger. Uji determinisme, konservasi kas dan posisi sesuai biaya, serta larangan akses data masa depan (KA-1, KA-2).
3. **Bangun API dan UI.** Tambahkan alur membuat eksperimen, melihat status, membandingkan strategi, dan mengekspor hasil. Cocokkan metrik dengan fixture manual (KA-3).
4. **Evaluasi.** Gunakan pembagian waktu walk-forward dengan periode uji yang lebih akhir dari periode kalibrasi. Publikasikan periode, parameter, dan jumlah konfigurasi yang diuji. Laporkan sensitivitas terhadap biaya dan slippage, serta estimasi ketidakpastian dengan bootstrap blok jika data memadai.
