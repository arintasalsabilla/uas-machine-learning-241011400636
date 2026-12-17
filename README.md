# UAS Machine Learning — `uas-machine-learning-241011400636`

Repositori ini berisi kode sumber, eksperimen, dan dataset untuk tugas **Ujian Akhir Semester (UAS) Machine Learning**.

## Informasi Mahasiswa
- **Nama:** Arinta Salsabilla
- **NIM:** 241011400636
- **Kelas:** 05 TPLM 004
- **Mata Kuliah:** Machine Learning
- **random_state:** `36`

## Isi Repositori
- `tugas_UAS.ipynb` : *Notebook* jawaban (sudah dijalankan, lengkap dengan *output*)
- `Kopi_Data.csv`, `Maze_Map.csv`, `Smartphone_Data.csv` : *Dataset* (masing-masing 120 baris untuk kopi & smartphone, serta peta grid `7x9` untuk maze)

## Ringkasan Hasil

### Bagian A: K-Means (`Kopi_Data.csv`)
- **K terpilih:** `4` (terbaik pada *silhouette score* `0.6325` untuk $K=2..8$ dan titik siku *inertia* turun dari `240.0` ($K=1$) ke `23.6910` ($K=4$))
- **Evaluasi (Inertia / Silhouette):** Inertia = `23.6910` | Silhouette Score = `0.6325` (hasil *best* dari `n_init=10` mulai `random_state=36`; pada 10 *run* individual `rs=36..45`, 9 *run* mencapai `23.6910` dan 1 *run* di `45.7779`)
- **Karakteristik Cluster:**
  - **Cluster 0 (30 data):** rata-rata `Kunjungan = 4.47`, `Belanja = 47.37` (kunjungan rendah, belanja menengah-rendah)
  - **Cluster 1 (24 data):** rata-rata `Kunjungan = 10.33`, `Belanja = 121.79` (kunjungan menengah, belanja tertinggi)
  - **Cluster 2 (31 data):** rata-rata `Kunjungan = 13.87`, `Belanja = 75.81` (kunjungan dan belanja menengah)
  - **Cluster 3 (35 data):** rata-rata `Kunjungan = 21.80`, `Belanja = 27.91` (kunjungan tertinggi, belanja terendah)
  - **Prediksi titik baru (A5):** `P1 -> Cluster 3` (jarak `0.4614`, gap `1.5966`), `P2 -> Cluster 0` (jarak `0.2227`, gap `1.4968`), `P3 -> Cluster 1` (jarak `0.1321`, gap `1.3283`), `P4 -> Cluster 2` (jarak `0.1945`, gap `1.3732`), `P5 -> Cluster 1` (jarak `0.833`, gap `0.1689`)

### Bagian B: PCA (`Smartphone_Data.csv`)
- **Jumlah komponen terpilih / Variance explained:** `2` komponen utama (`PC1` dan `PC2`) dengan *explained variance ratio* `PC1 = 44.52%` (`0.4452`) dan `PC2 = 34.43%` (`0.3443`), sehingga kumulatifnya mencapai `78.95%` (`0.7895`) dari total varians 7 fitur
- **Temuan utama:**
  - **Loadings:** `PC1` didominasi oleh `Harga` (`0.5018`), `RAM` (`0.4941`), `Storage` (`0.4566`), dan `Kamera` (`0.4428`); sedangkan `PC2` didominasi oleh `Berat` (`0.5895`), `Baterai` (`0.5321`), dan `Layar` (`0.4763`)
  - **Clustering (K=3):** *Inertia* pada ruang 2D PCA untuk $K=3$ adalah `160.9882` (*silhouette* `0.6183`, sedangkan $K=4$ `0.7091`). Pemetaan `PCA_KMeans` ($K=3$) identik 100% (`120/120` data, selisih `0`) dengan `Scaled7D_KMeans`: Cluster 0 (`59` data, rata-rata `RAM=11.12`, `Storage=292.88`, `Kamera=104.64`, `Baterai=4591.53`), Cluster 1 (`31` data, rata-rata `RAM=14.19`, `Storage=388.13`, `Baterai=6180.65`, `Berat=233.45`, `Layar=6.79`), dan Cluster 2 (`30` data, rata-rata `RAM=3.23`, `Storage=45.87`, `Kamera=10.50`, `Baterai=5621.67`)
  - **Prediksi titik baru (B5):** `H1 -> Cluster 2` (`[-2.399, -0.222]`), `H2 -> Cluster 0` (`[2.758, -0.559]`), `H3 -> Cluster 1` (`[0.191, 2.699]`), `H4 -> Cluster 0` (`[0.138, -1.629]`)

### Bagian C: Q-Learning (`Maze_Map.csv`)
- **Parameter utama:** Grid `7x9` (`S=(0,0)`, `G=(6,0)`, `mud_reward = -10.0`), `alpha = 0.1`, `gamma = 0.9`, `epsilon = 1.0` (`epsilon_decay = 0.99`, `epsilon_min = 0.05`), `n_episodes = 500`, `max_steps = 100`, `random_state = 36`
- **Hasil pelatihan:**
  - **Random agent (1.000 episode):** `goal = 52` (rata-rata `41.25` langkah, reward `-34.79`), `hole = 915` (rata-rata `28.77` langkah, reward `-53.74`), `time out = 33` (rata-rata `100.00` langkah, reward `-123.45`)
  - **Q-Learning training:** Rata-rata reward 50 episode pertama `-40.26` meningkat menjadi `9.88` pada 50 episode terakhir
  - **Hasil `play()` & metrik lanjutan:** `[lengkapi dari sisa output C3/C4 yang terpotong]`

## Cara Menjalankan
1. *Clone* repositori ini ke komputer lokal:
   ```bash
   git clone [https://github.com/arintasalsabilla/uas-machine-learning-241011400636.git](https://github.com/arintasalsabilla/uas-machine-learning-241011400636.git)
   cd uas-machine-learning-241011400636
