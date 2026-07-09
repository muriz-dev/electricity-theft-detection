# Deteksi Pencurian Listrik (Electricity Theft Detection) - UAS Machine Learning

Proyek ini adalah implementasi dan analisis performa model *Machine Learning* untuk mendeteksi pencurian listrik (Electricity Theft Detection) menggunakan algoritma **XGBoost**.

Fokus utama dari studi ini adalah mengevaluasi berbagai metode penanganan ketidakseimbangan kelas (*class imbalance handling methods*) karena kasus pencurian listrik umumnya jauh lebih sedikit dibandingkan penggunaan listrik normal.

## Metode yang Dievaluasi
Studi ini membandingkan empat pendekatan:
1. **Baseline XGBoost**: Model dasar tanpa penanganan ketidakseimbangan kelas. (Menghasilkan *Precision* tertinggi tetapi *Recall* sangat rendah).
2. **SMOTE**: Oversampling sintetis. (Meningkatkan deteksi kelas minoritas secara umum).
3. **SMOTE-ENN**: Kombinasi oversampling sintetis dan pembersihan data. (Menghasilkan *Recall* tertinggi, namun dengan banyak *False Positives* yang menurunkan *Precision*).
4. **Cost-Sensitive Learning**: Memasukkan bobot kelas langsung ke dalam proses pembelajaran XGBoost. 

## Kesimpulan Utama
Berdasarkan metrik utama *F1-Score* dan *PR-AUC*, **Cost-Sensitive Learning** memberikan performa keseluruhan terbaik dibandingkan metode lainnya pada dataset ini. Metode ini mampu mendeteksi kasus pencurian dengan lebih baik tanpa menghasilkan *false positives* berlebih seperti pada SMOTE-ENN. Pemilihan metode terbaik tetap bergantung pada kebutuhan spesifik (misalnya, jika mengutamakan *Recall* maka SMOTE-ENN lebih baik, namun jika mempertimbangkan keseimbangan *Precision* dan *Recall* maka Cost-Sensitive Learning lebih unggul).

---

## Dataset

Dataset yang digunakan dalam proyek ini diabaikan dari repositori Git (tidak di-upload) karena ukurannya yang terlalu besar. 

Anda dapat mengunduh dataset tersebut melalui tautan berikut:
**[Theft Detection Scheme in Smart Grids - Kaggle](https://www.kaggle.com/datasets/ahmedrady66/theft-detection-scheme-in-smart-grids)**

### Cara Penggunaan
1. Unduh dataset dari tautan Kaggle di atas.
2. Buat folder bernama `dataset/` di direktori utama proyek ini (sejajar dengan file `.ipynb`).
3. Ekstrak atau letakkan file dataset ke dalam folder `dataset/` tersebut.
4. Buka dan jalankan file `UAS_Kelompok_Machine_Learning.ipynb`.
