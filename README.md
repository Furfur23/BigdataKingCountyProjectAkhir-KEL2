# Prediksi Harga Rumah King County Menggunakan Apache Spark

Repositori ini merupakan salinan (*fork*) proyek akhir mata kuliah Big Data (**Kelompok 2**) dari repositori utama tim (`Catastrophera/BigdataKingCountyProjectAkhir-KEL2`) untuk keperluan dokumentasi dan portofolio pribadi. Proyek ini merupakan implementasi pengolahan dan analisis data berskala besar untuk memprediksi harga rumah di King County, Amerika Serikat. Pemrosesan data dilakukan menggunakan **Hadoop HDFS** sebagai penyimpanan terdistribusi dan **Apache Spark** untuk pembersihan data, analisis SQL, pemodelan regresi, eksperimen skalabilitas, serta evaluasi rentang prediksi.

## Tujuan

1. Menyiapkan penyimpanan dataset menggunakan Hadoop Distributed File System (HDFS).
2. Membersihkan dan menyiapkan data rumah untuk analisis.
3. Melakukan eksplorasi data menggunakan Spark SQL.
4. Membangun dan membandingkan model Linear Regression dan Polynomial Regression derajat 3.
5. Mengukur waktu pemrosesan ketika ukuran data diperbesar.
6. Menghasilkan rentang prediksi dengan target cakupan sekitar 80% dan mengevaluasi akurasi prediksi pada beberapa toleransi.

## Dataset

Dataset yang digunakan adalah **House Sales in King County, USA** dari Kaggle.

- Sumber: https://www.kaggle.com/datasets/harlfoxem/housesalesprediction
- File: `data/kc_house_data.csv`
- Isi: data transaksi penjualan rumah di King County, Washington, Amerika Serikat.
- Jumlah data pada dataset asli: 21.613 baris dengan 21 kolom, termasuk kolom target `price`.

Dataset mencakup informasi seperti jumlah kamar tidur dan kamar mandi, luas bangunan dan tanah, jumlah lantai, kondisi dan grade bangunan, tahun pembangunan, lokasi geografis, serta harga jual rumah.

## Teknologi

- **Docker Compose** untuk menjalankan layanan dalam container.
- **Apache Hadoop 3.4.1** untuk HDFS (NameNode dan DataNode).
- **Apache Spark 3.5.4** untuk pemrosesan data terdistribusi.
- **PySpark / Spark SQL / Spark MLlib** untuk ETL, analisis, dan machine learning.
- **Python, NumPy, dan Matplotlib** untuk kebutuhan pemodelan dan visualisasi.

## Struktur Direktori

```text
BigdataKingCountyProjectAkhir-KEL2/
├── data/
│   └── kc_house_data.csv          # Dataset mentah
├── scripts/
│   ├── 02_cleaning.py             # Pembersihan dan transformasi data
│   ├── 03_eda_sql.py              # Eksplorasi data menggunakan Spark SQL
│   ├── 04_modeling_eval.py        # Pelatihan dan evaluasi model regresi
│   ├── 05_scale_experiment.py     # Eksperimen skalabilitas data
│   ├── 06_prediction_range.py     # Pembentukan rentang prediksi 80%
│   ├── 07_grafik.py               # Pembuatan visualisasi
│   └── 08_akurasi_rentang.py      # Evaluasi akurasi berdasarkan toleransi
├── output/
│   ├── *.txt                      # Ringkasan keluaran setiap skrip
│   ├── *.log                      # Log proses Spark
│   └── grafik/                    # Hasil visualisasi
├── spark/
│   └── Dockerfile                 # Image Spark dengan dependensi Python
├── 01_hdfs_setup.sh               # Menyalakan cluster dan mengunggah dataset ke HDFS
├── docker-compose.yml             # Konfigurasi layanan Hadoop dan Spark
├── run.sh                         # Menjalankan skrip PySpark
└── README.md

```

## Persyaratan

Pastikan perangkat telah memiliki:

* Docker dan Docker Compose.
* Git Bash, WSL, atau terminal Linux/macOS untuk menjalankan berkas `.sh`.
* RAM yang cukup untuk menjalankan beberapa container Hadoop dan Spark. Konfigurasi worker pada proyek ini menggunakan 2 core dan memori 2 GB.

## Cara Menjalankan

Jalankan perintah dari direktori utama proyek.

### 1. Siapkan dan jalankan cluster HDFS serta Spark

```bash
bash 01_hdfs_setup.sh

```

Perintah tersebut akan membangun dan menjalankan container, menunggu HDFS siap, membuat direktori `/raw` dan `/clean`, lalu mengunggah `data/kc_house_data.csv` ke `/raw/` di HDFS.

### 2. Jalankan proses analisis secara berurutan

```bash
bash run.sh 02_cleaning.py
bash run.sh 03_eda_sql.py
bash run.sh 04_modeling_eval.py
bash run.sh 05_scale_experiment.py
bash run.sh 06_prediction_range.py
bash run.sh 07_grafik.py
bash run.sh 08_akurasi_rentang.py

```

Urutan tersebut penting karena skrip analisis membaca hasil pembersihan yang disimpan dalam format Parquet di HDFS pada lokasi `/clean/kc_house`.

### 3. Melihat hasil

* Ringkasan keluaran setiap skrip tersimpan di `output/` dalam format `.txt`.
* Log proses Spark tersimpan di `output/` dalam format `.log`.
* Grafik tersimpan di `output/grafik/`.
* Hadoop NameNode UI: http://localhost:9870
* Spark Master UI: http://localhost:8080

### 4. Menghentikan cluster

```bash
docker compose down

```

Perintah di atas menghentikan container. Volume Docker yang menyimpan data HDFS tidak dihapus. Untuk menghapus container sekaligus volume HDFS dan memulai penyimpanan dari kondisi kosong, gunakan perintah berikut dengan hati-hati:

```bash
docker compose down -v

```

## Alur Pemrosesan

1. **Penyimpanan data:** dataset CSV ditempatkan pada HDFS di direktori `/raw/`.
2. **Pembersihan (`02_cleaning.py`):** memeriksa nilai kosong dan anomali, menghapus baris yang memiliki nilai kosong atau duplikat, menyaring nilai tidak valid pada beberapa kolom utama, lalu membentuk fitur `sale_year`, `house_age`, dan `is_renovated`. Hasil disimpan sebagai Parquet di `/clean/kc_house`.
3. **Eksplorasi (`03_eda_sql.py`):** menganalisis harga berdasarkan grade bangunan, status waterfront, dan dekade pembangunan menggunakan Spark SQL.
4. **Pemodelan (`04_modeling_eval.py`):** membandingkan Linear Regression dan Polynomial Regression derajat 3 pada target `price` maupun `log_price` (dengan evaluasi akhir pada skala harga asli USD). Model menggunakan 16 fitur, standardisasi fitur, *clipping* persentil pada data latih, pembagian data latih-uji 80:20, serta cross-validation 3-fold untuk pemilihan `regParam`.
5. **Eksperimen skalabilitas (`05_scale_experiment.py`):** menggandakan baris data latih hingga faktor 50 untuk mengamati perubahan waktu agregasi dan pelatihan model. Duplikasi ini digunakan untuk pengukuran waktu, bukan untuk menambah informasi atau mengukur akurasi.
6. **Rentang prediksi (`06_prediction_range.py`):** membentuk rentang prediksi dengan pendekatan kalibrasi residual pada skala log, menggunakan kuantil 10% dan 90% untuk target cakupan 80%.
7. **Visualisasi (`07_grafik.py`):** menghasilkan grafik eksplorasi, perbandingan prediksi dengan nilai aktual, dan waktu pemrosesan terhadap ukuran data.
8. **Evaluasi toleransi (`08_akurasi_rentang.py`):** menghitung proporsi prediksi yang memiliki selisih maksimal ±10%, ±20%, dan ±30% dari harga aktual, serta merinci hasil berdasarkan karakteristik rumah.

## Ringkasan Hasil Eksperimen

Hasil berikut diambil dari berkas keluaran yang tersedia pada direktori `output/`.

### Perbandingan model

| Model | Target | `regParam` | RMSE (USD) | MAE (USD) | R² data uji | R² data latih |
| --- | --- | --- | --- | --- | --- | --- |
| Linear Regression | `price` | 1 | 196.220 | 124.842 | 0,6742 | 0,6791 |
| Polynomial Regression derajat 3 | `price` | 0 | 221.178 | 94.527 | 0,5861 | 0,8799 |
| Linear Regression | `log_price` | 0 | 182.340 | 109.682 | 0,7187 | 0,7448 |
| Polynomial Regression derajat 3 | `log_price` | 0,01 | 186.603 | 83.180 | 0,7054 | 0,8788 |

Pada skala `log_price`, Linear Regression menghasilkan RMSE dan R² uji yang lebih baik pada eksperimen ini, sedangkan Polynomial Regression derajat 3 menghasilkan MAE yang lebih rendah meskipun menunjukkan indikasi *overfitting* antara R² latih dan R² uji.

### Akurasi berdasarkan toleransi

| Model | ±10% | ±20% | ±30% |
| --- | --- | --- | --- |
| Linear Regression (`log_price`) | 33,5% | 60,2% | 79,5% |
| Polynomial Regression derajat 3 (`log_price`) | 46,3% | 75,2% | 88,4% |

### Rentang prediksi

| Model | Cakupan pada data uji | Lebar rentang rata-rata |
| --- | --- | --- |
| Linear Regression (`log_price`) | 80,0% | USD 326.780 |
| Polynomial Regression derajat 3 (`log_price`) | 79,8% | USD 247.400 |

Cakupan aktual kedua model mendekati target 80% pada data uji.

### Eksperimen skalabilitas

Eksperimen menggandakan data latih dari 17.335 baris hingga 866.750 baris (faktor 50). Model Polynomial Regression derajat 3 diuji sampai faktor 10, sedangkan Linear Regression diuji sampai faktor 50. Rincian waktu dapat dilihat pada `output/05_scale_experiment.txt`.

> Catatan: waktu pemrosesan dapat berbeda bergantung pada spesifikasi perangkat, alokasi sumber daya Docker, dan kondisi lingkungan saat eksperimen dijalankan.

## Kontribusi Anggota Kelompok

Proyek akhir Big Data ini dikerjakan secara kolaboratif oleh **Kelompok 2** dengan pembagian tanggung jawab sebagai berikut:

| Nama dan NIM | Kontribusi dan tanggung jawab |
| --- | --- |
| **Hafidz Ilham Al Pasluky Suryanto** (`24051204105`) | Melakukan eksplorasi data (EDA) dan analisis menggunakan Spark SQL; menyusun ringkasan karakteristik serta pola pada dataset; dan menyiapkan visualisasi pendukung untuk menyajikan hasil eksplorasi data. |
| **Ali Syava Ramadhan** (`24051204121`) | Mengimplementasikan pemodelan prediksi menggunakan Linear Regression dan Polynomial Regression; melakukan evaluasi serta perbandingan performa model berdasarkan metrik yang digunakan; dan mengolah hasil evaluasi akurasi rentang prediksi. |
| **Muhammad Adrian Vibrianto** (`24051204124`) | Mengidentifikasi dan menyiapkan dataset yang digunakan dalam proyek; menangani tahap awal persiapan lingkungan pengolahan data; membantu konfigurasi HDFS dan lingkungan Spark melalui berkas konfigurasi proyek; serta mengimplementasikan dan memeriksa proses pembersihan data. |
| **Akhmad Furqon Al Farid** (`24051204134`) | Mengimplementasikan eksperimen skalabilitas dengan peningkatan ukuran dataset; mengerjakan analisis rentang prediksi; serta menyusun draf artikel proyek yang merangkum latar belakang, metode, hasil, pembahasan, dan kesimpulan penelitian. |

**Kontribusi bersama:** Seluruh anggota berkontribusi dalam koordinasi, diskusi hasil, pemeriksaan keluaran proyek, penyempurnaan pekerjaan kelompok, dan penyampaian hasil saat presentasi; kegiatan presentasi tidak dirinci sebagai kontribusi individu dalam tabel pembagian tugas.

## Catatan

* Repositori ini merupakan *fork* dari `Catastrophera/BigdataKingCountyProjectAkhir-KEL2` dan dapat disinkronkan dengan repositori utama melalui fitur *Sync fork*.
* Skrip dijalankan melalui `spark-submit` pada layanan `spark-master` dengan master `spark://spark-master:7077`.
* Dataset mentah dibaca dari HDFS, bukan langsung dari folder lokal oleh skrip pemodelan.
* Jika ingin menjalankan ulang dari awal, periksa terlebih dahulu isi HDFS dan volume Docker. Penghapusan volume dengan `docker compose down -v` akan menghapus data HDFS yang tersimpan.
* Dokumen artikel dan materi presentasi merupakan berkas terpisah dari direktori kode proyek ini.

```

```
