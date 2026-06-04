# EDA Summary

Dokumen ini merangkum hasil audit EDA dari dataset processed dan menjadi penghubung antara `QUESTIONS.md`, `notebooks/eda_analysis.ipynb`, visualisasi dashboard, dan kesimpulan proyek.

## Dataset yang Digunakan

| Dataset | Shape | Missing Values | Duplicate Rows | Peran |
|---|---:|---:|---:|---|
| `data/processed/indotech_job_cleaned.csv` | 1,679 x 35 | 0 | 0 | Analisis demand lowongan tech |
| `data/processed/techtalent_profile_cleaned.csv` | 69,929 x 7 | 0 | 0 | Analisis supply kandidat |
| `data/external/skill_taxonomy_bisakerja_v3.csv` | 576 x 4 usable | 0 pada kolom usable | 0 | Normalisasi skill |

## Insight Utama

### 1. Demand pekerjaan tech masih terkonsentrasi pada IT & Software

Setelah kategori terkait teknologi dinormalisasi untuk kebutuhan dashboard, `IT & Software` mencakup 1,309 lowongan atau 78.0% dari dataset tech. Kategori berikutnya jauh lebih kecil: `Data & Analytics` 47 lowongan, `QA & Testing` 42 lowongan, dan `Product Management` 34 lowongan.

Implikasi bisnis:
- Rekomendasi skill awal sebaiknya kuat pada skill software engineering dan general IT.
- Kategori minoritas tetap perlu ditampilkan, tetapi interpretasinya harus hati-hati karena jumlah datanya lebih kecil.

### 2. Pasar paling banyak meminta kandidat entry-level

Distribusi experience level:

| Level | Count | Percentage |
|---|---:|---:|
| ENTRY_LEVEL | 875 | 52.1% |
| JUNIOR | 316 | 18.8% |
| MID_LEVEL | 206 | 12.3% |
| LEAD | 167 | 9.9% |
| SENIOR | 115 | 6.8% |

Implikasi bisnis:
- BisaKerja relevan untuk membantu kandidat awal karier memetakan skill minimum.
- Dashboard perlu menonjolkan filter entry-level dan skill readiness kandidat.

### 3. Skill demand tertinggi setelah noise filtering

| Skill | Demand Count | % of Jobs |
|---|---:|---:|
| CI/CD | 154 | 9.2% |
| SQL | 142 | 8.5% |
| React | 92 | 5.5% |
| Python | 92 | 5.5% |
| MySQL | 82 | 4.9% |
| Go | 81 | 4.8% |
| PostgreSQL | 80 | 4.8% |
| JavaScript | 79 | 4.7% |
| Java | 76 | 4.5% |
| Vue.js | 57 | 3.4% |

Catatan:
- Noise seperti `EXPIRES_SOON`, `Akan segera berakhir`, `Programming`, dan `Effective Communication` perlu dikeluarkan dari visualisasi skill demand.
- Beberapa skill belum match ke supply kandidat karena perbedaan representasi atau coverage taxonomy, misalnya `MySQL`, `Go`, `PostgreSQL`, dan `Vue.js`.

### 4. Demand vs supply menunjukkan gap representasi skill

Contoh top skill:

| Skill | Job Demand | Candidate Count | Candidate % |
|---|---:|---:|---:|
| CI/CD | 154 | 13,395 | 19.2% |
| SQL | 142 | 18,434 | 26.4% |
| React | 92 | 13,218 | 18.9% |
| Python | 92 | 29,008 | 41.5% |
| JavaScript | 79 | 13,312 | 19.0% |
| Java | 76 | 13,307 | 19.0% |

Implikasi bisnis:
- Python memiliki coverage kandidat paling kuat di antara top skill.
- Skill database dan backend tertentu perlu normalisasi tambahan agar demand dan supply lebih mudah dibandingkan.

### 5. Work type masih didominasi onsite

Distribusi work type:

| Work Type | Count |
|---|---:|
| ONSITE | 1,460 |
| HYBRID | 141 |
| REMOTE | 78 |

Implikasi bisnis:
- Insight remote/hybrid perlu ditampilkan sebagai konteks, bukan sebagai kesimpulan utama.
- Dashboard dapat menyediakan filter work type untuk kebutuhan eksplorasi kandidat.

## Kesimpulan

EDA mendukung empat pertanyaan bisnis utama: demand skill, kesiapan kandidat, distribusi pengalaman, dan role/skill overlap. Kesimpulan final harus tetap ditarik bersama visualisasi pada notebook atau dashboard, bukan hanya dari tabel ringkasan ini.
