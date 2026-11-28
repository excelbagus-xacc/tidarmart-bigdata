# TidarMart Data Platform

**Praktikum Big Data - Final Project (VARIAN 0: Pembatalan & Logistik)**

- Nama: Excel Bagus Herlambang
- NPM: 2505060056
- Universitas Tidar

## Deskripsi

TidarMart adalah platform e-commerce fiktif yang datanya dipakai di project ini. Masalah bisnis yang diangkat (VARIAN 0) adalah pembatalan pesanan dan logistik: pesanan yang dibatalkan bikin pendapatan hilang dan operasional pengiriman jadi tidak efisien. Project ini menganalisis data transaksi TidarMart untuk mencari pola pembatalan - metode pembayaran apa yang paling sering dibatalkan, pengaruh jarak pengiriman, dan kota mana yang paling besar kehilangan pendapatan karena pembatalan.

## Tahapan Pipeline

1. **Ingest ke HDFS** - data mentah (transaksi, produk, dll) dimuat dari lokal ke HDFS.
2. **Data profiling** - cek struktur, tipe data, missing value, dan statistik dasar tiap tabel sebelum dibersihkan.
3. **ETL ke Parquet** - data dibersihkan lalu disimpan dalam format Parquet (columnar) di HDFS supaya analitik berat lebih cepat.
4. **Batch analytics** - analisis agregasi dengan Spark SQL dan DataFrame API (dua-duanya, hasilnya dibandingkan), termasuk join tabel transaksi dengan tabel produk.
5. **MongoDB** - katalog produk yang atributnya beda-beda tiap kategori disimpan di MongoDB karena skemanya fleksibel.
6. **Structured streaming** - simulasi data transaksi yang masuk terus-menerus dan diproses secara streaming.
7. **MLlib** - model machine learning untuk prediksi terkait pembatalan pesanan.
8. **Integrasi & optimasi** - menggabungkan seluruh pipeline dan mengoptimasi konfigurasi Spark di VM yang memorinya terbatas.

## Tech Stack

- Apache Spark (PySpark): Spark SQL, DataFrame API, Structured Streaming, MLlib
- HDFS (Hadoop) + format Parquet
- MongoDB
- Jupyter Notebook

## Temuan Utama

- Tingkat pembatalan (cancel rate) metode pembayaran **COD 27,33%**, sekitar **2x lipat** metode pembayaran lain.
- Tingkat pembatalan **naik dari 16% ke 24%** seiring bertambahnya jarak pengiriman.
- **Kebumen, Yogyakarta, dan Solo** paling terdampak, dengan total pendapatan hilang akibat pembatalan sekitar **Rp196,3 miliar** (gabungan).

## Versi

Repo ini menyimpan riwayat versi project:

- **v1** - checkpoint tahap 1-4 (ingest sampai batch analytics).
- **final** - seluruh 8 tahap selesai.

File dataset (`data_proyek/`) tidak disertakan di repo ini sesuai ketentuan brief.
