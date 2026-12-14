# APC Cell Classification

## 1. Judul dan Ringkasan

Proyek ini mengembangkan pipeline analisis citologi serviks berbasis **YOLOv9s** dan **EfficientNet-B2** menggunakan dataset **APCData**.

- **YOLOv9s** mendeteksi lokasi sel pada gambar preparat.
- **EfficientNet-B2** mengklasifikasikan crop sel menjadi tiga kelas: `NORMAL`, `LOW-GRADE`, dan `HIGH-GRADE`.

Repository ini berisi dua notebook utama: preprocessing dataset serta training dan evaluasi model.

## 2. Data

### Sumber dataset

Dataset yang digunakan adalah **APCData: Cervical Cytology Cells**, tersedia di Mendeley Data:

- [Unduh APCData — Mendeley Data](https://data.mendeley.com/datasets/ytd568rh3p/1)
- DOI: `10.17632/ytd568rh3p.1`
- Versi: 1
- Lisensi dataset: **CC BY 4.0**

Menurut dokumentasi dataset, APCData berisi 425 gambar mikroskopis berukuran 2048 × 1532 piksel dari 73 pemeriksaan Pap smear. Dataset menyediakan anotasi enam kategori Bethesda, bounding box sel, dan titik koordinat inti sel.

### Struktur data mentah yang dibutuhkan

Notebook preprocessing membaca dua bagian dataset:

```text
APCData/
├── APCData_YOLO/
│   ├── classes.txt
│   ├── images/
│   └── labels/
│
└── APCData_points/
    └── labels/
        ├── csv/
        └── json/
```

File CSV titik inti harus memiliki kolom `bethesda_system`, `nucleus_x`, dan `nucleus_y`.

### Pengelompokan kelas penelitian

Notebook preprocessing mengubah enam label asli menjadi tiga kelas:

| Kelas hasil | Label APCData |
|---|---|
| `NORMAL` | NILM |
| `LOW-GRADE` | ASC-US dan LSIL |
| `HIGH-GRADE` | ASC-H, HSIL, dan SCC |

Pengelompokan tiga kelas tersebut merupakan pemetaan yang digunakan dalam proyek ini, bukan label asli dataset.

## 3. Instalasi

Proyek disiapkan untuk dijalankan di **Google Colab**. Gunakan runtime GPU untuk proses training.

1. Buka [Google Colab](https://colab.research.google.com/).
2. Upload atau buka kedua notebook dari repository ini.
3. Pada notebook training, jalankan perintah instalasi berikut jika library belum tersedia:

```python
!pip -q install ultralytics pyyaml scikit-learn pandas matplotlib
```

Library dasar seperti NumPy, Pillow, TensorFlow, dan PyTorch mengikuti paket yang tersedia pada runtime Google Colab. Versi Python dan paket tidak dikunci secara khusus di repository ini.

## 4. Menjalankan

Jalankan notebook sesuai urutan berikut.

### Langkah 1 — Preprocessing

Buka `01_Preprocessing_APCData.ipynb`.

1. Upload file ZIP APCData dari Mendeley Data ke Google Drive.
2. Notebook akan mencari ZIP APCData di MyDrive atau folder turunannya. Jika pencarian otomatis tidak menemukan file, isi variabel `ZIP_PATH` pada bagian konfigurasi.
3. Jalankan seluruh cell dari awal sampai akhir.
4. Hasil preprocessing tersimpan di:

```text
/content/APCData_jurnal3_jendela256/
```

5. Buat ZIP dari hasil preprocessing:

```python
!cd /content && zip -qr apc_preproses.zip APCData_jurnal3_jendela256
```

6. Simpan file `apc_preproses.zip` ke Google Drive dengan lokasi:

```text
MyDrive/ML/apc_preproses.zip
```

### Langkah 2 — Training dan Evaluasi

Buka `02_Training_Evaluation_YOLOv9s_EfficientNetB2.ipynb`.

1. Pilih runtime GPU di Google Colab.
2. Pastikan file `MyDrive/ML/apc_preproses.zip` sudah tersedia.
3. Jalankan seluruh cell secara berurutan.
4. Notebook akan memeriksa struktur dataset dan label, melatih YOLOv9s, mengevaluasi YOLOv9s pada validation set, melatih EfficientNet-B2, lalu mengevaluasi EfficientNet-B2 pada test set.
5. Di bagian akhir notebook, pengguna dapat mengunggah gambar preparat untuk menjalankan deteksi dan klasifikasi.

**Catatan:** Notebook training membaca hasil preprocessing yang sudah dibuat. Notebook ini tidak melakukan preprocessing, augmentasi, atau pembagian dataset ulang.

## 5. Hasil Utama

Setelah kedua notebook dijalankan, file keluaran utama yang dihasilkan adalah:

| Tahap | Keluaran |
|---|---|
| Preprocessing deteksi | Folder `detect/images` dan `detect/labels` untuk train dan validation |
| Preprocessing klasifikasi | Folder `classify/train`, `classify/val`, dan `classify/test` untuk tiga kelas |
| Laporan preprocessing | `manifest_klasifikasi.csv` dan `summary.txt` |
| Model deteksi | `best.pt` dan `last.pt` |
| Evaluasi YOLOv9s | Metrik validasi dan grafik evaluasi |
| Model klasifikasi | `best_EfficientNetB2_APCData_3class.keras` |
| Evaluasi EfficientNet-B2 | `classification_report_test.csv`, `confusion_matrix_test.png`, dan `test_metrics.json` |
| Ringkasan training | `training_summary.json` |
| Pengujian gambar | Visualisasi prediksi, crop setiap sel, dan file CSV hasil prediksi |

Secara default, hasil training disimpan di:

```text
MyDrive/ML/Training_Results/
```

Setiap proses training membuat folder run tersendiri.

## 6. Struktur Folder Repository

Repository dibuat sederhana agar mudah diikuti:

```text
APC-Cell-Classification/
├── README.md
├── 01_Preprocessing_APCData.ipynb
├── 02_Training_Evaluation_YOLOv9s_EfficientNetB2.ipynb
└── .gitignore
```

- `README.md`: panduan penggunaan proyek.
- `01_Preprocessing_APCData.ipynb`: menyiapkan dataset deteksi dan klasifikasi.
- `02_Training_Evaluation_YOLOv9s_EfficientNetB2.ipynb`: training, evaluasi, dan uji gambar.
- `.gitignore`: mengecualikan dataset, bobot model, dan hasil training dari Git.

Dataset dan bobot model tidak disimpan di repository. Simpan file tersebut secara terpisah di Google Drive.

## 7. Lisensi dan Sitasi

### Lisensi dataset

APCData menggunakan lisensi **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Penggunaan dan distribusi ulang dataset harus mengikuti ketentuan lisensi serta mencantumkan atribusi kepada pembuat dataset.

### Sitasi dataset

Cuña Cabrera, P., Pachiarotti, V. E., & Guerra, R. (2024). *APCData: Cervical cytology cells* (Version 1) [Data set]. Mendeley Data. https://doi.org/10.17632/ytd568rh3p.1

### Referensi metode

Cuña, P. D., Welfer, D., Santos, C., Aguiar, M., Pereira, A., Dias, M., & da Silva Guerra, R. (2026). A New Liquid-Based Cervical Cytology Dataset with a YOLO/EfficientNet-Based Detection and Classification Approach. In *Progress in Pattern Recognition, Image Analysis, Computer Vision, and Applications* (Lecture Notes in Computer Science, Vol. 16529, pp. 143–156). Springer. https://doi.org/10.1007/978-3-032-23176-5_11

**Lisensi kode repository:** repository ini belum menetapkan lisensi terpisah untuk kode notebook. Lisensi dataset APCData tidak otomatis menjadi lisensi kode proyek ini.

## 8. Peringatan

- Proyek ini merupakan prototipe penelitian dan **bukan alat diagnosis medis**.
- Hasil prediksi tidak boleh digunakan sebagai pengganti pemeriksaan atau keputusan tenaga medis.
- Bounding box YOLO menunjukkan lokasi objek sel dan bukan mask segmentasi yang mengikuti kontur sitoplasma.
- Pada preprocessing klasifikasi, crop diambil dari jendela 256 × 256 piksel yang berpusat pada titik inti, kemudian diubah ukurannya menjadi 260 × 260 piksel.
- Bagian uji gambar preparat utuh menggunakan crop konteks dari hasil deteksi YOLO. Sebelum digunakan pada website atau aplikasi lain, konsistensi prosedur crop inference dengan preprocessing training perlu diverifikasi.
- Jika file `specimen_group_verified.csv` tidak tersedia atau tidak lengkap, pembagian data dilakukan berdasarkan gambar, bukan berdasarkan identitas sediaan/pasien. Hal ini perlu diperhatikan saat menafsirkan evaluasi.
- Pastikan izin dan ketentuan penggunaan data dipatuhi ketika membagikan hasil atau membuat repository menjadi publik.
