# Petunjuk menjalankan dashboard DataCo

## 1. Persiapan
- Pastikan Python 3.10 atau lebih baru sudah terpasang.
- Unduh atau clone seluruh repository, jangan hanya mengunduh `app.py`.
- Buka terminal pada folder utama repository.

## 2. Instalasi

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## 3. Jalankan

```bash
streamlit run app.py
```

Dashboard akan terbuka pada browser lokal. Pastikan struktur folder `data_clean`, `analysis`, dan `app` tidak diubah karena aplikasi membaca file dari lokasi tersebut.

## 4. Isi repository
- `app.py`: aplikasi dashboard Streamlit.
- `data_clean/`: data pesanan yang telah dibersihkan.
- `analysis/`: hasil prediksi pada data uji historis.
- `app/`: model terlatih dan metadata model.
- `contoh_input.csv`: contoh variabel yang tersedia saat pesanan dikonfirmasi.
- `contoh_input_tidak_sah.csv`: contoh input kategori market yang tidak valid.
- `contoh_output.csv`: contoh hasil prediksi historis.

## Catatan interpretasi
Model menggunakan fitur yang tersedia pada saat pesanan dikonfirmasi. Kolom aktual seperti `days_real` dan `delivery_status` tidak digunakan sebagai fitur prediksi. Skor risiko bukan kepastian keterlambatan. Data historis berakhir pada 31 Januari 2018; performa pada periode lain perlu divalidasi kembali.
