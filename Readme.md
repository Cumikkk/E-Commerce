# Analisis Dataset: Indonesia E-Commerce Sales & Shipping 2023–2025

---

## 1. Informasi Umum Dataset
* **Nama Dataset:** Indonesia E-Commerce Sales & Shipping 2023–2025
* **Penyedia/Author:** BakiTacos
* **Sumber/URL:** [Kaggle Dataset](https://www.kaggle.com/datasets/bakitacos/indonesia-e-commerce-sales-and-shipping-20232025/data)
* **Format File:** CSV (`all_months_clean.csv` dan `RAW_PUBLIC` versions)
* **Rentang Waktu:** 24 Bulan (Desember 2023 – November 2025)

---

## 2. Penjelasan Singkat dan Kegunaan Dataset

### Penjelasan Singkat tentang Dataset
Dataset ini merupakan kumpulan data transaksi e-commerce di Indonesia yang mencakup periode 24 bulan (Desember 2023 hingga November 2025) dengan skala menengah hingga besar. Data ini diformat pada tingkat pesanan (*order-level*), yang berarti setiap baris merepresentasikan ringkasan satu transaksi belanja utuh (bukan per item produk). 

Untuk menjaga privasi, data ini telah disamarkan (*anonymized*) sehingga tidak mengandung data pribadi konsumen (seperti nama atau nomor telepon). Dataset ini disajikan dalam dua versi: versi **CLEAN** (yang sudah dinormalisasi dan siap digunakan untuk pemodelan) serta versi **RAW_PUBLIC** (yang mendekati struktur asli database).

### Kegunaan Dataset (Untuk Apa?)
Dataset ini sangat berguna untuk berbagai analisis data dan pemodelan prediktif, di antaranya:
1. **Prediksi Pembatalan Pesanan (Order Cancellation Prediction):**
   Membangun model klasifikasi (seperti *Random Forest* atau *XGBoost*) untuk memprediksi probabilitas pesanan dibatalkan berdasarkan metode pembayaran, besaran diskon, atau tujuan kirim.
2. **Optimasi Ongkos Kirim dan Logistik:**
   Menganalisis perbandingan antara berat barang, kurir yang digunakan, wilayah tujuan, dan selisih subsidi biaya kirim yang ditanggung platform.
3. **Analisis Perilaku Konsumen (Exploratory Data Analysis - EDA):**
   Memahami preferensi metode pembayaran (COD vs non-COD) di berbagai daerah, tren transaksi musiman, serta pola pembelian barang berdasarkan kategori produk.

---

## 3. Label/Kolom Dataset
Versi bersih (`all_months_clean.csv`) memiliki **19 kolom** utama. Berikut adalah rincian kolom beserta fungsinya:

| Nama Kolom/Atribut | Deskripsi | Tipe Data |
| :--- | :--- | :--- |
| **`order_id`** | ID unik transaksi yang telah disamarkan (anonymized) (contoh: `ORD_0000001`) | Kategori (String) |
| **`order_time`** | Tanggal dan waktu pesanan dibuat | Tanggal/Waktu |
| **`total_qty`** | Total kuantitas barang dalam satu pesanan | Numerik (Integer) |
| **`total_weight_gr`** | Berat total barang dalam gram | Numerik (Integer) |
| **`total_returned_qty`** | Jumlah item yang dikembalikan oleh pembeli | Numerik (Integer) |
| **`total_discount`** | Jumlah potongan harga dari diskon toko atau subsidi platform | Numerik (Decimal) |
| **`product_categories`** | Kategori produk yang dibeli | Kategori (String/List) |
| **`num_product_categories`**| Jumlah kategori produk yang unik dalam pesanan tersebut | Numerik (Integer) |
| **`status_pesanan`*** | Status akhir transaksi (seperti *Completed*, *Cancelled*, atau *Returned*) | Kategori (String) |
| **`alasan_pembatalan`** | Alasan pembatalan pesanan (jika berstatus *Cancelled*) | Kategori (String) |
| **`opsi_pengiriman`** | Metode/kurir pengiriman yang dipilih | Kategori (String) |
| **`shipping_fees`** (Paid/Estimated/Subsidized) | Rincian biaya kirim yang dibayarkan pembeli, estimasi biaya, dan subsidi platform | Numerik (Decimal) |
| **`payment_method`** | Metode pembayaran yang dipilih (COD, E-Wallet, Bank Transfer, dll) | Kategori (String) |
| **`provinsi`** / **`kota`** | Wilayah administratif tujuan pengiriman | Kategori (String) |

> [!NOTE]
> Kolom **`status_pesanan`** adalah target label utama yang sering digunakan untuk pemodelan klasifikasi prediktif.

---

## 4. Mengapa Memilih Dataset Ini?

Beberapa alasan utama pemilihan dataset ini adalah:
1. **Relevansi Konteks Pasar Indonesia:** Menyediakan perspektif riil perilaku belanja masyarakat Indonesia (seperti pola pembayaran COD dan ketergantungan pada diskon/subsidi ongkir).
2. **Kualitas Data Siap Pakai:** File `all_months_clean.csv` sudah dibersihkan dari *missing values* ekstrem, sehingga hemat waktu dalam tahap pra-pemrosesan data (*data preprocessing*).
3. **Kombinasi Fitur yang Kaya:** Menggabungkan data spasial (provinsi/kota), finansial (harga, diskon, ongkir), dan temporal (waktu pesanan) dalam satu tabel.
