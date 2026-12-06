# Laporan tim - KORBAN DEADLINE, kasus 22 Korban bencana

Status: Laporan akhir Sprint 3. Angka dapat ditarik ulang dari `data/silver/`, `data/gold/`, dan `log-keputusan.csv` (K-001 s.d. K-050; K-027 tidak dipakai karena duplikat hasil merge sudah dihapus).

## Ringkasan

Kasus 22 (Klaster G. Bencana BNPB) memuat data kejadian dan korban bencana tingkat provinsi di Indonesia untuk SDG 1.5.1, 11.5.1, dan 13.1.1. Tim mengolah 11 seri: 9 seri BNPB (`kejadian`, `korban_meninggal`, `korban_hilang`, `korban_luka_sakit`, `korban_mengungsi`, `korban_terdampak`, `korban_terdampak_mengungsi`, `korban_mengungsi_per_100rb`, `korban_meninggal_hilang_per_100rb`), 1 penyebut `jumlah_penduduk` 2025, dan 1 pembanding WDI `EN.CLC.MDAT.ZS`.

Hasil akhir: Silver 7.535 baris, 39 wilayah (38 provinsi dan kode 9999), 24 berkas sumber, periode 2009-2025. Gold berisi panel 3.382 baris (1.374 terisi), tabel nasional 90 baris, dan tabel rekonsiliasi 136 baris.

Temuan utama tentang kualitas data: 5.472 dari 6.080 sel grid panel pada rincian `total` (90,00%) kosong secara struktural karena BNPB tidak menerbitkan baris `total` korban per provinsi, dan rincian korban baru tersedia 2021-2025. Tim tidak mengimputasi sel ini. Dari 1.233 nilai ekstrem yang ditandai, 1.227 adalah bencana besar yang nyata dan hanya 2 baris galat input ekstrem yang dikoreksi.

## Data dan lineage

Sumber data adalah 44 berkas mentah snapshot 20 Oktober 2026 (dibandingkan dengan snapshot 17 Oktober 2026) dengan `data_hash` `f26ed8682abbbc3496c256c56ac008f22b4bb473cd3ad9a34eb5b2f443a63b2f`. Rinciannya: 1 metadata katalog CKAN, 26 berkas DataStore JSON BNPB, 13 berkas XLSX rekapitulasi unduhan tangan, dan 4 berkas WDI (1 data dan 3 metadata). Ekstraksi menghasilkan 51.074 baris mentah: 36.156 dari XLSX, 12.875 dari JSON, 66 dari data WDI, dan 1.977 dari metadata WDI.

Dari 44 berkas, 24 berkas masuk ke Silver: 11 XLSX, 12 JSON, dan 1 JSON WDI. Berkas kab/kota dan tabel kerusakan tidak masuk Silver; alasannya tercatat di `log-keputusan.csv` (K-006, K-007, K-014). Silver berisi 7.535 baris, 11 kolom, 11 seri, 39 wilayah, dan periode 2009-2025.

### Cara `_berkas_raw` dan `_sha256_raw` dibentuk

Setiap pembaca di `src/ekstraksi/` menulis dua kolom lineage pada setiap baris. `_berkas_raw` diisi jalur relatif berkas terhadap `data/raw/` dengan `path.relative_to("data/raw").as_posix()`. `_sha256_raw` diisi hash SHA-256 berkas yang dihitung oleh `src.common.manifest.sha256_raw()`. Pasangan ini dicocokkan dengan `data/raw/MANIFEST.csv` oleh `src.common.manifest.periksa()` dan `src.common.skema`. Artinya, satu baris Silver bisa ditelusuri ke berkas mentah dan hash-nya. Pemeriksaan R11 memastikan 24 pasangan berkas dan hash cocok 100% dengan manifest.

### Struktur Silver

Satu baris Silver = satu seri x wilayah x periode x rincian x berkas sumber. Kunci primernya 6 kolom: `sumber`, `seri_kode`, `wilayah_kode`, `periode`, `rincian`, `_berkas_raw`.

| Kolom | Tipe | Isi |
|---|---|---|
| `sumber` | string | `bnpb_xlsx`, `bnpb_json`, atau `wdi` |
| `seri_kode` | string | 11 kode indikator baku |
| `wilayah_kode` | integer | kode BPS 2 digit x 100; 9999 = Indonesia |
| `nama_wilayah` | string | nama baku 38 provinsi dan INDONESIA |
| `periode` | string | tahun `YYYY`, 2009-2025 |
| `jenis_periode` | string | selalu `tahun` |
| `rincian` | string | `total` dan 9 jenis bencana |
| `nilai` | float | nilai observasi, tanpa NaN |
| `satuan` | string | `jiwa`, `kejadian`, `per_100000_penduduk`, `persen_penduduk` |
| `_berkas_raw` | string | jalur relatif berkas mentah |
| `_sha256_raw` | string | hash SHA-256 berkas mentah |

Komposisi sumber Silver: `bnpb_xlsx` 4.383 baris, `bnpb_json` 3.151 baris, `wdi` 1 baris.

### Penyimpanan

`python pipeline.py` memuat empat tabel ke `data/gold/gold.sqlite`: `silver` (7.535 baris), `panel_gold` (3.382), `tabel_nasional` (90), dan `tabel_rekonsiliasi` (136). Setiap tabel memakai kunci primer komposit dan diuji otomatis agar jumlah baris SQL sama dengan Parquet. Berkas SQLite tidak di-commit karena dibuat ulang oleh pipeline; aturan ignore ada di `.gitignore`.

## Masalah data dan penanganannya

Tabel ini merangkum masalah yang ditemukan dan keputusan yang tercatat di `log-keputusan.csv`. Kolom "Baris atau unit terdampak" memakai angka dari kolom `dampak_baris`, grid panel, atau jumlah unit yang disebut di keputusan.

| Kategori | Bukti | Keputusan | Baris atau unit terdampak | Alternatif ditolak | Log |
|---|---|---|---|---|---|
| Struktur format | Berkas mentah tidak memuat kode seri eksplisit; ada 6 tata letak berbeda dalam format XLSX dan JSON. | Ekstraksi ke format seragam per sel; nama seri diturunkan dari judul resource katalog CKAN. | 51.074 baris mentah | Mengisi kode seri manual per berkas | K-003, K-005, K-013 |
| Penyatuan wilayah | Sel `Provinsi` pada XLSX 2021/2022 berupa merged cells bertingkat; ejaan nama antarberkas tidak seragam. | Forward-fill sel gabungan; pemetaan ke kode BPS 2 digit x 100 susunan 38 provinsi 2025, kode 9999 untuk nasional. | 2 berkas XLSX (2021, 2022) | Pemetaan berbasis nama provinsi; interpolasi nama | K-001, K-002 |
| Pencegahan double count | Berkas XLSX 2021 dan 2022 memuat rincian kab/kota sekaligus rekap total provinsi. | Baris kab/kota dibuang dari Silver; hanya baris rekap provinsi yang dipakai. | -28.924 baris | Menyimpan kab/kota dan rekap provinsi bersamaan | K-006 |
| Cakupan topik kasus | Berkas rekap BNPB memuat 17 indikator kerusakan fisik (rumah, kantor, jembatan) bersatuan `unit`. | Seri kerusakan fisik dikeluarkan dari Silver Kasus 22. | -2.834 baris | Memasukkan seri kerusakan dengan satuan campuran | K-007 |
| Inkonsistensi ejaan | Ejaan jenis bencana tidak konsisten, misalnya `GEMPABUMI` vs `GEMPA BUMI`, `ERUPSI` vs `LETUSAN`. | Penyeragaman 3 pasangan ejaan lewat kamus eksplisit. | 2.091 baris pada 3 rincian | Regex otomatis atau case folding sederhana | K-008 |
| Redundansi resource | Berkas JSON DataStore 2024 berakhiran `.xlsx` berisi tabel identik sel per sel dengan versi tanpa ekstensi. | Resource JSON berakhiran `.xlsx` dibuang dari Silver. | -2.106 baris | Membiarkan kedua resource termuat | K-014 |
| Perbedaan antarberkas | Baris INDONESIA tanah longsor 2024 tertulis 27 di tabel provinsi, padahal jumlah 38 provinsi dan tabel nasional bernilai 207. | Baris nasional kode 9999 diambil dari tabel nasional kanonik; nilai 207 dipertahankan. | -98 baris | Memakai baris provinsi atau membiarkan selisih | K-010, K-015 |
| Patahan wilayah | Pemekaran Kaltara (2012) dan 4 DOB Papua (2022) membuat jumlah provinsi bergeser dari 34 ke 38. | Provinsi baru hanya muncul sejak tahun berdirinya; tidak digabung ke provinsi induk. | 5 provinsi pemekaran | Menggabungkan ke induk dengan estimasi proporsi penduduk | K-001, K-002 |
| Celah panel (missing) | Grid 38 provinsi x 16 tahun x 10 seri pada rincian `total` = 6.080 sel, dengan 5.472 sel kosong (90,00%). | Sel kosong pada grid `total` ditetapkan sebagai structurally missing; tidak diimputasi. | 5.472 sel kosong | Imputasi statistik (mean, KNN, interpolasi deret) | K-020, K-035 |
| Pemisahan indikator | Pada 2010-2020, BNPB hanya menyediakan total korban tanpa memisahkan meninggal/hilang; `korban_meninggal` baru terbit 2021-2025. | Struktur asli dipertahankan tanpa pemisahan paksa. | 1.009 baris `korban_meninggal` 2021-2025 | Memisahkan rasio meninggal/hilang secara proporsional | K-028, K-036 |
| Anomali ekstrem (outlier) | Terdeteksi 1.233 nilai ekstrem melalui IQR 1,5 dan Z-Score absolut di atas 3 pada skala log. | 1.227 outlier asli dipertahankan apa adanya. | 1.227 baris | Trimming atau penghapusan outlier | K-012, K-021, K-029, K-037 |
| Galat input numerik | Rasio `korban_mengungsi_per_100rb` 2025 di Aceh (16.836,54) dan Maluku Utara (2.033,56) melampaui batas wajar. | Nilai tidak wajar diklasifikasikan sebagai galat input dan diubah menjadi NaN di `silver_clean.parquet`. | 6 teridentifikasi, 2 dikoreksi (-2 baris) | Mengisi dengan rata-rata atau membiarkan nilai korup | K-024, K-031, K-039 |
| Deduplikasi snapshot | Snapshot 17 dan 20 Oktober 2026 memuat observasi yang sama. | Nilai identik dipertahankan; perbedaan nilai dicatat sebagai revisi. Tidak ditemukan duplikat sejati atau revisi. | 0 | Menghapus langsung kunci kembar | K-023, K-038 |
| Koreksi satuan dan SDG | Satuan katalog awal kosong atau tidak konsisten; kode SDG belum terpetakan. | Satuan dibakukan; 8 seri korban dipetakan ke SDG 13.1.1, 1.5.1, dan 11.5.1. | 11 seri | Memakai teks satuan mentah apa adanya | K-011, K-017, K-018, K-019, K-028 |
| Penetapan pembanding | Seri WDI `EN.CLC.MDAT.ZS` hanya punya 1 titik observasi (2009). | Dicatat sebagai rata-rata tahunan 1990-2009 (0,1605897%); rincian total ditandai sebanding dengan agregat nasional 9999. | 1 baris | Memproyeksikan WDI ke deret tahunan 2010-2025 | K-018, K-025, K-026, K-030 |

### 1. Celah panel (structurally missing)

Grid lengkap 38 provinsi x 16 tahun (2010-2025) x 10 seri pada rincian `total` berukuran 6.080 sel (`reports/profil/kelengkapan_panel_per_seri.csv`). Sebanyak 608 sel terisi (10,00%), yaitu 570 sel `kejadian` (2010-2024) dan 38 sel `jumlah_penduduk` (2025), sedangkan 5.472 sel kosong (90,00%). Delapan seri korban tidak punya baris `total` per provinsi di grid. Nilai korban di panel Gold dibentuk dari penjumlahan rincian jenis bencana (`jumlah`), yang tersedia 2021-2025 untuk sebagian seri.

Sel kosong dikategorikan sebagai structurally missing, bukan missing at random. Di panel Gold, 2.008 sel kosong diberi status: 1.772 `tidak_diterbitkan` dan 236 `belum_ada` (K-020, K-035, K-045). Tidak ada imputasi.

### 2. Anomali dan galat input

Distribusi nilai korban sangat menceng. Pemindaian IQR 1,5 dan `|z| > 3` pada skala log menemukan 1.233 calon anomali (`reports/profil/klasifikasi_anomali.csv`). Sebanyak 1.227 di antaranya adalah bencana besar yang nyata, misalnya banjir Aceh 2025 dengan 947.224 jiwa mengungsi, gempa Jawa Barat 2022 dengan 602 korban meninggal, dan kekeringan 2018 dengan 7.798.763 jiwa terdampak. Nilai ini dipertahankan (K-012, K-029, K-037).

Enam baris teridentifikasi sebagai galat input karena rasio per 100.000 penduduk melebihi 1.000. Dua yang paling ekstrem, Aceh 16.836,54 dan Maluku Utara 2.033,56, diubah menjadi NaN di `data/silver/silver_clean.parquet` (K-024, K-031, K-039).

### 3. Patahan seri dan patahan wilayah

Pengujian patahan seri memakai ambang 70% provinsi berubah serentak dengan magnitudo di atas median delta historis (K-022). Hasilnya 0 patahan seri; `reports/profil/calon_patahan.csv` kosong.

Patahan wilayah ada 5 provinsi: Kalimantan Utara (kode 6500, terbentuk 2012, data penuh sejak 2013) dan 4 DOB Papua, yaitu Papua Selatan (9300), Papua Tengah (9400), Papua Pegunungan (9500), dan Papua Barat Daya (9600) yang mekar pada 2022 dan terisi sejak 2023. Provinsi baru hanya terisi sejak tahun berdirinya, tanpa rekonstruksi mundur ke provinsi induk (K-001, K-002).

### 4. Duplikasi dan revisi

Sebanyak 28.924 baris kab/kota dikeluarkan dari Silver untuk mencegah double counting (K-006). Sebanyak 1.530 baris hasil agregasi kab/kota diuji silang terhadap rekap provinsi; 21 selisih tercatat di `reports/validasi-agregasi-kabupaten.csv` dan diverifikasi sebagai kejadian multi-kabupaten.

Resource JSON berakhiran `.xlsx` pada dataset 2024 dibuang karena isinya identik sel per sel, mengurangi 2.106 baris (K-014). Baris nasional tanah longsor 2024 yang korup dikeluarkan, mengurangi 98 baris (K-015). `reports/profil/duplikat_dan_revisi.csv` kosong, jadi tidak ada duplikat sejati atau revisi antar snapshot (K-023, K-038).

### 5. Koreksi metadata dan katalog

Satuan dibakukan menjadi 4 nilai: `kejadian`, `jiwa`, `per_100000_penduduk`, dan `persen_penduduk` (K-011, K-017, K-018). Seri WDI `EN.CLC.MDAT.ZS` dikoreksi menjadi `persen_penduduk` dan disimpan sebagai satu baris 2009 dengan nilai 0,1605897% (K-018, K-025, K-030). Tiga pasangan ejaan jenis bencana diseragamkan (K-008). Sebanyak 11 seri di `docs/katalog-seri.csv` sudah punya tautan metadata CKAN atau WDI dan tautan SDG (K-031).

## Integrasi dan rekonsiliasi

`python pipeline.py` menghasilkan `data/gold/tabel_nasional.parquet` (90 baris) dan `data/gold/tabel_rekonsiliasi.parquet` (136 baris, 17 periode 2009-2025). Tabel nasional berisi 85 baris `baris_indonesia`, 4 baris `agregat_provinsi` (2021-2022), dan 1 baris `pembanding` WDI. Tabel rekonsiliasi memuat tiga pasangan: P1 34 baris, P2 85 baris, dan P3 17 baris. Sebanyak 13 baris punya nilai selisih; 123 baris lain tidak punya selisih, terdiri dari 122 baris tanpa pasangan dan 1 baris baseline WDI 2009.

```python
import pandas as pd

nas = pd.read_parquet("data/gold/tabel_nasional.parquet")
rek = pd.read_parquet("data/gold/tabel_rekonsiliasi.parquet")
print(nas.groupby("asal").size().to_dict())
print(rek.groupby(["pasangan_id", "status"]).size().to_dict())
print(rek.loc[rek.selisih.notna(),
              ["pasangan_id", "periode", "seri_kode", "nilai_utama",
               "nilai_pembanding", "selisih", "kategori"]].to_string())
```

### P1: rasio per 100.000 penduduk

Pasangan P1 membandingkan rasio terbitan BNPB dengan hitungan ulang dari jumlah korban dan penduduk 2025. Ada 2 baris yang bisa dibandingkan, keduanya tahun 2025 dan keduanya cocok.

| Seri | Terbitan BNPB | Hitung ulang | Selisih |
|---|---|---|---|
| `korban_mengungsi_per_100rb` | 405,993486 | 1.154.803 / 284.438.800 x 100.000 = 405,993486 | 0 |
| `korban_meninggal_hilang_per_100rb` | 0,660951 | (1.666 + 214) / 284.438.800 x 100.000 = 0,660951 | 0 |

Kategori `metode berbeda`: angka terbit dan hitungan ulang berasal dari berkas terpisah, tetapi penyebutnya sama, yaitu penduduk 2025 sebesar 284.438.800 jiwa. Selisih nol menunjukkan konsistensi internal BNPB. Periode 2009-2024 berstatus `cakupan berbeda` karena rasio per 100.000 belum diterbitkan (K-018, K-030).

### P2: agregasi kab/kota vs rekap provinsi

Pasangan P2 membandingkan hasil agregasi kab/kota dengan rekap provinsi untuk 2021 dan 2022. Ada 10 baris berpasangan: 4 seri korban dan 1 seri `kejadian` per tahun.

| Periode | Seri | Agregasi kab/kota | Rekap provinsi | Selisih | Kategori |
|---|---|---|---|---|---|
| 2021 | `kejadian` | 5.451 | 5.402 | +49 | `vintage berbeda` |
| 2021 | `korban_meninggal` | 728 | 728 | 0 | `metode berbeda` |
| 2021 | `korban_hilang` | 87 | 87 | 0 | `metode berbeda` |
| 2021 | `korban_luka_sakit` | 14.915 | 14.915 | 0 | `metode berbeda` |
| 2021 | `korban_terdampak_mengungsi` | 8.265.462 | 8.265.462 | 0 | `metode berbeda` |
| 2022 | `kejadian` | 3.595 | 3.544 | +51 | `vintage berbeda` |
| 2022 | `korban_meninggal` | 858 | 858 | 0 | `metode berbeda` |
| 2022 | `korban_hilang` | 37 | 37 | 0 | `metode berbeda` |
| 2022 | `korban_luka_sakit` | 8.733 | 8.733 | 0 | `metode berbeda` |
| 2022 | `korban_terdampak_mengungsi` | 6.087.878 | 6.087.878 | 0 | `metode berbeda` |

Selisih `kejadian` +49 dan +51 dijelaskan sebagai perbedaan cut-off vintage: rekap provinsi terbit sebelum seluruh laporan kab/kota terkumpul, dan kejadian lintas kabupaten dicatat di masing-masing kabupaten. Empat seri korban cocok 100% (K-006, K-015, K-049).

### P3: seri utama BNPB vs WDI

Pasangan P3 membandingkan seri BNPB dengan WDI `EN.CLC.MDAT.ZS`. WDI hanya punya satu nilai, yaitu rata-rata tahunan 1990-2009 sebesar 0,160590% pada periode 2009. BNPB mulai 2010, jadi tidak ada tahun yang beririsan.

| Sisi | Nilai | Periode | Satuan |
|---|---|---|---|
| WDI `EN.CLC.MDAT.ZS` | 0,160590 | 2009 | persen penduduk |
| BNPB `korban_terdampak` / penduduk | 3,851554 | 2025 | persen penduduk |
| Selisih konteks | 3,690965 | 2009 vs 2025 | poin persen |

Angka BNPB 2025 dihitung dari 10.955.315 jiwa terdampak dibagi 284.438.800 penduduk. Kategori `definisi berbeda`: WDI hanya mencakup kekeringan, banjir, dan suhu ekstrem, sedangkan BNPB mencakup 9 jenis bencana termasuk gempa dan erupsi. Selisih tidak dihitung sebagai kesalahan data (K-018, K-025, K-026, K-030, K-041, K-043).

### Ringkasan kategori

| Pasangan | Baris | Baris berpasangan | Selisih | Kategori |
|---|---|---|---|---|
| P1_RASIO_100RB | 34 | 2 | 0 | `metode berbeda` |
| P2_KAB_VS_PROVINSI | 85 | 10 | +49 (2021), +51 (2022) | `vintage berbeda` |
| P3_BNPB_VS_WDI | 17 | 1 | 3,690965 poin persen | `definisi berbeda` |

## Validasi dan reproduksibilitas

Validasi dijalankan sebagai tahap ke-8 `pipeline.py` dan menulis `reports/validasi.md`. Hasil pada data saat ini: 24 dari 24 aturan lolos, dengan 19 lolos murni, 5 lolos dengan catatan, dan 0 gagal.

| ID | Aturan | Status | Baris terdampak |
|---|---|---|---|
| R01 | Skema kolom Silver | LOLOS | 0 |
| R02 | Keunikan kunci Silver | LOLOS | 0 |
| R03 | Nilai tidak negatif dan berhingga | LOLOS | 0 |
| R04 | Bilangan bulat untuk jiwa/kejadian | LOLOS_DENGAN_CATATAN | 10 |
| R05 | Konsistensi satuan per seri | LOLOS | 0 |
| R06 | Rentang nilai masuk akal per satuan | LOLOS | 0 |
| R07 | Kode wilayah sah | LOLOS | 0 |
| R08 | Konsistensi nama wilayah | LOLOS_DENGAN_CATATAN | 41 ejaan |
| R09 | Periode dan jenis periode | LOLOS | 0 |
| R10 | Rincian jenis bencana dikenal | LOLOS | 0 |
| R11 | Lineage berkas mentah | LOLOS | 0 |
| R12 | Kelengkapan wilayah per seri/periode | LOLOS_DENGAN_CATATAN | 1.692 |
| R13 | Agregat kabupaten/kota ke provinsi | LOLOS_DENGAN_CATATAN | 21 |
| R14 | Agregat provinsi ke nasional | LOLOS_DENGAN_CATATAN | 5 |
| R15 | Kunci panel Gold unik | LOLOS | 0 |
| R16 | Satu satuan per indikator Gold | LOLOS | 0 |
| R17 | Status sel dan nilai Gold | LOLOS | 0 |
| R18 | Sel Gold tertelusur ke Silver | LOLOS | 0 |
| R19 | Nilai Gold sama dengan Silver | LOLOS | 0 |
| R20 | Tabel nasional unik | LOLOS | 0 |
| R21 | Kategori rekonsiliasi baku | LOLOS | 0 |
| R22 | Selisih konsisten | LOLOS | 0 |
| R23 | Baris berpasangan dihitung | LOLOS | 0 |
| R24 | Periode utama tidak dibuang | LOLOS | 0 |

Lima aturan dengan catatan:

1. R04: 10 baris Excel punya noise float di bawah 1e-6. Nilai dibulatkan sesuai K-010.
2. R08: 41 ejaan untuk 39 kode wilayah. Nama dinormalisasi lewat `src/wilayah.py` (K-001, K-002).
3. R12: 88 grup parsial dengan 1.692 sel kosong. Tidak diimputasi; di Gold diberi status sel (K-020, K-035).
4. R13: 1.530 baris agregasi kab/kota, 21 selisih tercatat di `reports/validasi-agregasi-kabupaten.csv` (K-049).
5. R14: 157 pasangan aditif dibandingkan, 5 selisih tercatat. Seri rasio dan persen tidak dijumlahkan (K-033, K-049).

### Waktu dan perintah reproduksi

Uji dari klon bersih dijalankan pada 6 Desember 2026 dengan data mentah 44 berkas sesuai `MANIFEST.csv`. Waktu `python pipeline.py`: 7,38 detik pada uji klon bersih #40. Di mesin 124450031, run pertama 22,32 detik dan run kedua 6,87 detik; run pertama lebih lambat karena venv dan cache masih dingin. Waktu ini hanya untuk pipeline; unduh data tidak termasuk. Lingkungan uji 124450031: Windows, Python 3.14.10, pandas 3.1.2, pyarrow 26.0.1, openpyxl 3.1.5, duckdb 2.0.1, pandera 0.36.0, dan matplotlib 3.11.2.

Perintah reproduksi:

```bash
git clone https://github.com/MuhRazan/capstone-dw-kelompok-22.git && cd capstone-dw-kelompok-22
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python unduh_data.py --kasus 22
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

Pemeriksaan skema mengeluarkan `LOLOS 7,535 baris, 11 seri, 39 wilayah, 24 berkas sumber`.

### Keterbatasan

- Tahap 7, analisis arsip WDI, belum dikerjakan. Berkas `data/raw/wdi_arsip/` belum dianalisis; laporan hanya memakai satu titik WDI 2009.
- Perbandingan pandas vs DuckDB untuk kinerja dan hasil belum dilakukan.
- Data BNPB 2025 masih rilis awal dan bisa direvisi pada rilis berikutnya.
- `requirements.txt` memakai batas bawah (`>=`), jadi versi paket bisa berbeda saat dijalankan lain waktu. Versi yang dipakai saat uji dicatat di bagian waktu dan perintah reproduksi.
- `data/gold/nasional.parquet` (8 baris) dan `data/gold/rekonsiliasi.parquet` (1 baris) adalah keluaran lama. Laporan ini memakai `tabel_nasional.parquet` dan `tabel_rekonsiliasi.parquet`.
- `data/gold/gold.sqlite` tidak di-commit karena dibuat ulang oleh pipeline.

## Pembagian kerja

| Anggota | NIM | Komponen | Tugas sampingan | Bagian laporan yang ditulis |
|---|---|---|---|---|
| Muhammad Razan Maulana Pratama | 124450031 | Transformasi dan panel | Koordinator | Ringkasan, Struktur Silver |
| Charrlindah | 124450037 | Profil dan pembersihan | Profiling | Masalah data dan penanganannya |
| Nazlah Auliya | 124450054 | Validasi dan dokumentasi | Quality Assurance | Validasi dan reproduksibilitas |
| Muhammad Rafka Fatih A | 124450089 | Integrasi, penyimpanan, dan skala | Integrator | Integrasi dan rekonsiliasi |
| Cika Adelia Br Marbun | 124450107 | Ekstraksi dan lineage | Data Engineer | Data dan lineage |
| Muhammad Harvinsyah | 124450128 | Ekstraksi format | Data Engineer | Ekstraksi WDI dan pembaca berkas |

Penyuntingan akhir seluruh bagian dilakukan oleh 124450031 pada Sprint 3. Isi teknis tetap berasal dari pemilik komponen dan dapat ditelusuri ke `log-keputusan.csv`.
