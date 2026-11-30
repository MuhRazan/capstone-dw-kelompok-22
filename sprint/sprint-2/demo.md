# Panduan & Pembahasan Demo Sprint 2 — Kasus 22 (Korban Bencana)

Dokumen ini berisi langkah teknis, **alasan setiap langkah dilakukan**, serta **hasil pembahasan** untuk verifikasi reproduksi klon bersih dan Demo Sprint 2 dengan alur:
**Klon Bersih $\rightarrow$ Silver $\rightarrow$ Panel Gold $\rightarrow$ SQL $\rightarrow$ Rekonsiliasi**.

---

## 0. Pengaturan Awal Lingkungan (Windows PowerShell)

### Kenapa Dilakukan
1. **Isolasi lingkungan bersih:** Repo diklon ke folder baru di luar direktori kerja lama (`C:\Users\asus\Downloads\demo-sprint-2`) dan memakai `.venv` baru agar memastikan pipeline tidak bergantung pada cache, berkas sementara, atau paket lokal yang tidak tercatat di `requirements.txt`.
2. **Penyesuaian UTF-8 PowerShell:** Aturan validasi `R22` di `src/validasi/gold.py` mencetak karakter minus Unicode (`−` / `\u2212`). Konsol PowerShell default memakai encoding `cp1252`, yang memicu `UnicodeEncodeError` saat mencetak ringkasan `R22` di terminal. Mengaktifkan `PYTHONUTF8=1` dan UTF-8 di konsol mengatasi kendala encoding tanpa mengubah kode repo yang sedang diuji.
3. **Penggunaan *pipe* `@' ... '@ | python -`:** Pada PowerShell 5.1, argumen `python -c "..."` sering memangkas tanda kutip ganda (`"`) di dalam skrip multi-baris. Mengalirkan skrip lewat `stdin` memastikan sintaks Python terbaca utuh.

### Perintah Persiapan
```powershell
cd C:\Users\asus\Downloads
git clone https://github.com/MuhRazan/capstone-dw-kelompok-22.git demo-sprint-2
cd demo-sprint-2

python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

$env:PYTHONUTF8 = "1"
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$OutputEncoding = [System.Text.Encoding]::UTF8
```

---

## 1. Reproduksi dari Klon Bersih & Uji Kesamaan dengan Commit

### Kenapa Dilakukan
- **Validasi integritas bahan mentah:** `data/raw/` tidak di-commit ke Git (sesuai `.gitignore`). Menjalankan `python unduh_data.py --kasus 22` memastikan seluruh berkas mentah diunduh ulang dengan sidik SHA-256 yang identik terhadap `data/raw/MANIFEST.csv`.
- **Reproduksibilitas *end-to-end*:** Menjalankan `python pipeline.py` dari awal membuktikan bahwa satu perintah mampu membentuk ulang lapisan Silver, Gold, SQLite, dan laporan validasi secara deterministik.
- **Pembuktian kesetaraan keluaran (`HEAD`):** Pada `git status -s`, berkas biner `data/gold/gold.sqlite` wajar tercatat sebagai `M` (*modified*) karena SQLite memperbarui header internal (*file change counter*) dan tata letak halaman B-tree saat tabel diisi ulang oleh `DROP`/`DELETE`/`INSERT` di `src/gold/muat_sql.py`. Karena itu, kesamaan isi tidak cukup dicek dengan `git diff` biner saja, melainkan perlu dibandingkan isi DataFrame-nya langsung terhadap commit `HEAD`.

### Perintah Verifikasi
```powershell
git log -n 1 --oneline
python unduh_data.py --kasus 22
Measure-Command { python pipeline.py | Out-Host }
git status -s
```

Pengecekan kesetaraan isi Parquet dan tabel SQLite terhadap `HEAD`:

```powershell
@'
import subprocess, tempfile, pathlib, sqlite3, pandas as pd

berkas_parquet = [
    "data/silver/silver.parquet",
    "data/gold/panel.parquet",
    "data/gold/panel_lebar.parquet",
    "data/gold/tabel_nasional.parquet",
    "data/gold/tabel_rekonsiliasi.parquet",
]
for b in berkas_parquet:
    raw = subprocess.check_output(["git", "show", f"HEAD:{b}"])
    with tempfile.NamedTemporaryFile(suffix=".parquet", delete=False) as tf:
        tf.write(raw)
        p = pathlib.Path(tf.name)
    df_now = pd.read_parquet(b)
    df_git = pd.read_parquet(p)
    p.unlink()
    sama = df_now.sort_values(list(df_now.columns)).reset_index(drop=True).equals(
        df_git.sort_values(list(df_git.columns)).reset_index(drop=True)
    )
    print(f"{b}: sama={sama} | baris={len(df_now)} (commit={len(df_git)})")

raw_db = subprocess.check_output(["git", "show", "HEAD:data/gold/gold.sqlite"])
with tempfile.NamedTemporaryFile(suffix=".sqlite", delete=False) as tf:
    tf.write(raw_db)
    p_db = pathlib.Path(tf.name)
c_now = sqlite3.connect("data/gold/gold.sqlite")
c_git = sqlite3.connect(p_db)
for t in ("silver", "panel_gold", "tabel_nasional", "tabel_rekonsiliasi"):
    d1 = pd.read_sql_query(f"SELECT * FROM {t}", c_now)
    d2 = pd.read_sql_query(f"SELECT * FROM {t}", c_git)
    sama = d1.sort_values(list(d1.columns)).reset_index(drop=True).equals(
        d2.sort_values(list(d2.columns)).reset_index(drop=True)
    )
    print(f"sqlite.{t}: sama={sama} | baris={len(d1)} (commit={len(d2)})")
c_now.close()
c_git.close()
p_db.unlink()
'@ | python -
```

### Hasil Pembahasan
- **Unduhan & Manifest:** **44 berkas mentah** berhasil diunduh dan **100% cocok** dengan `MANIFEST.csv`.
- **Waktu eksekusi pipeline:** Total **6,84 detik** (`ekstraksi` 1,6 s, `silver` 0,9 s, `gold` 1,3 s, `validasi` 1,4 s) dengan status **24/24 aturan validasi lolos**.
- **Kesamaan keluaran:** Seluruh berkas Parquet, CSV, dan laporan tidak memunculkan selisih di `git status`, dan hasil pembandingan isi terhadap `HEAD` menunjukkan **`sama=True`** pada ke-5 berkas Parquet maupun ke-4 tabel di `gold.sqlite`.

---

## 2. Lapis Silver (`data/silver/silver.parquet`)

### Kenapa Dilakukan
- Memastikan seluruh format mentah BNPB (JSON DataStore & XLSX dengan variasi tata letak) serta pembanding WDI sudah diseragamkan ke skema standar **11 kolom wajib** (`src/common/skema.py`) tanpa sel kosong pada kolom kunci dan nilai numerik.
- Memverifikasi provenans (*lineage*) setiap observasi agar tiap baris selalu terikat ke berkas sumber asli (`_berkas_raw`) dan sidik kriptografinya (`_sha256_raw`), serta tidak terjadi penggabungan paksa antarberkas pada lapisan Silver.

### Perintah Verifikasi
```powershell
python -m src.common.skema data/silver/silver.parquet

@'
import pandas as pd
df = pd.read_parquet("data/silver/silver.parquet")
print("Ukuran:", df.shape)
print("Kolom:", df.columns.tolist())
print(df.head(5)[["sumber", "seri_kode", "wilayah_kode", "periode", "rincian", "nilai", "satuan", "_berkas_raw"]].to_string(index=False))
'@ | python -
```

### Hasil Pembahasan
- Pemeriksa skema starter (`src.common.skema`) berstatus **LOLOS**: **7.535 baris × 11 kolom**.
- Mencakup **11 seri** (9 seri korban BNPB, 1 seri `jumlah_penduduk`, 1 seri pembanding WDI `EN.CLC.MDAT.ZS`), **39 kode wilayah** (38 provinsi BPS susunan 2025 + kode `9999` Indonesia), rentang periode **2009–2025**, dan berasal dari **24 berkas sumber** yang seluruhnya cocok dengan `MANIFEST.csv`.

---

## 3. Lapis Panel Gold (`data/gold/panel.parquet` & `panel_lebar.parquet`)

### Kenapa Dilakukan
- Mengubah data Silver yang masih memuat banyak berkas/rincian menjadi panel analitik **satu nilai per sel (`provinsi × periode × indikator`)** menggunakan aturan prioritas kanonik (mengutamakan snapshot terbaru 20 Oktober dan memilih deret agregat utama, sementara 5.410 baris rincian per jenis bencana/non-kanonik tetap disimpan di Silver untuk audit).
- Memisahkan representasi kosong secara eksplisit lewat `status_sel` daripada melakukan imputasi statistik, karena kekosongan data kebencanaan bersifat *structurally missing* (belum diterbitkan BNPB atau provinsi pemekaran belum terbentuk).
- Menyediakan kolom turunan (`nilai_per_100rb` dan `nilai_log1p`) untuk analisis lintas provinsi dengan distribusi menceng (*right-skewed*), tanpa mengubah `nilai` asli, serta membawa kolom `penanda` anomali dari Sprint 1.

### Perintah Verifikasi
```powershell
@'
import pandas as pd
p = pd.read_parquet("data/gold/panel.parquet")
pw = pd.read_parquet("data/gold/panel_lebar.parquet")
print("panel.parquet:", p.shape, "| panel_lebar.parquet:", pw.shape)
print("\nDistribusi status_sel:")
print(p["status_sel"].value_counts())
print("\nContoh penelusuran 1 sel (Aceh, kejadian, 2021):")
contoh = p[(p["wilayah_kode"] == 1100) & (p["periode"] == "2021") & (p["seri_kode"] == "kejadian")]
print(contoh[["indikator", "wilayah_kode", "nama_wilayah", "periode", "nilai", "nilai_per_100rb", "nilai_log1p", "status_sel", "penanda", "_berkas_raw"]].to_string(index=False))
'@ | python -
```

### Hasil Pembahasan
- `panel.parquet` berukuran **3.382 baris × 16 kolom** (10 indikator di 38 provinsi tanpa baris nasional `9999`), sedangkan `panel_lebar.parquet` berukuran **608 baris × 14 kolom**.
- Distribusi `status_sel`: **1.374 `terisi`**, **1.772 `tidak_diterbitkan`**, dan **236 `belum_ada`** (Kalimantan Utara pra-2012 dan 4 DOB Papua pra-2022).
- Setiap sel terisi tertelusur 100% ke Silver dan berkas mentah asalnya; misalnya sel Aceh (`1100`), `kejadian [jumlah]`, tahun `2021` bernilai **279**, berstatus `terisi`, dan menunjuk langsung ke berkas JSON DataStore BNPB di `_berkas_raw`.

---

## 4. Penyimpanan Relasional SQL (`data/gold/gold.sqlite`)

### Kenapa Dilakukan
- **Penegakan skema dan integritas kunci:** Berbeda dari lapis mentah Bronze (`data/raw/` JSON/XLSX) yang memakai pendekatan *schema-on-read* untuk menjaga keaslian struktur sumber, lapis Silver dan Gold membutuhkan *schema-on-write* dengan tipe kolom baku dan **Primary Key komposit** (`src/gold/skema.sql`) agar baris duplikat otomatis ditolak (`IntegrityError`).
- **Portabilitas & reproduksibilitas:** SQLite dipilih karena bersifat *serverless* dan tersimpan dalam satu berkas mandiri (`data/gold/gold.sqlite`), sehingga bisa di-query langsung oleh siapa pun tanpa perlu menyiapkan server database eksternal.
- **Verifikasi kesetaraan SQL vs Parquet:** Modul `src/gold/muat_sql.py` memvalidasi otomatis bahwa jumlah baris tiap tabel SQL sama persis dengan berkas Parquet asalnya.

### Perintah Verifikasi
```powershell
@'
import sqlite3
c = sqlite3.connect("data/gold/gold.sqlite")
print("Objek SQL:", c.execute("SELECT name, type FROM sqlite_master WHERE type IN ('table','view')").fetchall())
for t in ("silver", "panel_gold", "tabel_nasional", "tabel_rekonsiliasi"):
    print(f"{t}: {c.execute(f'SELECT COUNT(*) FROM {t}').fetchone()[0]:,} baris")
print("\nContoh query tabel_nasional (2009 & 2025):")
for row in c.execute("SELECT periode, seri_kode, nilai, asal FROM tabel_nasional WHERE periode IN ('2009','2025') ORDER BY periode, seri_kode"):
    print(row)
c.close()
'@ | python -
```

### Hasil Pembahasan
- Basis data memuat **4 tabel utama** (`silver`, `panel_gold`, `tabel_nasional`, `tabel_rekonsiliasi`) dan **2 view alias** (`panel`, `rekonsiliasi`).
- Jumlah baris SQL **100% cocok** dengan Parquet:
  - `silver`: **7.535 baris**
  - `panel_gold`: **3.382 baris**
  - `tabel_nasional`: **90 baris**
  - `tabel_rekonsiliasi`: **136 baris**
- Contoh query `tabel_nasional` memperlihatkan pemisahan asal angka secara eksplisit: seri `EN.CLC.MDAT.ZS` pada tahun **2009** tercatat dengan `asal = 'pembanding'` (`0.160589721908345`), sedangkan seri BNPB tahun **2025** tercatat dengan `asal = 'baris_indonesia'` (kode nasional `9999`).

---

## 5. Tabel Rekonsiliasi & Validasi (`tabel_rekonsiliasi.parquet` & `reports/validasi.md`)

### Kenapa Dilakukan
- Memasangkan seri utama dengan seri pembanding pada level nasional tanpa menyembunyikan atau memaksa `selisih` menjadi nol, melainkan menghitung selisih secara dinamis dari tabel nasional/Silver saat `pipeline.py` dijalankan (`src/gold/rekonsiliasi.py`) dan mengklasifikasikannya ke kategori penjelasan baku.
- Memastikan seluruh periode pengamatan utama (`2009–2025`) tetap tampil di tabel rekonsiliasi meskipun tidak memiliki pasangan beririsan langsung.
- Menguji kepatuhan seluruh lapis data melalui **24 aturan validasi** (`R01`–`R14` Silver dan `R15`–`R24` Gold & Rekonsiliasi) yang hasilnya dirangkum otomatis di `reports/validasi.md`.

### Perintah Verifikasi
```powershell
@'
import pandas as pd
r = pd.read_parquet("data/gold/tabel_rekonsiliasi.parquet")
print("Total baris:", len(r))
print("\nDistribusi kategori_penjelasan:")
print(r["kategori_penjelasan"].value_counts())
print("\nBaris dengan selisih terhitung:")
print(r[r["selisih"].notna()][["pasangan_id", "periode", "seri_kode", "nilai_seri_utama", "nilai_pembanding", "selisih", "kategori_penjelasan"]].to_string(index=False))
'@ | python -

Get-Content reports\validasi.md -TotalCount 35
```

### Hasil Pembahasan
- `tabel_rekonsiliasi.parquet` berisi **136 baris** (17 periode × 8 seri pasangan dalam 3 pasangan rekonsiliasi), dengan sebaran kategori: **`cakupan berbeda` (107 baris)**, **`vintage berbeda` (18 baris)**, **`metode berbeda` (10 baris)**, dan **`definisi berbeda` (1 baris)**.
- Temuan per pasangan:
  1. **`P1_RASIO_100RB`:** Hitungan rasio per 100 ribu penduduk (`korban_mengungsi_per_100rb` dan `korban_meninggal_hilang_per_100rb`) tahun 2025 cocok sempurna dengan terbitan BNPB (**`selisih = 0.0`**, kategori `metode berbeda`).
  2. **`P2_KAB_VS_PROVINSI`:** Agregasi kabupaten/kota terhadap rekap provinsi tahun 2021–2022 cocok sempurna untuk seluruh seri korban (`selisih = 0.0`, `metode berbeda`), sedangkan `kejadian` berselisih **`+49` (2021)** dan **`+51` (2022)** yang dijelaskan sebagai **`vintage berbeda`** akibat jeda pemutakhiran data BPBD/rekap provinsi.
  3. **`P3_BNPB_VS_WDI`:** Perbandingan seri BNPB dengan WDI `EN.CLC.MDAT.ZS` memiliki **0 tahun beririsan langsung** (WDI berakhir 2009, BNPB mulai 2010), dan pada komparasi konteks 2025 (`3,85%` vs baseline 1990–2009 `0,16%`, selisih `+3,69%`) dijelaskan sebagai **`definisi berbeda`** karena WDI hanya mencakup 3 bencana iklim dari CRED EM-DAT sementara BNPB mencatat seluruh jenis bencana.
- Validasi akhir di `reports/validasi.md` mencatat **24/24 aturan lolos** (`0` gagal).

---

## Ringkasan Pelaporan Tugas (Papan Tim)

```
- **Catatan waktu jalan (komentar tugas):**
  - Total waktu jalan reproduksi klon bersih: **6,84 detik** (`ekstraksi` 1,6 s, `silver` 0,9 s, `gold` 1,3 s, `validasi` 1,4 s), **24/24 aturan validasi lolos**, seluruh keluaran Silver, Panel Gold, Tabel Nasional, Tabel Rekonsiliasi, dan 4 tabel SQLite terverifikasi identik dengan `HEAD`.
