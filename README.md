# DL-Daun-Cabai: laporan final

Perbandingan empat CNN untuk klasifikasi enam kondisi daun cabai dengan tiga seed. Notebook utama: [Final.ipynb](Final.ipynb). Report menampilkan artefak historis Progress 3; angka di bawah bukan hasil evaluasi baru.

## Hasil utama

Mean +/- sample SD untuk tiga seed dari `progress3_final_results.json`:

| Model | Validation Macro-F1 | Test accuracy | Test Macro-F1 | Parameter |
|---|---:|---:|---:|---:|
| ResNet-50 | 0.9818 +/- 0.0027 | 0.9807 +/- 0.0022 | 0.9822 +/- 0.0020 | 23,520,326 |
| EfficientNet-B0 | 0.9802 +/- 0.0014 | 0.9731 +/- 0.0037 | 0.9747 +/- 0.0039 | 4,015,234 |
| MobileNetV3-Small | 0.9776 +/- 0.0017 | 0.9728 +/- 0.0024 | 0.9751 +/- 0.0019 | 1,524,006 |
| MobileNetV3-Small + CBAM | 0.9768 +/- 0.0020 | 0.9734 +/- 0.0018 | 0.9753 +/- 0.0016 | 1,565,576 |

ResNet-50 mencatat mean test Macro-F1 tertinggi pada hasil historis ini. CBAM menambah 41.570 parameter pada MobileNetV3-Small; delta test Macro-F1 berpasangan rata-rata +0.000215, dengan tanda yang tidak konsisten di tiga seed. Lihat notebook untuk per seed, kurva, benchmark dan confusion matrix.

## Membuka notebook: Report ringan

Buka `Final.ipynb` di VS Code dengan ekstensi Jupyter atau Jupyter Notebook. Output Report tersimpan di notebook. Untuk menjalankan ulang pada Windows dari root checkout, jika `.venv` belum ada, buat environment khusus dan pasang hanya paket Report berikut (tidak memasang PyTorch/CUDA):

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install ipykernel==7.3.0 nbclient==0.11.0 nbformat==5.10.4
```

Pilih interpreter `.venv` sebagai kernel, biarkan `MODE = "report"` dan `RUN_TRAINING = False`, lalu jalankan sel berurutan. Report membaca 12 config/history/kurva dan JSON final yang terlacak, tanpa gambar dataset atau checkpoint. Hasil final dikunci ke SHA-256 isi JSON pada basis `bec12b4` dengan normalisasi line ending.

## Reproduce dan training opsional

Reproduce belum diuji karena 12 checkpoint final belum tersedia. Minta kepada Amanta semua `best_checkpoint.pth` untuk run ID yang tepat di `progress3_final_results.json`, serta JSON tepercaya berisi tepat 12 pasangan `"run_id": "sha256"`. Simpan tiap checkpoint pada folder run yang cocok dan atur `DL_CABAI_CHECKPOINT_HASHES` ke path JSON. Gunakan Python 3.10 dan environment terpisah dengan seluruh paket pada [requirements.txt](requirements.txt), termasuk PyTorch dan torchvision; jangan mengubah environment Report. Untuk dataset eksternal, `DL_CABAI_DATA_DIR` menunjuk folder yang berisi `processed/` dan `extracted/`.

Set `MODE = "reproduce"` hanya setelah bahan tersedia dan biarkan `RUN_TRAINING = False`. Notebook memeriksa hash JSON final, identitas 12 checkpoint dan manifest, hash gambar validation/test, jumlah sampel, metrik dan confusion matrix. Loss dibandingkan dengan toleransi 1e-4, accuracy dan metrik makro 1e-6, serta support dan confusion matrix secara persis. Perbedaan dapat terjadi antar-perangkat atau versi; hasil dilaporkan sebagai perbedaan, bukan otomatis diubah. Tidak ada hasil historis yang ditimpa. Benchmark pada Report bersifat historis, bukan benchmark ulang.

Training baru tersedia hanya dengan `RUN_TRAINING = True` pada mode Report dan pemilihan model/seed eksplisit. Fitur ini belum dijalankan pada finalisasi; ia memakai folder run baru dan bukan pengganti checkpoint historis.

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

## Protokol eksperimen

- Manifest group-aware seed 42, 43, 44; per seed 5.556 train, 1.191 validation, 1.189 test. Tidak membuat split baru.
- RGB 224 x 224, normalisasi ImageNet, augmentasi horizontal flip 0.5, rotasi +/-15 derajat, brightness dan contrast 0.2 pada train saja; bobot kelas dari train saja.
- Dua tahap: head 3 epoch dengan LR 0.001, lalu fine-tuning 8 epoch dengan LR 0.0001; batch 32, AdamW, weight decay 0.0001, label smoothing 0.1, cosine annealing eta_min 0.000001.
- Pemilihan checkpoint berdasarkan validation Macro-F1. Test terkunci sampai model dan checkpoint dibekukan; jangan memakai test untuk memilih ulang model atau hyperparameter.

## Struktur repository

```text
Final.ipynb                         # narasi final, Report dan gerbang Reproduce
Starter.ipynb                       # fondasi notebook bersama
notebooks/                          # empat notebook model dan evaluasi historis
data/processed/                     # audit, manifest dan artefak ringkas terlacak
data/processed/runs/                # config, history, kurva dan hasil final terpilih terlacak
requirements.txt                    # environment eksperimen lengkap
README.md                           # panduan dan atribusi
```

Run folder diabaikan secara default; hanya artefak yang telah dipilih yang terlacak. Checkpoint, gambar mentah/ekstraksi, cache dan environment lokal tidak disimpan di Git. Ikuti `AGENTS.md` untuk staging artefak baru dan workflow anggota.

## Keterbatasan

Hasil berasal dari satu dataset; dHash adalah heuristik dan tidak membuktikan independensi biologis foto. Ada perbedaan jumlah citra pada metadata sumber dan audit arsip. Hanya tiga seed digunakan dan latensi historis bergantung perangkat. Hasil test dan benchmark merupakan catatan historis, belum diverifikasi ulang dengan checkpoint asli.
