# Data Tugas 1

## Dataset yang Dipilih

Isi informasi berikut sebelum Milestone 1.

| Item | Isi |
|---|---|
| Nama dataset | Indonesian News Dataset |
| Sumber | https://huggingface.co/datasets/iqballx/indonesian_news_datasets |
| Lisensi/ketentuan pakai | Apache-2.0 / Open Data |
| Ukuran | 737.9 MB (32.735 baris, 11 kolom) |
| Periode data | 2023 |
| Unit analisis | Artikel berita Indonesia (judul, isi, tanggal, embedding, ringkasan) |
| File & Checksum | `data.csv` (SHA-256: `cdde95f6de7c2f6a2af5d52df532f934f5ddb7381a59b3d1f99e7a475deadcbb`) |

## Tempat Mencari Dataset

Pilih dataset Indonesia yang legal digunakan, dapat didokumentasikan sumbernya, dan memenuhi batas ukuran tugas.

| Situs | Kegunaan |
|---|---|
| [Satu Data Indonesia](https://data.go.id/) | Portal data terbuka lintas instansi pemerintah Indonesia. |
| [Badan Pusat Statistik](https://www.bps.go.id/) | Statistik sosial, ekonomi, kependudukan, dan data wilayah. |
| [BMKG Data Online](https://dataonline.bmkg.go.id/) | Data cuaca, iklim, gempa bumi, dan observasi meteorologi. |
| [Hugging Face Datasets](https://huggingface.co/datasets) | Dataset publik yang dapat dicari berdasarkan topik, bahasa, atau ukuran. |
| [Kaggle Datasets](https://www.kaggle.com/datasets) | Katalog dataset publik; periksa lisensi dan dokumentasi pembuatnya. |
| [Google Dataset Search](https://datasetsearch.research.google.com/) | Mesin pencari untuk menemukan dataset dari berbagai portal. |

## Cara Memperoleh Data

1. Buka halaman dataset pada URL sumber di atas (`https://huggingface.co/datasets/iqballx/indonesian_news_datasets/tree/main`).
2. Unduh file `data.csv` (~737.9 MB) dan simpan ke folder `data/raw/data.csv` tanpa mengubah data mentah.
3. *(Opsional)* Verifikasi checksum SHA-256 (`shasum -a 256 data/raw/data.csv`) agar cocok dengan `cdde95f6de7c2f6a2af5d52df532f934f5ddb7381a59b3d1f99e7a475deadcbb`.
4. Variabel `DATA_PATH` pada `notebooks/01_data_profiling.ipynb` dan `notebooks/02_data_cleaning.ipynb` sudah diarahkan ke `data/raw/data.csv`.

## Aturan Penyimpanan

- Jangan commit dataset mentah atau hasil olahan berukuran besar ke Git.
- File pada `data/raw/` adalah data asli dan tidak boleh diubah.
- Simpan hasil transformasi yang dapat direproduksi pada `data/processed/`.
