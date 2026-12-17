# UAS Machine Learning — K-Means, PCA, & Q-Learning

- **Nama:** Fauzan Aristi R
- **NIM:** 241011403335
- **Kelas:** Reg B
- **random_state:** 35

## Ringkasan Hasil
| Soal | Hasil |
|---|---|
| K-Means (Kopi) | K terpilih = **4**, silhouette = **0.6325**, inertia = 23.69, ukuran klaster = [24, 30, 35, 31] |
| PCA (Smartphone) | PC1 = 44.5%, PC2 = 34.4%, 2 PC = 79.0%; **4 PC** untuk >= 90% varians |
| K-Means asli vs PCA | asli: K=6, silhouette 0.5588 · PCA: K=6, silhouette 0.6532 |
| Q-Learning | goal tercapai: **True**, **10 langkah**, total reward **91** |

Jalur Q-Learning (baris, kolom): `[(0, 0), (1, 0), (2, 0), (2, 1), (2, 2), (3, 2), (4, 2), (4, 1), (4, 0), (5, 0), (6, 0)]`

Detail, grafik, dan analisis ada di `tugas_UAS.ipynb` (sudah di-Run All). Hanya memakai numpy, pandas, matplotlib.
