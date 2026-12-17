# UAS Machine Learning — `uas-machine-learning-241011400636`

Repositori ini berisi kode sumber, eksperimen, dan dataset untuk tugas **Ujian Akhir Semester (UAS) Machine Learning**.

## Informasi Mahasiswa
- **Nama:** Arinta Salsabilla
- **NIM:** 241011400636
- **Kelas:** 05 TPLM 004
- **Mata Kuliah:** Machine Learning
- **random_state:** `36`

## Struktur Repositori
- `tugas_UAS.ipynb` — *Notebook* utama berisi tahapan *preprocessing*, eksplorasi data, pemodelan *machine learning*, dan evaluasi hasil.
- `Kopi_Data.csv` — Dataset terkait data kopi (`120` baris, `2` fitur: `Kunjungan`, `Belanja`).
- `Maze_Map.csv` — Dataset peta/grid *maze* (`7x9` = `63` sel: `1 S`, `1 G`, `4 H`, `1 M`, `17 W`, `39 .`).
- `Smartphone_Data.csv` — Dataset terkait data *smartphone* (`120` baris, `7` fitur: `Harga`, `RAM`, `Storage`, `Kamera`, `Baterai`, `Berat`, `Layar`).
- `README.md` — Dokumentasi proyek.

## Ringkasan Hasil

### Bagian A: K-Means (`Kopi_Data.csv`)
- **K terpilih:** `4` (terbaik pada *silhouette score* `0.6325` untuk $K=2..8$, sementara *inertia* turun dari `240.0` pada $K=1$ menjadi `23.6910` pada $K=4$)
- **Evaluasi (Inertia / Silhouette):** Inertia = `23.6910` | Silhouette Score = `0.6325` (`n_init=10`, `random_state=36`)
- **Karakteristik Cluster:**
  - **Cluster 0 (`30` data):** rata-rata `Kunjungan = 4.47`, `Belanja = 47.37` (kunjungan rendah, belanja menengah-rendah)
  - **Cluster 1 (`24` data):** rata-rata `Kunjungan = 10.33`, `Belanja = 121.79` (kunjungan menengah, belanja tertinggi)
  - **Cluster 2 (`31` data):** rata-rata `Kunjungan = 13.87`, `Belanja = 75.81` (kunjungan dan belanja menengah)
  - **Cluster 3 (`35` data):** rata-rata `Kunjungan = 21.80`, `Belanja = 27.91` (kunjungan tertinggi, belanja terendah)
  - **Prediksi data baru (A5):** `P1 -> Cluster 3` (jarak `0.4614`, gap `1.5966`), `P2 -> Cluster 0` (jarak `0.2227`, gap `1.4968`), `P3 -> Cluster 1` (jarak `0.1321`, gap `1.3283`), `P4 -> Cluster 2` (jarak `0.1945`, gap `1.3732`), `P5 -> Cluster 1` (jarak `0.833`, gap `0.1689`)

### Bagian B: PCA (`Smartphone_Data.csv`)
- **Jumlah komponen terpilih / Variance explained:** `2` komponen utama (`PC1` dan `PC2`) dengan *explained variance ratio* `PC1 = 44.52%` (`0.4452`) dan `PC2 = 34.43%` (`0.3443`), sehingga kumulatifnya mencapai `78.95%` (`0.7895`) dari total varians 7 fitur (`21.05%` varians tersisa pada `PC3..PC7`)
- **Temuan utama:**
  - **Loadings:** `PC1` dominan pada `Harga` (`0.5018`), `RAM` (`0.4941`), `Storage` (`0.4566`), dan `Kamera` (`0.4428`); `PC2` dominan pada `Berat` (`0.5895`), `Baterai` (`0.5321`), dan `Layar` (`0.4763`)
  - **Clustering (K=3):** *Inertia* ruang 2D PCA untuk $K=3$ adalah `160.9882` (*silhouette* `0.6183`, sedangkan $K=4$ `0.7091`). Pemetaan `PCA_KMeans` ($K=3$) selaras 100% (`120/120` data) dengan `Scaled7D_KMeans`: Cluster 0 (`59` data, `RAM=11.12`, `Storage=292.88`, `Kamera=104.64`, `Baterai=4591.53`), Cluster 1 (`31` data, `RAM=14.19`, `Storage=388.13`, `Baterai=6180.65`, `Berat=233.45`, `Layar=6.79`), dan Cluster 2 (`30` data, `RAM=3.23`, `Storage=45.87`, `Kamera=10.50`, `Baterai=5621.67`)
  - **Prediksi data baru (B5):** `H1 -> Cluster 2` (`[-2.399, -0.222]`), `H2 -> Cluster 0` (`[2.758, -0.559]`), `H3 -> Cluster 1` (`[0.191, 2.699]`), `H4 -> Cluster 0` (`[0.138, -1.629]`)

### Bagian C: Q-Learning (`Maze_Map.csv`)
- **Parameter utama:** Grid `7x9` (`S=(0,0)`, `G=(6,0)`, lumpur `M` di `(3,1)` dengan `mud_reward = -10.0`), `alpha = 0.1`, `gamma = 0.9`, `epsilon = 1.0` (`epsilon_decay = 0.99`, `epsilon_min = 0.05`), `n_episodes = 500`, `max_steps = 100`, `random_state = 36`
- **Hasil pelatihan:**
  - **Jalur manual & Random Agent (1.000 episode):** Jalur lewat lumpur = `8` langkah (`reward = +4`), jalur memutar tanpa lumpur = `10` langkah (`reward = +11`). Pada random agent (1.000 episode): `goal = 52` (rata-rata `41.25` langkah, reward `-34.79`), `hole = 915` (rata-rata `28.77` langkah, reward `-53.74`), `time out = 33` (rata-rata `100.00` langkah, reward `-123.45`)
  - **Training & Play (C3–C4):** Rata-rata reward naik dari `-40.26` (50 episode pertama) menjadi `9.88` (50 episode terakhir), mencapai `38/50` goal pada episode `101–150` dan `50/50` goal pada episode `401–500`. Saat `play()`, agent menempuh `10` langkah (menghindari lumpur) dengan total reward `+11` (`S(0,0)` aksi `down` Q = `1.623`; `(2,1)` aksi `right` Q = `5.943` vs `down` Q = `-6.452`)
  - **Eksperimen reward lumpur (C5):** Melewati lumpur (`8` langkah) pada `mud_reward = -1` (`reward = +13`) dan `-2` (`reward = +12`); memutar (`10` langkah, `reward = +11`) pada `mud_reward = -5` dan `-10`; titik impas terjadi pada `mud_reward = -3` (`reward = +11` pada kedua jalur)
  - **Eksperimen hyperparameter (C6):** `alpha = 0.01` menghasilkan rata-rata reward 50 episode akhir `-13.62` (`191` lubang, saat `play()` *time out* `100` langkah, reward `-100.0`), `alpha = 0.1` (`9.88`, `107` lubang, `play()` `10` langkah, reward `+11.0`), `alpha = 0.5` (`9.68`, `69` lubang, `play()` `10` langkah, reward `+11.0`); variasi `epsilon_decay = 0.999` menghasilkan rata-rata reward 50 episode akhir `-19.30` (`338` lubang, `play()` `10` langkah, reward `+11.0`)

### Bagian D: Pemahaman Konsep & Bonus (`scikit-learn`)
- **Ringkasan konsep (D1–D5):** Perbedaan *supervised*, *unsupervised*, dan *reinforcement learning*; alasan *silhouette score* lebih tepat daripada *inertia* murni untuk memilih $K$; pentingnya merujuk ke fitur asli setelah reduksi PCA (`78.95%` varians di 2D); keseimbangan *exploration vs exploitation* pada $\varepsilon$; serta dampak *step reward* (`-1` vs `+1`) terhadap efisiensi jalur agen.
- **Perbandingan `scikit-learn` (Bonus +5):** *Silhouette score* Bagian A (`0.6325`) dan *explained variance ratio* Bagian B (`44.52%` dan `34.43%`) identik dengan implementasi NumPy, dengan pemetaan klaster $K=3$ pada Bagian B yang konsisten pada `120` data.

## Cara Menjalankan
1. *Clone* repositori ini ke komputer lokal:
   ```bash
   git clone [https://github.com/arintasalsabilla/uas-machine-learning-241011400636.git](https://github.com/arintasalsabilla/uas-machine-learning-241011400636.git)
   cd uas-machine-learning-241011400636
