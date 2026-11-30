# Analisis tambahan setelah review

Semua analisis dalam direktori ini dilakukan setelah pengujian utama. Hasil utama
1.000 graf tetap menggunakan konfigurasi yang tercatat pada `Studi_Rute_Fase2`.
Tidak ada naskah artikel di repositori ini.

## Isi

- `phase6_search_space_strata.csv`: pengelompokan 1.000 graf menurut ukuran
  ruang pencarian, dihitung dari `exhaustive_per_seed.csv` dan berkas waktu.
- `phase6_repeat_selection.json`, `phase6_repeat_exact.json`,
  `phase6_repeats.jsonl`, `phase6_repeats_summary.json`: 30 graf per kelompok,
  10 inisialisasi per graf dan metode. Pengulangan pertama sama dengan uji utama.
- `phase7_ga_sensitivity.json` dan `phase7_ga_*.jsonl`: enam konfigurasi GA pada
  90 graf pengembangan, masing-masing dengan 744 evaluasi. Berkas `.mjs`
  bernama sama menyimpan implementasi tepat untuk tiap konfigurasi.
- `phase7_unified_benchmark.jsonl` dan ringkasannya: 90 graf, lima pengukuran
  per metode, sepuluh graf pemanasan, satu proses Node.js v22.20.0. Urutan
  metode diputar. Waktu meliputi pembuatan peta dan persiapan graf.
- `phase7_random_input_rows.jsonl` dan ringkasannya: 100 kode numerik delapan
  digit yang dipilih deterministik dengan SHA-256, terpisah dari kode masukan
  pengembangan dan pengujian utama. Tiap metode dijalankan sekali per graf.

## Menjalankan ulang dari akar repositori

Contoh pengulangan kestabilan:

```sh
node Studi_Rute_Fase3/Analisis_Review/phase6_repeat_optimizers.mjs \
  --source Studi_Rute_Fase2/phase2_test/logika_snapshot.js \
  --selection Studi_Rute_Fase3/Analisis_Review/phase6_repeat_selection.json \
  --exact Studi_Rute_Fase3/Analisis_Review/phase6_repeat_exact.json \
  --out hasil_pengulangan.jsonl
```

Contoh benchmark yang sebanding:

```sh
node Studi_Rute_Fase3/Analisis_Review/phase7_unified_benchmark.mjs \
  --source Studi_Rute_Fase2/phase2_test/logika_snapshot.js \
  --selection Studi_Rute_Fase3/Analisis_Review/phase6_repeat_selection.json \
  --exact Studi_Rute_Fase3/Analisis_Review/phase6_repeat_exact.json \
  --out hasil_benchmark.jsonl
```

Untuk tiap varian GA, gunakan `phase7_ga_<nama>.mjs` dengan pasangan argumen
`--selection phase7_development_selection.json`,
`--exact phase7_development_exact.json`, dan `--out` ke berkas baru. Untuk
pemeriksaan kode numerik, gunakan `phase7_random_input_check.mjs` dengan
`phase7_random_input_selection.json` dan `phase7_empty_exact.json`.

Pengukuran ulang dapat berbeda menurut perangkat, versi Node.js, dan aktivitas
sistem. Jumlah pencapaian optimum diperiksa terhadap nilai enumerasi eksak.
