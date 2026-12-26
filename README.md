<div align="center">

<img src="assets/banner.svg" alt="Argii Enhance — Video Studio untuk Android" width="100%"/>

**Argii Enhance** — studio analisis &amp; peningkatan video yang berjalan sepenuhnya di perangkat Android Anda: konversi **SDR → HDR**, pembuatan **Dolby Vision**, **remux lossless**, **grading + LUT**, sampai **validasi hasil ekspor otomatis**.

![Version](https://img.shields.io/badge/version-0.2.0_beta-8B5CF6?style=for-the-badge&logo=android&logoColor=white)
![Platform](https://img.shields.io/badge/Android-11%2B_(API_30)-22D3EE?style=for-the-badge&logo=android&logoColor=white)
![ABI](https://img.shields.io/badge/ABI-arm64--v8a_·_16KB_page-F59E0B?style=for-the-badge&logo=arm&logoColor=white)
![UI](https://img.shields.io/badge/UI-Bahasa_Indonesia-EC4899?style=for-the-badge&logo=googletranslate&logoColor=white)
![Lokal](https://img.shields.io/badge/Pemrosesan-100%25_di_perangkat-34D399?style=for-the-badge&logo=shield&logoColor=white)

*Semua pemrosesan terjadi lokal di HP Anda — tidak ada video yang diunggah ke server.*

</div>

<a id="fitur"></a>
## 🌟 Fitur Unggulan

<img src="assets/highlights.svg" alt="Enam fitur unggulan Argii Enhance" width="100%"/>

### 1. Konversi SDR → HDR langsung di GPU
Video SDR (Rec.709) dinaikkan ke HDR10 (PQ / SMPTE ST 2084) atau HLG (ARIB STD-B67) dengan *inverse tone mapping* yang dihitung per frame oleh shader **OpenGL ES 3**, lengkap dengan pemetaan gamut **BT.709 → BT.2020** dan target puncak hingga **10.000 nits**. Tersedia 4 metode konversi — *Default ★, BT.2446 Method A, Soft-knee, dan Linear* — plus pengaturan peak (nits) dan diffuse white (default mengikuti rekomendasi **BT.2408: putih 203 nits, peak 1000 nits**).

### 2. Pembuatan Dolby Vision Profil 8.1 & 8.4
Dari sumber SDR, aplikasi dapat menghasilkan Dolby Vision profil **8.1** (kompatibel HDR10 — direkomendasikan ★) atau **8.4** (diputar sebagai HLG, seperti rekaman iPhone). RPU digenerate oleh **libdovi**, di-*inject* ke bitstream HEVC 10-bit via FFmpeg, record **dvcC/dvvC** disisipkan ke kontainer MP4, lalu hasilnya **divalidasi ulang** otomatis. Di HP tanpa dukungan Dolby Vision, hasil tetap terbaca sebagai HDR10/HLG biasa.

### 3. Remux Lossless oleh Engine Rust
Mode **Remux (salin stream)** menyalin sampel video & audio apa adanya tanpa encode ulang — kualitas 100% terjaga, proses sangat cepat, dan ini **satu-satunya cara mempertahankan Dolby Vision penuh** (RPU + record) serta metadata dari video sumber. Semua operasi remux dan patch kontainer dikerjakan oleh **engine Rust kustom** (`libhidzz_engine`) melalui JNI.

### 4. Grading 12-Parameter + LUT `.cube`
Panel grading profesional dengan 12 kontrol: *exposure, contrast, gamma, saturation, highlight, shadow, temperature, tint, vibrance, black level, white level*. Impor **LUT `.cube` 1D maupun 3D** (LUT 1D otomatis dikonversi ke grid 3D) dengan pengaturan **intensitas (%)**. Grading & LUT dijalankan sebagai **tekstur 3D di GPU** per frame sebelum encode, sehingga hasil ekspor konsisten dengan pratinjau.

### 5. Inspector — Analisis Video Level Parse
Bedah file oleh engine Rust sampai level box MP4: **mastering display (mdcv)**, **content light level (clli)**, **HDR10+ (SEI T.35)**, **RPU Dolby Vision**, profil/tier/level, jumlah NAL RPU/EL, chroma, pixel format, hingga diagnostik engine. Ada juga tab **Kemampuan Pemrosesan** yang memeriksa encoder H.264/HEVC, **HEVC Main10 HDR10**, surface **EGL RGBA1010102 (10-bit)**, encoder/decoder Dolby Vision, dan layar HDR perangkat Anda — plus fitur **Uji Pelestarian Dolby Vision** yang me-remux file dengan dua muxer berbeda lalu membaca ulang hasilnya.

### 6. Ekspor Transparan: Laporan + Validasi Otomatis
Ekspor berjalan sebagai *foreground service* dengan **notifikasi progres** dan tombol batal. Setelah selesai, **file hasil dibaca ulang oleh engine Rust** dan dilaporkan apa adanya: codec, resolusi, FPS, bit depth, format HDR, record Dolby Vision, RPU, audio, sinkronisasi A/V, dan durasi terhadap sumber — sehingga Anda tahu persis apakah HDR/DV benar-benar "bertahan" di file keluaran.

---

<a id="cara-kerja"></a>
## 🧠 Cara Kerja

<img src="assets/pipeline.svg" alt="Alur pemrosesan Argii Enhance" width="100%"/>

Argii Enhance tidak memakai satu jalur encode untuk semuanya. Sebelum ekspor, **Planner** menyusun rencana berdasarkan hasil analisis file dan kemampuan perangkat, lalu memilih satu dari **4 backend** pemrosesan. Perubahan yang memengaruhi kualitas (misal encode ulang menghapus metadata dinamis) diumumkan sebelumnya sebagai **peringatan**, dan syarat yang tidak terpenuhi ditampilkan sebagai **blokir** — bukan gagal diam-diam.

| Backend | Teknologi | Cocok untuk |
|---|---|---|
| **Media3 Transformer** | Encode ulang hardware MediaCodec | Proses cepat & hemat baterai; otomatis fallback tone-map SDR bila encoder HDR tak tersedia |
| **Pipeline OpenGL ES (Argii)** | Shader GPU + MediaCodec | SDR→HDR, grading, dan LUT dengan hasil yang mengikuti pratinjau; butuh encoder Main10 + surface EGL 10-bit |
| **FFmpeg · x265** | Software HEVC Main10 10-bit + LUT tetrahedral | Konsisten di semua HP; jalur utama pembuatan Dolby Vision (RPU generate + inject) |
| **Remux Rust** | Stream copy oleh engine Rust | Paling cepat, kualitas 1:1, mempertahankan Dolby Vision |

Setelah encode/remux selesai, **finishing kontainer** dijalankan oleh engine Rust: patch penanda warna `colr nclx` **BT.2020 PQ/HLG** (yang tidak ditulis oleh muxer Android) dan penyisipan `dvcC/dvvC` untuk Dolby Vision — dua hal kecil yang sering membuat file HDR "hilang" warnanya di pemutar lain.

---

<a id="instalasi"></a>
## 📲 Instalasi

**Persyaratan**

| Syarat | Keterangan |
|---|---|
| OS | Android 11 (API 30) atau lebih baru |
| Arsitektur | arm64-v8a (semua HP modern) |
| Ruang | ± 35 MB untuk pemasangan |
| Lainnya | Izin notifikasi (Android 13+) agar progres ekspor tampil |

**Langkah pemasangan**

1. Unduh `Argii-Enhance-v0.2.0.apk`.
2. Buka file APK dari pengelola berkas; bila muncul peringatan *"install dari sumber tidak dikenal"*, izinkan pemasangan untuk aplikasi tersebut (ini normal karena aplikasi didistribusikan di luar Play Store).
3. Tekan **Install** dan tunggu selesai.
4. Buka **Argii Enhance** — tab Home akan menampilkan status engine (versi, arsitektur, jumlah thread CPU) sebagai tanda semuanya siap.

> 💡 Aplikasi meminta izin notifikasi saat ekspor pertama kali. Tanpa izin ini ekspor tetap berjalan, hanya saja progres tidak muncul di status bar.

---

<a id="pemakaian"></a>
## 🚀 Panduan Pemakaian

Aplikasi terdiri dari **6 tab** dengan alur kerja kiri → kanan:

| Tab | Fungsi |
|---|---|
| **Home** | Status engine, ringkasan fitur, riwayat pemrosesan terakhir, info aplikasi |
| **Editor** | Pilih video + pratinjau, analisis otomatis oleh engine Rust, atur codec/resolusi/FPS/kualitas/bitrate/audio |
| **Studio** | Konversi HDR (metode, peak nits, diffuse white), grading 12-parameter, impor LUT `.cube`, target Dolby Vision |
| **Tools** | Mode pemrosesan, pilihan backend, nama & lokasi keluaran, mulai ekspor, laporan validasi |
| **Inspector** | Bedah detail file (HDR/DV/container) + kemampuan perangkat + uji pelestarian DV |
| **Settings** | Default encode, lokasi ekspor, notifikasi, tema, thread engine |

### Alur dasar (pemakaian pertama kali)

1. **Pilih video** — buka tab **Editor**, tekan *Pilih video dari galeri*. Aplikasi langsung menganalisis file (resolusi, bitrate, HDR, Dolby Vision) dan menampilkan pratinjau yang bisa diputar.
2. **Atur keluaran** — masih di Editor: pilih codec (H.264/HEVC), resolusi (Sumber/2160p/1440p/1080p/720p/480p), kualitas (*Hemat/Seimbang/Tinggi*) atau bitrate manual, FPS, serta audio (*pertahankan* / *hapus audio*).
3. **(Opsional) Atur HDR/LUT di Studio** — bila ingin naik ke HDR: pilih keluaran **HDR10 atau HLG**, metode konversi, target peak; atau pasang **LUT `.cube`** dan geser slider grading sesuai selera.
4. **Ekspor di Tools** — pilih mode **Encode ulang** atau **Remux (salin stream)**, cek ringkasan *Rencana Ekspor* (backend, metode, codec, audio), tentukan nama berkas & lokasi (*Galeri Movies/Argii* atau folder aplikasi), lalu tekan **Mulai ekspor**. Progres tampil di notifikasi dan bisa dibatalkan.
5. **Cek laporan** — setelah selesai, kartu **Hasil Ekspor** menampilkan pemeriksaan yang **dibaca ulang dari file jadi**. Hijau berarti lolos; ada catatan/× bila sesuatu tidak bertahan (mis. encoder HP tidak mendukung HDR).
6. **Dalami di Inspector** — untuk file tertentu, jalankan *Analisis* untuk melihat mdcv/clli/HDR10+/RPU, atau **Uji pelestarian Dolby Vision** untuk memastikan DV tidak rusak setelah di-remux.

### Resep cepat

<details>
<summary><b>🎬 Ubah video SDR biasa menjadi HDR10</b></summary>

1. Editor → pilih video → pastikan codec **HEVC** (HDR butuh HEVC 10-bit).
2. Studio → aktifkan **SDR→HDR** → keluaran **PQ (HDR10)** → biarkan peak **1000 nits** dan diffuse **203 nits** (rekomendasi ★).
3. Tools → mode *Encode ulang* → backend **Media3 Transformer** atau **Pipeline OpenGL ES** → Mulai ekspor.
4. Cek laporan: baris *Format HDR* harus terbaca PQ.

</details>

<details>
<summary><b>⚡ Salin video tanpa menurunkan kualitas (remux)</b></summary>

1. Editor → pilih video.
2. Tools → mode **Remux (salin stream)** → pengaturan encode otomatis diabaikan (mengikuti sumber).
3. Mulai ekspor — selesai dalam hitungan detik, kualitas identik, Dolby Vision tetap utuh.

</details>

<details>
<summary><b>🌈 Buat Dolby Vision 8.1 dari video SDR</b></summary>

1. Editor → pilih video **SDR** → codec **HEVC**.
2. Studio → keluaran Dolby Vision → profil **8.1 (HDR10) ★**.
3. Tools → mode *Encode ulang* → aplikasi otomatis memakai jalur **FFmpeg · x265** dengan RPU dari libdovi.
4. Setelah ekspor, laporan menampilkan status Dolby Vision (*dipertahankan / dikonversi / hilang*) — dibaca ulang dari file jadi, bukan perkiraan.

</details>

<details>
<summary><b>🎨 Terapkan LUT favorit Anda (DaVinci / platform lain)</b></summary>

1. Studio → *Impor LUT* → pilih file `.cube` (1D atau 3D).
2. Atur **Intensitas (%)** — LUT diterapkan pada sinyal SDR sebelum konversi HDR (gunakan LUT berdomain SDR/Rec.709).
3. Lanjutkan ke ekspor; LUT dijalankan sebagai tekstur 3D di GPU per frame.

</details>

---

<a id="referensi"></a>
## 🎛️ Referensi Pengaturan

### Metode SDR → HDR

| Metode | Karakter |
|---|---|
| **Default ★** | Paling terang — cocok untuk konten yang ingin "pop" di layar HDR |
| **BT.2446 Method A** | Paling natural (rekomendasi ITU-R BT.2446-1) — putih SDR dipetakan ke target peak |
| **Soft-knee** | Hanya highlight yang naik; area midtone tetap |
| **Linear** | Skala linier — kontras paling mudah berubah, cocok untuk percobaan |

> Rekomendasi umum: **peak 1000 nits, diffuse white 203 nits** (BT.2408). Nilai peak lebih tinggi hanya memperluas highlight terang, bukan membuat seluruh gambar lebih terang.

### Parameter grading

| Kontrol | Efek |
|---|---|
| Exposure / Gamma | Kecerahan keseluruhan / kurva midtone |
| Contrast | Kekuatan kontras di sekitar titik tengah |
| Saturation / Vibrance | Intensitas warna global / hanya warna pudar yang didorong |
| Highlight / Shadow | Pemulihan detail area terang / gelap |
| Temperature / Tint | Keseimbangan warna biru–oranye / hijau–magenta |
| Black level / White level | Titik hitam & putih (pedestal) |

### Keluaran ekspor

| Opsi | Pilihan |
|---|---|
| Mode | Encode ulang · Remux (salin stream) |
| Codec | HEVC (H.265) · H.264 (AVC) |
| Resolusi | Sumber · 2160p · 1440p · 1080p · 720p · 480p |
| Kualitas | Hemat · Seimbang · Tinggi (atau bitrate manual, kbps) |
| HDR | Mati (SDR) · HDR10 (PQ) · HLG · Dolby Vision 8.1/8.4 |
| Audio | Dipertahankan (AAC disalin; non-AAC di-encode ulang ke AAC) · Dihapus |
| Lokasi | Galeri `Movies/Argii` · Folder aplikasi |
| Nama | Otomatis `Argii_tanggal_jam.mp4` atau nama kustom |

---

<a id="inspector"></a>
## 🔬 Apa saja yang ditampilkan Inspector?

- **Kontainer** — brand, brand kompatibel, ukuran berkas, jumlah track, fragmented MP4, ukuran `moov`, waktu parsing.
- **Warna & bit depth** — sample entry (fourcc), profil/level/tier, chroma, pixel format, primaries, transfer, matrix, range, rotasi, jumlah frame.
- **Mastering display (mdcv)** — luminansi maks/min, primer RGB (x,y), titik putih.
- **Content light level (clli)** — MaxCLL & MaxFALL (nits).
- **HDR10+ (SEI T.35)** — keberadaan metadata dinamis dan jumlah sampel yang dipindai.
- **Dolby Vision** — record dvcC/dvvC, deskripsi profil, compatibility ID, flag base/enhancement layer & RPU, jumlah NAL RPU/EL, catatan kompatibilitas (mis. profil 5).
- **Audio** — kanal, sample rate, bit per sampel, bitrate terukur vs deklarasi.
- **Kemampuan perangkat** — encoder H.264/HEVC, HEVC Main10 HDR10, surface EGL 10-bit (RGBA1010102), encoder/decoder Dolby Vision, layar HDR.

---

<a id="setelan"></a>
## ⚙️ Setelan Aplikasi

- **Engine** — jumlah thread CPU untuk pemindaian paralel bitstream (RPU/HDR10+).
- **Default Editor** — codec, resolusi, FPS, kualitas, dan bitrate default untuk konfigurasi baru.
- **Ekspor** — lokasi keluaran (galeri/folder aplikasi) dan notifikasi saat ekspor selesai.
- **Aplikasi** — tema **Gelap / Terang / Ikuti sistem**.

---

<a id="batasan"></a>
## ⚠️ Catatan & Batasan Teknis

Disediakan apa adanya supaya hasilnya tidak mengejutkan — aplikasi yang jujur lebih baik daripada klaim palsu:

- **SDR→HDR adalah konversi sintetis** (inverse tone mapping). Hasilnya bukan data HDR asli dari kamera/mastering — highlight diperluas berdasarkan parameter yang Anda pilih.
- **Encode ulang menghapus Dolby Vision** (RPU & layer tambahan tidak ikut ter-encode) dan **metadata dinamis HDR10+**; yang tersisa hanya HDR10 statis. Untuk mempertahankan keduanya, gunakan mode **Remux**.
- **Pembuatan Dolby Vision baru hanya dari sumber SDR** dan mode encode ulang. Profil 5 tidak dapat di-encode ulang (base layer tidak kompatibel) — gunakan Remux.
- **HDR memerlukan HEVC 10-bit**; bila encoder HP tidak mendukungnya, Planner akan memblokir atau menyarankan keluaran SDR.
- **FPS naik memakai duplikasi frame** pada grid waktu tetap (tanpa interpolasi gerak); FPS turun memakai pembuangan frame. Hanya untuk sumber SDR — sumber HDR hanya bisa diturunkan FPS-nya.
- **Backend software (FFmpeg) belum mendukung grading & LUT** kustom; gunakan backend GL/Media3 untuk itu.
- **Pratinjau 3 panel di Studio belum tersedia** (versi beta) — hasil dicek melalui ekspor dan laporan validasi.
- Ekspor **selalu berformat MP4**; galeri memerlukan Android 10+ (versi lebih lama menyimpan di folder aplikasi).

---

<a id="faq"></a>
## ❓ FAQ

**Apakah file saya diunggah ke internet?**
Tidak. Semua analisis, encoding, dan validasi berjalan lokal di perangkat — video tidak pernah keluar dari HP Anda.

**Kenapa hasilnya bukan Dolby Vision padahal sumbernya DV?**
Encode ulang hanya membawa base layer — RPU/EL tidak ikut ter-encode, dan aplikasi memberi tahu Anda sebelum ekspor. Gunakan mode **Remux (salin stream)** agar DV tetap utuh.

**Kenapa HDR hilang setelah ekspor di HP tertentu?**
Beberapa encoder hardware HP tidak mengiklankan dukungan HDR; Media3 akan beralih ke tone-mapping SDR. Laporan validasi akan menandai ini. Solusi: pilih codec HEVC + pastikan *HEVC Main10 HDR10* tersedia di tab Inspector, atau pakai backend **FFmpeg · x265**.

**Apa perbedaan profil 8.1 dan 8.4?**
8.1 kompatibel dengan HDR10 (paling luas didukung ★); 8.4 diputar sebagai HLG — perilaku yang sama seperti rekaman Dolby Vision dari iPhone.

**File HDR hasil ekspor terlihat kusam di pemutar lain?**
Engine Rust otomatis menambahkan penanda warna `colr nclx BT.2020/PQ-HLG` ke kontainer — yang sering tidak ditulis oleh muxer Android. Bila masih kusam, pastikan pemutar mendukung HDR dan layar HP memang mendukung HDR (cek tab Inspector).

---

<a id="spesifikasi"></a>
## 📊 Spesifikasi Teknis

| Item | Nilai |
|---|---|
| Nama aplikasi | Argii Enhance |
| Paket | `com.hidzz.videostudio` |
| Versi | 0.2.0 (versionCode 2) — *beta* |
| Platform | Android 11+ (minSdk 30), target API 35 (Android 15) |
| Arsitektur | arm64-v8a · mendukung halaman memori 16 KB |
| Ukuran APK | ± 35 MB |
| UI | Jetpack Compose (Material 3) · Bahasa Indonesia · tema gelap/terang |
| Engine analisis/remux | Rust (`libhidzz_engine`) via JNI |
| Encode hardware | Media3 Transformer (MediaCodec) |
| Encode software | FFmpeg + libx265 Main10 (`libffmpeg.so`) |
| Dolby Vision | libdovi (RPU generate/inject) + insert `dvcC/dvvC` |
| Pipeline GPU | OpenGL ES 3 + EGL RGBA1010102 (10-bit), GLSL PQ/HLG OETF, inverse BT.2446-1 A |
| Format keluaran | MP4 · `Movies/Argii` (MediaStore) atau folder aplikasi |
| Latar belakang | Foreground service `mediaProcessing` + notifikasi progres dengan tombol batal |

---

<a id="kredit"></a>
## 👤 Kredit & Kontak

- **Dikembangkan oleh** [ArgiiYure](https://tiktok.com/@loastxng) · TikTok [@loastxng](https://tiktok.com/@loastxng)
- Laporan bug/saran: hubungi melalui TikTok di atas.

## 📄 Disclaimer

Argii Enhance disediakan apa adanya (*as-is*) untuk keperluan pemrosesan video pribadi. Pengguna bertanggung jawab atas file yang diproses dan penggunaan hasilnya. Argii Enhance bukan produk afiliasi Dolby Laboratories — dukungan Dolby Vision pada keluaran mengikuti kemampuan perangkat masing-masing.
