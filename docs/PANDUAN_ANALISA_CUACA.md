# Panduan Metodologi & Struktur — Analisa Data Cuaca

Dokumen ini menjadi acuan tahapan analisis data cuaca yang terstruktur dan dapat direproduksi (*reproducible*).

## 1. Tahapan Alur Analisis Data

1. **Pengumpulan Data (*Data Ingestion*):**
   - Simpan dataset mentah (misalnya `.csv` atau `.json` dari sumber terbuka seperti BMKG/Open-Meteo/Kaggle) di `data/raw/`.
   - Catat sumber data, lisensi, dan rentang waktu observasi.
2. **Pembersihan Data (*Data Cleaning*):**
   - Standarisasi kolom tanggal/waktu (`datetime`).
   - Tangani nilai hilang (*missing values*) dan deteksi nilai ekstrem (*outlier*) yang tidak masuk akal secara fisik.
3. **Analisis Eksploratif (*EDA*):**
   - Statistik deskriptif: rata-rata, median, minimum, maksimum, dan standar deviasi suhu, kelembapan, tekanan udara, serta curah hujan.
   - Analisis deret waktu (*time-series*): pola harian, mingguan, dan musiman.
   - Matriks korelasi antarvariabel meteorologi.
4. **Visualisasi & Pelaporan:**
   - Grafik garis tren suhu dan curah hujan.
   - *Heatmap* korelasi dan *boxplot* distribusi bulanan.
   - Simpan grafik akhir ke direktori `outputs/`.

## 2. Kebersihan Repositori & Keamanan

- Jangan menyimpan file dataset berukuran sangat besar (>50 MB) langsung ke Git; gunakan tautan sumber data atau skrip pengunduh.
- Apabila menggunakan API cuaca (seperti OpenWeatherMap), simpan API key hanya di file `.env` lokal (yang sudah dikecualikan oleh `.gitignore`) dan sediakan `.env.example` tanpa nilai kunci asli.
