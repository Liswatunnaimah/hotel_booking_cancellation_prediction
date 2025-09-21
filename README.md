# Hotel Booking Cancellation Prediction

## Project Overview

Pembatalan pemesanan hotel merupakan tantangan besar di industri hospitality karena dapat menyebabkan kehilangan pendapatan, kamar tidak terpakai, serta inefisiensi dalam operasional dan promosi.
Proyek ini membangun model machine learning untuk memprediksi kemungkinan pembatalan pemesanan. Dengan adanya prediksi, hotel dapat melakukan intervensi yang lebih tepat sasaran, misalnya menargetkan promosi pada pelanggan yang berisiko tinggi membatalkan, sehingga biaya promosi dapat ditekan secara signifikan.

---

## Objectives

1. Mengidentifikasi faktor utama yang berpengaruh terhadap pembatalan pemesanan.
2. Membangun model prediktif dengan fokus pada keseimbangan Recall dan F1 Score.
3. Menghasilkan insight yang dapat digunakan oleh tim manajemen hotel untuk strategi bisnis yang lebih efektif.

---

## Methodology

1. **Data Understanding dan Cleaning**

   * Dataset: Hotel Booking Demand (83.573 baris data pemesanan).
   * Distribusi target tidak seimbang: 63 persen tidak batal, 37 persen batal.
   * Menangani missing value pada fitur `country` dan melakukan outlier capping pada fitur numerik.

2. **Feature Engineering**

   * Encoding variabel kategorikal dan scaling fitur numerik.
   * Menangani imbalance dengan SMOTE.

3. **Modeling**

   * Baseline: Logistic Regression, KNN, Decision Tree.
   * Advanced: Random Forest, AdaBoost, XGBoost, LightGBM.
   * Hyperparameter tuning untuk meningkatkan performa model.

4. **Evaluation**

   * Recall diprioritaskan karena kesalahan dalam mendeteksi pembatalan (false negative) lebih merugikan bisnis.
   * F1 Score dan PR Curve digunakan sebagai metrik tambahan.

5. **Explainability**

   * Menggunakan SHAP untuk menginterpretasikan pengaruh fitur terhadap prediksi.
   * Membantu menjelaskan hasil model kepada stakeholder non-teknis.

6. **Business Simulation**

   * Membandingkan biaya promosi dengan dan tanpa bantuan model.

---

## Results

* Model terbaik: LightGBM

  * Recall (kelas Cancel) = 0,69
  * F1 Score = 0,73
* Fitur terpenting berdasarkan analisis SHAP:

  * `deposit_type` (Non Refund vs No Deposit)
  * `market_segment` (Online Travel Agent)
  * `country` (asal pelanggan, terutama Portugal)
  * `total_of_special_requests`
* Business impact:

  * Tanpa model, biaya promosi Rp 65.400.
  * Dengan model, biaya promosi Rp 13.100.
  * Penghematan Rp 52.300 atau sekitar 80 persen per batch promosi.

---

## Insights

* Pelanggan dengan deposit Non Refund memiliki kemungkinan lebih rendah untuk membatalkan. Sebaliknya, No Deposit meningkatkan risiko pembatalan. Rekomendasi: memperketat kebijakan deposit pada segmen berisiko.
* Pemesanan melalui Online Travel Agent menunjukkan risiko pembatalan yang lebih tinggi dibanding channel lain. Rekomendasi: evaluasi kerja sama dan strategi khusus untuk OTA.
* Jumlah special requests yang rendah dan riwayat pembatalan sebelumnya meningkatkan kemungkinan cancel. Rekomendasi: promosi lebih selektif berdasarkan profil pelanggan.
* Insight dapat digunakan oleh Revenue Management dan Marketing Team untuk menyesuaikan strategi promosi serta kebijakan pemesanan.

---

## Limitations and Next Steps

* Model masih berbasis data historis, belum memanfaatkan data real-time seperti perilaku login atau interaksi aplikasi.
* Belum dilakukan A/B testing untuk mengukur efektivitas model dalam situasi nyata.
* Langkah selanjutnya:

  * Mengintegrasikan data perilaku pelanggan secara real-time.
  * Melakukan A/B testing untuk menguji strategi promosi berbasis prediksi.
  * Membangun dashboard interaktif untuk penggunaan langsung oleh tim hotel.
  * Monitoring dan retraining model untuk mengatasi data drift.

---

## Author

Liswatun Naimah
LinkedIn: [linkedin.com](https://www.linkedin.com)
GitHub: [github.com/Liswatunnaimah](https://github.com/Liswatunnaimah)

---
