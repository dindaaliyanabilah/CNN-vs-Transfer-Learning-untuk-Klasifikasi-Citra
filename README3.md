# Tugas Machine Learning
## Perbandingan CNN From Scratch dan Transfer Learning Menggunakan MobileNetV2 pada Dataset Dogs vs Cats

**Nama:** Dinda Aliya Nabilah
**NIM:** 452024618082
**Kelas:** TI 5 C1
**Mata Kuliah:** Pembelajaran Mesin 2

## Deskripsi Proyek

Project ini dibuat untuk memenuhi tugas individu mata kuliah Machine Learning mengenai perbandingan performa **CNN From Scratch** dan **Transfer Learning** pada klasifikasi citra.

Tujuan utama proyek ini adalah membandingkan kedua pendekatan berdasarkan performa model, risiko overfitting, waktu pelatihan, kemudahan implementasi, serta kesesuaiannya terhadap dataset yang digunakan.

---

## Dataset

Dataset yang digunakan adalah **Dogs vs Cats Classification** yang berisi citra kucing dan anjing untuk tugas klasifikasi biner.

Link Dataset:

https://www.kaggle.com/datasets/blourdhuraju/dogs-vs-cats-classification

Struktur dataset:

```text
train/
├── cats/
└── dogs/

validation/
├── cats/
└── dogs/

test/
├── cats/
└── dogs/
```

Dataset telah menyediakan pembagian data training, validation, dan testing sehingga tidak diperlukan proses splitting tambahan.

---

## Preprocessing Data

Tahapan preprocessing yang dilakukan:

1. Memuat dataset menggunakan TensorFlow Dataset API.
2. Mengubah ukuran citra menjadi 224 × 224 piksel.
3. Normalisasi nilai piksel agar proses pelatihan lebih stabil.
4. Membentuk dataset training, validation, dan testing menggunakan batching.

---

# Eksperimen 1: CNN From Scratch

Pada eksperimen pertama, model CNN dibangun dari awal tanpa menggunakan pretrained model.

### Arsitektur CNN

* Conv2D (32 filter, 3×3)
* MaxPooling2D
* Conv2D (64 filter, 3×3)
* MaxPooling2D
* Flatten
* Dense (128 neuron)
* Dropout (0.5)
* Dense Output (Sigmoid)

### Konfigurasi Training

* Optimizer : Adam
* Loss Function : Binary Crossentropy
* Batch Size : 32
* Epoch : 5

### Alasan Pemilihan Arsitektur

Arsitektur CNN dirancang sederhana agar mudah diimplementasikan namun tetap mampu mengekstraksi fitur penting dari citra kucing dan anjing. Penggunaan dua convolution layer memungkinkan model mempelajari fitur tingkat rendah hingga menengah, sedangkan dropout digunakan untuk mengurangi risiko overfitting.

---

# Eksperimen 2: Transfer Learning

Pada eksperimen kedua digunakan pendekatan Transfer Learning dengan model pretrained **MobileNetV2**.

### Model yang Digunakan

* MobileNetV2
* GlobalAveragePooling2D
* Dense Layer
* Output Layer (Sigmoid)

### Strategi Transfer Learning

Strategi yang digunakan adalah **Feature Extraction**, yaitu menggunakan MobileNetV2 sebagai feature extractor dan menambahkan classifier baru pada bagian akhir model.

### Alasan Memilih MobileNetV2

* Memiliki ukuran model yang relatif ringan.
* Efisien untuk klasifikasi citra.
* Sudah dilatih pada dataset ImageNet.
* Membutuhkan waktu pelatihan yang lebih singkat dibanding melatih model dari awal.

---

# Hasil Eksperimen

## Perbandingan CNN From Scratch dan Transfer Learning

| Aspek                     | CNN From Scratch                                  | Transfer Learning (MobileNetV2)                          |
| ------------------------- | ------------------------------------------------- | -------------------------------------------------------- |
| Akurasi Training          | 82,69%                                            | 79,20%                                                   |
| Akurasi Validation        | 73,13%                                            | 65,00%                                                   |
| Akurasi Testing           | 75,40%                                            | -                                                        |
| Loss Training             | 0,3824                                            | 0,4606                                                   |
| Loss Validation           | 0,5712                                            | 0,6319                                                   |
| Waktu Training            | Relatif lebih lama karena model dilatih dari awal | Relatif lebih cepat karena memanfaatkan model pretrained |
| Jumlah Parameter          | Lebih sedikit                                     | Lebih banyak karena menggunakan MobileNetV2              |
| Risiko Overfitting        | Sedang                                            | Rendah hingga sedang                                     |
| Kemudahan Implementasi    | Memerlukan perancangan arsitektur dari awal       | Lebih mudah karena menggunakan model pretrained          |
| Kesesuaian dengan Dataset | Baik                                              | Baik                                                     |

---

# Analisis Perbandingan Model

Berdasarkan hasil eksperimen, CNN From Scratch menghasilkan performa yang lebih baik dibandingkan Transfer Learning MobileNetV2 pada dataset yang digunakan. CNN memperoleh akurasi training sebesar 82,69%, akurasi validation sebesar 73,13%, dan akurasi testing sebesar 75,40%.

Transfer Learning menggunakan MobileNetV2 memperoleh akurasi training sebesar 79,20% dan akurasi validation sebesar 65,00%. Meskipun proses pelatihan lebih cepat dan implementasinya lebih mudah, performa model masih berada di bawah CNN From Scratch pada eksperimen ini.

Hasil ini menunjukkan bahwa penggunaan pretrained model tidak selalu menghasilkan performa terbaik. Kesesuaian dataset, strategi pelatihan, dan karakteristik data tetap menjadi faktor penting dalam menentukan keberhasilan model.

---

# Struktur Repository

```text
project-cnn-vs-transfer-learning/
├── dataset/
│   └── link_dataset.txt
├── notebook/
│   └── cnn_vs_transfer_learning.ipynb
├── report/
│   └── laporan.pdf
├── README.md
└── requirements.txt
```

---

# Cara Menjalankan Project

1. Clone repository ini.

```bash
git clone <repository-url>
```

2. Install seluruh dependency.

```bash
pip install -r requirements.txt
```

3. Download dataset dari Kaggle.

4. Sesuaikan path dataset pada notebook.

5. Jalankan seluruh cell secara berurutan.

6. Lakukan training dan evaluasi model.

---

# Kesimpulan

Pada eksperimen ini, CNN From Scratch memberikan hasil yang lebih baik dibandingkan Transfer Learning MobileNetV2. CNN menghasilkan akurasi validation dan testing yang lebih tinggi, meskipun membutuhkan waktu pelatihan yang lebih lama.

Transfer Learning tetap menjadi pilihan yang baik ketika waktu pelatihan terbatas atau sumber daya komputasi tidak memadai. Namun, pada dataset Dogs vs Cats yang digunakan dalam proyek ini, CNN From Scratch mampu memberikan performa yang lebih optimal.

Melalui tugas ini dapat dipahami bahwa pemilihan antara CNN From Scratch dan Transfer Learning harus mempertimbangkan ukuran dataset, kebutuhan akurasi, ketersediaan komputasi, serta karakteristik permasalahan yang ingin diselesaikan.
