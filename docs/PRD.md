# PRD Trading Simulator

- **Tujuan.** Membantu mahasiswa dan peneliti membandingkan strategi sederhana dengan eksperimen perdagangan historis yang dapat direplikasi.
- **Alur utama.** Pilih data historis, modal virtual, periode, aturan strategi, biaya transaksi, dan slippage. Jalankan simulasi lalu tinjau kurva ekuitas, transaksi, dan metrik.
- **Cakupan awal.** Satu instrumen likuid, data OHLCV harian, posisi long, market order, dan pembanding buy-and-hold dengan periode, modal, serta biaya yang sama.
- **Batasan.** Perdagangan dengan uang riil, leverage, data real-time, dan simulasi antrean order book berada di luar cakupan awal.

## Kriteria penerimaan

- **KA-1.** Dataset dan konfigurasi yang sama, termasuk versi mesin serta seed jika ada komponen acak, menghasilkan ledger dan metrik yang sama.
- **KA-2.** Sinyal dari penutupan satu bar hanya bisa dieksekusi mulai pembukaan bar berikutnya. Data di luar waktu keputusan tidak tersedia bagi strategi.
- **KA-3.** Laporan menampilkan return bersih, drawdown maksimum, dan hasil pembanding. Ekspor memuat transaksi, konfigurasi, versi mesin, dan identitas dataset.
