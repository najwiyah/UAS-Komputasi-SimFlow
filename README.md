# SIMULASI DAN ANALISIS KARAKTERISTIK ALIRAN FLUIDA DI SEKITAR BANGUNAN MENGGUNAKAN SIMFLOW

## Identitas

- **Nama:** Najwiyah Dzawata Afnan
- **NIM:** 124290010
- **Program Studi:** Sains Atmosfer dan Keplanetan
- **Fakultas:** Sains
- **Institusi:** Institut Teknologi Sumatera
- **Mata Kuliah:** Komputasi Sains Atmosfer dan Keplanetan
- **Tahun:** 2026

## Deskripsi

Repository ini berisi dokumentasi pengerjaan Ujian Akhir Semester (UAS) mata kuliah Komputasi Sains Atmosfer dan Keplanetan dengan topik simulasi dan analisis karakteristik aliran fluida di sekitar bangunan menggunakan perangkat lunak SimFlow.

Simulasi dilakukan menggunakan metode **Computational Fluid Dynamics (CFD)** untuk mengamati perilaku aliran udara ketika berinteraksi dengan bangunan. Analisis dilakukan dengan membandingkan dua variasi kecepatan inlet, yaitu 5 m/s dan 10 m/s.

## Tujuan

1. Memahami karakteristik aliran fluida di sekitar bangunan menggunakan metode Computational Fluid Dynamics (CFD) melalui perangkat lunak SimFlow.
2. Mengetahui pengaruh variasi kecepatan inlet terhadap pola aliran fluida di sekitar bangunan.
3. Menganalisis distribusi kecepatan dan tekanan fluida berdasarkan hasil simulasi pada dua skenario kecepatan inlet.
4. Mengidentifikasi karakteristik turbulensi, vorteks, dan daerah wake yang terbentuk akibat interaksi aliran fluida dengan bangunan.

## Metodologi Simulasi

Simulasi dilakukan menggunakan perangkat lunak SimFlow dengan pendekatan Computational Fluid Dynamics (CFD). Model geometri bangunan dan domain aliran udara mengikuti tutorial Buildings pada dokumentasi SimFlow.

Dua skenario simulasi digunakan dengan pengaturan geometri dan parameter yang sama, tetapi memiliki kecepatan inlet yang berbeda.

| Skenario | Kecepatan Inlet |
|---|---:|
| A | 5 m/s |
| B | 10 m/s |

## Parameter yang Dianalisis

Parameter yang diamati dalam simulasi meliputi:

- Magnitudo kecepatan aliran udara (magU).
- Distribusi tekanan kinematik (p).
- Arah dan pola vektor kecepatan.
- Indikasi daerah wake, turbulensi, dan vorteks di sekitar bangunan.

## Hasil dan Pembahasan

Berdasarkan hasil simulasi dan visualisasi menggunakan ParaView, diperoleh beberapa hasil utama:

- Pada skenario A dengan kecepatan inlet 5 m/s, magnitudo kecepatan maksimum yang ditampilkan pada legenda adalah 13 m/s.
- Pada skenario B dengan kecepatan inlet 10 m/s, magnitudo kecepatan maksimum yang ditampilkan pada legenda adalah 28 m/s.
- Rentang tekanan kinematik pada skenario 5 m/s adalah -110 hingga 95 m²/s².
- Rentang tekanan kinematik pada skenario 10 m/s adalah -430 hingga 380 m²/s².
- Aliran udara mengalami pembelokan ketika berinteraksi dengan bangunan dan menunjukkan indikasi terbentuknya daerah wake di bagian belakang bangunan.

Nilai tersebut merupakan nilai yang dibaca dari skala legenda visualisasi untuk keseluruhan domain simulasi.

## Perangkat Lunak

- **SimFlow:** Pembuatan model dan pelaksanaan simulasi CFD.
- **ParaView:** Visualisasi dan pengamatan hasil simulasi.

## Struktur Repository

- `README.md`: Informasi dan dokumentasi singkat pengerjaan tugas.
- `Laporan UAS`: Laporan hasil simulasi dan pembahasan.
- `Visualisasi`: Gambar hasil simulasi pada kedua skenario kecepatan inlet.

## Kesimpulan

Peningkatan kecepatan inlet dari 5 m/s menjadi 10 m/s memengaruhi karakteristik aliran udara di sekitar bangunan. Perubahan tersebut terlihat pada peningkatan magnitudo kecepatan maksimum serta rentang tekanan kinematik. Selain itu, keberadaan bangunan menyebabkan perubahan arah aliran dan indikasi terbentuknya daerah wake di bagian belakang bangunan.

## Referensi

Daftar pustaka dan referensi yang digunakan dalam pengerjaan tugas tercantum secara lengkap di dalam laporan UAS.
