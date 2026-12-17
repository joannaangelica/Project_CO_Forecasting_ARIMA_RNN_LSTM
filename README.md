# Prediksi Kadar Karbon Monoksida (CO) pada Data Sensor Kualitas Udara: ARIMA vs RNN vs LSTM

Proyek UAS Capstone mata kuliah **AID01 – Sequential Data Analytics and Modeling** (Universitas Bunda Mulia, Semester Ganjil 2026/2027).
Proyek ini mengerjakan siklus pemodelan data sekuensial secara menyeluruh pada dataset UCI Air Quality: preprocessing, model statistik klasik (ARIMA), model Deep Learning (RNN dan LSTM), evaluasi komparatif, dan kesiapan produksi.

## Ringkasan

- **Tujuan:** memprediksi rata-rata harian kadar CO dan membandingkan model klasik dengan Deep Learning dari sisi akurasi dan waktu komputasi.
- **Data:** 9.357 pengukuran per jam (10 Maret 2004 sampai 4 April 2005) yang diubah menjadi 391 data harian.
- **Model:** ARIMA(2,1,1), RNN biasa (SimpleRNN), dan LSTM dengan tuning jumlah layer, hidden units, dropout, dan learning rate.
- **Pengujian:** prediksi 59 hari terakhir sekaligus (multi-step).

## Dataset

[UCI Air Quality](https://archive.ics.uci.edu/dataset/360/air+quality): hasil pengukuran per jam dari perangkat multisensor kimia di area jalan raya di sebuah kota di Italia. Variabel target adalah `CO(GT)` (konsentrasi karbon monoksida, mg/m³).

> Nilai **-200** pada dataset ini adalah penanda data hilang, bukan hasil pengukuran. Pada kolom target terdapat 1.683 jam (18,0%) bernilai -200, dan nilai tersebut diubah menjadi data hilang sebelum analisis.

## Alur Pengerjaan

1. **Pembersihan data:** nilai -200 menjadi data hilang, agregasi rata-rata harian, imputasi dengan interpolasi linear berbasis waktu (dipilih lewat uji imputasi), dan penanganan outlier dengan IQR.
2. **Analisis karakteristik:** uji stasioneritas (ADF dan KPSS), tren, musiman, serta ACF/PACF.
3. **Feature engineering:** exponential smoothing, lag features, normalisasi Min-Max (hanya dari data training), dan sliding window 12 hari.
4. **Pemodelan:** ARIMA, RNN, dan LSTM dengan pembagian data kronologis 70/15/15.
5. **Evaluasi:** MAE, RMSE, MAPE, serta waktu training, tuning, dan inferensi.
6. **Critical thinking:** penanganan data sensor, kompleksitas model, dan rencana monitoring concept drift (PSI dan alarm error bergulir).

## Hasil

Evaluasi pada 59 hari terakhir (5 Februari – 4 April 2005):

| Model | MAE | RMSE | MAPE | Training (detik) | Tuning (detik) | Inferensi (ms/data) |
|---|---|---|---|---|---|---|
| ARIMA(2,1,1) | 0,3624 | 0,4670 | 19,43% | 1,08 | 1,08 | 0,21 |
| RNN (2 layer, 32 unit, dropout 0,3, lr 0,001) | 0,4497 | 0,5701 | 26,56% | 11,24 | 212,57 | 74,17 |
| LSTM (2 layer, 64 unit, dropout 0,1, lr 0,001) | 0,4469 | 0,5550 | 26,80% | 19,57 | 340,33 | 103,46 |

**Kesimpulan singkat:** pada skema pengujian ini, ARIMA paling akurat sekaligus paling cepat. Kenaikan beban komputasi pada RNN/LSTM tidak sebanding dengan hasilnya.

## Catatan dan Keterbatasan

- Prediksi 59 hari dilakukan sekaligus (rekursif), sehingga prediksi semua model cenderung mendatar. Kesimpulan "ARIMA terbaik" hanya berlaku untuk skema ini dan belum tentu berlaku untuk prediksi satu hari ke depan.
- Metrik dihitung terhadap data uji hasil smoothing, bukan data harian bersih.
- Data hanya 391 hari dan pemodelan bersifat univariat.
- Waktu komputasi bergantung pada perangkat (diukur pada CPU Google Colab) dan berubah setiap kali dijalankan. Cara pengukuran inferensi ARIMA dan Deep Learning berbeda.
- Hasil RNN/LSTM dapat sedikit berbeda antar proses pelatihan meski random seed sudah ditetapkan (42).

## Struktur Repositori

```
.
├── Sequential_UAS_AirQuality.ipynb   # kode program utama
├── AirQualityUCI.xlsx                # Dataset
└── README.md
```

## Cara Menjalankan

1. Unduh `AirQualityUCI.xlsx` dari repositori atau dari [halaman dataset UCI](https://archive.ics.uci.edu/dataset/360/air+quality).
2. Buka notebook di Google Colab (tombol **Open In Colab** di atas).
3. Unggah `AirQualityUCI.xlsx` ke folder `/content` pada Colab.
4. Jalankan seluruh sel secara berurutan (`Runtime` lalu `Run all`). Proses tuning memerlukan sekitar 10 menit pada CPU Colab.

## Teknologi

Versi yang dipakai pada percobaan: NumPy 2.4.6, Pandas 2.2.3, TensorFlow 2.21.0, Statsmodels 0.15.0, Scikit-learn 1.6.1.

## Sumber Data

Vito, S. (2008). *Air Quality* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C59K5F

De Vito, S., Massera, E., Piga, M., Martinotto, L., & Francia, G. (2008). On field calibration of an electronic nose for benzene estimation in an urban pollution monitoring scenario. *Sensors and Actuators B: Chemical*.

## Anggota Kelompok

- Joanna Angelica Widjaja
- Alra Nava Ratna Mandala
