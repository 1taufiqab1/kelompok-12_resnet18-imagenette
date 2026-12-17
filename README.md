# Kelompok 12 ResNet18 Imagenette
- Dhana Prasetya (23051204152)
- Mohammad Mujib Nur Rohman (23051204157)
- Taufiq Abdullah (23051204175)
- Muhammad Faizun Karim (23051204178)

## Overview

Repo ini berisi implementasi eksperimen klasifikasi gambar menggunakan **ResNet18** dengan framework **PyTorch** pada dataset **Imagenette**. Eksperimen dijalankan menggunakan Kaggle Notebook.

Penelitian ini bertujuan untuk mengevaluasi performa model ResNet18 dalam mengklasifikasikan 10 kelas gambar pada dataset Imagenette, membandingkan beberapa kandidat learning rate, serta menganalisis pengaruh perubahan konfigurasi terhadap performa dan kebutuhan komputasi model.

## Dataset

Dataset yang digunakan adalah **Imagenette v2-160**, yang terdiri dari 10 kelas:

1. Tench
2. English Springer
3. Cassette Player
4. Chain Saw
5. Church
6. French Horn
7. Garbage Truck
8. Gas Pump
9. Golf Ball
10. Parachute

Dataset yang digunakan berjumlah **13.394 gambar** dengan ukuran gambar 160 × 160 piksel.

Pembagian dataset dilakukan dengan ketentuan:
- Folder `train` dari Imagenette dibagi menjadi training set dan validation set dengan rasio 90:10.
- Folder `val` asli dari Imagenette digunakan sebagai test set untuk evaluasi akhir.
- Pembagian training dan validation dilakukan secara terpisah untuk setiap kelas.
- Digunakan tiga seed, yaitu 0, 1, dan 2, untuk menghasilkan variasi pembagian data.

## Technologies

- **Programming Language:** Python
- **Deep Learning Framework:** PyTorch
- **Model Architecture:** ResNet18
- **Execution Environment:** Kaggle Notebook
- **Hardware:** NVIDIA Tesla T4 GPU

## Experimental Configuration

Konfigurasi utama yang digunakan dalam eksperimen:

| Parameter | Configuration |
|---|---|
| Model | ResNet18 |
| Pretrained Weights | None |
| Dataset | Imagenette v2-160 |
| Image Size | 160 × 160 pixels |
| Random Seed | 0, 1, 2 |
| Candidate Learning Rate | 0.01, 0.05, 0.1 |
| Maximum Epochs | 30 |
| Early Stopping Patience | 10 |
| Batch Size | 64 |
| Optimizer | SGD |
| Momentum | 0.9 |
| Weight Decay | 0.0005 |
| Loss Function | CrossEntropyLoss |
| Learning Rate Scheduler | CosineAnnealingLR |

### Data Augmentation

Transformasi gambar dibedakan berdasarkan jenis dataset:

**Training Set**
- RandomResizedCrop dengan ukuran 160 × 160 piksel.
- RandomHorizontalFlip.

**Validation Set dan Test Set**
- CenterCrop dengan ukuran 160 × 160 piksel.

Transformasi tersebut digunakan sesuai rancangan eksperimen.

## Experimental Results

### Learning Rate Comparison

Rata-rata validation accuracy dari tiga seed untuk setiap kandidat learning rate:

| Learning Rate | Average Validation Accuracy |
|---|---:|
| 0.01 | 84.36% |
| 0.05 | 84.60% |
| 0.1 | **84.95%** |

Berdasarkan hasil tersebut, learning rate **0.1** memperoleh rata-rata validation accuracy tertinggi sehingga dipilih untuk evaluasi akhir.

### Final Test Results

Evaluasi akhir dilakukan terhadap tiga model terbaik dari masing-masing seed menggunakan learning rate 0.1.

| Evaluation Metric | Mean | Standard Deviation |
|---|---:|---:|
| Test Accuracy | 83.98% | 0.89 |
| Test Precision | 84.23% | 0.87 |
| Test Recall | 84.01% | 0.91 |
| Test F1-Score | 84.06% | 0.88 |

Hasil evaluasi menunjukkan bahwa model ResNet18 memperoleh test accuracy sebesar **83.98%**. Standar deviasi dihitung dari hasil tiga eksperimen dengan seed yang berbeda.

### Computational Complexity

Hasil pengukuran kompleksitas model dan waktu komputasi:

| Parameter | Result |
|---|---:|
| Total Parameters | 11,181,642 |
| MACs | 0.93 GMACs |
| Peak GPU Memory (Batch Size 64) | 0.8657 GB |
| Average Training Time per Epoch | 0.26 minutes |
| Average Inference Time per Image | 0.450 ms |
| Inference Throughput | 2,224.46 images/second |

## Ablation Study

Ablation study dilakukan untuk menganalisis pengaruh perubahan tiga konfigurasi terhadap hasil eksperimen.

Tiga kondisi yang diuji adalah:

1. **Learning Rate = 0**  
   Learning rate diubah menjadi nol untuk mengamati pengaruhnya terhadap pembaruan bobot model.

2. **Batch Size = 8**  
   Batch size diubah dari 64 menjadi 8 untuk mengamati perubahan penggunaan memori GPU dan variasi training loss antar-batch.

3. **Epoch = 0**  
   Jumlah epoch diubah menjadi nol untuk mengevaluasi performa model tanpa menjalankan proses training.

### Ablation Results

| Experiment | Results |
|---|---|
| Learning Rate = 0 | Training loss sekitar 2.42 dan validation accuracy 12.05% |
| Batch Size = 8 | Peak GPU memory 0.2687 GB dan standar deviasi loss per-batch 0.4031 |
| Batch Size = 64 (Baseline) | Peak GPU memory 0.8657 GB dan standar deviasi loss per-batch 0.1842 |
| Epoch = 0 | Validation accuracy 10.04% |

Hasil ablation study menunjukkan bahwa:

- Learning rate nol menyebabkan bobot model tidak diperbarui oleh optimizer sehingga model tidak dapat belajar secara efektif.
- Batch size yang lebih kecil mengurangi penggunaan memori GPU, tetapi meningkatkan variasi loss antar-batch.
- Tanpa proses training, model memperoleh validation accuracy sebesar 10.04%.
