# Paper 3A — Working Draft: Section 2 (RELATED WORK)

- Bahasa: Bahasa Indonesia (manuskrip kerja; konversi Inggris menyusul setelah seluruh bagian lengkap, atas keputusan Bapak 9 Des).
- Sumber: pustaka 75 PDF `paper-3A/` (ringkasan terverifikasi 5 pembaca paralel) + buku teori wavelet.
- Status: **RELATED WORK DRAFTED (Bahasa Indonesia), menunggu review.** Tabel 2 naskah global ada di sini; tabel METHOD bergeser menjadi Tabel 3–5 di manuskrip.
- Konvensi: `[CIT: ...]`; penomoran referensi model IEEE ditugaskan SETELAH Introduction–Discussion lengkap.

---

# BAGIAN DRAFT (BAHASA INDONESIA)

## 2. RELATED WORK

### 2.1. Dasar Teori Transformasi Wavelet

Teori wavelet berkembang dari basis ortogonal piecewise-constant Haar (1909) menuju formulasi modern pada 1980-an oleh Grossmann dan Morlet untuk analisis sinyal seismik, lalu dimatiskan oleh konstruksi basis ortonormal berdukungan kompak Daubechies dan kerangka analisis multiresolusi (MRA) Mallat yang mewujudkan dekomposisi sebagai bank filter dua kanal [CIT: Daubechies, 1992; Mallat, 2009; Chui, 1992]. Dalam MRA, sinyal direkursikan oleh pasangan filter low-pass dan high-pass ortogonal; dekomposisi wavelet standar (DWT) hanya memecah cabang aproksimasi sehingga menghasilkan band oktaf, sedangkan wavelet packet transform (WPT) memecah kedua cabang dan menghasilkan $2^J$ sub-band berlebar seragam — resolusi yang lebih sesuai untuk ucapan yang menempati pita rendah hingga tinggi sekaligus [CIT: Graps, 1995; Polikar; Cansel et al., 2023]. Tinjauan konseptual Graps dan tutorial Polikar merangkum alasan migrasi dari Fourier ke wavelet: sinyal non-stasioner dengan transien tajam lebih tepat dilokalisasi oleh basis waktu-frekuensi [CIT: Graps, 1995; Polikar].

### 2.2. Pemilihan Basis Wavelet: Kriteria dan Dampaknya

Studi-studi yang secara eksplisit menyoroti kepekaan hasil terhadap pilihan basis membentuk bukti bahwa keputusan ini material, namun tanpa protokol yang disepakati. Ganchev dkk. mengevaluasi sembilan basis untuk parametrisasi ucapan pada skala ERB (Battle-Lemarie-5 terbaik; perbaikan EER relatif 2,3–4,2% terhadap baseline MFCC) dan menyimpulkan bahwa praktik coba-coba harus digantikan kriteria eksplisit [CIT: Ganchev et al., 2014]. Saraswathy dkk. menyaring 56 kandidat mother wavelet untuk klasifikasi tangis bayi dengan tiga kriteria bertingkat — kemiripan cross-correlation dengan sinyal, regularitas berbasis uji-t, dan akurasi klasifikasi — dan memperoleh dmey sebagai basis terbaik [CIT: Saraswathy et al., 2014]. Bassett dkk. menunjukkan panjang filter berdampak lebih besar daripada tipe filter, merekomendasikan panjang ≥ 8 dan pelaporan pilihan secara eksplisit, serta menemukan MODWT lebih stabil daripada DWT [CIT: Bassett et al., 2016]. Pada domain ucapan dan ECG, studi komparatif menegaskan hal yang sama: Adiwijaya dkk. menunjukkan akurasi deteksi fibrilasi atrial mencapai 94,17% pada db2 level-4 dan menurun ketika level dinaikkan [CIT: Adiwijaya et al., 2023], sementara Soumya dkk. melaporkan rentang 68–86% pada klasifikasi ucapan balita ASD semata-mata karena arsitektur (DWT vs DWPA), basis (Haar, db4, db8, db16), dan level dekomposisi berubah [CIT: Soumya et al., 2025]. Tabel 2 merangkum kelima studi beserta kriteria dan temuannya. Terkumpul, bukti ini memotivasi desain terkontrol multi-basis pada studi kami — dengan unit analisis tiap basis diturunkan dari kelayakan matematis dekomposisi lima level (Subbab 3.4, persamaan (9)) alih-alih dipilih diam-diam.

**Tabel 2. Studi pemilihan basis wavelet: domain, kandidat, kriteria, dan temuan utama**

| Studi | Domain | Kandidat basis | Kriteria pemilihan | Temuan utama |
|---|---|---|---|---|
| Ganchev et al. (2014) | verifikasi penutur (ucapan) | 9 basis (db12/32/44, Battle-Lemarie-5, Meyer diskret, sym25, coif5, Beylkin, Vaidyanathan) | EER atas dua database (Polycost, NIST 2001) | Battle-Lemarie-5 terbaik; perbaikan EER relatif 2,3–4,2% vs MFCC; bidang butuh kriteria eksplisit |
| Saraswathy et al. (2014) | tangis bayi (patologi) | 56 basis (haar, db, sym, coif, bior, rbio, dmey) | cross-correlation; regularitas (uji-t); akurasi klasifikasi | dmey terbaik; prosedur tiga-kriteria yang dapat direplikasi |
| Bassett et al. (2016) | jaringan otak fMRI | DWT/MODWT × tipe filter × panjang 2–24 | stabilitas estimasi; akurasi klasifikasi | panjang filter ≥ 8; panjang > tipe; MODWT lebih stabil; laporkan pilihan eksplisit |
| Adiwijaya et al. (2023) | ECG fibrilasi atrial | keluarga Daubechies × level dekomposisi | akurasi SVM 5-fold | db2 level-4: 94,17%; akurasi menurun pada level lebih tinggi |
| Soumya et al. (2025) | ucapan balita ASD | Haar/db4/db8/db16 × DWT vs DWPA × level 1–8 | akurasi SVM LOOCV | DWPA 86% vs Haar-DWT 68%; basis, arsitektur, dan level semuanya material |

### 2.3. Agregasi Statistik Koefisien untuk Sinyal Ucapan Patologis

Lapisan kedua literatur menyangkut cara koefisien (kepstral maupun wavelet) diagregasi menjadi vektor fitur. Campo dkk. menghitung statistik per level dekomposisi (rerata, median, rentang interkuartil, simpangan baku, zero-crossing, kurtosis, skewness) lalu memilih fitur berbasis uji-t, mencapai 90,96% pada Emo-DB [CIT: Campo et al., 2016]. Nasrolahzadeh dkk. memakai energi dan entropi Shannon per sub-band WPT dengan pemilihan sub-band NSGA-II untuk diagnosis Alzheimer dari ucapan spontan (98,33%) [CIT: Nasrolahzadeh et al., 2020]. Tasci menggabungkan 1D-LBP dan 20 momen statistik atas sub-band MDWT untuk depresi (94,63%) [CIT: Tasci, 2024]; Tyagi dkk. menunjukkan lima momen statistik MFCC terpilih via SVM-RFE memisahkan sempurna EEG skizofrenia [CIT: Tyagi et al., 2024]; Benayad dkk. mengombinasikan DWT (dmey terbaik) dengan delta-delta MFCC untuk Parkinson (97,5%) [CIT: Benayad et al., 2022]; dan Karan serta Kumar merumuskan wavelet cepstral coefficients dari wavelet packet + analisis Hilbert yang mengungguli baseline MFCC pada dua bahasa [CIT: Karan & Kumar, 2024]. Pola yang menonjol dari himpunan studi ini: komposisi penanda dirakit secara ad hoc — sebagian memakai statistik urutan (minimum/maksimum), sebagian momen, sebagian entropi — tanpa justifikasi terhadap redundansi dan sensitivitas artefak. Studi kami menanggapi hal ini dengan himpunan enam penanda yang berprinsip (momen orde satu sampai empat + energi tak terpusat + entropi ternormalisasi) dan pengecualian statistik urutan yang eksplisit alasannya (Subbab 3.5).

### 2.4. Ucapan untuk Skrining Kesehatan Mental: Konvergensi dan Posisi Data Klinis

Tiga tinjauan besar menegaskan arah lapangan sekaligus kekosongannya. Tinjauan scoping Lombardo dkk. atas 12 studi empiris 2014–2024 menyimpulkan speech emotion recognition menjanjikan untuk diagnosis dini gangguan mental, namun biomarker spesifik-penyakit masih langka [CIT: Lombardo et al., 2025]. Tinjauan sistematis Shuvo dkk. atas 112 studi menemukan DWT mendominasi (43% studi), aplikasi kesehatan mental tumbuh cepat (16%), dan menyebut pemilihan wavelet optimal, validasi klinis, serta generalisasi lintas dataset sebagai kesenjangan terbuka [CIT: Salvi et al., 2025]. Kompilasi Drougkas dkk. memetakan penanda wicara per gangguan (variabilitas pitch menurun pada depresi; jitter/shimmer meningkat pada ansietas; skor MFCC berubah pada skizofrenia) dan menunjukkan unimodal audio berada di 64–72% akurasi [CIT: Drougkas et al., 2024]. Sementara itu, Zhang dkk. membuktikan label diagnosis klinis (MINI/DSM) menghasilkan model yang jauh lebih kuat daripada label self-report [CIT: Zhang et al., 2025], dan Fernandez-Velasco dkk. menemukan representasi continuous wavelet tidak mengungguli fitur prosodi/fonasi pada tugas distress — menegaskan bahwa klaim unggulan representasi harus diuji secara terkontrol, bukan diasumsikan [CIT: Fernandez-Velasco et al., 2026]. Belum ada satu pun korpus berlabel klinis berbahasa Indonesia yang muncul dalam literatur yang ditinjau; posisi inilah yang diisi MHD-Corpus.

Ketiga arus — teori yang menyediakan resolusi seragam WPT, bukti kepekaan basis tanpa protokol, dan agregasi penanda yang belum berprinsip — konvergen pada desain studi ini: lima jalur ekstraksi dibandingkan di atas korpus klinis berlabel psikiater, dengan preprocessing, himpunan penanda, dan standardisasi yang identik, serta transparansi kelayakan unit analisis per basis.

---

**Catatan review Related Work** (bukan bagian naskah):

1. Struktur 4 subbab: teori → pemilihan basis (+Tabel 2) → agregasi statistik → tinjauan kesehatan mental & posisi data klinis; ditutup paragraf sintesis yang menghubungkan langsung ke desain METHOD (persamaan (9), Subbab 3.4–3.5).
2. Tidak ada tumpang tindih angka dengan Introduction: RW membawa detail (kriteria, rentang akurasi, jumlah kandidat basis) yang tidak disebut di Intro — pembagian kerja Intro=sketsa, RW=kedalaman.
3. Semua angka terverifikasi dari ringkasan pembacaan PDF (mis. EER relatif 2,3–4,2% Ganchev; 56 kandidat Saraswathy; panjang filter ≥ 8 Bassett; 68–86% Soumya; 90,96% Campo; 97,5% Benayad).
4. Buku teori (Chui 1992, Daubechies 1992, Mallat 2009, Graps 1995, Polikar) masuk di 2.1 sebagai rujukan fondasi.
5. Penomoran tabel global naskah: Tabel 1 (Intro, SOTA), Tabel 2 (RW, pemilihan basis), Tabel 3–5 (METHOD: durasi, sampel pilot, properti basis) — diterapkan di `Manuscript-3A.docx`.

<!-- STATUS: RELATED WORK DRAFTED (Bahasa Indonesia) — menunggu review; disinkron ke Manuscript-3A.docx bersama INTRODUCTION & METHOD. -->
