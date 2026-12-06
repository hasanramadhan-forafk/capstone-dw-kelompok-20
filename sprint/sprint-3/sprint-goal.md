# Sprint 3 (30 November - 6 Desember 2026) - Tim MBG (Kasus 20)

## Sprint Goal

Merapikan repositori tim agar dapat dijalankan ulang dari klon bersih dalam satu alur tanpa langkah tangan, menyajikan `README.md` sebagai halaman depan Portofolio Sains Data ITERA, serta menyelesaikan laporan akhir tim (`reports/tim.md`), lima laporan perorangan (`reports/individu/<nim>.md`), dan `AI_LOG.md` di `main` dengan seluruh angka tertelusur ke data dan log keputusan yang sudah di-*commit*.

## Definition of Done yang dipakai

### Kartu 1 — Repo Rapi, Reproduksi Bersih, dan Portofolio
- [x] Isi repo dirapikan (tidak ada notebook coba-coba, `data/raw/`, atau berkas `*.duckdb` ter-*commit*; `.gitignore` terverifikasi).
- [x] `README.md` memuat judul & kasus, pertanyaan, sumber data, alur Bronze → Silver → Gold → SQL → rekonsiliasi, temuan utama, struktur folder, anggota tim, tautan laporan & `AI_LOG.md`, serta bagian **Cara menjalankan ulang** sesuai templat.
- [x] Klon bersih berhasil mengunduh data dan menjalankan `python pipeline.py` + `python -m src.common.skema data/silver/silver.parquet` ≤ 15 menit (teruji ~9,9 detik total).
- [ ] Draf Portofolio di `https://sd.itera.ac.id/portofolio/` terbentuk dan tautannya ditempel di Papan Tim (langkah manual di portal).

### Kartu 2 — Laporan Akhir dan `AI_LOG.md`
- [x] Keenam bagian `reports/tim.md` terisi (*Ringkasan*, *Data dan lineage*, *Masalah data dan penanganannya* beserta alternatif ditolak & id log, *Integrasi dan rekonsiliasi*, *Validasi dan reproduksibilitas* termasuk keterbatasan jujur tahap skala, dan *Pembagian kerja*).
- [x] Seluruh lima anggota memiliki `reports/individu/<nim>.md` buatannya sendiri (`124450013`, `124450026`, `124450084`, `124450087`, `124450122`).
- [x] `AI_LOG.md` memuat baris pemakaian AI dari seluruh anggota tim dengan kolom *Apa yang diubah dari keluarannya* terisi.
- [x] Seluruh berkas tergabung di `main` sebelum 6 Desember 2026 pukul 23.59 WIB.
