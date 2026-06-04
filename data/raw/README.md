# Raw Data Inventory

Folder ini menyimpan data sumber sebelum proses cleaning dan filtering. File raw dipertahankan agar proses data wrangling dapat diaudit ulang dari input awal sampai output processed.

| File | Rows | Columns | Missing Values | Keterangan |
|---|---:|---:|---:|---|
| `job_listings_dataset.csv` | 1,005 | 126 | 34,483 | Versi awal dataset lowongan kerja |
| `job_listings_dataset_v2.csv` | 2,099 | 126 | 71,296 | Versi menengah dataset lowongan kerja |
| `job_listings_dataset_v3.csv` | 3,883 | 126 | 133,103 | Versi terbaru dan sumber utama wrangling job dataset |
| `resume_dataset.csv` | 100,000 | 8 | 0 | Dataset profil kandidat sebelum filtering role dan cleaning |

Catatan penggunaan:
- Gunakan `job_listings_dataset_v3.csv` sebagai sumber utama untuk pipeline job wrangling terbaru.
- Jangan melakukan analisis final langsung dari folder ini tanpa proses assessing dan cleaning.
- Output final yang siap EDA/modeling berada di `data/processed/`.
