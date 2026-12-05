# Pengaruh Urutan dan Parameter LoG dan Morphological Filtering terhadap Kualitas Citra dan Segmentasi Lesi CT Scan Paru-Paru

Proyek mata kuliah Pengolahan Citra Digital (PCD).

## Anggota Kelompok
| Nama | Bagian |
|---|---|
| Agischa | Tahap 1–5: pemeriksaan dataset, preprocessing, LoG, Morphological Filtering, dua urutan kombinasi |
| Marleyn | Tahap 6–9: pengujian CLAHE, evaluasi kuantitatif, visualisasi, kesimpulan awal |
| Nasywa | Tahap 10–13: tuning parameter, segmentasi lesi, uji dataset kedua, kesimpulan akhir |

## Deskripsi
Penelitian ini membandingkan dua urutan penerapan **Laplacian of Gaussian (LoG)** dan **Morphological Closing** pada citra CT scan paru-paru. Ada 5 skenario: Original, LoG Only, Morph Only, LoG→Morph, dan Morph→LoG.
Evaluasinya memakai **Entropy**, **Variance of Laplacian**, **SSIM**, serta **Dice/IoU** untuk segmentasi nodul.

## Dataset
1. 10 citra CT paru dari Radiopaedia (dataset paper acuan).
2. LIDC-IDRI (The Cancer Imaging Archive): 64 nodul dari pasien 0001–0030.

## Struktur Repository
```
notebooks/   13 notebook Google Colab (tahap01 – tahap13)
gambar/      ringkasan_akhir.png
```

## Cara Menjalankan
1. Buka notebook di Google Colab (File → Upload notebook, atau buka dari GitHub).
2. Jalankan notebook secara berurutan dari `tahap01` sampai `tahap13`, karena setiap tahap memakai hasil tahap sebelumnya yang disimpan di Google Drive (`MyDrive/PCD_LoG_Morph`).
3. Pustaka utama: OpenCV, scikit-image, NumPy, pandas, matplotlib, SciPy.

## Hasil Utama
- Urutan berpengaruh: **LoG→Morph** lebih tajam dan memiliki SSIM lebih tinggi daripada Morph→LoG (10/10 citra Radiopaedia, 64/64 irisan LIDC).
- Dengan parameter paper acuan, ketajaman citra Radiopaedia justru turun, sedangkan pada LIDC naik. Parameter perlu disesuaikan dengan resolusi citra.
- Peningkatan ketajaman hampir tidak berhubungan dengan peningkatan akurasi segmentasi (Dice).

![Ringkasan hasil](gambar/ringkasan_akhir.png)
