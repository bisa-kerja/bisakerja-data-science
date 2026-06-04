# Modeling Readiness

Dokumen ini menjelaskan kesiapan dataset untuk tahap pemodelan dan batasan agar tidak terjadi data leakage.

## Dataset Siap Pakai

| Dataset | Shape | Status | Catatan |
|---|---:|---|---|
| `data/processed/indotech_job_cleaned.csv` | 1,679 x 35 | Siap EDA dan dashboard | Dataset tech aktif, tidak mengandung missing values |
| `data/processed/indotech_job_train.csv` | 1,678 x 35 | Modeling-ready | Bukan train split final, hanya subset quality gate |
| `data/processed/techtalent_profile_cleaned.csv` | 69,929 x 7 | Siap analisis kandidat | Target role tersedia pada `Job_Role` |
| `data/features/` | bervariasi | Siap untuk eksperimen fitur dan A/B testing | Perlu dokumentasi transformasi untuk setiap output baru |

## Target dan Fitur

### Job role classification

Target:
- `Job_Role`

Fitur yang relatif aman:
- `Skills`
- `Projects`
- `Education`
- `Experience`

Kolom yang harus dihindari sebagai fitur:
- `Job_Role`
- `Required_Skills`
- fitur turunan langsung dari `Required_Skills` jika targetnya `Job_Role`

Alasan:
- Pada dataset kandidat, `Required_Skills` sangat deterministik terhadap `Job_Role`, sehingga dapat membocorkan target.

### Job matching atau skill gap scoring

Input job side:
- `skills_clean`
- `requirement_summary`
- `requirements_concat`
- `experience_level`
- `category`

Input candidate side:
- `Skills`
- `Projects`
- `Education`
- `Experience`

Output yang disarankan:
- `skill_overlap_count`
- `skill_overlap_ratio`
- `missing_skill_count`
- `fit_score_proxy` atau score model final

## Kolom Audit yang Tidak Disarankan sebagai Fitur Model

Kolom berikut berguna untuk audit pipeline, tetapi sebaiknya dikeluarkan dari feature matrix kecuali memang menjadi target eksplisit:

- `_is_tech_cat`
- `_is_tech_title`
- `_is_tech_skills`
- `is_tech`
- `tech_signal_source`
- `is_train_ready`
- `fit_input_quality_score`
- `fit_input_has_requirements`
- `fit_input_has_skills`

## Feature Engineering yang Disarankan

| Fitur | Sumber | Tujuan |
|---|---|---|
| `candidate_skill_count` | `Skills` | Mengukur kelengkapan profil kandidat |
| `job_skill_count` | `skills_clean` | Mengukur kompleksitas requirement lowongan |
| `skill_overlap_count` | `Skills`, `skills_clean` | Menghitung jumlah skill yang cocok |
| `skill_overlap_ratio` | `Skills`, `skills_clean` | Mengukur rasio kecocokan skill |
| `missing_required_skill_count` | candidate dan job requirement | Mengukur gap upskilling |
| `requirement_text_length` | `requirement_summary` | Proxy kualitas informasi requirement |
| `has_salary_info` | job dataset | Indikator kelengkapan informasi kompensasi |
| `experience_level_encoded` | `experience_level` | Fitur ordinal untuk model |

## Quality Gate

Sebelum training formal:
- Buat split eksplisit `train`, `validation`, dan `test`.
- Fit encoder, scaler, imputer, dan threshold hanya pada training set.
- Terapkan transformasi yang sama ke validation/test.
- Jangan menghitung baseline skill atau threshold dari seluruh dataset jika hasilnya dipakai untuk evaluasi model.
- Simpan daftar `FEATURE_COLUMNS`, `TARGET_COLUMN`, dan `EXCLUDE_COLUMNS`.

## Kesimpulan

Dataset processed sudah siap untuk EDA, dashboard, dan eksperimen modeling awal. Namun, `indotech_job_train.csv` belum boleh dianggap sebagai train split final. Tahap modeling formal tetap membutuhkan split eksplisit dan pencegahan leakage seperti yang dijelaskan di dokumen ini.
