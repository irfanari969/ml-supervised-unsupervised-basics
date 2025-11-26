# 📚 Proyek Machine Learning Dasar: Supervised & Unsupervised Learning 📊

* **Nama Proyek:** Project Camp 02: Machine Learning Dasar: Supervised & Unsupervised Learning
* **Tanggal:** 21/09/2025

**ml-supervised-unsupervised-basics**

Repositori ini menyajikan implementasi dua paradigma pembelajaran mesin fundamental menggunakan Python dan pustaka Scikit-learn:
1.  **Supervised Learning** (Regresi Linear untuk prediksi harga rumah).
2.  **Unsupervised Learning** (K-Means Clustering untuk segmentasi pelanggan).

---

## 🛠️ Teknologi yang Digunakan

| Kategori | Pustaka/Teknologi | Fungsi Utama |
| :--- | :--- | :--- |
| **Utama ML** | **Scikit-learn** | Implementasi model Regresi Linear dan K-Means. |
| **Data Ops** | **Pandas** & **NumPy** | Manipulasi, strukturisasi, dan komputasi numerik data. |
| **Visualisasi** | **Matplotlib** & **Seaborn** | Pembuatan grafik sebar, garis regresi, dan visualisasi cluster. |

---

## 1. 🏠 Proyek Supervised Learning: Regresi Linear

### 📝 Deskripsi Proyek
Model ini bertujuan untuk memprediksi **Harga Rumah** berdasarkan **Luas Rumah**. Ini adalah contoh kasus **Regresi Linear Sederhana** yang menunjukkan bagaimana model belajar korelasi antara satu fitur input dan output kontinu.

### 🎯 Hasil & Metrik
Model dilatih menggunakan `LinearRegression` dari Scikit-learn pada data simulasi.

* **Metrik Evaluasi:** Mean Squared Error (MSE) dan R-squared ($R^2$) Score. Semakin dekat nilai $R^2$ ke 1, semakin baik modelnya.

### 🖼️ Visualisasi Garis Regresi
Plot yang menunjukkan data harga rumah aktual (titik) dan garis prediksi terbaik (garis lurus) yang ditemukan oleh model.


[Image of Simple Linear Regression Plot]


---

## 2. 👥 Proyek Unsupervised Learning: K-Means Clustering

### 📝 Deskripsi Proyek
Model ini menggunakan algoritma **K-Means Clustering** untuk mengelompokkan pelanggan ke dalam segmen (cluster) berdasarkan **Pendapatan Tahunan** dan **Skor Pengeluaran** mereka, tanpa memerlukan label data awal.

### 🧠 Metodologi
1.  **Menentukan K Optimal:** Menggunakan **Metode Elbow** untuk memilih jumlah cluster ($K$) yang paling efisien, yang dalam kasus ini adalah $K=3$.
2.  **Model:** Model `KMeans` dilatih dengan $n\_clusters=3$ untuk mengidentifikasi segmen pelanggan.

### 🎨 Visualisasi Cluster
Visualisasi hasil clustering yang memisahkan pelanggan ke dalam tiga kelompok berbeda (misalnya: Target Iklan, Standar, Hemat), ditunjukkan dengan warna yang berbeda.



---

## 🚀 Instalasi dan Menjalankan Proyek

### Prasyarat
Pastikan Anda memiliki **Python** (disarankan 3.8+) terinstal.

### Langkah-Langkah

1.  **Clone Repositori:**
    ```bash
    git clone [https://github.com/IrfanArianto/ml-supervised-unsupervised-basics.git](https://github.com/IrfanArianto/ml-supervised-unsupervised-basics.git)
    cd ml-supervised-unsupervised-basics
    ```

2.  **Instal Dependensi:**
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn
    ```

3.  **Jalankan Proyek:**
    * Untuk Regresi Linear: `python nama_file_regresi.py`
    * Untuk K-Means Clustering: `python nama_file_clustering.py`

---
