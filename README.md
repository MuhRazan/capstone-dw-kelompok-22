# Korban Bencana di Indonesia (Kasus 22)

Repositori tim **KORBAN DEADLINE** untuk **Capstone Data Wrangling: Indikator SDG Indonesia dari Banyak Sumber** (Program Studi Sains Data ITERA, Data Science Workbench). Proyek ini membangun *pipeline* data yang reproduktif untuk mengolah data kejadian dan korban bencana di Indonesia (SDG **1.5.1**, **11.5.1**, dan **13.1.1**) dari berkas mentah hingga basis data analitik dan tabel rekonsiliasi.

## Pertanyaan yang Dijawab

1. Bagaimana dinamika jumlah kejadian bencana dan korban jiwa (meninggal, hilang, luka/sakit, mengungsi, terdampak, serta laju per 100.000 penduduk) di 38 provinsi Indonesia sepanjang 2010–2025?
2. Bagaimana pola kekosongan data panel (*structurally missing* vs provinsi pemekaran baru), dan mana nilai ekstrem yang merupakan bencana besar asli dibandingkan galat input?
3. Apakah angka rasio per 100.000 penduduk dan rekapitulasi provinsi BNPB konsisten ketika direkonsiliasi terhadap perhitungan ulang pembilang/penyebut, agregasi kabupaten/kota, serta *baseline* historis World Bank WDI (`EN.CLC.MDAT.ZS`)?

## Sumber Data

Pipeline memproses **44 berkas mentah** (snapshot 17–20 Oktober 2026, `data_hash`: `f26ed8682abbbc3496c256c56ac008f22b4bb473cd3ad9a34eb5b2f443a63b2f`) yang diverifikasi terhadap `data/raw/MANIFEST.csv`:

- **BNPB (Pusdatinkom / DIBI)**: 1 metadata katalog CKAN, 26 berkas JSON DataStore, dan 13 berkas XLSX rekapitulasi tahunan (2010–2025) yang mencakup 9 seri utama (`kejadian`, `korban_meninggal`, `korban_hilang`, `korban_luka_sakit`, `korban_mengungsi`, `korban_terdampak`, `korban_terdampak_mengungsi`, `korban_mengungsi_per_100rb`, `korban_meninggal_hilang_per_100rb`) serta 1 seri penyebut `jumlah_penduduk` (2025, 284.438.800 jiwa).
- **World Bank WDI**: 4 berkas (1 berkas data dan 3 berkas metadata) untuk indikator pembanding nasional `EN.CLC.MDAT.ZS` (*Droughts, floods, extreme temperatures, % of population, average 1990–2009*).

## Alur Pipeline: Bronze → Silver → Gold → SQL → Rekonsiliasi

```text
data/raw/ (Bronze)
   │  unduh_data.py --kasus 22  (44 berkas, cek SHA-256 MANIFEST.csv)
   ▼
src/ekstraksi/ (Ekstraksi)
   │  bnpb_xlsx.py, bnpb_json.py, wdi.py  (51.074 baris mentah + lineage)
   ▼
src/silver/ (Lapis Silver)
   │  data/silver/silver.parquet  (7.535 baris, 11 kolom wajib, 11 seri, 39 wilayah)
   ▼
src/gold/ (Lapis Gold)
   ├── panel.py           → data/gold/panel.parquet (3.382 baris) & panel_lebar.parquet (608 x 14)
   ├── tabel_nasional.py  → data/gold/tabel_nasional.parquet (90 baris) & tabel_nasional_periode_seri.parquet
   ├── rekonsiliasi.py    → data/gold/tabel_rekonsiliasi.parquet (136 baris) & .csv
   └── muat_sql.py        → data/gold/gold.sqlite (4 tabel SQL + verifikasi baris 100% cocok)
   ▼
src/validasi/ (Validasi Otomatis)
   └─ 24 aturan (R01–R24) → reports/validasi.md (19 LOLOS, 5 LOLOS_DENGAN_CATATAN, 0 GAGAL)
```

1. **Bronze (`data/raw/`, `src/ekstraksi/`)**: Berkas mentah diunduh ulang lewat `unduh_data.py` dan diperiksa *checksum*-nya. Pembaca ekstraksi mempertahankan bentuk sumber tanpa pembersihan dini serta mencatat `_berkas_raw` dan `_sha256_raw`.
2. **Silver (`data/silver/silver.parquet`)**: Menyeragamkan 24 berkas sumber terpilih menjadi 7.535 baris (38 provinsi BPS × 100 + `9999` nasional, periode 2009–2025). Tahap ini menangani *merged cells*, menyamakan ejaan jenis bencana, membuang rincian kabupaten/kota agar tidak terjadi *double count*, menyingkirkan seri kerusakan fisik serta *resource* JSON duplikat `.xlsx`, dan memisahkan baris nasional kanonik.
3. **Gold (`data/gold/`)**: Menyusun panel lengkap provinsi × periode × indikator (`panel.parquet` dan `panel_lebar.parquet`) dengan status sel (`terisi`, `tidak_diterbitkan`, `belum_ada`), kolom normalisasi `nilai_per_100rb`, transformasi `nilai_log1p`, serta tabel agregat nasional (`tabel_nasional.parquet`).
4. **SQL (`src/gold/skema.sql`, `src/gold/muat_sql.py`)**: Memuat empat tabel utama (`silver`, `panel_gold`, `tabel_nasional`, `tabel_rekonsiliasi`) ke `data/gold/gold.sqlite` dengan *Primary Key* komposit dan uji kesetaraan baris SQL vs Parquet otomatis.
5. **Rekonsiliasi & Validasi (`src/gold/rekonsiliasi.py`, `src/validasi/`)**: Membangun tabel rekonsiliasi dinamis (`tabel_rekonsiliasi.parquet`, 136 baris untuk 17 periode 2009–2025) dan mengeksekusi 24 aturan validasi keras/peringatan secara *fail-fast*.

## Temuan Utama

- **Celah panel (*structurally missing*):** Pada kerangka grid 38 provinsi × 16 tahun × 10 seri pada rincian `total` (6.080 sel), 90,00% sel kosong karena BNPB tidak menerbitkan baris `total` korban per provinsi. Nilai korban di panel Gold dihitung dari rincian jenis bencana, yang tersedia 2021–2025 untuk sebagian seri. Pada panel Gold, 236 sel berstatus `belum_ada` (Kalimantan Utara sebelum 2013 dan 4 DOB Papua sebelum 2023). Tidak dilakukan imputasi buatan.
- **Anomali & galat input:** Dari 1.233 calon anomali (IQR 1,5 dan $|z| > 3$ pada skala `log1p`), **1.227 adalah outlier asli** akibat bencana besar (mis. banjir Aceh 2025 dan gempa Jawa Barat 2022) dan dipertahankan utuh. Dua galat input ekstrem pada `korban_mengungsi_per_100rb` tahun 2025 (Aceh `16.836,54` dan Maluku Utara `2.033,56`) ditandai dan dibersihkan pada `silver_clean.parquet`.
- **Rekonsiliasi 3 pasangan (selisih median = `0,0`):**
  - *Rasio per 100.000 penduduk (2025):* Perhitungan ulang dari jumlah korban dan `jumlah_penduduk` (`284.438.800`) cocok sempurna (**selisih 0,000000**) terhadap publikasi BNPB (`405,993486` mengungsi/100rb; `0,660951` meninggal+hilang/100rb; kategori `metode berbeda`).
  - *Agregasi kab/kota vs rekap provinsi (2021–2022):* Keempat seri korban jiwa cocok 100% (**selisih 0**), sedangkan `kejadian` berselisih **+49** (2021) dan **+51** (2022) akibat perbedaan *cut-off vintage* dan pencatatan kejadian lintas kabupaten (`vintage berbeda`).
  - *BNPB vs WDI `EN.CLC.MDAT.ZS`:* *Baseline* WDI rata-rata 1990–2009 (`0,16059%` pada `2009`) tidak beririsan tahun dengan BNPB (2010–2025) dan berbeda cakupan bencana dibanding paparan BNPB 2025 (`3,851554%`, kategori `definisi berbeda`).

## Struktur Folder

```text
.
├── pipeline.py               # Orkestrasi penuh: ekstraksi -> silver -> gold & SQL -> validasi
├── unduh_data.py             # Pengunduh paket data mentah kasus 22 + verifikasi SHA-256
├── requirements.txt          # Dependensi Python
├── log-keputusan.csv         # Catatan lengkap keputusan wrangling (K-001 dst.)
├── AI_LOG.md                 # Log penggunaan AI oleh anggota tim
├── src/
│   ├── common/               # Utilitas starter: manifest, skema Silver, dan hasil metrik
│   ├── ekstraksi/            # Pembaca berkas mentah (bnpb_xlsx, bnpb_json, wdi)
│   ├── silver/               # Pembersihan, penyeragaman wilayah & periode, deret profil
│   ├── profil/               # Profiling seri, deteksi anomali, patahan, duplikat, & grafik
│   ├── gold/                 # Panel Gold, tabel nasional, rekonsiliasi dinamis, DDL & muat SQL
│   └── validasi/             # 24 aturan validasi Silver, Gold, katalog, dan rekonsiliasi
├── data/
│   ├── kasus.json            # Daftar metadata kasus
│   ├── silver/               # Keluaran Silver (silver.parquet, silver_clean.parquet, grid_lengkap.parquet)
│   └── gold/                 # Keluaran Gold (panel, tabel_nasional, tabel_rekonsiliasi)
├── docs/                     # Kamus data (data-dictionary.md) dan katalog seri (katalog-seri.csv)
├── reports/                  # Laporan tim, laporan teknis, grafik, dan laporan individu
├── results/                  # Metrik keluaran per NIM (metrics.json)
└── sprint/                   # Catatan sprint tim
```

> **Catatan:** Folder `data/raw/` dan basis data SQL (`data/gold/*.sqlite`, `*.db`, `*.duckdb`) tidak disimpan di Git; keduanya dibuat ulang secara otomatis saat menjalankan perintah reproduksi di bawah.

## Anggota Tim

| Nama | NIM | Komponen | Peran |
|---|---|---|---|
| Muhammad Razan Maulana Pratama | 124450031 | Transformasi dan panel | Koordinator |
| Charrlindah | 124450037 | Profil dan pembersihan | Profiling |
| Nazlah Auliya | 124450054 | Validasi dan dokumentasi | Quality Assurance |
| Muhammad Rafka Fatih A | 124450089 | Integrasi, penyimpanan, dan skala | Integrator |
| Cika Adelia Br Marbun | 124450107 | Ekstraksi dan lineage | Data Engineer |
| Muhammad Harvinsyah | 124450128 | Ekstraksi format | Data Engineer |

## Tautan Laporan dan Dokumentasi

- **Laporan Tim Lengkap:** [reports/tim.md](reports/tim.md)
- **Laporan Teknis Komponen:**
  - Uji Ekstraksi: [reports/uji-ekstraksi.md](reports/uji-ekstraksi.md)
  - Panel Gold: [reports/panel-gold.md](reports/panel-gold.md) & [reports/verifikasi-panel.md](reports/verifikasi-panel.md)
  - Rancangan Penyimpanan SQL: [reports/penyimpanan.md](reports/penyimpanan.md)
  - Integrasi & Rekonsiliasi: [reports/rekonsiliasi.md](reports/rekonsiliasi.md)
  - Validasi Silver & Gold: [reports/validasi.md](reports/validasi.md)
  - Verifikasi Katalog Seri: [reports/verifikasi-katalog.md](reports/verifikasi-katalog.md)
- **Kamus Data & Katalog:** [docs/data-dictionary.md](docs/data-dictionary.md), [docs/katalog-seri.csv](docs/katalog-seri.csv), [log-keputusan.csv](log-keputusan.csv)
- **Log Penggunaan AI:** [AI_LOG.md](AI_LOG.md)
- **Laporan Individu:** [124450031](reports/individu/124450031.md), [124450037](reports/individu/124450037.md), [124450054](reports/individu/124450054.md), [124450089](reports/individu/124450089.md), [124450107](reports/individu/124450107.md), [124450128](reports/individu/124450128.md)

## Cara menjalankan ulang

```bash
git clone https://github.com/MuhRazan/capstone-dw-kelompok-22.git && cd capstone-dw-kelompok-22
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python unduh_data.py --kasus 22
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

## Lisensi

Kode starter berlisensi [MIT](LICENSE). Data mentah mengikuti lisensi masing-masing sumber (BNPB dan World Bank WDI); basis data turunan mengacu pada ODbL 1.0 dengan atribusi sumber.
