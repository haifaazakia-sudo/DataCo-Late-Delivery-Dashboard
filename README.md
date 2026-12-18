# DataCo — Dashboard Risiko Keterlambatan Pengiriman

Proyek Analitika Data untuk menganalisis keterlambatan pengiriman pesanan dan membangun model prediksi risiko keterlambatan menggunakan informasi yang tersedia saat pesanan dikonfirmasi.

## Fitur dashboard
- Ringkasan jumlah pesanan, jumlah pesanan terlambat, dan tingkat keterlambatan.
- Filter berdasarkan mode pengiriman, market, dan segmen pelanggan.
- Visualisasi pola keterlambatan berdasarkan mode pengiriman dan jam pemesanan.
- Daftar pesanan uji historis yang diurutkan berdasarkan skor risiko.
- Simulasi prediksi risiko untuk pesanan baru.

## Struktur repository

```text
DataCo-Late-Delivery-Dashboard/
├── app.py
├── config.json
├── requirements.txt
├── PETUNJUK.md
├── contoh_input.csv
├── contoh_input_tidak_sah.csv
├── contoh_output.csv
├── data_clean/
│   ├── README.md
│   └── dataco_orders_clean.csv
├── analysis/
│   └── holdout_prediction_priority.csv
└── app/
    ├── dataco_late_model.joblib
    ├── model_metadata.json
    └── model_metrics.json
```

## Cara menjalankan

```bash
pip install -r requirements.txt
streamlit run app.py
```

Lihat [PETUNJUK.md](PETUNJUK.md) untuk langkah lengkap.

## Catatan metodologi dan batasan
Model yang digunakan adalah Random Forest dengan pemisahan data kronologis 80% data latih dan 20% data uji. Fitur prediksi dibatasi pada informasi yang diasumsikan tersedia saat pesanan dikonfirmasi. Kolom yang mengandung informasi setelah pengiriman, seperti durasi aktual dan status pengiriman, dikecualikan dari fitur model.

Skor risiko merupakan estimasi probabilitas dari model, bukan kepastian keterlambatan. Ambang kategori risiko pada dashboard merupakan batas demonstrasi dan belum dikalibrasi untuk penerapan operasional. Data historis berakhir pada 31 Januari 2018 sehingga validasi pada data terbaru tetap diperlukan.

## Teknologi
Python, Pandas, Scikit-learn, Joblib, dan Streamlit.
