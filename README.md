# Geotechnical Intelligence System (WK Rokan)

Web app database geoteknik terintegrasi: peta GIS, log borehole/SPT/CPT, penampang stratigrafi, pencarian SI terdekat, perbandingan parameter, preliminary foundation screening, upload PDF laporan SI, dan export laporan.

Aplikasi ini **satu file statis** (`index.html`). Tidak ada server, tidak perlu build, dan tidak perlu API key.

## Fitur versi hosted
- **Basemap:** citra satelit Esri World Imagery (default), Esri Clarity (citra lebih detail), OpenStreetMap, Esri Topo, atau tanpa basemap. Pindah lewat tombol layer di kanan atas peta. Overlay tambahan: grid koordinat, kota (perkiraan), skala.
- **Zoom detail:** peta bisa di-zoom sampai level 21 (skala ~5 m). Di atas resolusi asli citra (level 17-18 di area pedesaan Riau), tile diperbesar dari level terakhir yang tersedia, jadi gambar tetap tampil walau agak buram.
- **Penyimpanan:** data tersimpan di browser masing-masing pengguna (IndexedDB, dengan cadangan localStorage). Data **tidak** otomatis terbagi antar pengguna atau antar komputer.
- **Berbagi / backup data:** tab Laporan → *Ekspor database (.json)*. Rekan Anda cukup *Impor database (.json)*. Tombolnya ada di tab Upload SI dan tab Laporan.
- **Upload PDF:** teks dibaca di browser memakai pdf.js, lalu diurai dengan parser aturan (regex). Koordinat desimal, DMS dan UTM 47N/48N dikenali, dan sondir kg/cm² dikonversi ke MPa/kPa. Hasilnya selalu ditinjau dulu sebelum disimpan.
- **Upload banyak file sekaligus:** pilih atau tarik beberapa PDF, atau file .zip berisi PDF (subfolder ikut dibaca). File diproses berurutan dengan progres per file, lalu semua hasil tampil di satu tabel tinjauan: ID dan koordinat bisa dikoreksi, dan ada peringatan untuk koordinat kosong, ID duplikat, atau ID yang akan menimpa data lama. Setelah itu simpan sekaligus. PDF hasil scan ditandai; buka file itu sendiri untuk menjalankan OCR, isi manual, atau proses di versi artifact dengan Claude.
- **PDF → Markdown:** setiap PDF diubah dulu menjadi Markdown per halaman. Tabel tetap berbentuk tabel `| … |`, dan tombol *Unduh Markdown (.md)* tersedia. Halaman yang berupa gambar (scan, grafik, log hasil gambar) **tidak** diubah: di versi artifact halaman itu dikirim langsung sebagai gambar ke Claude, sehingga kedalaman dan nilai dibaca dari gambarnya.
- **Parser aturan** mengenali format laporan Indonesia yang umum: tabel lapisan bernomor (*No | Kedalaman | Tebal | Deskripsi*, termasuk deskripsi yang berlanjut ke baris berikutnya), tabel SPT (*No | depth | N1 N2 N3 | ∑N*), header log (*COORDINATE : X / Y*, *FINAL GWL*), dan laporan sondir dengan banyak titik (*Test No. : S - 01 …*, kolom CR/TR/SF/TSF/LSF dalam kg/cm²).
- **Borelog dan tabel SPT (Des 2026):** parser membaca posisi teks di halaman, jadi borelog dengan sumbu kedalaman (kolom angka 0, 1, 2, … m) dan kolom *N1 N2 N3 N-SPT* ikut terbaca walau barisnya tidak memuat kedalaman. Baris SPT dianggap pasti bila N = N2 + N3. Rentang lapisan di akhir baris (*Lempung lanau Abu-abu … 6.45 - 16.00 m*), ringkasan *Layer 1 (0.00 – 1.50m): …*, koma desimal (1,50) dan koordinat UTM berlabel tertukar (*Norting (X) / Easting (Y)*) juga dikenali.
- **Teks hasil baca PDF + Tempel baris tabel:** setelah upload, buka *Teks hasil baca PDF* untuk melihat isi teks per halaman, salin baris tabelnya ke kotak *Tempel baris tabel*, lalu tekan *Urai dan tambahkan ke form* (SPT, lapisan, sondir; jenis baris bisa dipilih).
- **OCR halaman gambar (tanpa API key):** halaman scan dideteksi otomatis dan nomor halamannya diisikan (diutamakan halaman setelah sampul *Boring Log*). Tombol *OCR halaman gambar* menjalankan tesseract.js (bahasa Indonesia + Inggris) di browser dengan pembersihan garis tabel. Hasil OCR scan resolusi rendah tetap bisa salah baca, jadi hanya baris SPT yang konsisten yang diambil otomatis; sisanya bisa disalin dari teks OCR.
- **Koordinat:** desimal, DMS (LU/BT) dan UTM (Easting 6 digit) dikonversi otomatis. Koordinat dengan sistem lain tetap disimpan apa adanya (`coord_raw`) dan ditandai, tidak pernah ditebak.
- **Pilihan sistem koordinat:** form input, lokasi proyek (SI terdekat), tabel tinjauan upload dan tabel tempel bisa memakai *Derajat (lintang, bujur; desimal atau DMS)* atau *UTM 47N/48N (Easting, Northing)*. Data selalu disimpan dalam derajat WGS84. Log titik menampilkan keduanya.
- **Tampilan v2 (13 Des 2026):** desain ulang netral terang/gelap (tombol tema di kanan atas), menu dengan ikon dan indikator geser, tab **Database** (tabel semua titik: filter ID/proyek, filter BH/CPT, urutkan kolom, centang untuk dijadikan pilihan penampang, zoom ke hasil, unduh CSV hasil filter), palet perintah **Ctrl/⌘ K** (cari titik, buka menu, ekspor/impor, ganti tema), notifikasi toast, pembatas peta/panel yang bisa diseret (klik dua kali untuk reset), tombol *tampilkan semua titik* dan *perbesar peta*, koordinat kursor (derajat + UTM) di pojok peta (klik kanan peta untuk menyalin), tombol `/` untuk fokus ke pencarian ID. Pola UI diadaptasi dari komponen gratis Arc (uiarc.dev), beUI dan bencho.dev, ditulis ulang dalam JS biasa tanpa build step. Versi lama ada di `v1-backup/` (jangan ikut di-commit bila tidak perlu).
- **Jenis tiang (13 Des 2026):** tiang pancang beton, bored pile, steel pipe pile (API RP2GEO, ujung plugged) dan helical pile (individual bearing per helix, FS 2). Verifikasi lapangan opsional: pukulan per foot + energi palu (FHWA modified Gates FS 3,5, ENR pembanding) untuk tiang pancang/pipa baja, serta torsi instalasi dari tekanan hidrolik psi × faktor drive head (Qu = Kt·T, AC358) untuk helical.
- **Satuan (13 Des 2026):** tab Pondasi awal punya pilihan SI (kN, m, kPa, kN·m, MPa), Imperial (kip, ft, in, ksf, ft-lb, psi, pukulan/ft) dan Metric (ton, m, mm, t/m², kgf·m, bar, mm/pukulan). Perhitungan tetap dalam SI; pilihan tersimpan di browser. Drive head preset Auger Torque 150,000MAX (152.319 N·m @ 340 bar = 448 N·m/bar = 22,78 ft-lb/psi) untuk konversi tekanan hidrolik ke torsi, dengan peringatan bila di luar rentang 160–340 bar.
- **Klasifikasi Field > Lokasi > Laporan (13 Des 2026):** dropdown di peta dan filter di tab Database dikelompokkan per field (mis. Petani Field › GS Petani › laporan). Klasifikasi otomatis dibaca dari judul laporan/area (pola GS, CGS, SLS, WIP, dll. dan nama field WK Rokan; kata "PHR Duri" diabaikan karena nama kantor). Bisa diubah manual di tab Database (centang titik › Klasifikasi field / lokasi); disimpan sebagai `field` dan `site` di JSON (opsional, file lama tetap terbaca).
- **Koreksi koordinat (13 Des 2026):** di tab Log titik buka *Koreksi koordinat titik*: isi nilai baru dalam Derajat, UTM 47N atau UTM 48N, atau tekan *Geser di peta* lalu seret simbol titik, kemudian *Simpan koordinat*. Data lapisan/SPT/CPT tidak berubah; `coord_raw` mencatat tanggal koreksi dan koordinat tertulis aslinya.
- **Export:** laporan .html (bisa dicetak ke PDF lewat Ctrl/Cmd+P), data .csv, dan database .json.

## Analisis dan pemeriksaan (tab Analisis)

- Pemeriksaan data per titik dan seluruh database: koordinat di luar Indonesia/WK Rokan, koordinat perkiraan atau kembar, celah/tumpang tindih lapisan, urutan kedalaman, N-SPT di luar 0–100, qc yang kemungkinan masih kg/cm², Rf > 10%, MAT kosong, PI > LL, γ tidak wajar.
- Kelas situs SNI 1726:2019 dari N rata-rata harmonik 30 m, Vs30 indikatif (Imai & Tonouchi 1982), SE untuk lempung lunak > 3 m, SF untuk gambut > 3 m.
- SPT terkoreksi: N60 (ER), (N1)60 (Liao & Whitman), φ' Hatanaka & Uchida, Dr Skempton.
- CPT: Ic dan Qtn Robertson (2009), su = (qt − σv)/Nkt, φ' Kulhawy & Mayne, N60 ekivalen Robertson (2012). Klasifikasi lapisan dari CPT memakai Isbt Robertson (2010).
- Likuifaksi Idriss & Boulanger (2014) berbasis SPT dan CPT, input PGA_M dan Mw, LPI Iwasaki.
- Pondasi dangkal: kontrol keruntuhan geser Vesić dan penurunan segera Schmertmann (1978). Tiang: pembanding metode sondir Begemann/Meyerhof (qc·Ap/3 + JHL·K/5).
- SI terdekat: estimasi IDW di lokasi proyek dengan galat validasi silang leave-one-out.
- Virtual borehole: profil N-SPT prediksi ordinary kriging (variogram eksponensial gabungan, selang 95%) dan lapisan dominan di lokasi proyek; peta sebaran N-SPT atau simpangan baku kriging pada kedalaman terpilih.
- Pondasi dangkal memakai faktor muka air tanah Cwq/Cwγ AASHTO LRFD 2012 dan menampilkan qR = φb·qn. Kapasitas tiang dibatasi kekuatan struktur (spun pile ACI 543R, bored pile 0,25f'c·Ag).
- Penampang menampilkan garis elevasi lapisan keras (N ≥ 30).
- Peta: basemap vektor OpenFreeMap (Positron terang, Liberty jalan; gratis tanpa API key, data OpenStreetMap, dimuat dari unpkg saat dipilih) dan opsi "Nilai N-SPT pada … m" yang memberi label warna N di setiap titik (merah < 10, hijau 10–30, biru > 30).
- Perbaikan hasil verifikasi hitung tangan: σ'v diintegrasi eksak per batas lapisan/MAT, data SPT tepat di dasar lapisan terakhir ikut dirata-rata, α API untuk ψ > 1, β bored pile dikali N/15 bila N < 15, tabel δ/fmax/Nq/qmax API pasir sesuai baris kepadatan.

## Tampilan

- v3 (Desember 2026): gaya monokrom netral dengan aksen oranye keselamatan, judul Inter tebal, tombol berbentuk pil dan header kapsul mengambang (terinspirasi supahero.io, tanpa menyalin aset).
- Pemilih peta ringkas (ikon lapisan di kanan atas peta): kartu pratinjau basemap 3 kolom dan saklar overlay.
- **Bahasa dan tema (23 Des 2026):** tombol palet di kanan atas membuka pilihan bahasa (Indonesia, English), mode (perangkat, terang, gelap) dan lima tema warna (Standar, Air tanah, Pasir, Hutan, Kontras tinggi). Pilihan tersimpan per browser (`gis-lang`, `gis-theme`, `gis-tema`). Laporan .html mengikuti bahasa yang dipilih. Nama proyek, deskripsi lapisan dan data lain dari laporan tidak diterjemahkan, dan hasil hitungan tidak bergantung pada bahasa.
- **Menambah teks baru:** tulis teks Indonesia di dalam `_t('...')` atau `` _t`... ${nilai} ...` ``, lalu tambahkan padanannya di kamus `EN` pada `index.html`. Nilai menjadi `{0}`, `{1}`, dan seterusnya. Teks tanpa padanan tetap tampil dalam bahasa Indonesia. Teks yang disimpan ke database (misalnya status) tetap bahasa Indonesia dan diterjemahkan hanya saat ditampilkan.

## Sinkronisasi antar perangkat (laptop, iPad, HP)

Data aplikasi disimpan per browser (IndexedDB). Agar semua perangkat melihat database yang sama, buka tab **Database** → **Sinkronisasi antar perangkat**:

1. Buat repository **private** `geotech-data` (tautan ada di aplikasi).
2. Buat fine-grained token dengan izin **Contents: Read and write** hanya untuk repo itu.
3. Tempel token, tekan **Simpan & sinkronkan**. Data perangkat ini digabung ke `geotech-db.json` di repo tersebut.
4. Perangkat lain: buka **Salin tautan pengaturan** di perangkat lain, atau tempel token yang sama.

Setiap perubahan dikirim otomatis (jeda 1,5 detik); perangkat lain menarik data saat dibuka, saat kembali aktif, dan tiap 1 menit. Penggabungan 3 arah per titik (berdasarkan `id`), jadi tambah/ubah/hapus dari perangkat berbeda tetap tergabung; bila titik yang sama diubah di dua perangkat, versi perangkat yang menyinkron terakhir menang. Token hanya tersimpan di localStorage perangkat dan hanya dikirim ke api.github.com. Data tidak ditaruh di repo aplikasi ini karena repo ini publik.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `geotech-intelligence`.
2. Upload `index.html`, `README.md` dan `.nojekyll` ke branch `main`. Bisa lewat *Add file → Upload files*, atau dengan perintah:
   ```bash
   git init && git add . && git commit -m "Initial version"
   git branch -M main
   git remote add origin https://github.com/<akun-anda>/geotech-intelligence.git
   git push -u origin main
   ```
3. Buka **Settings → Pages**. Pada *Source*, pilih *Deploy from a branch*, branch `main`, folder `/ (root)`, lalu **Save**.
4. Setelah 1–2 menit, aplikasi bisa dibuka di `https://<akun-anda>.github.io/geotech-intelligence/`.

**Catatan repository privat:** GitHub Pages untuk repository privat butuh paket GitHub Pro/Team/Enterprise. Halaman yang dihasilkan tetap bisa dibuka publik. Kalau isinya tidak boleh publik, pakai hosting internal (lihat di bawah).

## Alternatif hosting
- **Vercel / Netlify:** import repository, framework "Other", tanpa build command, output directory `/`.
- **Server internal / intranet:** salin `index.html` ke web server mana pun (IIS, nginx, Apache). Komputer pengguna tetap perlu akses internet ke CDN dan tile peta (lihat dependensi).

## Dependensi eksternal (dimuat saat runtime)
| Kegunaan | Sumber |
|---|---|
| Leaflet 1.9.4 | cdnjs.cloudflare.com |
| pdf.js 3.11.174 | cdnjs.cloudflare.com (dimuat saat upload PDF) |
| JSZip 3.10.1 | cdnjs.cloudflare.com (dimuat saat upload .zip) |
| Font Inter, Space Grotesk | fonts.googleapis.com |
| Tile OSM | tile.openstreetmap.org (patuhi tile usage policy; untuk pemakaian berat pakai penyedia tile sendiri) |
| Tile Esri | server.arcgisonline.com (pemakaian non-komersial/evaluasi; untuk produksi cek ketentuan Esri / ArcGIS Location Platform) |

## Alur kerja tanpa API key (pakai langganan Claude)
Ekstraksi PDF dengan AI dilakukan di **versi artifact di claude.ai**, yang memakai langganan Claude Anda. Versi hosted cukup menerima hasilnya.

1. Buka artifact *Geotechnical Intelligence System* di claude.ai, lalu masuk ke tab **Upload SI**.
2. Upload PDF laporan SI. Untuk banyak laporan, pilih beberapa PDF sekaligus atau satu file .zip; opsi **Ekstraksi dengan Claude** aktif otomatis per file, termasuk PDF hasil scan. Untuk satu PDF, tekan **Ekstraksi dengan Claude** (atau **Baca halaman scan dengan Claude**).
3. Periksa form tinjauan, lalu tekan **Simpan ke database**. Ulangi untuk setiap titik.
4. Di bagian **Database titik SI** (tab Upload SI), tekan **Ekspor database (.json)**.
5. Buka versi hosted, masuk ke tab **Upload SI**, lalu tekan **Impor database (.json)** dan pilih file tadi.

Format .json kedua versi sama (`{"format":"geotech-si-db","version":1,"data":[...]}`; daftar titik biasa juga diterima). Impor selalu **menggabungkan**: titik dengan ID sama diperbarui, titik lain tetap ada. Jadi data bisa bolak-balik di antara kedua versi tanpa ada yang hilang.

## Yang butuh API key atau backend (belum ada di versi ini)
- **Database bersama multi-user**, misalnya Supabase/PostGIS atau Firebase. Butuh backend dan kunci proyek. Saat ini setiap browser menyimpan datanya sendiri.
- **Ekstraksi PDF dengan AI langsung di versi hosted.** Ini butuh Claude API key, jadi sengaja tidak dipakai. Gunakan alur kerja artifact → .json di atas.
- **Basemap komersial** seperti Mapbox, MapTiler atau Google. Butuh API key masing-masing.

## Batasan teknis
- Rekomendasi pondasi hanya untuk **screening awal** dan memakai korelasi empiris (Skempton, Meyerhof-Bowles, metode α/β, Meyerhof tip). Hasilnya tidak menggantikan penyelidikan tanah spesifik lokasi maupun desain oleh geotechnical engineer yang berwenang.
- Batas WK Rokan dan posisi kota di peta hanya indikatif, bukan data resmi.
- Parser PDF bersifat heuristik. Format laporan kontraktor yang berbeda bisa terbaca keliru, jadi selalu periksa form tinjauan sebelum menyimpan.
