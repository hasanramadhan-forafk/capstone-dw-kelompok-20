<div align="center">

# Hutan, Lahan, dan Kualitas Lingkungan Indonesia: Capstone Data Wrangling (Kasus 20)

Tim **MBG: Memang Banyak tuGas** · Kelompok 20 · Mata Kuliah Data Wrangling, Program Studi Sains Data ITERA

[![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![pandas](https://img.shields.io/badge/pandas-2.2%2B-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![DuckDB](https://img.shields.io/badge/DuckDB-1.0%2B-FFF000?style=flat-square&logo=duckdb&logoColor=black)](https://duckdb.org/)
[![SDG](https://img.shields.io/badge/SDG-11%20%26%2015-4C9F38?style=flat-square)](https://sdgs.un.org/goals)
[![Validasi](https://img.shields.io/badge/Validasi-16%2F17%20Lolos-2ea44f?style=flat-square)](reports/validasi.md)
[![Lisensi](https://img.shields.io/badge/Lisensi-MIT%20%7C%20ODbL%201.0-0969DA?style=flat-square)](LICENSE)

</div>

> Pipeline yang dapat dijalankan ulang dari data mentah BPS dan World Bank (WDI) sampai tabel Silver, panel Gold, basis data SQL, dan tabel rekonsiliasi, lengkap dengan lineage ke berkas mentah dan log setiap keputusan wrangling.

**Navigasi cepat:** [Pertanyaan yang dijawab](#pertanyaan-yang-dijawab) · [Sumber data](#sumber-data) · [Alur data](#alur-data) · [Temuan utama](#temuan-utama) · [Struktur folder](#struktur-folder) · [Anggota tim](#anggota-tim) · [Dokumen proyek](#dokumen-proyek) · [Cara menjalankan ulang](#cara-menjalankan-ulang) · [Lisensi dan atribusi](#lisensi-dan-atribusi)

---

## Pertanyaan yang dijawab

> Seberapa dapat dipercaya data BPS tentang tutupan hutan, lahan kritis, dan kualitas lingkungan per provinsi (2014 sampai 2023) setelah dirapikan menjadi panel yang dapat ditelusuri ke berkas mentahnya, dan seberapa jauh angka nasionalnya sejalan dengan pembanding dari World Bank?

Kasus ini terkait SDG 11 dan 15 (kasus 20 pada paket data capstone).

---

## Sumber data

| Sumber | Seri | Keterangan |
|---|---|---|
| **BPS (tabel TPB)** | `tabel:sdg15_tutupan_hutan` (luas dan persen), `var1304`, `var588`, `var2532` | Tutupan hutan, kawasan hutan, lahan kritis, dan komponen Indeks Kualitas Lingkungan Hidup (IKLH) per provinsi |
| **World Bank WDI** | `AG.LND.FRST.ZS`, `AG.LND.FRST.K2`, `EN.ATM.PM25.MC.M3` | Pembanding nasional: luas hutan (persen dan km persegi) dan PM2.5 |

Data diunduh dari sumbernya pada 17 sampai 20 Oktober 2026 (lapis Bronze, 13 berkas) dan diperiksa dengan sha256 terhadap `MANIFEST.csv`. Atribusi: `"Sumber: Badan Pusat Statistik"` dan `"Sumber: World Bank, World Development Indicators"` (CC BY 4.0).

---

## Alur data

```text
Bronze (data/raw, 13 berkas, sha256)
   │
   ▼ Silver        (data/silver, 3.940 baris, 5 seri, lineage _berkas_raw dan _sha256_raw)
   │
   ▼ Gold          (data/gold: panel provinsi 2.616 baris, panel lebar 474 baris x 12 indikator, tabel nasional 184 baris)
   │
   ▼ SQL           (DuckDB: silver, gold_panel, gold_nasional, rekonsiliasi)
   │
   ▼ Rekonsiliasi  (BPS vs WDI, 36 baris, kategori selisih baku)
   │
   ▼ Validasi      (17 aturan: 16 lolos, 1 peringatan)
```

- Satuan diseragamkan per indikator (ribu hektar, persen, tanpa satuan untuk indeks); nilai asli dan penanda koreksi tetap tersimpan.
- Setiap sel Gold dapat ditelusuri ke baris Silver asalnya, dan setiap baris Silver ke berkas mentahnya.
- Enam komponen IKLH disimpan terpisah, tidak dirata-rata menjadi indeks baru karena tidak ada bobot resmi.

---

## Temuan utama

- **Celah panel bersifat struktural.** Dari 4.370 sel grid (38 provinsi x periode x rincian), 545 kosong. Sebanyak 540 di antaranya struktural (334 provinsi belum ada sebelum pemekaran, 156 di luar cakupan seri, 50 digabung provinsi induk), dan hanya 5 sel yang benar-benar hilang. Tidak ada yang diimputasi.
- **Galat input sistematis.** Blok nilai tahun 2020 pada tabel tutupan hutan tertukar di 25 provinsi (100 baris dikoreksi, terbukti lewat identitas jumlah rincian dan persentase); total DI Yogyakarta 2016 bernilai 10 kali jumlah komponennya dan dikoreksi.
- **Pemekaran provinsi.** Kalimantan Utara tidak punya nilai pada 2014 sampai 2020 (35 baris tidak masuk Silver), dan sumber menandai Kalimantan Timur 2014 sampai 2022 sebagai gabungan Kaltim dan Kaltara.
- **Satuan diseragamkan.** Lahan kritis (hektar) menjadi ribu hektar, dan luas hutan WDI (km persegi) dikali 0,1 menjadi ribu hektar agar sebanding dengan seri BPS.
- **Rekonsiliasi BPS vs WDI** (36 baris, empat pasangan). Selisih dihitung pada 26 baris dengan median selisih relatif mutlak 0,29% (0,50% bila hanya P1 dan P2); selisih terbesar jatuh pada 2018 (-1,91% pada luas dan -1,94% pada persentase hutan), tahun ketika nilai BPS paling rendah dalam deretnya.
  - **P1**, luas hutan nasional (2014 sampai 2023): median 0,38%; sembilan tahun berkategori definisi berbeda (BPS memakai kelas penutupan lahan KLHK, WDI memakai definisi FAO) dan satu tahun tidak berselisih.
  - **P2**, persentase hutan: median 0,83%; seluruh 10 tahun berkategori definisi berbeda karena penyebutnya berbeda (penutupan lahan vs luas daratan).
  - **P3**, indeks kualitas udara vs PM2,5: hanya pasangan konteks (skala berlawanan), selisih tidak dihitung.
  - **P4**, kawasan hutan vs tutupan hutan (dua tabel KLHK): sama persis pada 6 tahun, dan 4 tahun tanpa pasangan.
  - Pola ini sejalan dengan perbedaan definisi tetapi tidak membuktikannya; pengaruh perbedaan rilis (vintage) WDI diuji di tahap skala.
- **Validasi otomatis:** 17 aturan, 16 lolos, 0 gagal, 1 peringatan (`deteksi_anomali_2020`, 26 baris).

> Rincian lengkap ada di [laporan tim](reports/tim.md) dan [`log-keputusan.csv`](log-keputusan.csv).

---

## Struktur folder

```text
capstone-dw-kelompok-20/
├── unduh_data.py            # unduh paket data kasus dan periksa sha256
├── pipeline.py              # satu perintah: ekstraksi -> silver -> gold -> validasi
├── requirements.txt         # dependensi Python
├── log-keputusan.csv        # setiap keputusan wrangling beserta alternatif yang ditolak
├── AI_LOG.md                # catatan pemakaian AI
├── src/
│   ├── common/              # pemeriksa skema, manifest (lineage), penulis metrics (milik dosen)
│   ├── ekstraksi/           # pembaca setiap format mentah
│   ├── silver/              # transformasi ke tabel Silver
│   ├── gold/                # panel Gold, tabel nasional, rekonsiliasi, pemuatan SQL
│   └── validasi/            # aturan validasi Silver dan Gold
├── data/
│   ├── silver/              # keluaran Silver (data/raw tidak di-commit)
│   └── gold/                # keluaran Gold (data/raw tidak di-commit)
├── docs/                    # data dictionary
├── reports/                 # laporan tim, validasi, basis data, rekonsiliasi, gambar dan tabel profil
├── results/<nim>/           # metrics.json tiap anggota
└── sprint/                  # log sprint tiap anggota
```

---

## Anggota tim

| NIM | Nama | Komponen | Tugas sampingan |
|:---:|---|---|---|
| `124450013` | Hasan Nur Ramadhan | Validasi dan dokumentasi | Koordinator |
| `124450084` | Dwi Rahma Fitriani | Ekstraksi dan lineage | Penjaga Data dan Evaluasi |
| `124450026` | Farhanah Hadaya Fatin | Transformasi dan panel | Reproduksi dan Demo |
| `124450087` | Melva Shaprina Febrianti | Integrasi, penyimpanan, dan skala | Analis Utama |
| `124450122` | Raisya Izzati Harira | Profil dan pembersihan | Integrator |

---

## Dokumen proyek

| Dokumen | Tautan |
|---|---|
| Laporan tim | [`reports/tim.md`](reports/tim.md) |
| Validasi, basis data, dan rekonsiliasi | [`reports/validasi.md`](reports/validasi.md), [`reports/basis-data.md`](reports/basis-data.md), [`reports/rekonsiliasi.md`](reports/rekonsiliasi.md) |
| Kamus data | [`docs/data-dictionary.md`](docs/data-dictionary.md) |
| Log keputusan | [`log-keputusan.csv`](log-keputusan.csv) |
| Catatan pemakaian AI | [`AI_LOG.md`](AI_LOG.md) |

---

## Cara menjalankan ulang

Perlu Python 3 dan koneksi internet. Diuji dari klon bersih; waktu `python pipeline.py` sekitar **19.7263182 detik** di laptop Acer.

```bash
git clone https://github.com/hasanramadhan-forafk/capstone-dw-kelompok-20.git && cd capstone-dw-kelompok-20
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python unduh_data.py --kasus 20
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

> Di Windows PowerShell, aktifkan venv dengan `.\.venv\Scripts\Activate.ps1`. Pipeline menulis ulang Silver, Gold, dan basis data DuckDB, lalu menjalankan validasi. Hasilnya harus sama dengan yang di-commit.

---

## Lisensi dan atribusi

Kode: MIT. Data berasal dari BPS dan World Bank (WDI, CC BY 4.0); basis data turunan yang diterbitkan memakai ODbL 1.0 dengan atribusi kepada BPS dan World Bank.
