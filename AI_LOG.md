# AI_LOG — <Nama tim>

Satu baris per pemakaian AI yang bermakna (ChatGPT, Claude, Copilot, Bravais, dan sejenisnya).
Ringkas dan jujur; transkrip penuh tidak diminta. Yang dinilai bukan "pakai AI atau tidak",
melainkan "mengerti atau tidak" — isi kolom terakhir dengan apa yang Anda ubah dari keluarannya.

| Tanggal | Siapa (NIM) | Alat | Untuk apa | Apa yang diubah dari keluarannya |
|---|---|---|---|---|
| 2026-11-08 | 124450107 | Claude | Panduan langkah Sprint 0: venv, unduh data, push pertama, format baris K-001 log-keputusan | Mengganti NIM dan isi keputusan sesuai kesepakatan tim; unduhan sempat gagal karena path Windows 260 karakter, saya aktifkan LongPathsEnabled lalu unduh ulang |
| 2026-11-13 | 124450107 | Claude | Kerangka pembaca XLSX BNPB (bnpb_xlsx.py) | Kerangka awal salah menaruh Jenis Bencana sebagai kolom lebar dan salah menebak header. Setelah saya jalankan intip.py dan membaca isi 13 berkas, header dicari otomatis dari sel "Provinsi" (kab/kota 2021 berbeda), baris satuan diisi ke kanan, baris INDONESIA/Total dipertahankan |
| 2026-11-13 | 124450107 | Claude | Penulisan baris log K-003 s.d. K-005 | Nomor id kembar dengan K-002 milik rekan, saya geser nomornya; angka dampak_baris diisi 0 karena hanya menandai |
| 2026-11-19 | 124450107 | Claude | Penyambungan ekstraksi (__init__.py) dan pembaca WDI (wdi.py) | Menguji dengan cek_berkas.py sampai 44/44 terbaca; 66 baris EN.CLC.MDAT.ZS ternyata hanya 1 bernilai (2009), saya pertahankan null di pembaca; definisi baris_mentah diubah menjadi 51.074 dan dicatat di log |
| 2026-11-20 | 124450107 | Claude | Verifikasi data_hash antaranggota (tugas #17) dan pemetaan commit ke kartu | Memeriksa sendiri hasil cek hash dan daftar results/ di main, serta hanya mengklaim commit yang benar-benar saya tulis (bukan merge commit) |
| 2026-11-21 | 124450107 | Claude | Penjelasan latihan Transformasi, Integrasi, Validasi (melt, pivot, outer join, pandera) | Hanya untuk memahami konsep; jawaban isian saya cocokkan dengan halaman "Lihat perubahannya" |
| 2026-11-25 | 124450107 | Claude | Draf komentar kartu dan Log Sprint untuk tabel nasional Gold | Kode src/gold/tabel_nasional.py dan keputusan K-047 saya tulis sendiri; saya mengganti teks sesuai angka nyata dari pipeline dan memeriksa tautan blob vs blame |
