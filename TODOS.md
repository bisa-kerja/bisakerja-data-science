# TODO Roadmap Perapihan Proyek Data Science BisaKerja

Dokumen ini menjadi acuan kerja untuk merapihkan alur proyek BisaKerja agar sesuai dengan checklist data science, tanpa mengubah script code yang sudah sesuai dengan ketentuan. Setiap perubahan sebaiknya dilakukan bertahap, terdokumentasi, dan selalu disertai penjelasan markdown atau teks.

## Prinsip Utama

- Jangan mengubah script yang sudah benar hanya untuk alasan gaya penulisan.
- Prioritaskan perapihan struktur, dokumentasi, validasi output, dan konsistensi alur.
- Setiap analisis harus memiliki narasi markdown: tujuan, metode singkat, hasil, insight, dan kesimpulan.
- Setiap kesimpulan harus didukung tabel ringkasan dan visualisasi.
- Dataset akhir harus siap digunakan untuk tahap modeling.
- Hindari data leakage: target tidak boleh masuk ke fitur training.
- Simpan data mentah, data processed, data feature, notebook, dashboard, dan dokumen pada folder yang jelas.

## Struktur Folder Target

Gunakan struktur berikut sebagai acuan. Jika folder atau file sudah ada dan isinya sudah sesuai, cukup pertahankan.

```text
BisaKerja/
|-- README.md
|-- QUESTIONS.md
|-- DATA_WRANGLING.md
|-- REPORT.md
|-- todos.md
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- README.md
|   |-- processed/
|   |   |-- indotech_job_cleaned.csv
|   |   |-- indotech_job_train.csv
|   |   |-- indotech_nontech.csv
|   |   |-- techtalent_profile_cleaned.csv
|   |-- features/
|   |   |-- feature_engineering_outputs.csv
|   |   |-- ab_testing_summary.csv
|   |   |-- ab_testing_statistical_results.csv
|-- notebooks/
|   |-- data_wrangling.ipynb
|   |-- eda_analysis.ipynb
|   |-- feature_engineering.ipynb
|-- dashboard/
|   |-- dashboard.py
|   |-- assets/
|-- docs/
|   |-- PROJECT_OVERVIEW.md
|   |-- DATA_DICTIONARY.md
|   |-- EDA_SUMMARY.md
|   |-- MODELING_READINESS.md
|   |-- AB_TESTING.md
|   |-- STREAMLIT_DEPLOYMENT.md
```

Catatan:
- Folder `for ai/` dapat dipertahankan sebagai arsip sementara jika masih dipakai oleh anggota tim, tetapi dataset final yang dirujuk dokumentasi utama sebaiknya berada di `data/processed/` dan `data/features/`.
- Jangan menghapus atau memindahkan file sebelum memastikan notebook dan dashboard tidak bergantung pada path lama.

## Phase 0 - Audit Awal dan Penataan Referensi

Tujuan: memastikan kondisi proyek saat ini jelas sebelum melakukan perbaikan.

Checklist:
- [ ] Cek struktur folder dan daftar file yang ada.
- [ ] Cek apakah semua notebook dapat dibuka dan dijalankan dari atas ke bawah.
- [ ] Cek apakah `dashboard/dashboard.py` dapat berjalan dengan `streamlit run dashboard/dashboard.py`.
- [ ] Cek konsistensi angka dataset pada `README.md`, `DATA_WRANGLING.md`, dan `docs/PROJECT_OVERVIEW.md`.
- [ ] Tandai file yang sudah sesuai dan tidak perlu diubah.
- [ ] Buat catatan jika ada file duplikat atau folder lama seperti `for ai/`.

Output yang diharapkan:
- Update ringan pada dokumentasi jika ditemukan angka dataset yang berbeda.
- Daftar file final yang menjadi sumber utama proyek.

Markdown pelengkap:
- `docs/PROJECT_OVERVIEW.md` untuk ringkasan proyek.
- `README.md` untuk panduan umum repository.

## Phase 1 - Business Question dan Scope Analisis

Tujuan: mendefinisikan pertanyaan bisnis yang dapat diukur.

Checklist:
- [ ] Pastikan `QUESTIONS.md` berisi pertanyaan bisnis utama.
- [ ] Setiap pertanyaan harus memiliki metrik yang dapat dihitung.
- [ ] Setiap pertanyaan harus menyebutkan dataset dan kolom yang digunakan.
- [ ] Prioritaskan pertanyaan yang relevan dengan dashboard dan model.

Pertanyaan minimum:
- [ ] Skill apa yang paling banyak diminta oleh lowongan tech?
- [ ] Bagaimana coverage skill kandidat terhadap demand pasar?
- [ ] Bagaimana distribusi experience level pada lowongan tech?
- [ ] Role tech apa yang paling banyak tersedia dan bagaimana proporsi kandidatnya?
- [ ] Seberapa besar skill overlap kandidat dengan requirement lowongan?

Output yang diharapkan:
- `QUESTIONS.md` menjadi acuan EDA, visualisasi, dashboard, dan kesimpulan.

Markdown pelengkap:
- Tambahkan bagian "metrik", "dataset", dan "kolom utama" jika belum lengkap.

## Phase 2 - Data Gathering dan Inventaris Dataset

Tujuan: menjelaskan sumber data dan memastikan dataset yang digunakan relevan.

Checklist:
- [ ] Dokumentasikan sumber data lowongan kerja.
- [ ] Dokumentasikan sumber data profil kandidat.
- [ ] Jelaskan apakah data berasal dari scraping, public dataset, synthetic dataset, atau kurasi manual.
- [ ] Simpan data mentah di `data/raw/` jika tersedia.
- [ ] Jangan hanya menggunakan dataset siap pakai tanpa proses pembersihan manual.
- [ ] Dokumentasikan keterbatasan dataset, termasuk bias, cakupan waktu, dan asumsi.

Output yang diharapkan:
- Sumber data jelas.
- Dataset raw dan processed memiliki posisi yang dapat dilacak.
- Ada alasan mengapa dataset tersebut relevan untuk pertanyaan bisnis.

Markdown pelengkap:
- `README.md`
- `DATA_WRANGLING.md`
- `docs/PROJECT_OVERVIEW.md`

## Phase 3 - Data Wrangling End-to-End

Tujuan: menjalankan proses gathering, assessing, dan cleaning secara lengkap.

### 3.1 Gathering Data

Checklist:
- [ ] Catat nama file input.
- [ ] Catat sumber data.
- [ ] Catat jumlah baris dan kolom awal.
- [ ] Catat format file dan encoding jika relevan.

### 3.2 Assessing Data

Checklist:
- [ ] Cek missing values.
- [ ] Cek duplicated rows.
- [ ] Cek inconsistent values.
- [ ] Cek tipe data.
- [ ] Cek outlier yang tidak wajar.
- [ ] Cek kolom teks yang masih mengandung HTML atau noise.
- [ ] Cek kolom target dan risiko data leakage.

### 3.3 Cleaning Data

Checklist:
- [ ] Bersihkan duplikasi.
- [ ] Bersihkan HTML, karakter noise, separator skill, dan teks kosong.
- [ ] Normalisasi kategori pekerjaan.
- [ ] Normalisasi skill dan role jika taxonomy tersedia.
- [ ] Tangani missing values dengan alasan yang jelas.
- [ ] Pisahkan dataset tech dan non-tech jika diperlukan.
- [ ] Buat dataset training-ready.
- [ ] Simpan output ke `data/processed/`.

Output yang diharapkan:
- `data/processed/indotech_job_cleaned.csv`
- `data/processed/indotech_job_train.csv`
- `data/processed/indotech_nontech.csv`
- `data/processed/techtalent_profile_cleaned.csv`
- `DATA_WRANGLING.md` menjelaskan semua proses dan alasan keputusan cleaning.

Markdown pelengkap:
- Notebook `notebooks/data_wrangling.ipynb` wajib berisi markdown untuk setiap tahap.
- `DATA_WRANGLING.md` wajib memuat ringkasan formal.

## Phase 4 - Data Dictionary dan Kesiapan Dataset

Tujuan: memastikan data siap dianalisis dan siap diproses oleh model.

Checklist:
- [ ] Buat atau lengkapi `docs/DATA_DICTIONARY.md`.
- [ ] Jelaskan nama kolom, tipe data, definisi, contoh nilai, dan fungsi kolom.
- [ ] Tandai kolom identifier.
- [ ] Tandai kolom fitur.
- [ ] Tandai kolom target.
- [ ] Tandai kolom audit atau metadata yang tidak boleh digunakan sebagai fitur training.
- [ ] Pastikan dataset akhir tidak memiliki format yang sulit dipakai modeling.

Output yang diharapkan:
- Data dictionary lengkap dan mudah dibaca.
- Daftar kolom fitur dan target jelas.
- Risiko data leakage terdokumentasi.

Markdown pelengkap:
- `docs/DATA_DICTIONARY.md`
- `docs/MODELING_READINESS.md`

## Phase 5 - Exploratory Data Analysis (EDA)

Tujuan: mendapatkan insight awal dari data.

Checklist:
- [ ] Jalankan EDA pada dataset lowongan kerja.
- [ ] Jalankan EDA pada dataset kandidat.
- [ ] Analisis distribusi kategori pekerjaan.
- [ ] Analisis distribusi experience level.
- [ ] Analisis top skills dari lowongan.
- [ ] Analisis top roles dari kandidat.
- [ ] Analisis demand vs supply skill.
- [ ] Analisis skill overlap kandidat dan lowongan.
- [ ] Sertakan markdown penjelasan sebelum dan sesudah grafik.

Output yang diharapkan:
- Notebook `notebooks/eda_analysis.ipynb` memiliki alur yang jelas.
- Insight utama dapat dipindahkan ke dashboard dan laporan.
- Tidak ada analisis tanpa penjelasan teks.

Markdown pelengkap:
- `docs/EDA_SUMMARY.md`
- `REPORT.md`

## Phase 6 - Visualisasi dan Explanatory Analysis

Tujuan: menjawab pertanyaan bisnis menggunakan grafik dan narasi.

Checklist:
- [ ] Setiap business question minimal memiliki satu visualisasi.
- [ ] Setiap visualisasi memiliki judul, label axis, dan interpretasi.
- [ ] Kesimpulan tidak boleh dibuat tanpa dukungan visualisasi.
- [ ] Visualisasi harus menjawab "so what", bukan hanya menampilkan angka.
- [ ] Gunakan format grafik yang sesuai: bar chart, horizontal bar, heatmap, stacked bar, atau line chart jika ada dimensi waktu.
- [ ] Hindari visualisasi yang terlalu ramai.

Output yang diharapkan:
- Tabel dan grafik untuk setiap pertanyaan bisnis.
- Narasi insight dan rekomendasi.
- Visualisasi siap dipakai pada dashboard.

Markdown pelengkap:
- `REPORT.md`
- `docs/EDA_SUMMARY.md`

## Phase 7 - Feature Engineering dan Modeling Readiness

Tujuan: menghasilkan fitur yang lebih informatif dan aman untuk modeling.

Checklist:
- [ ] Tentukan target model secara eksplisit.
- [ ] Pisahkan fitur dan target.
- [ ] Pastikan target tidak masuk ke fitur training.
- [ ] Buat fitur turunan yang informatif.
- [ ] Buat fitur skill count.
- [ ] Buat fitur skill overlap.
- [ ] Buat fitur requirement quality.
- [ ] Buat encoding untuk kategori yang dibutuhkan model.
- [ ] Simpan output feature engineering di `data/features/`.
- [ ] Dokumentasikan alasan pembuatan setiap fitur.

Contoh fitur yang disarankan:
- `skills_count_total`
- `candidate_skill_count`
- `required_skill_count`
- `skill_overlap_count`
- `skill_overlap_ratio`
- `requirement_text_length`
- `has_salary_info`
- `experience_level_encoded`
- `role_category_encoded`

Data leakage checklist:
- [ ] Jangan masukkan kolom target ke fitur.
- [ ] Jangan masukkan fitur yang dibuat langsung dari label target.
- [ ] Jangan gunakan informasi masa depan atau hasil evaluasi sebagai fitur.
- [ ] Jangan menggunakan kolom audit yang secara tidak langsung membocorkan target.

Output yang diharapkan:
- Notebook `notebooks/feature_engineering.ipynb`.
- Dataset fitur di `data/features/`.
- `docs/MODELING_READINESS.md` yang menjelaskan fitur, target, dan data leakage prevention.

## Phase 8 - A/B Testing Menggunakan Python

Tujuan: mengimplementasikan A/B Testing untuk membandingkan dua varian secara statistik.

Checklist:
- [ ] Tentukan tujuan A/B Testing.
- [ ] Tentukan control group dan treatment group.
- [ ] Tentukan metrik utama.
- [ ] Tentukan hipotesis nol dan hipotesis alternatif.
- [ ] Hitung sample size atau jelaskan asumsi jumlah sampel.
- [ ] Jalankan uji statistik menggunakan Python.
- [ ] Simpan hasil ringkasan statistik.
- [ ] Jelaskan interpretasi hasil dalam markdown.

Contoh skenario:
- Control: rekomendasi skill berdasarkan frekuensi global.
- Treatment: rekomendasi skill berdasarkan skill gap per role atau experience level.
- Metrik: peningkatan skill overlap ratio, click-through simulation, atau readiness score.

Output yang diharapkan:
- `data/features/ab_testing_summary.csv`
- `data/features/ab_testing_statistical_results.csv`
- `docs/AB_TESTING.md`

Markdown pelengkap:
- Jelaskan hipotesis, metode, hasil, p-value, effect size, dan kesimpulan.

## Phase 9 - Dashboard Streamlit

Tujuan: membuat dashboard interaktif untuk menampilkan insight dan kesimpulan.

Checklist:
- [ ] Dashboard membaca dataset dari folder yang jelas.
- [ ] Dashboard menampilkan ringkasan dataset.
- [ ] Dashboard memiliki filter interaktif.
- [ ] Dashboard menjawab business questions utama.
- [ ] Dashboard menampilkan visualisasi demand skill.
- [ ] Dashboard menampilkan visualisasi demand vs supply.
- [ ] Dashboard menampilkan distribusi experience level.
- [ ] Dashboard menampilkan insight dan kesimpulan.
- [ ] Dashboard tidak hanya menampilkan grafik tanpa narasi.
- [ ] Dashboard dapat dijalankan secara lokal.

Output yang diharapkan:
- `dashboard/dashboard.py`
- `dashboard/assets/` untuk aset visual.
- Dashboard lokal berjalan dengan:

```bash
streamlit run dashboard/dashboard.py
```

Markdown pelengkap:
- `docs/STREAMLIT_DEPLOYMENT.md`

## Phase 10 - Deployment Streamlit Cloud

Tujuan: membuat dashboard dapat diakses publik.

Checklist:
- [ ] Pastikan `requirements.txt` lengkap.
- [ ] Pastikan path data menggunakan path relatif dari repository.
- [ ] Pastikan file data yang dibutuhkan ikut tersedia di repository.
- [ ] Push repository ke GitHub.
- [ ] Deploy ke Streamlit Cloud.
- [ ] Tambahkan link dashboard publik di `README.md`.
- [ ] Dokumentasikan langkah deployment.

Output yang diharapkan:
- Link Streamlit Cloud publik.
- `docs/STREAMLIT_DEPLOYMENT.md` berisi langkah deployment dan troubleshooting.

## Phase 11 - Final Review dan Quality Gate

Tujuan: memastikan semua checklist terpenuhi sebelum final submission.

Checklist final:
- [ ] Business questions sudah terukur di `QUESTIONS.md`.
- [ ] Data wrangling end-to-end terdokumentasi.
- [ ] EDA memiliki insight dan markdown explanation.
- [ ] Visualisasi menjawab business questions.
- [ ] Dashboard Streamlit interaktif dan memiliki kesimpulan.
- [ ] Data dictionary tersedia.
- [ ] Dataset akhir siap modeling.
- [ ] Dataset tidak hanya siap pakai tanpa cleaning manual.
- [ ] Tidak ada analisis tanpa penjelasan markdown.
- [ ] Tidak ada kesimpulan tanpa visualisasi.
- [ ] Tidak ada data leakage.
- [ ] Feature engineering tersedia dan terdokumentasi.
- [ ] A/B Testing menggunakan Python tersedia.
- [ ] Dashboard sudah deploy ke Streamlit Cloud.

## Standar Penulisan Notebook

Gunakan pola berikut untuk setiap notebook:

```text
1. Judul dan tujuan notebook
2. Import library
3. Load data
4. Data overview
5. Proses utama
6. Output tabel/grafik
7. Insight
8. Kesimpulan sementara
9. Simpan output jika diperlukan
```

Setiap section penting wajib memiliki markdown singkat:
- Apa yang dilakukan.
- Mengapa dilakukan.
- Hasil yang ditemukan.
- Dampaknya terhadap pertanyaan bisnis atau modeling.

## Standar Penulisan Kode

Checklist:
- [ ] Gunakan nama variabel yang deskriptif.
- [ ] Pisahkan fungsi bantu jika logic dipakai berulang.
- [ ] Hindari hardcoded path yang sulit dipindahkan.
- [ ] Gunakan `pathlib.Path` untuk path file jika memungkinkan.
- [ ] Simpan konfigurasi penting di bagian awal notebook/script.
- [ ] Tambahkan komentar hanya untuk logic yang tidak langsung jelas.
- [ ] Jangan mengubah output data tanpa dokumentasi alasan.

## Standar Dokumentasi Insight

Gunakan format singkat berikut setelah visualisasi:

```markdown
### Insight

- Temuan utama:
- Bukti dari data:
- Dampak terhadap pertanyaan bisnis:
- Catatan keterbatasan:
```

Untuk kesimpulan akhir:

```markdown
### Kesimpulan

Berdasarkan visualisasi dan hasil perhitungan, ...
```

## Mapping Checklist Data Science ke Phase

| Checklist | Phase |
|---|---|
| Mendefinisikan pertanyaan bisnis terukur | Phase 1 |
| Gathering, assessing, cleaning data | Phase 2 dan Phase 3 |
| Exploratory Data Analysis | Phase 5 |
| Visualisasi dan explanatory analysis | Phase 6 |
| Dashboard interaktif Streamlit | Phase 9 |
| Data siap model dan data dictionary | Phase 4 dan Phase 7 |
| Tidak memakai dataset siap pakai tanpa cleaning manual | Phase 2 dan Phase 3 |
| Tidak analisis tanpa markdown | Phase 5 dan Phase 6 |
| Tidak menarik kesimpulan tanpa visualisasi | Phase 6 |
| Dataset akhir siap modeling | Phase 7 dan Phase 11 |
| Tidak data leakage | Phase 4 dan Phase 7 |
| Feature engineering | Phase 7 |
| Deployment Streamlit Cloud | Phase 10 |
| A/B Testing dengan Python | Phase 8 |

## Urutan Prioritas Pengerjaan

1. Validasi dokumen dan struktur folder.
2. Pastikan `QUESTIONS.md` sudah terukur.
3. Sinkronkan `DATA_WRANGLING.md`, `README.md`, dan `docs/PROJECT_OVERVIEW.md`.
4. Lengkapi data dictionary.
5. Rapikan notebook EDA agar semua analisis punya markdown.
6. Pastikan semua kesimpulan punya visualisasi.
7. Review feature engineering dan data leakage.
8. Lengkapi A/B Testing dan dokumentasinya.
9. Jalankan dashboard secara lokal.
10. Deploy dashboard ke Streamlit Cloud.

## Catatan Eksekusi

- Jika ada script yang sudah sesuai, jangan diubah.
- Jika hanya perlu menambah penjelasan, ubah markdown/dokumentasi saja.
- Jika perlu merapihkan struktur folder, pastikan path pada notebook dan dashboard tetap berjalan.
- Jika ada perubahan dataset output, dokumentasikan alasan dan dampaknya.
- Setiap phase sebaiknya diselesaikan dengan commit atau catatan perubahan agar mudah ditelusuri.
