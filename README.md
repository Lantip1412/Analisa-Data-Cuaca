# Analisa Data Cuaca

Repositori proyek eksplorasi dan analisis data cuaca (*Exploratory Data Analysis / EDA*) berbasis **Python** untuk mengolah, membersihkan, memvisualisasikan, dan mengekstrak pola meteorologi (seperti tren suhu, curah hujan, kelembapan, dan kecepatan angin).

> **Status Repositori:** Tahap inisialisasi & dokumentasi kerangka kerja. Skrip analisis, notebook, dan dataset sampel dapat ditambahkan mengikuti struktur yang direkomendasikan di bawah ini.

## Tujuan Proyek

- Mengumpulkan dan membersihkan dataset cuaca (penanganan nilai kosong, duplikasi, dan konversi format waktu).
- Menganalisis pola suhu harian/bulanan, curah hujan, serta korelasi antarvariabel cuaca.
- Menyajikan visualisasi informatif untuk mendukung interpretasi tren musiman dan deteksi anomali cuaca.

## Struktur Repositori

```text
.
├── README.md                          # Ringkasan proyek & panduan memulai
├── .gitignore                         # Pengecualian cache Python, virtual env, & checkpoint Jupyter
└── docs/
    └── PANDUAN_ANALISA_CUACA.md       # Panduan struktur folder, alur EDA, & rekomendasi pustaka
```

### Struktur Pengembangan yang Disarankan

```text
.
├── data/
│   ├── raw/                           # Dataset mentah (tidak dimodifikasi)
│   └── processed/                     # Dataset bersih siap analisis
├── notebooks/                         # Jupyter Notebook untuk eksplorasi & visualisasi
├── src/                               # Modul skrip Python untuk pemrosesan & pemodelan
└── outputs/                           # Grafik & ringkasan hasil analisis
```

## Prasyarat & Persiapan Lingkungan

```bash
git clone https://github.com/Lantip1412/Analisa-Data-Cuaca.git
cd Analisa-Data-Cuaca
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Contoh pustaka umum analisis data:
pip install pandas numpy matplotlib seaborn jupyter
```

## Dokumentasi Lengkap

Panduan lengkap metodologi analisis, contoh variabel cuaca, serta praktik kebersihan repositori data tersedia di [`docs/PANDUAN_ANALISA_CUACA.md`](docs/PANDUAN_ANALISA_CUACA.md).
