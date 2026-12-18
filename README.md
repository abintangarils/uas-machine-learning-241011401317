# UAS Machine Learning

## Identitas

- **Nama:** A Bintang Aril S
- **NIM:** 241011401317
- **Kelas:** Reg B
- **Random state:** 17

## Ringkasan Hasil

### Bagian A: K-Means pada Data Pelanggan Kopi

- Nilai **K terpilih: 4**
- Nilai **silhouette terbaik: 0.632517** pada K = 4
- Inertia pada model akhir: **23.691007**
- Profil cluster:

| Cluster | Rata-rata kunjungan | Rata-rata belanja (ribu Rp) | Jumlah pelanggan |
|---|---:|---:|---:|
| 0 | 21.80 | 27.91 | 35 |
| 1 | 10.33 | 121.79 | 24 |
| 2 | 13.87 | 75.81 | 31 |
| 3 | 4.47 | 47.37 | 30 |

- Pelanggan baru paling meragukan: **P5**
- Prediksi pelanggan baru:
  - P1 -> Cluster 0
  - P2 -> Cluster 3
  - P3 -> Cluster 1
  - P4 -> Cluster 2
  - P5 -> Cluster 1

### Bagian B: PCA dan K-Means pada Data Smartphone

- Dua komponen PCA menyimpan **78.95%** informasi.
- Komponen minimum untuk menyimpan minimal **80%** informasi adalah **3 komponen**.
- PC1 menyimpan **44.5208%** dan PC2 menyimpan **34.4265%** informasi.
- Nilai **K terpilih: 4**
- Silhouette pada K = 4 adalah **0.709143**.
- Sebanyak **60 smartphone** dikelompokkan berbeda oleh model pada data 7 fitur dan model pada hasil PCA.
- Prediksi smartphone baru:
  - H1 -> Segmen 1
  - H2 -> Segmen 3
  - H3 -> Segmen 0
  - H4 -> Segmen 2

Profil segmen smartphone:

| Segmen | Harga (juta Rp) | RAM (GB) | Storage (GB) | Kamera (MP) | Baterai (mAh) | Berat (g) | Layar (inci) | Jumlah |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 7.92 | 14.13 | 384.00 | 56.53 | 6228.33 | 233.97 | 6.79 | 30 |
| 1 | 1.56 | 3.23 | 45.87 | 10.50 | 5621.67 | 199.80 | 6.69 | 30 |
| 2 | 5.27 | 8.48 | 228.85 | 84.06 | 4636.36 | 179.03 | 6.45 | 33 |
| 3 | 14.81 | 14.52 | 379.26 | 133.33 | 4542.59 | 203.15 | 6.46 | 27 |

### Bagian C: Q-Learning pada Labirin

- Ukuran labirin: **7 x 9**
- Dua jalur manual terpendek:
  - Jalur melewati lumpur: **8 langkah**, total reward **4**
  - Jalur tanpa lumpur: **10 langkah**, total reward **11**
- Rata-rata reward 50 episode pertama: **-49.76**
- Rata-rata reward 50 episode terakhir: **8.54**
- Jalur policy Q-Learning memerlukan **10 langkah** dan menghasilkan total reward **11**.
- Policy yang dipelajari **tidak melewati lumpur**.
- Titik setara jalur lewat lumpur dan jalur memutar terjadi pada reward lumpur sekitar **-3.0**.
- Pada eksperimen nilai reward lumpur:

| Reward lumpur | Langkah jalur dipelajari | Melewati lumpur | Total reward |
|---:|---:|---|---:|
| -1 | 8 | Ya | 13 |
| -2 | 8 | Ya | 12 |
| -5 | 10 | Tidak | 11 |
| -10 | 10 | Tidak | 11 |

- Eksperimen hyperparameter menunjukkan:
  - `alpha=0.01`: rata-rata reward 50 akhir -13.58, 190 episode jatuh lubang, jalur 100 langkah dengan reward -100.
  - `alpha=0.1`: rata-rata reward 50 akhir 8.54, 101 episode jatuh lubang, jalur benar 10 langkah dengan reward 11.
  - `alpha=0.5`: rata-rata reward 50 akhir 10.44, 82 episode jatuh lubang, jalur benar 10 langkah dengan reward 11.
  - `epsilon_decay=0.9`: rata-rata reward 50 akhir 9.68 dan 41 episode jatuh lubang.
  - `epsilon_decay=0.99`: rata-rata reward 50 akhir 8.54 dan 101 episode jatuh lubang.
  - `epsilon_decay=0.999`: rata-rata reward 50 akhir -23.30 dan 350 episode jatuh lubang.

## Struktur Repository

```text
uas-machine-learning-241011401317/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

## File Utama

- [Notebook UAS](tugas_UAS.ipynb)
- [Dataset pelanggan kopi](Kopi_Data.csv)
- [Dataset smartphone](Smartphone_Data.csv)
- [Peta labirin](Maze_Map.csv)
