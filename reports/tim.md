# Laporan tim — MBG : Memang Banyak tuGas, kasus 20 Hutan, lahan, dan lingkungan

## Ringkasan

Kasus 20 (**Hutan, lahan, dan lingkungan**) mengintegrasikan lima seri utama BPS/KLHK — luas penutupan lahan hutan/non-hutan (`tabel:sdg15_tutupan_hutan:luas_ribu_ha`), persentase tutupan hutan (`tabel:sdg15_tutupan_hutan:persen`), penutupan lahan menurut status kawasan (`var1304`), luas lahan kritis (`var588`), dan enam komponen Indeks Kualitas Lingkungan Hidup / IKLH (`var2532`) — ke dalam 3.940 baris tabel Silver terstandardisasi, 2.616 baris panel Gold provinsi (474 baris panel lebar, 12 indikator), dan 184 baris tabel nasional bersama tiga seri pembanding World Bank WDI (`AG.LND.FRST.K2`, `AG.LND.FRST.ZS`, dan `EN.ATM.PM25.MC.M3`), yang seluruhnya dimuat ke basis data relasional DuckDB (`data/gold/gudang.duckdb`) dan disandingkan ke dalam 36 baris tabel rekonsiliasi (`reports/rekonsiliasi.md`). Temuan utama tentang kualitas data adalah terdeteksinya galat input sistematis berupa blok nilai tahun 2020 pada tabel tutupan hutan yang tertukar di 25 provinsi — terbukti secara matematis lewat siklus tertutup identitas penjumlahan dan persentase — serta fakta bahwa 99,1% celah kekosongan panel provinsi (540 dari 545 sel) bersifat struktural akibat pemekaran provinsi dan cakupan geografis, bukan data hilang (*missing*) murni.

## Data dan lineage

Sebanyak **13 berkas mentah** yang tercatat pada `data/raw/MANIFEST.csv` diekstraksi dan diverifikasi nilai hash SHA-256 miliknya secara otomatis pada awal `python pipeline.py` tanpa intervensi manual:

- **BPS (snapshot 17 Oktober 2026 — 9 berkas):** 4 berkas CSV (`sdg15_tutupan_hutan.csv`, `sdg15_lahan_kritis.csv`, `sdg15_tutupan_kawasan.csv`, `sdg15_iklh.csv`), 4 berkas JSON (`json/sdg15_tutupan_hutan.json` berformat tabel HTML tersemat dan 3 JSON WebAPI dinamis), serta 1 berkas `manifest_asal.json`.
- **World Bank WDI (snapshot 20 Oktober 2026 — 4 berkas):** 1 berkas data JSON (`kelompok-01-hal-01.json`) memuat 60 seri indikator Indonesia untuk periode 1990–2025, serta 3 berkas JSON metadata indikator dan sumber (`sumber2_indikator.json`, `sumber46_indikator.json`, `daftar_sumber.json`).

**Pembentukan kolom lineage (`_berkas_raw` dan `_sha256_raw`):**

1. Kolom `_berkas_raw` diisi jalur relatif berkas terhadap `data/raw/` dengan pemisah `/` (misalnya `bps/2026-10-17/sdg15_iklh.csv` atau `wdi/2026-10-20/data/kelompok-01-hal-01.json`).
2. Kolom `_sha256_raw` tidak pernah ditulis tangan, melainkan diambil secara terprogram melalui fungsi `src.common.manifest.sha256_raw()` yang memetakan nama `_berkas_raw` ke digest SHA-256 di `data/raw/MANIFEST.csv`.
3. Sebelum ekstraksi dimulai, `src.common.manifest.periksa()` menghitung ulang SHA-256 seluruh 13 berkas fisik di `data/raw/` terhadap `MANIFEST.csv` dan menghentikan eksekusi bila ada satu pun berkas yang berubah atau hilang.
4. Pada lapis Gold (`panel.parquet` dan `nasional.parquet`), kedua kolom lineage tetap dibawa sehingga setiap sel terisi dapat ditelusuri kembali ke baris Silver hingga berkas mentah asalnya.

### Penyimpanan Basis Data (Tabel Relasional vs Dokumen)

Lapis Silver (`seri`, `silver`) dan Gold (`gold_panel`, `gold_nasional`, `rekonsiliasi`) dimuat ulang setiap kali `python pipeline.py` dijalankan ke basis data **DuckDB** (`data/gold/gudang.duckdb`, ukuran 4,73 MB, tidak di-commit karena dibangun ulang oleh pipeline) berdasarkan DDL di `src/gold/silver.sql` dan `src/gold/gold.sql`, dengan verifikasi jumlah baris yang sama persis terhadap berkas Parquet-nya.

- **Mengapa DuckDB:** Beroperasi dalam satu berkas lokal tanpa server (*serverless*) sehingga setiap anggota dan pemeriksa cukup menjalankan `python pipeline.py`, mendukung kueri analitik kolumnar (agregasi, *pivot*, *join*) dengan cepat, serta terintegrasi langsung dengan format Parquet.
- **Tabel Relasional vs Dokumen JSON:** Berkas respons mentah BPS dan WDI disimpan apa adanya pada tabel `dokumen_mentah` (`isi JSON`, 9 berkas) sebagai pembanding dan arsip lapis Bronze (hasil uji kueri di `reports/basis-data.md`: tabel Silver 1,11–5,35 ms vs penguraian JSON 4,99–27,17 ms pada pertanyaan `var1304`). Pendekatan **dokumen** menjaga struktur bersarang asli (`var`, `vervar`, `turvar`), namun rumit diurai saat agregasi dan tidak dapat menegakkan keunikan tingkat sel. Sebaliknya, **tabel relasional** cocok untuk Silver dan Gold karena analisis selalu berdimensi `seri × wilayah × periode × rincian`, serta memungkinkan penegakan kunci primer komposit (uji PK pada `gold_panel` terbukti menolak baris kembar dengan `ConstraintException`), *foreign key* ke `seri`, dan batasan `CHECK` pada wilayah, status sel, kategori rekonsiliasi, serta konsistensi selisih.

## Masalah data dan penanganannya

Seluruh masalah kualitas data—mencakup *missing*, *outlier*/galat input, patahan seri, duplikat, format/satuan, dan wilayah—serta pembakuan Gold, rekonsiliasi, dan validasi tercatat berurutan di `log-keputusan.csv` (`K-002` s.d. `K-045`):

| Masalah (Kategori) | Bukti | Keputusan | Alternatif yang ditolak | Baris terdampak | Id log |
|---|---|---|---|---:|---|
| **Missing** (celah panel grid) | Dari 4.370 sel grid (38 provinsi × periode terbit × rincian): 334 belum dimekarkan, 156 luar cakupan, 50 digabung induk, hanya 5 sel kosong murni (`var588` & `var2532`) | Klasifikasi `belum_ada`, `di_luar_cakupan`, `digabung_induk`, dan `missing`; nilai kosong tidak masuk Silver (`K-006`, `K-011`) dan tidak diimputasi; nilai kosong WDI (93 sel) juga dilewati | Mengisi angka 0, menginterpolasi, atau menyalin dari provinsi induk sehingga mengarang data | 545 sel grid; 35 baris BPS & 93 baris WDI dilewati | K-006, K-011, K-013, K-014, K-015, K-016, K-017, K-039 |
| **Outlier & galat input** (blok 2020 tertukar) | Pada `tabel:sdg15_tutupan_hutan` tahun 2020, 25 provinsi melanggar identitas `hutan + non_hutan = total` dan `persen = luas / total` karena nilai tergeser antarprovinsi | Siklus tertutup (*closed-cycle matching*): blok nilai 2020 dikembalikan ke provinsi pemilik sah di Gold sambil menyimpan `nilai_asal` | Membiarkan atau menghapus seluruh data tahun 2020, atau memaksa perbaikan langsung di Silver tanpa jejak asal | 100 baris diperbaiki (26 baris terdeteksi saat pivot validasi Silver) | K-019, K-024 |
| **Outlier & galat input** (total 10x & persen) | DI Yogyakarta 2016 total 10× lipat jumlah rincian; satu baris `persen` melanggar `hutan + non_hutan = 100%`; Bali 2018 selisih pembulatan 0,3 (`567,2` vs `566,9`) | Nilai DIY 2016 (`A2`) dan pelanggaran persen dengan bukti luas/total (`A3`) dikoreksi; pembulatan Bali 2018 & 26 lonjakan tanpa bukti independen hanya ditandai tanpa diubah | Menghapus nilai atau menginterpolasi seluruh 725 calon anomali secara membabi buta | 2 (A2), 1 (A3), 1 (pembulatan), 26 (dugaan), 725 calon diklasifikasi | K-023, K-025, K-026, K-028, K-029 |
| **Patahan seri** (pemekaran wilayah) | Perubahan cakupan Kaltim–Kaltara dan pemekaran 4 provinsi baru Papua pada tahun 2022–2023 menimbulkan lonjakan struktural | Ditandai sebagai `patahan` dan dibawa sebagai penanda kolom ke Gold tanpa meluruskan deret | Menyetel ulang deret secara artifisial agar terlihat mulus | 31 | K-027, K-038 |
| **Duplikat** & ganda snapshot/format | JSON dan CSV BPS berisi salinan observasi yang sama; kunci Silver mencakup `_berkas_raw` sehingga berisiko terhitung ganda bila keduanya dimuat | Silver hanya membaca CSV BPS (`K-010`); kunci komposit `sumber + seri + wilayah + periode + rincian` membedakan salinan sama vs revisi antar-snapshot (dipakai snapshot terbaru) | Memuat CSV dan JSON sekaligus ke Silver, atau merata-ratakan angka yang berbeda antar-rilis | 3.940 (CSV dipilih); 0 duplikat salah | K-010, K-022, K-032, K-033 |
| **Format** (satuan, rincian, periode, SDG) | `var588` bersatuan hektar sedangkan seri lain ribu ha; label 'Jumlah' tidak konsisten; satuan IKLH kosong; katalog `var1304` tertulis 15.3.1 & `var2532` 11.6.2 | `var588` dibagi 1.000 ke `ribu_hektar`; 'Jumlah' dibakukan menjadi `total`; nama rincian pakai `turvar_id`; satuan IKLH ditulis `tidak_ada` (6 komponen dipisah); kode SDG diralat (`var1304` → `15.1.1`, `var2532` → `15`); WDI `km2` × 0,1 di Gold | Membiarkan satuan/label beragam di Silver atau memaksa rata-rata 6 komponen IKLH menjadi satu indeks | 399 (`var588`), 689 (`total`), 2.205 (`turvar_id`), 1.179 (`var2532`/SDG), 3.940 (periode) | K-002, K-003, K-004, K-005, K-009, K-012, K-018, K-020, K-035, K-037, K-041, K-044 |
| **Wilayah** (pemetaan 38 provinsi & 9999) | Tabel statis tutupan hutan hanya memuat nama provinsi tanpa kode; Kaltim 2014–2022 mencakup Kaltara; baris nasional (`9999`) bercampur dengan provinsi | Kode wilayah dipetakan dari kamus nama–kode BPS 38 provinsi 2025; Kaltim 2014–2022 ditandai; baris Indonesia (`9999`) dipisah ke tabel `nasional.parquet` | Mengetik kode wilayah secara manual atau membuang/membagi paksa angka gabungan Kaltim–Kaltara | 1.735 (pemetaan), 45 (Kaltim), 115 (kode 9999) | K-007, K-008, K-021 |
| **Transformasi Gold, SQL & Validasi** | Pembentukan panel panjang/lebar tanpa rata-rata tersembunyi, pemuatan SQL berbatasan ketat, rekonsiliasi 4 pasangan, serta validasi dua lapis | Rincian turunan tetap di Silver; panel lebar pakai `pivot` ketat; 6 tabel dimuat ke DuckDB; kategori rekonsiliasi baku P1–P4; `deteksi_anomali_2020` jadi `peringatan` di Silver sementara 8 aturan Gold keras | Pakai `pivot_table` yang merata-ratakan duplikat diam-diam, menyimpan Gold hanya Parquet tanpa DDL CHECK, atau menggagalkan pipeline pada peringatan 2020 Silver | 1.245 (hanya Silver), 474 (lebar), 2.836 (SQL Gold), 36 (rekon), 26 (peringatan 2020) | K-030, K-031, K-034, K-036, K-040, K-042, K-043, K-045 |

### Rangkuman Temuan Kualitas Data

1. **Celah Panel (Missing vs Struktural)**:
   Dari total 4.370 sel grid (38 provinsi × periode terbit × rincian), terdapat 3.825 sel terisi dan 545 sel kosong. Celah panel didominasi faktor struktural: **334 sel `belum_ada`** (4 provinsi baru Papua sebelum 2023 dan Kaltara sebelum 2012), **156 sel `di_luar_cakupan`** (rincian air laut/gambut yang memang tidak dimiliki provinsi tanpa laut/gambut), dan **50 sel `digabung_induk`** (Kaltara yang digabung dengan Kaltim pada rilis resmi BPS). Celah *missing* sebenarnya hanya ditemukan pada 5 sel (Kepulauan Riau pada `var588` 2006, Kalimantan Utara pada IKTL `var2532` 2019, dan Papua Tengah pada IKAL `var2532` 2023).
2. **Galat Input dan Anomali Sumber**:
   Sebanyak 725 calon anomali teridentifikasi dari deteksi ambang IQR dan loncatan deret waktu. Prinsip penanganan tim adalah *hanya galat input yang terbukti secara matematis oleh identitas independen yang diperbaiki; outlier asli dan patahan nyata dipertahankan*. Blok hutan/non-hutan/persen 2020 pada 25 provinsi yang tertukar berhasil dipulihkan via *closed-cycle matching*, galat faktor 10× pada DI Yogyakarta 2016 dikoreksi ke jumlah rincian, dan 26 dugaan lonjakan tanpa bukti independen tetap ditandai tanpa diubah.
3. **Patahan Seri dan Koreksi Katalog**:
   Patahan akibat pemekaran Kalimantan Utara dan pemekaran empat provinsi di Papua tahun 2022 ditandai sebagai batas segmen analitik (31 baris terdampak). Selain itu, kode SDG katalog yang salah dikoreksi (`var1304`: 15.3.1 → 15.1.1; `var2532`: 11.6.2 → Tujuan 15).

## Integrasi dan rekonsiliasi

Tabel nasional Gold (`data/gold/nasional.parquet`) memuat 184 baris dari 8 seri (1990–2025): seri utama nasional BPS dan tiga seri pembanding WDI, semuanya berwilayah 9999 dan bersatuan baku (K-037, K-039). Tabel rekonsiliasi (`data/gold/rekonsiliasi.parquet`, 36 baris; rincian per baris di `reports/rekonsiliasi.md`) menyandingkan empat pasangan pada periode beririsan. Selisih = nilai utama − nilai pembanding, dan selisih relatif dinyatakan dalam persen terhadap pembanding. Setiap baris membawa kategori dan penjelasan (tidak ada yang kosong). Periode yang hanya ada di satu sisi tetap tampil, dan tidak ada selisih yang dihapus atau dipaksa sama (K-043).

### Pasangan yang dibandingkan dan besar selisihnya

| Pasangan | Yang dibandingkan | Periode | Median selisih relatif | Rentang selisih | Kategori baris |
|---|---|---|---|---|---|
| P1 | Luas hutan nasional: BPS (`tabel:sdg15_tutupan_hutan:luas_ribu_ha`, ribu ha) vs WDI (`AG.LND.FRST.K2`, km² × 0,1) | 2014–2023, 10 berpasangan | 0,38% | −1,91% (2018) s.d. +0,51% (2014); −1.822,1 s.d. +483,0 ribu ha | definisi berbeda (9), tidak berselisih (1) |
| P2 | Persentase hutan: BPS (terhadap penutupan lahan) vs WDI (`AG.LND.FRST.ZS`, terhadap luas daratan) | 2014–2023, 10 berpasangan | 0,83% | −1,94% (2018) s.d. +1,23% (2022); −0,98 s.d. +0,62 poin persen | definisi berbeda (10) |
| P3 | Indeks kualitas udara (`var2532`, komponen IKU) vs PM2,5 (`EN.ATM.PM25.MC.M3`): pasangan konteks | 2019–2024, 5 berpasangan, 1 hanya sisi BPS (2024) | tidak dihitung | tidak dihitung | definisi berbeda (6) |
| P4 | Kawasan hutan (`var1304`, total) vs tutupan hutan (tabel statis, luas, total): dua tabel KLHK | 2014–2023, 6 berpasangan, 4 tanpa pasangan | 0,00% | 0,00 pada keenam tahun | tidak berselisih (6), tanpa pasangan (4) |

Pada 26 baris yang selisihnya dihitung (P1 10, P2 10, P4 6), median selisih relatif mutlak adalah **0,29%**. Angka itu tertarik ke bawah oleh enam selisih nol pada P4: untuk P1 dan P2 saja (20 baris) median-nya 0,50%, dan 8 dari 20 baris melewati 1% (P1: 2017–2019; P2: 2017–2019, 2022, 2023). Selisih terbesar jatuh pada 2018 di kedua pasangan (−1,91% dan −1,94%), yaitu tahun ketika nilai BPS paling rendah dalam deretnya (93.526,2 ribu ha; 49,8%). Deret WDI bergerak lebih sempit (95.027,9–95.806,3 ribu ha) daripada deret BPS (93.526,2–96.231,4 ribu ha). Pola ini sejalan dengan perbedaan definisi, tetapi tidak membuktikannya.

### Penjelasan tiap kategori

- **Definisi berbeda (25 baris: P1 9, P2 10, P3 6).** Kedua sisi mengukur hal yang berbeda menurut definisinya, sehingga selisih bukan galat salah satu sisi. P1: BPS memakai kelas penutupan lahan hutan menurut KLHK, WDI memakai definisi FAO (pohon setinggi ≥ 5 m, tanpa perkebunan); satuan sudah diseragamkan lebih dulu (1 km² = 0,1 ribu ha, K-044), jadi selisih bukan efek satuan. P2: penyebut BPS adalah jumlah luas penutupan lahan provinsi, penyebut WDI adalah luas daratan (`% of land area`). P3: IKU tinggi berarti udara baik, PM2,5 tinggi berarti buruk, dan skalanya berbeda (IKU 86,56–88,67 vs PM2,5 18,86–23,97 µg/m³ pada 2019–2023), maka kedua nilai hanya ditampilkan berdampingan dan selisihnya tidak dihitung (K-030). Pada 2024 hanya ada nilai IKU (90,13) karena seri PM2,5 di tabel nasional berakhir 2023; baris itu mengikuti kategori pasangan konteks.
- **Tidak berselisih (7 baris: P1 2020, P4 enam tahun).** Angka kedua sisi sama persis (selisih 0,00). P1 2020: 95.561,9 ribu ha di BPS dan WDI setelah konversi; hanya satu tahun, jadi kategori pasangan P1 tetap definisi berbeda. P4 2014–2018 dan 2023: total kawasan hutan `var1304` sama dengan luas tutupan hutan tabel statis (187.751,9 ribu ha pada 2014–2018; 187.938,7 pada 2023), sesuai dengan sumber yang sama (rekalkulasi KLHK). Di tingkat provinsi, total kedua tabel juga sama pada 209 pasangan provinsi-tahun (K-003).
- **Tanpa pasangan (4 baris: P4 2019–2022).** Periode yang nilainya ada di satu sisi saja: tabel statis memuat 187.751,9; 187.751,9; 187.679,1; dan 187.587,9 ribu ha, tetapi `var1304` tidak punya nilai nasional pada tahun itu (hanya 2014–2018 dan 2023). Sisi yang kosong tidak diisi atau diinterpolasi (K-039, K-043), jadi selisihnya tidak dihitung.
- Kategori baku lain (metode berbeda, vintage berbeda, cakupan berbeda, belum terjelaskan) tidak dipakai pada baris mana pun (0 baris).

### Keterbatasan

- Kategori ditetapkan dari bukti definisi di Sprint 1 (K-030), bukan dari besar selisihnya (K-043). Kemungkinan bahwa sebagian selisih P1 dan P2 berasal dari perbedaan rilis (vintage) WDI belum diuji; itu menunggu arsip rilis WDI pada tahap skala.
- Kategori baku pasangan P4 di `src/konfigurasi.py` masih `belum terjelaskan` (K-043), padahal seluruh selisih yang dihitung bernilai nol sehingga baris-barisnya berkategori tidak berselisih; tidak ada selisih P4 yang tersisa untuk dijelaskan.
- Perbandingan memakai total nasional, jadi koreksi blok 2020 antarprovinsi (K-024) tidak mengubah angka P1, P2, dan P4 (jumlah nasional tidak berubah).
- Periode pembanding di luar rentang tahun seri utama tidak ditulis (P1: 26 tahun, P2: 25 tahun, P3: 29 tahun), sedangkan seluruh periode seri utama tetap tampil termasuk yang tanpa pasangan. Nilai kosong WDI dilewati, tidak diisi (93 baris, K-039).

### Penelusuran angka

| Angka di bagian ini | Cara menarik ulang |
|---|---|
| 184 baris, 8 seri, 1990–2025 | `nasional.parquet`: `len`, `seri_kode.nunique()`, `tahun.min()/max()` |
| 36 baris, 4 pasangan, tidak ada kategori atau penjelasan kosong | `rekonsiliasi.parquet`: `len`, `pasangan_id.nunique()`, `kategori.isna()`, `penjelasan.isna()` |
| Baris per kategori (25, 7, 4) dan per pasangan | `rekonsiliasi.parquet`: `groupby(["pasangan_id", "kategori", "asal"]).size()` |
| Median, rentang, dan jumlah selisih > 1% | `rekonsiliasi.parquet`: `selisih_relatif.abs()` dan `selisih`, per `pasangan_id` (baris dengan nilai terisi) |
| Periode di luar rentang (26, 25, 29) | tahun pembanding di `nasional.parquet` dikurangi periode berpasangan di `rekonsiliasi.parquet` |
| Konversi km² → ribu ha, kategori pasangan, 209 pasangan, 93 baris WDI | `log-keputusan.csv`: K-044, K-043 dan K-030, K-003, K-039 |

## Validasi dan reproduksibilitas

Validasi otomatis dijalankan setiap kali `python pipeline.py` dieksekusi melalui `src/validasi/` dan ditulis ke `reports/validasi.md`:

| Tahap | Aturan | Jenis | Hasil |
|---|---|---|---|
| Silver | `keunikan_kunci_primer` | keras (umum) | `LOLOS` |
| Silver | `rentang_satuan_sah` | keras (umum) | `LOLOS` |
| Silver | `satu_satuan_per_seri` | keras (umum) | `LOLOS` |
| Silver | `wilayah_kode_sah` | keras (umum) | `LOLOS` |
| Silver | `kolom_wajib_lengkap` | keras (umum) | `LOLOS` |
| Silver | `luas_tidak_negatif` | keras (kasus) | `LOLOS` |
| Silver | `komponen_iklh_sah` | keras (kasus) | `LOLOS` |
| Silver | `konsistensi_lahan_kritis` | keras (kasus) | `LOLOS` |
| Silver | `deteksi_anomali_2020` | peringatan (kasus) | `PERINGATAN (26 baris)` |
| Gold | `gold: kunci panel unik` | keras (gold) | `LOLOS` |
| Gold | `gold: satu satuan per indikator` | keras (gold) | `LOLOS` |
| Gold | `gold: status sel dan nilai` | keras (gold) | `LOLOS` |
| Gold | `gold: sel tertelusur ke Silver` | keras (gold) | `LOLOS` |
| Gold | `gold: tabel nasional unik` | keras (gold) | `LOLOS` |
| Gold | `rekonsiliasi: kategori baku` | keras (gold) | `LOLOS` |
| Gold | `rekonsiliasi: baris berpasangan berkategori` | keras (gold) | `LOLOS` |
| Gold | `rekonsiliasi: selisih = utama - pembanding` | keras (gold) | `LOLOS` |

- **Ringkasan validasi:** **17 aturan, 16 LOLOS, 0 GAGAL, 1 PERINGATAN** (peringatan `deteksi_anomali_2020` pada Silver yang sengaja dipertahankan sebelum koreksi Gold agar lineage nilai asal tetap terjaga; K-045).
- **Pemeriksaan Skema Minimal Silver:** `python -m src.common.skema data/silver/silver.parquet` menghasilkan **`LOLOS 3,940 baris, 5 seri, 39 wilayah, 4 berkas sumber`**.
- **Verifikasi Basis Data DuckDB:** `src/gold/muat_sql.py` memuat 6 tabel (`seri=8`, `silver=3940`, `gold_panel=2616`, `gold_nasional=184`, `rekonsiliasi=36`, `dokumen_mentah=9`) ke `data/gold/gudang.duckdb` (4,73 MB) dengan kunci primer yang menolak sisipan duplikat (`ConstraintException`).
- **Waktu eksekusi dari nol (uji klon bersih):** Pada pengujian penuh dari klon bersih di direktori terpisah (`venv` baru + `pip install -r requirements.txt`, Windows AMD64, Python 3.15.0), `python unduh_data.py --kasus 20` selesai dalam **1,1 detik**, `python pipeline.py` selesai dalam **7,8 detik**, dan seluruh rangkaian hingga `python -m src.common.skema data/silver/silver.parquet` selesai dalam **9,9 detik** (jauh di bawah batas 15 menit).

### Perintah reproduksi

```bash
git clone https://github.com/hasanramadhan-forafk/capstone-dw-kelompok-20.git && cd capstone-dw-kelompok-20
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python unduh_data.py --kasus 20
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

### Keterbatasan yang tersisa

1. **Tahap skala (arsip WDI 142 rilis) belum dikerjakan:** Pengujian pergeseran revisi seri pembanding WDI antar-142 rilis melalui `python unduh_data.py --arsip-wdi` dan modul `src/skala/` (termasuk perbandingan kinerja `pandas` vs `DuckDB/Dask` pada dataset skala besar tersebut) tidak sempat dikerjakan hingga penutupan Sprint 3. Perbandingan kinerja yang ada (`reports/basis-data.md`) masih terbatas pada kueri tabel relasional vs dokumen JSON di DuckDB.
2. **Integrasi `ekstraksi` → `silver`:** `src/silver/__init__.py` masih menerima argumen `ekstraksi` tanpa memakainya dan membaca ulang CSV BPS lewat `src/silver/transformasi.py` (sesuai keputusan K-010 agar pembacaan CSV tetap konsisten).
3. **Lima sel *missing* dan IKLH tanpa bobot:** Lima sel *missing* murni (`var588` dan `var2532`) dibiarkan kosong tanpa imputasi, dan enam komponen IKLH (`var2532`) tidak digabung menjadi satu indeks komposit karena tidak tersedia bobot resmi pada sumber.

## Pembagian kerja

| Anggota | NIM | Komponen | Tugas sampingan | Bagian laporan yang ditulis |
|---|---|---|---|---|
| Hasan Nur Ramadhan | `124450013` | Validasi dan dokumentasi | Koordinator | Validasi dan reproduksibilitas, Data dan lineage, Masalah data, README & koordinasi naskah |
| Dwi Rahma Fitriani | `124450084` | Ekstraksi dan lineage | Penjaga Data & Evaluasi | Ekstraksi sumber mentah, verifikasi SHA-256 `MANIFEST.csv`, tabel nasional awal |
| Farhanah Hadaya Fatin | `124450026` | Transformasi dan panel | Reproduksi & Demo | Transformasi Silver, panel lebar & `kamus_indikator`, uji reproduksi & demo |
| Melva Shaprina Febrianti | `124450087` | Integrasi, penyimpanan, dan skala | Analis Utama | Penyimpanan DuckDB (`silver.sql`/`gold.sql`), integrasi & rekonsiliasi P1–P4 |
| Raisya Izzati Harira | `124450122` | Profil dan pembersihan | Integrator | Ringkasan awal, profil seri, grid kelengkapan panel, klasifikasi & koreksi anomali, pemilihan Gold |
