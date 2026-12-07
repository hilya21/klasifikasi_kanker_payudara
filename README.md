# Klasifikasi Kanker Payudara

Proyek tugas mata kuliah **Machine Learning** untuk mengklasifikasikan data kanker payudara menggunakan 5 model. Proyek ini hanya untuk pembelajaran dan bukan alat diagnosis medis.

## Dataset
Dataset diberikan oleh dosen pengampu mata kuliah dan tidak disertakan di repositori ini.

## Metode
- Bahasa dan library: Python, Pandas, scikit-learn
- Model yang dibandingkan: SVM, k-NN, Random Forest, Naive Bayes, dan Decision Tree
- Evaluasi: accuracy, F1-score, dan confusion matrix pada 114 data uji

## Hasil
Dari percobaan yang membandingkan 5 model, SVM memberi hasil paling baik dengan accuracy 98,25% dan F1-Score kelas malignant 97,62%. Dari 114 data uji, SVM hanya salah menebak 2 data, yaitu 1 tumor ganas yang terbaca jinak dan 1 tumor jinak yang terbaca ganas.

k-NN dan Random Forest ada di urutan berikutnya dengan accuracy yang sama, 95,61%. Keduanya sama-sama melewatkan 3 kasus ganas. Naive Bayes dapat accuracy 92,98% dan paling banyak melewatkan kasus ganas, yaitu 4 kasus. Decision Tree paling rendah dengan accuracy 91,23%, dan paling sering salah menebak tumor jinak sebagai ganas (7 kasus).

## Cara menjalankan
Buka notebook `klasifikasi_kanker_payudara.ipynb` di Google Colab, lalu jalankan sel dari atas ke bawah. Unggah dataset sendiri dengan format yang sama saat diminta.
