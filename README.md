# Infant Cry Classification — README

Notebook klasifikasi jenis tangisan bayi menggunakan dataset **Donate-a-Cry Corpus** (`infant-cry-audio-corpus`), 5 kelas: `belly_pain`, `burping`, `discomfort`, `hungry`, `tired`.

## Cara Menjalankan

1. Upload folder dataset ke Google Drive dengan struktur:
   ```
   /content/drive/MyDrive/infant-cry-audio-corpus/
       belly_pain/*.wav
       burping/*.wav
       discomfort/*.wav
       hungry/*.wav
       tired/*.wav
   ```
2. Buka `infant_cry_classification.ipynb` di Google Colab.
3. Jalankan cell dari atas ke bawah (Runtime → Run all), mount Drive saat diminta.

## Alur Pipeline

```
Import → Data Cleaning → Data Splitting → Preprocessing → Ekstraksi Fitur
   → Training Model → Evaluasi Model → Perbandingan
```

## Catatan Teknis Penting

- **Data leakage dicegah**: split train/val/test dilakukan pada level file audio asli, sebelum segmentasi — bukan pada level segmen.
- **Augmentasi hanya di train set**: validation dan test set selalu berisi data asli (tidak diaugmentasi), agar metrik evaluasi mencerminkan performa dunia nyata.
- **Segmentasi 2 detik**: audio >2 detik dipecah jadi beberapa segmen non-overlap; audio <2 detik di-zero-pad hingga genap 2 detik.
- **Metrik evaluasi** memakai macro-average (precision, recall, F1) karena dataset sangat imbalanced — mencegah performa kelas mayoritas (`hungry`) menutupi kegagalan pada kelas minoritas (`burping`).

## Struktur File

```
infant_cry_classification.ipynb   # Notebook utama (seluruh pipeline)
README.md                          # File ini
```
