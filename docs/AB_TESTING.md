# A/B Testing

Dokumen ini merangkum implementasi A/B Testing menggunakan Python berdasarkan output yang sudah tersedia di `data/features/`.

## Tujuan

Membandingkan dua pendekatan rekomendasi atau scoring kandidat:

- Variant A: baseline/control.
- Variant B: treatment berbasis fitur atau rekomendasi yang lebih informatif.

Metrik utama:
- `observed_fit_score_proxy`
- `high_fit_proxy_rate`

## Dataset Output

| File | Keterangan |
|---|---|
| `data/features/ab_testing_summary.csv` | Ringkasan metrik per variant |
| `data/features/ab_testing_statistical_results.csv` | Hasil uji statistik, confidence interval, dan signifikansi |
| `data/features/ab_testing_candidate_assignments.csv` | Assignment kandidat ke variant |
| `data/features/ab_testing_data_readiness.csv` | Audit kesiapan data A/B testing |

## Ringkasan Hasil

| Variant | Candidates | Avg Skill Count | Avg Missing Required Skill Count | Avg Fit Score Proxy | High Fit Proxy Rate |
|---|---:|---:|---:|---:|---:|
| A | 17,380 | 7.66 | 1.77 | 8.11 | 0.25 |
| B | 17,535 | 7.66 | 1.77 | 27.95 | 62.00 |

## Hasil Statistik

| Metric | Variant A | Variant B | Difference B - A | 95% CI Low | 95% CI High | P-value | Significant |
|---|---:|---:|---:|---:|---:|---:|---|
| `observed_fit_score_proxy` | 8.1079 | 27.9526 | 19.8447 | 19.7461 | 19.9434 | 0.0 | True |
| `high_fit_proxy_rate` | 0.2474 | 61.9960 | 61.7486 | 61.0264 | 62.4708 | 0.0 | True |

## Interpretasi

Variant B menunjukkan peningkatan yang besar dan signifikan secara statistik pada kedua metrik. Berdasarkan hasil ini, treatment lebih baik daripada baseline untuk proxy kecocokan kandidat.

Catatan:
- Karena metrik masih berupa proxy, hasil ini harus diposisikan sebagai validasi eksperimen awal.
- Untuk eksperimen produksi, perlu definisi event nyata seperti click-through, apply rate, completion rate, atau accepted recommendation rate.
- Pastikan assignment kandidat dilakukan sebelum outcome dihitung agar tidak terjadi bias.
