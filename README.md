# Daming Spotify — Klasterisasi Lagu dengan K-Means

Eksperimen *unsupervised learning* untuk mengelompokkan lagu Spotify (rilis 2020 ke atas) berdasarkan fitur audio menggunakan **K-Means**. Seluruh alur — dari pembacaan data, preprocessing, EDA, pemilihan jumlah cluster, eksperimen tiga skenario fitur, hingga evaluasi — ada di satu notebook: `spotify_terbaru.ipynb`.

## Deskripsi

- **Tujuan:** melihat apakah fitur audio saja cukup untuk memisahkan lagu ke dalam kelompok yang bermakna, lalu membandingkan seberapa selaras cluster dengan genre (`playlist_genre`).
- **Preprocessing:** gabung dataset high + low popularity → ambil tahun rilis dari `track_album_release_date` → agregasi per `track_id` (rata-rata fitur, genre terbanyak) → saring lagu rilis **≥ 2020** → standardisasi (`StandardScaler`). Hasil akhir ±2.800 lagu.
- **Pemilihan K:** Silhouette Score untuk K = 2–10 dengan 7 fitur audio; K terbaik dipakai pada semua skenario (K = 2).
- **Tiga skenario fitur:**

| Skenario | Fitur |
|---|---|
| A – Rhythm & Energy | danceability, energy, tempo |
| B – Karakteristik Audio | valence, acousticness, instrumentalness, speechiness |
| C – Semua Fitur | ketujuh fitur di atas |

- **Evaluasi:** Silhouette Score, Davies-Bouldin Index (internal), serta ARI dan NMI terhadap genre (eksternal).

### Ringkasan hasil

| Skenario | Silhouette ↑ | Davies-Bouldin ↓ | ARI | NMI |
|---|---|---|---|---|
| A – Rhythm & Energy | 0,4173 | 1,0788 | 0,0143 | 0,0920 |
| B – Karakteristik Audio | 0,4114 | 0,9924 | 0,0423 | 0,1581 |
| C – Semua Fitur | 0,3597 | 1,1808 | 0,0388 | 0,1483 |

## Sumber Dataset

Dua file CSV data fitur audio Spotify yang sudah termasuk di repositori ini:

- `high_popularity_spotify_data.csv` — lagu dengan popularitas tinggi
- `low_popularity_spotify_data.csv` — lagu dengan popularitas rendah

Sumber asli: (https://www.kaggle.com/datasets/solomonameh/spotify-music-dataset?high_popularity_spotify_data.csv)

## Struktur Folder

```
.
├── spotify_terbaru.ipynb                  # notebook utama
├── high_popularity_spotify_data.csv       # data mentah
├── low_popularity_spotify_data.csv        # data mentah
├── hasil_evaluasi_kmeans.csv              # output: metrik tiap skenario
├── hasil_cluster_setiap_skenario.csv      # output: label cluster tiap lagu
├── profil_cluster_semua_skenario.csv      # output: rata-rata fitur per cluster
├── distribusi_genre_semua_skenario.csv    # output: komposisi genre per cluster
├── requirements.txt
└── README.md
```

## Cara Menjalankan

```bash
# 1. Clone repositori
git clone https://github.com/dasilovers0210-a11y/daming-spotify
cd daming-spotify

# 2. (Disarankan) buat virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependensi
pip install -r requirements.txt

# 4. Buka notebook
jupyter notebook spotify_terbaru.ipynb
```

Jalankan seluruh sel dari atas ke bawah (**Run All**). Notebook membaca CSV dari folder yang sama, jadi jalankan Jupyter dari root repositori. Output CSV akan ditulis ulang di sel terakhir.

## Dependensi

Python 3.10+ dan paket berikut (lihat `requirements.txt`):

- pandas
- numpy
- matplotlib
- scikit-learn
- jupyter / notebook

## Kontributor

Dikerjakan bersama — lihat tab *Contributors* di GitHub.
