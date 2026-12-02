# Tugas Besar Komstat 2026 RB Kelompok 9 (Visualisasi Data)

> **Judul Tugas Besar:**  
> **EKSPLORASI VISUAL KESEJAHTERAAN PEKERJA, UPAH MINIMUM, DAN BIAYA HIDUP DI WILAYAH SUMBAGSEL**

Repositori ini berisi seluruh berkas submisi Tugas Besar mata kuliah **Komputasi Statistik** (Ganjil 2026/2027) **Kelas RB - Kelompok 9** dengan topik **Visualisasi Data**.

---

## Anggota Kelompok

| No | Nama Lengkap | NIM |
| :---: | :--- | :---: |
| 1 | Kaleb Filbert Istel | `124450053` |
| 2 | Afghanis Nursholehatunnisa | `124450042` |
| 3 | Sekar Dini Widya Putri | `124450082` |
| 4 | Muhammad Fathiy Zumar Yazid | `124450081` |

---

## Ringkasan Studi Kasus

Studi kasus ini menganalisis dinamika ketenagakerjaan, upah minimum provinsi (UMP), garis kemiskinan, dan pola pengeluaran masyarakat di lima provinsi **Sumatera Bagian Selatan (Sumbagsel)**—yaitu **Lampung, Sumatera Selatan, Jambi, Bengkulu, dan Kepulauan Bangka Belitung**—serta relevansinya terhadap kondisi ekonomi dan kesiapan lulusan **Institut Teknologi Sumatera (ITERA)**.

### Visualisasi Utama (`codeR_9_RB.Rmd`)
1. **Tren Pertumbuhan UMP Sumbagsel (2002–2022):** Line plot historis menggunakan `ggplot2` (`geom_line()` + `geom_point()`).
2. **Disparitas Garis Kemiskinan Kota vs Desa:** *Notched boxplot* menggunakan `ggplot2` (`geom_boxplot(notch = TRUE)`).
3. **Struktur Pengeluaran Makanan vs Non-Makanan (2022):** *Grouped faceted barplot* menggunakan `ggplot2` (`geom_bar()` + `facet_wrap(~ daerah)`).
4. **Korelasi Antar Indikator Kesejahteraan (2015–2022):** Matriks *scatterplot* `pairs()` (Base R Graphics) dengan panel diagonal kurva densitas poligon dan koefisien korelasi Pearson.

---

## Struktur Direktori

```text
TUBES/
├── codeR_9_RB.Rmd                        # Script R Markdown utama (wrangling & visualisasi)
├── Laporan_9_RB.pdf                      # Laporan akhir Tugas Besar
├── Poster_9_RB.pdf                       # Poster ilmiah (ukuran A2)
├── PPT_9_RB.pptx                         # Slide presentasi
├── Video_9_RB.mp4                        # Video pemaparan Tugas Besar
├── README.md                             # Dokumentasi repositori ini
└── data/
    ├── minUpah.csv                       # Data Upah Minimum Provinsi (2002–2022)
    ├── rataRataUpah.csv                  # Data rata-rata upah pekerja per jam (2015–2022)
    ├── garisKemiskinan.csv               # Data Garis Kemiskinan kota & desa (2013–2022)
    ├── pengeluaran.csv                   # Data pengeluaran per kapita sebulan (2007–2022)
    └── Hasil Wrangling/
        └── gabungan_sumbagsel.csv        # Dataset terintegrasi 5 provinsi Sumbagsel (2015–2022)
```

---

## Cara Menjalankan Kode R

1. Clone atau unduh repositori ini, lalu buka [`codeR_9_RB.Rmd`](./codeR_9_RB.Rmd) menggunakan **RStudio** (pastikan *working directory* mengarah ke folder utama repositori).
2. Pastikan paket R yang dibutuhkan sudah terpasang:
   ```r
   install.packages(c("tibble", "dplyr", "ggplot2"))
   ```
3. Klik tombol **Knit** (atau tekan `Ctrl + Shift + K`) pada RStudio untuk menjalankan seluruh analisis dan merender hasil visualisasi ke dokumen HTML.
