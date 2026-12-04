# Capstone Data Wrangling — Kasus 20: Hutan, Lahan, dan Lingkungan

**Tim MBG : Memang Banyak tuGas** — Program Studi Sains Data ITERA (Data Science Workbench, Semester Ganjil 2026).

Repositori ini membangun *pipeline* data yang dapat direproduksi dari data mentah multi-sumber (**Bronze**) menjadi tabel **Silver** yang terstandardisasi dan ber-provenans, tabel **Gold** siap analisis (panel provinsi panjang/lebar, tabel nasional, rekonsiliasi), basis data relasional **DuckDB**, hingga validasi otomatis untuk **Kasus 20: Hutan, lahan, dan lingkungan**.

---

## Pertanyaan yang Dijawab

1. Bagaimana kondisi dan tren indikator hutan, lahan kritis, status kawasan hutan, dan enam komponen Indeks Kualitas Lingkungan Hidup (IKLH) di **38 provinsi Indonesia**?
2. Masalah kualitas data apa saja yang terdapat pada data mentah (sel kosong struktural akibat pemekaran wilayah, galat input, patahan seri, perbedaan satuan, hingga salah kode SDG pada katalog), dan bagaimana menanganinya secara teraudit tanpa mengarang angka?
3. Bagaimana perbandingan seri nasional BPS/KLHK dengan seri pembanding internasional World Bank (WDI/FAO), serta apa penyebab selisih antar-sumber?

---

## Sumber Data (Bronze)

Seluruh data mentah berjumlah **13 berkas** yang diverifikasi integritasnya menggunakan hash SHA-256 terhadap `data/raw/MANIFEST.csv`:

| Sumber | Snapshot | Seri / Isi | Format Mentah |
|---|---|---|---|
| **BPS** (Badan Pusat Statistik / KLHK) | 17 Oktober 2026 | • `tabel:sdg15_tutupan_hutan:luas_ribu_ha` (luas penutupan lahan, ribu ha)<br>• `tabel:sdg15_tutupan_hutan:persen` (persentase tutupan hutan)<br>• `var1304` (luas penutupan lahan menurut status kawasan)<br>• `var588` (luas lahan kritis & sangat kritis)<br>• `var2532` (6 komponen Indeks Kualitas Lingkungan Hidup / IKLH) | 4 CSV, 4 JSON WebAPI/HTML statis, 1 `manifest_asal.json` |
| **World Bank (WDI)** | 20 Oktober 2026 | • `AG.LND.FRST.K2` (Forest area, km²)<br>• `AG.LND.FRST.ZS` (Forest area, % of land area)<br>• `EN.ATM.PM25.MC.M3` (PM2.5 air pollution, µg/m³) | 1 JSON data Indonesia (`kelompok-01-hal-01.json`), 3 JSON metadata |

---

## Alur Pipeline (Bronze → Silver → Gold → SQL → Rekonsiliasi → Validasi)

Seluruh alur dieksekusi dalam satu perintah `python pipeline.py`:

```text
Bronze (data/raw/, 13 berkas + verifikasi MANIFEST SHA-256)
  │
  ▼  1. Ekstraksi (src/ekstraksi/)
     Membaca berkas BPS & WDI beserta metadata lineage (_berkas_raw, _sha256_raw)
  │
  ▼  2. Silver (src/silver/) ──▶ data/silver/silver.parquet (3.940 baris BPS, 5 seri)
     Penyeragaman skema, satuan (hektar -> ribu_hektar), wilayah (38 provinsi 2025 + 9999),
     kode rincian baku, serta audit profil/kelengkapan/klasifikasi anomali (src/analisis/)
  │
  ▼  3. Gold (src/gold/pilih.py, lebar.py, nasional.py)
     • data/gold/panel.parquet & panel_provinsi.parquet (2.616 baris, 12 indikator, penanda kualitas terbawa)
     • data/gold/panel_lebar.parquet (474 baris provinsi × tahun) & kamus_indikator.parquet
     • data/gold/nasional.parquet (184 baris nasional BPS + WDI, 8 seri, tahun 1990–2025)
  │
  ▼  4. Penyimpanan SQL (src/gold/muat_sql.py) ──▶ data/gold/gudang.duckdb
     Memuat tabel relasional (seri, silver, gold_panel, gold_nasional, rekonsiliasi)
     dengan Primary Key, Foreign Key, CHECK constraint, dan tabel dokumen_mentah (9 JSON)
  │
  ▼  5. Rekonsiliasi (src/gold/rekonsiliasi.py) ──▶ data/gold/rekonsiliasi.parquet (36 baris)
     Menyandingkan 4 pasangan (P1–P4), menghitung selisih (utama − pembanding) & selisih relatif,
     serta melabeli setiap baris dengan kategori baku dan penjelasannya
  │
  ▼  6. Validasi Otomatis (src/validasi/) ──▶ reports/validasi.md
     Menjalankan 17 aturan keras & peringatan pada Silver (9 aturan) dan Gold (8 aturan)
```

---

## Temuan Utama

- **Galat input blok tahun 2020 tertukar antarprovinsi:** Ditemukan 25 provinsi pada tabel tutupan hutan tahun 2020 memiliki nilai hutan/non-hutan/persen yang bergeser antarprovinsi. Hal ini dibuktikan secara matematis lewat siklus tertutup (`hutan + non_hutan = total` dan `persen = luas / total`) dan dikoreksi di Gold sambil menyimpan `nilai_asal` (**103 perbaikan galat** diterapkan di panel, penanda terbawa tanpa menghilangkan nilai asli).
- **Celah panel didominasi alasan struktural, bukan *missing* murni:** Dari 4.370 sel grid (38 provinsi × periode terbit × rincian BPS), terdapat 545 sel kosong yang terdiri atas **334 `belum_ada`** (pemekaran Kalimantan Utara dan 4 provinsi baru Papua), **156 `di_luar_cakupan`** (komponen air laut/gambut pada provinsi tanpa wilayah laut/gambut), **50 `digabung_induk`** (Kaltara digabung dengan Kaltim di rilis BPS), dan hanya **5 sel `missing`** sebenarnya.
- **Koreksi katalog SDG:** `var1304` pada katalog sumber tercatat sebagai SDG 15.3.1 padahal mengukur tutupan kawasan hutan (15.1.1); `var2532` (IKLH 6 komponen) tercatat 11.6.2 padahal 11.6.2 hanya spesifik kualitas udara perkotaan (dirujuk ke Tujuan 15).
- **Rekonsiliasi BPS vs WDI tetap menampilkan selisih apa adanya:**
  - **P1 (Luas hutan: BPS vs WDI `AG.LND.FRST.K2`)** & **P2 (Persen hutan: BPS vs WDI `AG.LND.FRST.ZS`)**: setelah satuan diseragamkan (`1 km² = 0,1 ribu ha`), median selisih relatif masing-masing **0,38%** (rentang −1,91% s.d. +0,51%) dan **0,83%** (rentang −1,94% s.d. +1,23%), berstatus **definisi berbeda** (kelas tutupan lahan berhutan KLHK vs kriteria kanopi FAO ≥ 5 m tanpa perkebunan; penyebut luas penutupan lahan vs luas daratan).
  - **P3 (IKU `var2532` vs PM2.5 `EN.ATM.PM25.MC.M3`)**: pasangan konteks karena arah skalanya berlawanan (IKU tinggi = baik, PM2.5 tinggi = buruk).
  - **P4 (Kawasan hutan `var1304` vs tabel statis tutupan hutan)**: keduanya bersumber dari rekalkulasi KLHK sehingga pada 6 tahun yang beririsan (2014–2018, 2023) selisihnya **0,00** (*tidak berselisih*).
- **Validasi menyeluruh:** Dari 17 aturan validasi (9 Silver, 8 Gold & rekonsiliasi), **16 aturan LOLOS**, **0 GAGAL**, dan **1 PERINGATAN** terduga (deteksi anomali 2020 pada data Silver sebelum koreksi Gold).

---

## Struktur Folder

```text
unduh_data.py              unduh paket data mentah Kasus 20 dan verifikasi sha256
pipeline.py                satu perintah reproduksi: ekstraksi -> silver -> gold -> validasi
requirements.txt           daftar dependensi Python yang dipatok
log-keputusan.csv          log audit seluruh keputusan wrangling (K-001 s.d. K-045)
AI_LOG.md                  catatan jujur pemakaian alat AI oleh seluruh anggota tim
src/
  common/                  skema minimal Silver, manifest sha256, dan pencatat metrik
  ekstraksi/               pembaca sumber mentah (BPS CSV/JSON/HTML, WDI JSON)
  analisis/                profil seri, grid kelengkapan panel, klasifikasi anomali
  silver/                  transformasi dan standardisasi ke Silver
  gold/                    pemilihan Gold, panel lebar, nasional, SQL DuckDB, rekonsiliasi
  validasi/                9 aturan Silver + 8 aturan Gold & rekonsiliasi
data/
  silver/                  tabel Silver tervalidasi (silver.parquet, silver_bersih.parquet)
  gold/                    tabel Gold (panel, panel_lebar, nasional, rekonsiliasi, kamus_indikator)
docs/data-dictionary.md    kamus data Silver dan seluruh tabel Gold + contoh lineage
reports/
  tim.md                   laporan akhir tim (6 bagian)
  individu/<nim>.md        laporan perorangan masing-masing anggota tim
  validasi.md              hasil otomatis 17 aturan validasi
  basis-data.md            perbandingan DuckDB relasional vs dokumen JSON
  rekonsiliasi.md          rincian 36 baris tabel rekonsiliasi P1–P4
results/<nim>/metrics.json bukti metrik terverifikasi tiap anggota
sprint/                    catatan kerja dan Sprint Goal tiap sprint
```

---

## Anggota Tim

| Nama | NIM | Komponen | Tugas Sampingan |
|---|---|---|---|
| Hasan Nur Ramadhan | `124450013` | Validasi dan dokumentasi | Koordinator |
| Dwi Rahma Fitriani | `124450084` | Ekstraksi dan lineage | Penjaga Data & Evaluasi |
| Farhanah Hadaya Fatin | `124450026` | Transformasi dan panel | Reproduksi & Demo |
| Melva Shaprina Febrianti | `124450087` | Integrasi, penyimpanan, dan skala | Analis Utama |
| Raisya Izzati Harira | `124450122` | Profil dan pembersihan | Integrator |

---

## Tautan Laporan dan Dokumentasi

- **Laporan Akhir Tim:** [`reports/tim.md`](reports/tim.md)
- **Laporan Perorangan:** [`reports/individu/`](reports/individu/) (`124450013.md`, dan masing-masing anggota)
- **Log Pemakaian AI:** [`AI_LOG.md`](AI_LOG.md)
- **Log Keputusan Wrangling:** [`log-keputusan.csv`](log-keputusan.csv)
- **Kamus Data (Silver & Gold):** [`docs/data-dictionary.md`](docs/data-dictionary.md)
- **Hasil Validasi Otomatis:** [`reports/validasi.md`](reports/validasi.md)
- **Laporan Basis Data SQL & Rekonsiliasi:** [`reports/basis-data.md`](reports/basis-data.md), [`reports/rekonsiliasi.md`](reports/rekonsiliasi.md), [`reports/panel-gold.md`](reports/panel-gold.md)

---

## Cara menjalankan ulang

Jalankan perintah berikut dari direktori kosong (klon bersih) untuk mengunduh data mentah, membangun ulang seluruh tabel Silver, Gold, basis data DuckDB, dan memverifikasi skema secara otomatis:

```bash
git clone https://github.com/hasanramadhan-forafk/capstone-dw-kelompok-20.git && cd capstone-dw-kelompok-20
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python unduh_data.py --kasus 20
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

---

## Lisensi

Kode starter berlisensi MIT (`LICENSE`). Data mentah dan basis data turunan tunduk pada ketentuan sumber (BPS, World Bank WDI) dengan lisensi ODbL 1.0 setelah pengunduhan (`data/LISENSI.md`).
