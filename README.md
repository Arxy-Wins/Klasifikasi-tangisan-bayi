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

## Pembagian Presentasi (5 Orang)

| # | Anggota | Bagian | Section | Poin yang Dijelaskan |
|---|---|---|---|---|
| 1 | — | **Setup & Eksplorasi Data** | 1–3 (Import, Pemahaman Domain, EDA Audio) | Kenapa dataset imbalanced (hungry 382 vs burping 8 file); insight dari distribusi kelas, durasi, waveform, spectrogram, dan MFCC per kelas |
| 2 | — | **Data Cleaning, Splitting & Preprocessing** | 4–6 (termasuk 6.0 visualisasi pipeline, 6.1 augmentasi) | Kenapa file korup dibuang di awal; kenapa split dilakukan di level file (bukan segmen) untuk mencegah data leakage; cara kerja segmentasi 2 detik & zero-padding; kenapa augmentasi hanya diterapkan pada train set |
| 3 | — | **Ekstraksi Fitur** | 7 (7.1–7.4: fitur waktu/frekuensi/MFCC/pitch, feature engineering, mel-spectrogram, ringkasan total fitur) | Kenapa dua representasi fitur berbeda dipakai untuk dua jenis model berbeda (fitur statistik untuk tradisional, mel-spectrogram untuk modern); breakdown jumlah fitur (68 vs 72) |
| 4 | — | **Training Model** | 8–9 (SVM, Random Forest, CNN, CNN-LSTM) | Alasan pemilihan parameter tiap model; perbedaan arsitektur CNN vs CNN-LSTM; fungsi early stopping |
| 5 | — | **Evaluasi & Perbandingan** | 10–12 (metrik evaluasi, MFCC vs MFCC+Pitch, tradisional vs modern, sebelum vs sesudah augmentasi, kesimpulan) | Model mana yang paling unggul dan kenapa; insight dari confusion matrix; dampak augmentasi & fitur pitch terhadap performa |

> Isi kolom "Anggota" dengan nama masing-masing sebelum presentasi.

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
