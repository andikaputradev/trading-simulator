# Arsitektur Trading Simulator

## Teknologi yang direncanakan

- **Antarmuka.** Next.js dan TypeScript dengan mode strict untuk konfigurasi eksperimen dan tampilan hasil.
- **API dan mesin.** Python, FastAPI, dan Pydantic untuk kontrak API. Mesin simulasi berbasis peristiwa dapat dijalankan langsung untuk pengujian.
- **Data.** Polars membaca dataset Parquet yang diberi versi. PostgreSQL menyimpan konfigurasi, status eksperimen, dan ledger transaksi.
- **Pengembangan.** uv dan pnpm dengan lockfile, pytest dan Hypothesis untuk pengujian mesin, serta GitHub Actions untuk integrasi berkelanjutan. Tetapkan versi stabil yang kompatibel saat implementasi dimulai.

## Aturan simulasi

- Validasi lisensi, skema, urutan waktu, dan bar yang hilang saat impor. Rekam checksum dataset, kalender bursa, serta kebijakan aksi korporasi.
- Mesin mengurutkan peristiwa dengan waktu dan nomor urut yang stabil. Sinyal dihitung dari data yang tersedia saat itu. Order terisi pada pembukaan bar berikutnya dengan biaya dan slippage yang dikonfigurasi. Tolak order bila kas atau posisi tidak mencukupi.
- Gunakan aritmetika desimal dengan aturan pembulatan eksplisit untuk kas dan harga. Hitung ekuitas dari kas dan posisi yang dinilai pada harga penutupan.
- Simpan input eksperimen, versi mesin, seed jika digunakan, dan ledger agar setiap metrik dapat ditelusuri ke transaksi sumber.
