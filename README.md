# DL-Daun-Cabai

Repositori kolaborasi untuk membandingkan empat arsitektur CNN pada klasifikasi enam kondisi daun cabai. Setiap anggota bekerja pada branch dan notebook model masing-masing, memakai dataset, manifest, dan protokol yang sama.

Fondasi ini hanya menyiapkan pipeline bersama. Belum ada training baru atau hasil anggota yang diklaim. `Starter.ipynb` sengaja tidak memuat implementasi arsitektur, bobot model, atau output eksperimen.

## Sumber dataset dan atribusi

Unduh arsip yang digunakan proyek dari [Google Drive](https://drive.google.com/drive/folders/1E44RAI1peuiq79lwv0a4Xbv-ymzEkyRH?usp=sharing). Tautan ini berasal dari README repository referensi. Sebelum memakai manifest, cocokkan SHA-256 arsip yang diunduh dengan nilai audit di bawah; checksum salinan di Drive belum diverifikasi secara independen.

Dataset asli: [Chilli Leaf Disease Image Dataset for Classification and Early Diagnosis in Agriculture](https://data.mendeley.com/datasets/tm3v4zmh7c/1), DOI [10.17632/tm3v4zmh7c.1](https://doi.org/10.17632/tm3v4zmh7c.1), oleh Radoanul Arifen dan S. M. Meriyan Islam, berlisensi [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Pertahankan atribusi tersebut jika dataset digunakan atau diadaptasi.

Arsip ZIP yang diaudit bernama `Chilli Leaf Disease Image Dataset for Classificati.zip`, dengan SHA-256:

```text
7b95cbbf3b725d3fc7f7315438efb374c5ce58e226473975a28e5079f7a08c4d
```

Metadata sumber dan arsip lokal berbeda tiga citra: metadata melaporkan 8.814 citra, sedangkan audit arsip mencatat 8.817 citra valid, termasuk 846 citra Powdery Mildew. Selisih ini dipertahankan sebagai temuan audit; jangan menghapus citra atau mengubah label untuk memaksakan jumlah lain.

## Dataset siap pakai

Untuk setup langsung, unduh [`prepared_dataset.zip` dari Google Drive](https://drive.google.com/file/d/1ZdGxMSNvf9qrw90ZL4ADd94mA5GbSySm/view), lalu letakkan di root checkout. Ukuran file di Drive cocok dengan salinan lokal, yaitu 3.086.059.522 byte; checksum konten di Drive belum diverifikasi. Arsip lokal berisi seluruh 8.817 citra dari `data/extracted/` di bawah folder akar `extracted/`, sehingga dapat diekstrak langsung ke `data/`. ZIP diabaikan oleh Git.

Verifikasi checksum sebelum ekstraksi:

Checksum ini dihitung dari salinan ZIP lokal. Pemeriksaan akan menolak file unduhan yang byte-nya berbeda.

```powershell
$expected = 'f5747b9a6c66a391dbe2731453c87e5ed1f77c61a7d2b2592177866ff6127538'
$actual = (Get-FileHash -LiteralPath '.\prepared_dataset.zip' -Algorithm SHA256).Hash.ToLowerInvariant()
if ($actual -ne $expected) { throw 'SHA-256 prepared_dataset.zip tidak cocok.' }
Write-Output "SHA-256 cocok: $actual"
```

Pada checkout yang belum memiliki `data/extracted/`, ekstrak dengan:

```powershell
Expand-Archive -LiteralPath '.\prepared_dataset.zip' -DestinationPath '.\data'
```

Arsip siap pakai mempertahankan nama dan byte semua citra sumber. Manifest, label, dan split tidak dibuat ulang.

## Audit dan manifest

Artefak di `data/processed/` adalah salinan artefak audit dan manifest terverifikasi dari repository referensi. Jangan dibuat ulang, diubah, atau diganti tanpa keputusan pemilik proyek.

| Kelas manifest | Valid | Unik setelah duplikat persis | Train | Validation | Test | Dikecualikan |
|---|---:|---:|---:|---:|---:|---:|
| Bacterial Spot | 1.629 | 1.280 | 896 | 192 | 192 | 349 |
| Cercospora Leaf Spot | 1.898 | 1.683 | 1.178 | 253 | 252 | 215 |
| Curl Virus | 1.590 | 1.582 | 1.108 | 237 | 237 | 8 |
| Healthy Leaf | 1.647 | 1.481 | 1.037 | 222 | 222 | 166 |
| Nutrient Deficiency | 1.207 | 1.067 | 747 | 160 | 160 | 140 |
| Powdery Mildew | 846 | 843 | 590 | 127 | 126 | 3 |
| **Total** | **8.817** | **7.936** | **5.556** | **1.191** | **1.189** | **881** |

Pembagian bersifat group-aware untuk menghindari exact duplicate dan kelompok kandidat near-duplicate melintasi subset. Jumlah di atas sama untuk seed 42, 43, dan 44. dHash adalah heuristik visual; dataset tidak memiliki identitas daun atau tanaman, sehingga manifest tidak membuktikan bahwa semua foto berasal dari individu biologis yang berbeda.

Artefak yang dipertahankan:

- [Ringkasan audit](data/processed/audit.json)
- [Manifest split seed 42/43/44](data/processed/split_manifest.csv)
- [Exact duplicate](data/processed/exact_duplicates.csv)
- [Kandidat near-duplicate](data/processed/near_duplicate_candidates.csv)
- [Distribusi kelas](data/processed/class_distribution.png)

## Menyiapkan data dari arsip mentah (alternatif)

Dataset dan gambar hasil ekstraksi tidak disimpan di Git. Simpan ZIP di `data/raw/`, lalu verifikasi arsip di PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 '.\data\raw\Chilli Leaf Disease Image Dataset for Classificati.zip'
```

Ekstrak ZIP luar ke folder sementara. Arsip itu berisi empat ZIP kelas dan dua folder kelas langsung. Siapkan `data/extracted/`, ekstrak isi gambar dari ZIP kelas ke folder target, lalu salin isi dua folder langsung ke folder target. Jangan menambahkan folder akar ekstra di antara `data/extracted/` dan folder kelas. Pertahankan nama file gambar.

| Isi arsip sumber | Folder target |
|---|---|
| `Bacterial_Spot.zip` | `data/extracted/Bacterial Spot/` |
| `Cercospora_Leaf_Spot.zip` | `data/extracted/Cercospora Leaf Spot/` |
| `Curl_Virus.zip` | `data/extracted/Curl Virus/` |
| `Healthy_Leaf.zip` | `data/extracted/Healthy Leaf/` |
| `Nutrition_Deficiency/` | `data/extracted/Nutrient Deficiency/` |
| `Powdery_Mildew/` | `data/extracted/Powdery Mildew/` |

Kolom `relative_path` dalam manifest relatif terhadap `data/extracted/`. Contoh: `Bacterial Spot/Bacterial_Spot_001.jpg` harus tersedia di `data/extracted/Bacterial Spot/Bacterial_Spot_001.jpg`.

## Environment dan protokol eksperimen

Gunakan Python 3.10.x dan dependensi yang dipatok di [`requirements.txt`](requirements.txt). Contoh environment lokal di Windows:

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --user --name dl-daun-cabai --display-name "Python (DL-Daun-Cabai)"
```

Pilih kernel environment tersebut saat membuka notebook. Perintah memakai interpreter `.venv` secara langsung sehingga aktivasi PowerShell tidak diperlukan. Untuk data di lokasi lain, set `DL_CABAI_DATA_DIR` ke direktori yang memuat folder `extracted/` dan `processed/`.

Keputusan eksperimen mengikuti [catatan metodologi pemilik proyek](https://github.com/Mingoming/Deep-Learning-Cabai/blob/main/docs/DL-01-DL-02-decisions.md) dan [notebook canonical pada repository referensi](https://github.com/Mingoming/Deep-Learning-Cabai/blob/main/Klasifikasi_Daun_Cabai.ipynb):

- Empat perbandingan: MobileNetV3-Small (`IMAGENET1K_V1`), ResNet-50 (`IMAGENET1K_V2`), EfficientNet-B0 (`IMAGENET1K_V1`), dan MobileNetV3-Small + CBAM (`IMAGENET1K_V1`). Implementasi tiap arsitektur dibuat hanya pada notebook milik anggota.
- Gunakan manifest group-aware yang sama untuk seed 42, 43, dan 44. Jangan membuat split baru.
- Masukan RGB 224 x 224 dan normalisasi mean/std bobot TorchVision yang dipilih.
- Training dua tahap: head 3 epoch pada learning rate 0,001, lalu fine-tuning seluruh model 8 epoch pada learning rate 0,0001.
- Setiap run memakai direktori unik di `data/processed/runs/` dan menghasilkan `best_checkpoint.pth`, `experiment_config.json`, `training_history.json`, serta `training_curves.png`.
- Batch size 32, AdamW, weight decay 0,0001, label smoothing 0,1, cosine annealing dengan `eta_min=0,000001`.
- Augmentasi hanya untuk train: horizontal flip 0,5, rotasi +/-15 derajat, brightness 0,2, dan contrast 0,2. Class weight dihitung hanya dari baris train pada seed terkait.
- Validation Macro-F1 adalah metrik utama untuk memilih checkpoint. Validation loss dan metrik lain bersifat diagnostik.
- Test set tidak digunakan untuk memilih arsitektur, hyperparameter, atau checkpoint. Simpan untuk evaluasi akhir setelah pilihan model dibekukan.

Nilai epoch dan hyperparameter di atas adalah konfigurasi awal yang disetujui proyek, bukan klaim hasil baru. Saat konfigurasi berubah, catat alasannya dan koordinasikan perubahan yang memengaruhi perbandingan agar semua model tetap memakai protokol yang sama.

## Workflow anggota

Setiap anggota memakai satu branch model yang sudah disiapkan dari commit fondasi yang sama:

| Branch | Notebook kerja |
|---|---|
| `model/mobilenetv3-small` | `notebooks/mobilenetv3-small.ipynb` |
| `model/resnet50` | `notebooks/resnet50.ipynb` |
| `model/efficientnet-b0` | `notebooks/efficientnet-b0.ipynb` |
| `model/mobilenetv3-cbam` | `notebooks/mobilenetv3-cbam.ipynb` |

Langkah kerja:

1. Clone repository dan checkout branch anggota:

   ```powershell
   git clone https://github.com/Mingoming/DL-Daun-Cabai.git
   cd DL-Daun-Cabai
   git switch --track origin/model/mobilenetv3-small
   ```

   Ganti nama branch pada perintah sesuai pembagian anggota.

2. Buat `notebooks/`, lalu salin `Starter.ipynb` ke nama notebook pada tabel. Jangan mengembangkan arsitektur di `Starter.ipynb`.
3. Implementasikan hanya model yang menjadi tanggung jawab anggota. Ulangi untuk seed 42, 43, dan 44; panggil `seed_everything(seed)` sebelum inisialisasi model agar bobot head ikut reproducible. Gunakan fungsi data, training, dan evaluasi bersama.
4. Jalankan training secara eksplisit setelah data dan environment siap. Simpan bobot serta cache lokal saja. Gunakan validation untuk pemilihan checkpoint; jangan membuka test set sebelum evaluasi akhir tim.
5. Simpan konfigurasi, riwayat, grafik, dan hasil yang benar-benar dihasilkan oleh anggota pada notebook/branch tersebut. Jangan menyalin atau mengatribusikan output eksperimen repository referensi sebagai hasil baru.
6. Commit notebook model dan artefak ringan yang disepakati, lalu buat Pull Request dari branch anggota ke `main`. Jangan sertakan dataset mentah, gambar hasil ekstraksi, checkpoint, cache, atau `.venv`.

Contoh perintah untuk langkah penyalinan di PowerShell:

```powershell
New-Item -ItemType Directory -Force notebooks | Out-Null
Copy-Item Starter.ipynb notebooks\mobilenetv3-small.ipynb
```

Sesuaikan dua nama tersebut dengan branch anggota. `Starter.ipynb` tetap menjadi template bersama.

### Staging artefak run

Folder `data/processed/runs/` dan checkpoint diabaikan Git. Untuk mengirim artefak ringan, stage hanya konfigurasi, history, dan kurva dari run yang sedang direview. Ganti nilai `$runDir` dengan satu folder run aktual:

```powershell
$runDir = 'data/processed/runs/<folder-run-aktual>'
git add -f -- "$runDir/experiment_config.json" "$runDir/training_history.json" "$runDir/training_curves.png"
git diff --cached --name-only
git status --short
```

Periksa daftar staged sebelum commit. Jangan gunakan `git add -f` pada seluruh folder `runs/` dan jangan stage `best_checkpoint.pth`.

## Struktur repository

```text
.
├── .gitignore
├── AGENTS.md
├── README.md
├── Starter.ipynb
├── requirements.txt
└── data/
    └── processed/
        ├── audit.json
        ├── class_distribution.png
        ├── exact_duplicates.csv
        ├── near_duplicate_candidates.csv
        └── split_manifest.csv
```

`data/raw/`, `data/extracted/`, folder run, checkpoint, cache, dan environment lokal diabaikan oleh Git.
