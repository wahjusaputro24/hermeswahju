# Paper 3A — Working Draft: Section 3 (Materials and Methods)

- Target journal: SSRG-IJEEE (template: Letter, dua kolom, Times New Roman; submission .docx)
- Status: **SECTION 3 disetujui penuh Bapak 7 Des (pembuka + 3.1–3.6, dwibahasa; empat titik `[review]` dibiarkan terbuka atas keputusan Bapak).** Tersinkron ke manuskrip `Saputro-Fadlil-Murinto-Artikel-3A.docx` (bagian METHOD, persamaan OMML native). Tahap berikut: INTRODUCTION, RESULTS AND DISCUSSION, CONCLUSION + seluruh kalimat tercitasi → baru konversi template SSRG.
- **Bahasa**: sejak permintaan Bapak 7 Des ("bahasa Indonesia dulu"), draf kerja ditulis dalam **Bahasa Indonesia** (Bagian A — untuk review); versi Bahasa Inggris pada Bagian B dibekukan sampai seluruh subbab disetujui, lalu disinkronkan menjadi dasar naskah submission pada tahap formatting. Istilah teknis baku (MFCC, WPT, Z-score, RMS, frame, pre-emphasis, zero-padding) tetap dalam bentuk aslinya mengikuti konvensi penulisan ilmiah Indonesia.
- Konvensi: `[CIT: ...]` = sitasi (nomor ditugaskan pada tahap formatting); `[review: ...]` = titik keputusan Bapak; angka sampel terverifikasi eksekusi.
- File draft kerja di clone lokal — BELUM di-push (push di akhir atas perintah Bapak).

---

# BAGIAN A — DRAF KERJA (BAHASA INDONESIA, untuk review)

## 3. MATERIAL AND METHODS

Studi ini dirancang sebagai karakterisasi sistematis penanda statistik ucapan pada lima jalur ekstraksi fitur yang diterapkan pada korpus ucapan berbahasa Indonesia berlabel klinis yang sama, di bawah kondisi eksperimental yang dijaga identik secara ketat. Sebagaimana ditunjukkan pada Gambar 1, workflow mencakup satu dataset, dua keluarga ekstraksi fitur — jalur Mel-Frequency Cepstral Coefficients (MFCC) dan jalur Packet Wavelet Transform (WPT) yang dievaluasi pada empat basis wavelet (Haar, Meyer, Daubechies, dan Symlet) — satu himpunan enam penanda statistik, dan satu standardisasi Z-score. Karena dataset, preprocessing, definisi penanda, dan standardisasi dijaga tetap sama pada kelima jalur, setiap perbedaan perilaku penanda antar-jalur dapat diatribusikan kepada transformasinya sendiri, bukan kepada kondisi eksperimental. Bagian ini mendeskripsikan dataset (Subbab 3.1), preprocessing (Subbab 3.2), jalur MFCC (Subbab 3.3), jalur WPT (Subbab 3.4), agregasi statistik (Subbab 3.5), dan standardisasi (Subbab 3.6). Seluruh komputasi diimplementasikan pada Python 3.13 menggunakan NumPy, SciPy, dan PyWavelets (PyWT) 1.8.

### 3.1. Dataset: MHD-Corpus

MHD-Corpus adalah korpus ucapan berbahasa Indonesia berlabel klinis yang dikumpulkan melalui program penyaringan di rumah sakit. Korpus memuat 540 rekaman yang terbagi rata menjadi 270 rekaman pasien rawat jalan gangguan mental (MD) dan 270 rekaman kontrol sehat (HC). Kurasi korpus dilakukan melalui proses penyaringan yang dibantu psikiater dan tenaga medis kejiwaan, dan setiap rekaman MD membawa label klinis yang diberikan oleh dokter spesialis psikiatri; dengan demikian label kelas merupakan ground truth klinis, bukan penilaian peneliti.

Pengumpulan data diatur oleh tiga dokumen perlindungan: lembar informasi (information sheet), persetujuan setelah penjelasan (informed consent), dan ethical clearance bernomor DP.04.03/D.XXXVI.12/51/2025 yang terbit pada 27 Oktober 2025. [review: dicantumkan seperti PDF lama, atau dianonimkan?] Lembar informasi memuat tujuan penelitian, pernyataan kerahasiaan, dan pengenalan skenario perekaman. Informed consent mencatat klasifikasi ternomor gangguan mental mengikuti ICD-10 [CIT: WHO, ICD-10], jenis kelamin, usia, asal pasien, aksen atau dialek, serta persetujuan wali pasien. Kriteria inklusi adalah usia 15–60 tahun, kedua jenis kelamin, serta kemampuan memahami bahwa ujaran akan direkam dan berkomunikasi dua arah. Kandidat yang lolos penyaringan tidak diwajibkan berpartisipasi: setiap kandidat terlebih dahulu diperkenalkan ke ruang perekaman dan diberi penjelasan sesuai lembar informasi, dan partisipasi sepenuhnya sukarela — tidak ada paksaan pada tahap mana pun pengumpulan data.

Skenario perekaman terdiri atas satu ujaran, "udara sangat segar", yang disepakati sebelum perekaman. Perekaman hanya diizinkan bagi diagnosis dalam kelas ICD-10 yang didaftarkan untuk direkam: spektrum skizofrenia (F20–F29), gangguan mood (afektif) (F30–F33), gangguan ansietas dan disosiatif (F40–F44), gangguan somatoform (F45), dan gangguan neurotik (F48).

Perekaman berlangsung di ruang kedap suara, jauh dari kebisingan, dengan tempat duduk yang nyaman dan pencahayaan cukup terang. Rantai perekaman terdiri atas mikrofon kondensor, sound card, dan kabel audio standar, yang dioperasikan melalui perangkat lunak Audacity. Seluruh rekaman disimpan dalam format WAV, kanal mono, frekuensi sampling 16 kHz, dan resolusi PCM 24-bit, pada workstation berspesifikasi prosesor Intel Core Ultra 125H (3,60 GHz), RAM 16 GB, dan SSD 512 GB.

Tabel 1 merangkum karakteristik durasi korpus. Kelas MD memiliki total ucapan 872,15 detik (14,54 menit) dengan durasi rerata 3,23 detik (simpangan baku 0,67 detik), sedangkan kelas HC memiliki total 689,38 detik (11,49 menit) dengan durasi rerata 2,55 detik (simpangan baku 0,43 detik).

**Tabel 1. Karakteristik durasi MHD-Corpus**

| Kelas | Jml File | Terpendek (dtk) | Terpanjang (dtk) | Rerata (dtk) | Std (dtk) |
|---|---|---|---|---|---|
| MD | 270 | 1,94 | 6,37 | 3,23 | 0,67 |
| HC | 270 | 1,62 | 4,21 | 2,55 | 0,43 |

*(Jml = jumlah file. Kolom rerata pada draf PDF lama dilabeli "MD" yang bertabrakan dengan singkatan kelas MD; pada draf ini diganti "Rerata"/"Std".)*

Karakterisasi penanda yang dilaporkan pada artikel ini dilakukan atas sampel pilot enam rekaman dari korpus — tiga MD dan tiga HC — sebagaimana didaftar pada Tabel 2. [review: framing "pilot / tahap kelayakan" — lihat catatan review] Korpus penuh 540 rekaman didukung penuh oleh implementasi yang menyertai studi ini, dan analisis pilot merupakan tahap kelayakan studi penanda; karakterisasi korpus penuh disiapkan untuk tahap lanjutan program riset ini.

**Tabel 2. Sampel pilot dalam eksperimen**

| ID Naskah | ID Internal | Kelas | Durasi (dtk) |
|---|---|---|---|
| D1 | d26 | MD | 2,96 |
| D2 | d45 | MD | 5,43 |
| D3 | d51 | MD | 2,68 |
| H1 | s4 | HC | 3,09 |
| H2 | s18 | HC | 2,87 |
| H3 | s31 | HC | 2,90 |
| — | — | **Total** | **19,94** |

### 3.2. Preprocessing

Seluruh rekaman dibaca sebagai file WAV PCM 24-bit dan dikonversi menjadi sampel floating-point berskala satuan dengan membagi setiap sampel oleh 2²³. Seluruh rekaman korpus dibuat melalui rantai perekaman yang sama pada 16 kHz mono (Subbab 3.1); format setiap file yang diproses diverifikasi ulang pada saat pembacaan, sehingga tahap resampling berperan sebagai verifikasi format (resampling identitas), bukan konversi laju sampling. Laju 16 kHz memberikan lebar pita analisis 8 kHz yang merupakan standar pemrosesan ucapan sekaligus mencakup rentang frekuensi yang diperiksa jalur wavelet. Tidak ada kuantisasi lanjutan; seluruh pemrosesan berikutnya menggunakan presisi floating-point penuh.

Untuk menghilangkan perbedaan level antar-rekaman, setiap ujaran dinormalisasi menuju nilai root-mean-square (RMS) yang sama. Misalkan $x[n]$, $n = 0, \ldots, N-1$, menyatakan sebuah ujaran tererekam; nilai RMS-nya adalah

$$\mathrm{RMS}(x) = \sqrt{\frac{1}{N}\sum_{n=0}^{N-1} x^2[n]} \tag{1}$$

dan sinyal ternormalisasinya adalah

$$\tilde{x}[n] = x[n] \cdot \frac{10^{-23/20}}{\mathrm{RMS}(x)} \tag{2}$$

sehingga setiap ujaran memiliki nilai RMS yang identik sebesar $10^{-23/20} \approx 0{,}0708$, yaitu $-23$ dBFS (desibel relatif terhadap skala penuh). Normalisasi sengaja dilakukan sebelum ekstraksi fitur: rekaman dari pasien dan sesi yang berbeda dapat berbeda kekerasan suara (loudness) keseluruhannya, dan penanda statistik yang dihitung pada data belum ternormalisasi akan ikut mencerminkan variabel pengganggu ini. Setelah normalisasi, energi sinyal per ujaran menjadi konstan secara konstruksi; perbedaan antar-kelas pada penanda karenanya menggambarkan bentuk distribusi koefisien, bukan skalanya. Pemeriksaan konsistensi Parseval pada jalur wavelet (dilaporkan bersama hasil) memverifikasi bahwa sifat ini terjaga melintasi transformasi. [review: nomor rujukan silang ditetapkan saat formatting]

Voice activity detection (VAD) tidak diterapkan. Ujaran skenario berdurasi pendek (rerata kelas 2,55 detik dan 3,23 detik; rentang korpus 1,62–6,37 detik) dan direkam di ruang kedap suara dengan satu frasa yang disepakati, sehingga interval non-ucapan minim dan setiap rekaman didominasi ujaran target. VAD berbasis energi karenanya tidak diperlukan, dan mempertahankan gelombang utuh menjaga konteks statistik penuh ujaran, termasuk segmen berenergi rendah serta jeda di dalam ujaran.

Untuk analisis berbasis frame, setiap ujaran ternormalisasi dibagi menjadi frame yang saling bertumpang tindih

$$x_i[m] = \tilde{x}[iH + m], \quad m = 0, \ldots, L-1, \quad i = 0, \ldots, T-1 \tag{3}$$

dengan panjang frame $L = 400$ sampel (25 ms pada 16 kHz) dan pergeseran $H = 160$ sampel (10 ms, tumpang tindih 60%), menghasilkan $T = \lfloor (N - L)/H \rfloor + 1$ frame per ujaran. Pada sampel pilot ($N = 42.920$–$86.920$ sampel), $T$ berkisar 266–541. Representasi terbingkai merupakan unit analisis bagi jalur MFCC dan tiga dari empat basis wavelet; jalur Meyer bekerja pada ujaran penuh karena alasan dukungan filter, sebagaimana dijustifikasi pada Subbab 3.4. Operasi spesifik-cabang yang diterapkan di atas preprocessing bersama ini — pre-emphasis dan windowing pada jalur MFCC — dideskripsikan bersama jalurnya masing-masing (Subbab 3.3).

### 3.3. Ekstraksi Fitur — Cabang A: MFCC

Jalur MFCC merepresentasikan setiap ujaran terpreproses dalam ranah cepstral — pengodean ringkas dari envelope spektral pada skala frekuensi yang berbasis persepsi [CIT: Davis & Mermelstein, 1980]. Lima operasi diterapkan pada setiap ujaran: pre-emphasis, windowing, analisis Fourier, penyaringan Mel, dan transformasi kosinus diskrit.

Pre-emphasis diterapkan pada sinyal ternormalisasi sebelum pembingkaian:

$$y[0] = \tilde{x}[0], \qquad y[n] = \tilde{x}[n] - \alpha\,\tilde{x}[n-1], \quad n \geq 1, \qquad \alpha = 0{,}97 \tag{4}$$

Operasi high-pass orde pertama ini memperkuat komponen frekuensi tinggi ucapan dan meratakan kemiringan spektrum rata-rata, sehingga filterbank Mel bekerja pada spektrum yang lebih seragam.

Setiap frame dari sinyal ter-pre-emphasis kemudian dikalikan dengan jendela Hamming periodik,

$$w[m] = 0{,}54 - 0{,}46 \cos\left(\frac{2\pi m}{M}\right), \quad m = 0, \ldots, M-1, \quad M = 400 \tag{5}$$

yang meredam kebocoran spektral pada batas frame. Frame berjendela di-zero-padding dari 400 menjadi $N_{\mathrm{FFT}} = 512$ sampel — pangkat dua terdekat di atas panjang frame — lalu ditransformasikan dengan fast Fourier transform bernilai real, menghasilkan spektrum daya satu sisi $S_i[k] = |X_i[k]|^2 / N_{\mathrm{FFT}}$ dengan jarak antar-bin frekuensi $16000/512 = 31{,}25$ Hz.

Energi spektral selanjutnya dipetakan ke bank 26 filter segitiga yang tersebar seragam pada skala Mel antara 0 Hz dan batas Nyquist 8 kHz. Skala Mel didefinisikan sebagai

$$\mathrm{mel}(f) = 2595\,\log_{10}\!\left(1 + \frac{f}{700}\right) \tag{6}$$

dengan filter ke-$m$ berfrekuensi pusat $f_m$ pada sumbu Mel; responsnya naik linear hingga satu pada $f_m$ dan turun linear hingga nol pada tepi tetangganya $f_{m-1}$ dan $f_{m+1}$. Energi yang ditangkap filter ke-$m$ pada frame $i$ adalah $E_m[i] = \sum_k S_i[k]\,H_m[k]$, dan konstanta tambahan kecil ($10^{-10}$) diterapkan sebelum logaritma natural demi stabilitas numerik.

Akhirnya, vektor log-Mel 26-dimensi setiap frame di-dekorelasi dengan transformasi kosinus diskrit tipe II (DCT-II) ortonormal:

$$c_j[i] = k_j \sum_{m=0}^{K-1} \log E_m[i] \cos\!\left(\frac{\pi j (2m+1)}{2K}\right), \quad k_j = \begin{cases} \sqrt{1/K}, & j = 0 \\ \sqrt{2/K}, & j \geq 1 \end{cases} \tag{7}$$

dengan $K = 26$. Koefisien ke-nol, $c_0$, dibuang: koefisien ini merepresentasikan rerata log-energi frame dan didominasi oleh intensitas keseluruhan serta kondisi perekaman, bukan oleh bentuk envelope spektral; pada pipeline ini level perekaman sudah dikunci oleh normalisasi RMS Subbab 3.2, sehingga $c_0$ tidak membawa informasi diskriminatif tambahan. Dua belas koefisien $C_1$–$C_{12}$ dipertahankan — titik operasi baku untuk representasi envelope spektral dalam karakterisasi ucapan [CIT: Davis & Mermelstein] — menghasilkan matriks koefisien $T \times 12$ per ujaran ($T = 266$–$541$ pada sampel pilot). Agregasi statistik pada Subbab 3.5 mereduksi setiap dari dua belas kolom matriks ini menjadi enam penanda, sehingga dihasilkan 72 fitur MFCC per rekaman.

### 3.4. Ekstraksi Fitur — Cabang B: Packet Wavelet Transform (WPT)

Cabang kedua menggunakan Packet Wavelet Transform (WPT). Dekomposisi wavelet standar (DWT) hanya memecah cabang aproksimasi pada setiap level sehingga menghasilkan band frekuensi oktaf — resolusi frekuensi rapat di daerah rendah dan kasar di daerah tinggi. Sebaliknya, WPT memecah kedua cabang, aproksimasi maupun detail, secara rekursif; dekomposisi penuh pada level $J$ menghasilkan $2^J$ paket ber-lebar-band seragam. Karena informasi penanda spektral yang relevan secara klinis dapat berada pada bagian mana pun dari spektrum ucapan, resolusi frekuensi yang seragam merupakan pilihan yang tepat. Level dekomposisi ditetapkan $J = 5$, sehingga setiap paket mencakup $\Delta f = f_s/2^{J+1} = 16.000/64 = 250$ Hz dan 32 paket membagi rata seluruh rentang analisis 0–8 kHz; paket ke-$p$ meliputi band $[(p-1)\cdot 250,\; p\cdot 250]$ Hz dan diindeks P1–P32 menurut urutan frekuensi.

Rekursi WPT dijalankan oleh pasangan filter ortogonal — low-pass $h$ dan high-pass $g$ — milik basis wavelet yang dipilih [CIT: Wickerhauser; Mallat]:

$$c_{j+1,\,2p}[k] = \sum_n h[n-2k]\,c_{j,p}[n], \qquad c_{j+1,\,2p+1}[k] = \sum_n g[n-2k]\,c_{j,p}[n] \tag{8}$$

dengan $c_{0,0}$ adalah sinyal masukan (frame atau ujaran penuh) dan $c_{J,p}$ koefisien paket ke-$p$ pada level $J = 5$. Penanganan batas memakai mode periodic — sinyal diperlakukan periodik — sehingga jumlah koefisien tetap terkendali tanpa ekstensi batas yang menimbulkan artefak. Sesuai desain preprocessing bersama (Subbab 3.2), frame WPT dihitung dari sinyal ternormalisasi RMS tanpa pre-emphasis dan tanpa jendela tambahan (rektangular), berbeda dari konvensi analisis Fourier pada jalur MFCC.

Empat basis wavelet ortogonal dievaluasi sebagai kandidat induk dekomposisi: Haar, Meyer, Daubechies, dan Symlet (Tabel 3). Keempatnya menjangkau dua kutub desain filter — Haar dengan dukungan waktu paling pendek (2-tap) dan Meyer yang halus (aproksimasi FIR 62-tap dari Meyer eksak) — serta dua basis kompak praktis db4 dan sym4, pasangan asimetris versus hampir-simetris (least asymmetric) dengan momen hilang yang sama. Di lingkungan komputasi, Meyer eksak tidak tersedia dan diwakili aproksimasi diskret dmey pada PyWavelets 1.8 [CIT: PyWavelets].

**Tabel 3. Properti empat basis wavelet (mengikuti properti PyWavelets 1.8)**

| Basis (PyWT) | Panjang filter (tap) | Momen hilang (ψ) | Simetri | Unit analisis |
|---|---|---|---|---|
| Haar | 2 | 1 | asimetrik | per-frame |
| Meyer (dmey) | 62 | — | simetrik | ujaran penuh |
| Daubechies (db4) | 8 | 4 | asimetrik | per-frame |
| Symlet (sym4) | 8 | 4 | hampir simetrik | per-frame |

Unit analisis tiap basis tidak dipilih bebas, melainkan ditentukan oleh kelayakan matematis dekomposisi lima level pada panjang sinyal masukan. Level dekomposisi maksimum yang sah untuk sinyal sepanjang $N$ dengan filter sepanjang $K$ tap adalah

$$L_{\max}(N, K) = \left\lfloor \log_2 \frac{N}{K-1} \right\rfloor \tag{9}$$

Pada frame $N = 400$ sampel, Haar ($K = 2$) memberi $L_{\max} = 8$ dan db4/sym4 ($K = 8$) memberi $L_{\max} = 5$ — tepat pada batas kelayakan — sehingga dekomposisi per-frame lima level sah untuk ketiganya. Sebaliknya, Meyer/dmey ($K = 62$) hanya memberi $L_{\max} = 2$ pada frame, sehingga dekomposisi lima level per-frame tidak sah untuk basis ini; jalur Meyer karenanya dihitung pada ujaran penuh ($N = 42.920$–$86.920$ sampel, $L_{\max} = 9$–$10$) dan menjadi satu-satunya jalur ber-unit ujaran penuh. Perbedaan unit analisis ini merupakan konsekuensi wajib dari dukungan filter, bukan preferensi desain, dan dilaporkan eksplisit demi transparansi metodologis: koefisien per paket per frame adalah 13 untuk Haar dan 19 untuk db4/sym4 (mode periodic), sedangkan paket Meyer pada ujaran penuh memuat 1.400–2.775 koefisien; konsekuensi pooling seluruhnya dibahas pada Subbab 3.5.

Setiap ujaran karenanya direpresentasikan oleh 32 paket per basis, dan agregasi statistik pada Subbab 3.5 mereduksi setiap paket menjadi enam penanda — 192 fitur per rekaman per basis (32 × 6). Cabang B dengan demikian menghasilkan empat himpunan fitur, satu per basis, yang seluruhnya dibangun di atas preprocessing yang identik, sejajar dengan 72 fitur Cabang A, sehingga kelima jalur dapat dibandingkan secara adil pada tahap standardisasi.

### 3.5. Penanda Statistik dan Agregasi

Kedua cabang menghasilkan koefisien per ujaran — jalur MFCC berupa matriks $T \times 12$ dan setiap basis WPT berupa 32 paket koefisien — yang belum dapat dibandingkan antar-jalur karena strukturnya berbeda. Tahap agregasi karenanya mereduksi setiap kanal menjadi enam penanda statistik, dengan kanal didefinisikan sebagai kolom koefisien MFCC ($C_1$–$C_{12}$) atau paket WPT ($P_1$–$P_{32}$), sehingga setiap rekaman terwakili oleh vektor fitur berdimensi tetap yang seragam strukturnya lintas kelima jalur.

Untuk setiap kanal, seluruh koefisien ujaran di-pool lintas frame menjadi satu himpunan $\{v_1, \ldots, v_n\}$: jalur MFCC menyumbang satu nilai per frame per kanal ($n = T = 266$–$541$), Haar $n = T \times 13 = 3.458$–$7.033$, db4/sym4 $n = T \times 19 = 5.054$–$10.279$, dan Meyer $n = 1.400$–$2.775$ koefisien ujaran penuh per paket. Pooling dilakukan karena momen orde tinggi tidak bermakna pada sampel kecil: skewness dan kurtosis yang diestimasi dari 13–19 koefisien per frame sangat tidak stabil; setelah pooling, ukuran sampel yang berorde ribuan menjadikan estimasi keempat momen terandalkan.

Enam penanda dihitung pada himpunan ter-pool setiap kanal dengan definisi yang identik untuk kelima jalur, sehingga perbandingan antar-jalur tidak bias oleh perbedaan definisi fitur. Lokasi dan skala distribusi diringkas oleh rerata dan simpangan baku estimator sampel (pembagi $n-1$):

$$\mu = \frac{1}{n}\sum_{t=1}^{n} v_t \tag{10}$$

$$s = \sqrt{\frac{1}{n-1}\sum_{t=1}^{n} (v_t - \mu)^2} \tag{11}$$

Bentuk distribusi diringkas oleh dua momen ternormalisasi; dengan momen terpusat $m_r = \frac{1}{n}\sum_{t=1}^{n} (v_t - \mu)^r$:

$$g_1 = \frac{m_3}{m_2^{3/2}} \tag{12}$$

$$\beta_2 = \frac{m_4}{m_2^2} \tag{13}$$

Kurtosis memakai bentuk Pearson non-excess: $\beta_2 = 3$ untuk distribusi Gaussian dan $\beta_2 > 3$ menandakan ekor lebih tebal; konvensi ini dinyatakan eksplisit agar tidak tertukar dengan excess kurtosis $\gamma_2 = \beta_2 - 3$. Energi kanal dihitung sebagai rerata kuadrat tak terpusat — momen kedua tak terpusat yang mempertahankan informasi level dan, melalui relasi Parseval, tetap keterlacakan dari energi ranah waktu:

$$\bar{E} = \frac{1}{n}\sum_{t=1}^{n} v_t^2 \tag{14}$$

Terakhir, keseragaman penyebaran energi antar koefisien diringkas oleh entropi Shannon ternormalisasi. Dengan $p_t = v_t^2 / \sum_t v_t^2$ dan konstanta kecil $10^{-30}$ pada normalisasi maupun di dalam logaritma demi stabilitas numerik:

$$H = -\frac{1}{\ln n} \sum_{t=1}^{n} p_t \ln p_t \tag{15}$$

sehingga $H \in [0, 1]$: mendekati nol bila energi terpusat pada sedikit koefisien, mendekati satu bila energi tersebar merata.

Keenam penanda membentuk deskripsi sistematis atas satu distribusi: lokasi ($\mu$), skala ($s$), asimetri ($g_1$), ketebalan ekor ($\beta_2$), level/energi ($\bar{E}$), dan keseragaman penyebaran energi ($H$) — mencakup momen orde satu sampai empat serta dua deskriptor energi tanpa saling tumpang tindih definisi.

Statistik minimum dan maksimum kanal sengaja dikecualikan dari set inti. Keduanya adalah statistik urutan yang paling sensitif terhadap artefak perekaman dan paling tidak stabil pada ujaran pendek, dan sebagian besar informasinya tumpang tindih dengan skala ($s$) dan ketebalan ekor ($\beta_2$), sehingga hanya menambah dimensi tanpa daya pisah yang baru.

Agregasi menghasilkan vektor fitur per rekaman: 12 kanal × 6 penanda = **72 fitur** pada jalur MFCC, dan 32 paket × 6 penanda = **192 fitur** pada setiap basis WPT. Kelima vektor — satu per jalur — berbagi struktur definisi yang identik dan dibangun di atas preprocessing yang sama, lalu memasuki tahap standardisasi (Subbab 3.6) dalam skala yang seragam.

### 3.6. Standardisasi Z-Score

Tahap terakhir menyamakan skala antar-penanda. Keenam penanda menempati rentang yang berbeda — kurtosis Pearson bernilai puluhan, entropi terbatas pada $[0, 1]$, dan rerata mendekati nol — sehingga tanpa standardisasi, penanda berskala besar akan mendominasi analisis multivariat yang mengikuti. Setiap fitur $j$ pada vektor fitur suatu jalur distandardisasi:

$$z_j = \frac{x_j - \mu_j}{\sigma_j} \tag{16}$$

dengan $\mu_j$ dan $\sigma_j$ — berturut-turut rerata dan simpangan baku populasi (pembagi $n$) — dihitung atas seluruh rekaman sampel analisis (keenam rekaman pilot, Tabel 2) untuk jalur yang bersangkutan. Konvensi pembagi $n$ dipakai karena parameter standardisasi dihitung atas keseluruhan populasi rekaman analisis, bukan diestimasi dari himpunan sampel koefisien seperti pada persamaan (11).

Standardisasi dijalankan terpisah untuk tiap jalur: vektor 72 fitur MFCC dan masing-masing vektor 192 fitur WPT memakai parameter $\mu_j$, $\sigma_j$ miliknya sendiri, sehingga kelima himpunan fitur ternormalisasi berada pada skala tanpa dimensi yang seragam. Fitur yang bernilai konstan pada seluruh rekaman ($\sigma_j = 0$) dipetakan ke nol. Parameter $\mu_j$ dan $\sigma_j$ disimpan bersama vektor ternormalisasi sehingga transformasi dapat direproduksi maupun dibalik.

Program riset ini berhenti pada representasi ternormalisasi. Keluaran akhir tahap metode adalah lima himpunan vektor Z-score — 72 fitur MFCC dan $4 \times 192 = 768$ fitur WPT, total 840 fitur tanpa dimensi — siap menjadi masukan bagi analisis perbandingan lintas-jalur dan, pada studi lanjutan, tahap klasifikasi. Dengan seluruh variabel selain transformasi dijaga identik — dataset, preprocessing, definisi penanda, dan standardisasi — perbedaan perilaku penanda pada kelima himpunan fitur ini dapat diatribusikan murni kepada pemilihan jalur ekstraksi.

---

# BAGIAN B — VERSI BAHASA INGGRIS (dibekukan; untuk konversi naskah submission)

## 3. MATERIALS AND METHODS

This study was designed as a systematic characterization of statistical speech markers over five feature-extraction routes applied to the same clinically labeled Indonesian speech corpus under strictly identical conditions. As shown in Figure 1, the workflow comprises one dataset, two families of feature extraction — the Mel-Frequency Cepstral Coefficients (MFCC) route and the Packet Wavelet Transform (WPT) route evaluated in four wavelet bases (Haar, Meyer, Daubechies, and Symlet) — one set of six statistical markers, and one Z-score standardization. Because the dataset, preprocessing, marker definitions, and standardization are held constant across the five routes, any difference in marker behaviour is attributable to the transformation itself rather than to experimental conditions. This section describes the dataset (Subsection 3.1), preprocessing (Subsection 3.2), the MFCC route (Subsection 3.3), the WPT route (Subsection 3.4), statistical aggregation (Subsection 3.5), and standardization (Subsection 3.6). All computations were implemented in Python 3.13 using NumPy, SciPy, and PyWavelets (PyWT) 1.8.

### 3.1. Dataset: MHD-Corpus

The MHD-Corpus is a clinically labeled Indonesian speech corpus collected through a hospital screening program. It contains 540 recordings evenly divided into 270 recordings of mental-disorder (MD) outpatients and 270 recordings of healthy control (HC) outpatients. Corpus curation was performed through a screening process assisted by psychiatrists and psychiatric medical personnel, and every MD recording carries a clinical label assigned by a specialist psychiatrist; the class labels therefore constitute clinical ground truth rather than researcher judgment.

Data collection was governed by three protection documents: an information sheet, an informed consent, and an ethical clearance issued under number DP.04.03/D.XXXVI.12/51/2025 on October 27, 2025. [review: cantumkan nomor seperti PDF lama, atau anonimkan?] The information sheet stated the research objectives and a statement of confidentiality and introduced the recording scenario. The informed consent recorded the coded mental-disorder classification following the ICD-10 [CIT: WHO, ICD-10], gender, age, patient origin, accent or dialect, and the consent of the patient's guardian. Inclusion criteria were ages 15–60 years, both genders, and the ability to understand that speech would be recorded and to engage in two-way communication. Candidates who passed the screening were not obliged to participate: each candidate was first introduced to the recording room and briefed according to the information sheet, and participation was entirely voluntary — no coercion was applied at any stage of data collection.

The recording scenario consisted of a single utterance, "udara sangat segar", agreed upon before recording. Recording was permitted only for diagnoses within the ICD-10 classes listed for recording: the schizophrenia spectrum (F20–F29), mood (affective) disorders (F30–F33), anxiety and dissociative disorders (F40–F44), somatoform disorders (F45), and neurotic disorders (F48).

Recordings took place in a soundproof room, away from noise, in a comfortable seated setting with sufficiently bright lighting. The recording chain consisted of a condenser microphone, a sound card, and a standard audio cable, operated through Audacity software. All recordings were stored in WAV format, mono channel, at a 16 kHz sampling frequency and a 24-bit PCM resolution, on a workstation equipped with an Intel Core Ultra 125H processor (3.60 GHz), 16 GB of RAM, and 512 GB of SSD storage.

Table 1 summarizes the duration characteristics of the corpus. The MD class totals 872.15 s (14.54 min) of speech with a mean duration of 3.23 s (standard deviation 0.67 s), while the HC class totals 689.38 s (11.49 min) with a mean duration of 2.55 s (standard deviation 0.43 s).

**Table 1. Duration characteristics of the MHD-Corpus**

| Classes | NoF | Shortest (s) | Longest (s) | Mean (s) | Std (s) |
|---|---|---|---|---|---|
| MD | 270 | 1.94 | 6.37 | 3.23 | 0.67 |
| HC | 270 | 1.62 | 4.21 | 2.55 | 0.43 |

*(NoF = number of files. The mean-duration column of the earlier draft was labelled "MD", which collided with the class abbreviation; it is renamed "Mean" here.)*

The marker characterization reported in this article was conducted on a pilot sample of six recordings drawn from the corpus — three MD and three HC — listed in Table 2. [review: framing "pilot / feasibility stage" — lihat catatan review] The full 540-recording corpus is directly supported by the accompanying implementation, and the pilot analysis constitutes the feasibility stage of the marker study; full-corpus characterization is reserved for the subsequent stage of this research program.

**Table 2. Pilot sample used in the experiments**

| Paper ID | Internal ID | Class | Duration (s) |
|---|---|---|---|
| D1 | d26 | MD | 2.96 |
| D2 | d45 | MD | 5.43 |
| D3 | d51 | MD | 2.68 |
| H1 | s4 | HC | 3.09 |
| H2 | s18 | HC | 2.87 |
| H3 | s31 | HC | 2.90 |
| — | — | Total | 19.94 |

### 3.2. Preprocessing

All recordings were ingested as 24-bit PCM WAV files and converted to unit-scale floating-point samples by dividing each sample by 2²³. All corpus recordings were captured with the same recording chain at 16 kHz in mono (Subsection 3.1); the format of every processed file was re-verified at ingestion, so the resampling stage acts as a format verification (identity resampling) rather than a rate conversion. The 16 kHz rate provides an 8 kHz analysis bandwidth, which is standard for speech processing and covers the frequency range examined by the wavelet routes. No further quantization was applied; all subsequent processing used full floating-point precision.

To remove level differences between recordings, each utterance was normalized to a common root-mean-square (RMS) level. Let $x[n]$, $n = 0, \ldots, N-1$, denote a recorded utterance; its RMS value is

$$\mathrm{RMS}(x) = \sqrt{\frac{1}{N}\sum_{n=0}^{N-1} x^2[n]} \tag{1}$$

and the normalized signal is

$$\tilde{x}[n] = x[n] \cdot \frac{10^{-23/20}}{\mathrm{RMS}(x)} \tag{2}$$

so that every utterance carries an identical RMS level of $10^{-23/20} \approx 0.0708$, i.e. $-23$ dBFS (decibels relative to full scale). Normalization is performed deliberately before feature extraction: recordings acquired from different patients and sessions may differ in overall loudness, and statistical markers computed on unnormalized data would partly reflect this nuisance variable. After normalization the per-utterance signal energy is constant by construction; between-class differences in the markers therefore describe the shape of the coefficient distribution rather than its scale. A Parseval consistency check on the wavelet routes (reported together with the results) verifies that this property is preserved through the transforms. [review: nomor rujukan silang ditetapkan saat formatting]

No voice activity detection (VAD) was applied. The scenario utterances are short (class means of 2.55 s and 3.23 s; corpus range 1.62–6.37 s) and were recorded in a soundproof room using a single agreed phrase, so non-speech intervals are minimal and each recording is dominated by the target utterance. Energy-based VAD was therefore unnecessary, and retaining the complete waveform preserves the utterance's full statistical context, including low-energy segments and intra-utterance pauses.

For frame-based analysis, each normalized utterance was divided into overlapping frames

$$x_i[m] = \tilde{x}[iH + m], \quad m = 0, \ldots, L-1, \quad i = 0, \ldots, T-1 \tag{3}$$

with a frame length of $L = 400$ samples (25 ms at 16 kHz) and a hop size of $H = 160$ samples (10 ms, 60% overlap), giving $T = \lfloor (N - L)/H \rfloor + 1$ frames per utterance. For the pilot sample ($N = 42{,}920$–$86{,}920$ samples), $T$ ranges from 266 to 541. The framed representation is the unit of analysis for the MFCC route and for three of the four wavelet bases; the Meyer route operates on the full utterance for reasons of filter support, as justified in Subsection 3.4. Branch-specific operations applied on top of this shared preprocessing — pre-emphasis and windowing in the MFCC route — are described with the corresponding route (Subsection 3.3).

### 3.3. Feature Extraction — Branch A: MFCC

The MFCC route represents each preprocessed utterance in the cepstral domain — a compact encoding of the spectral envelope on a perceptually motivated frequency scale [CIT: Davis & Mermelstein, 1980]. Five operations are applied to every utterance: pre-emphasis, windowing, Fourier analysis, Mel filtering, and the discrete cosine transform.

Pre-emphasis was applied to the normalized signal prior to framing:

$$y[0] = \tilde{x}[0], \qquad y[n] = \tilde{x}[n] - \alpha\,\tilde{x}[n-1], \quad n \geq 1, \qquad \alpha = 0.97 \tag{4}$$

This first-order high-pass operation boosts the higher-frequency components of speech and flattens the average spectral slope, so that the Mel filterbank operates on a more uniform spectrum.

Each frame of the pre-emphasized signal was multiplied by a periodic Hamming window,

$$w[m] = 0.54 - 0.46 \cos\left(\frac{2\pi m}{M}\right), \quad m = 0, \ldots, M-1, \quad M = 400 \tag{5}$$

which attenuates spectral leakage at the frame boundaries. Windowed frames were zero-padded from 400 to $N_{\mathrm{FFT}} = 512$ samples — the nearest power of two at or above the frame length — and transformed by the real-valued fast Fourier transform, giving the one-sided power spectrum $S_i[k] = |X_i[k]|^2 / N_{\mathrm{FFT}}$ with a frequency-bin spacing of $16000/512 = 31.25$ Hz.

The spectral energy was then mapped onto a bank of 26 triangular filters uniformly spaced on the Mel scale between 0 Hz and the 8 kHz Nyquist limit. The Mel scale is

$$\mathrm{mel}(f) = 2595\,\log_{10}\!\left(1 + \frac{f}{700}\right) \tag{6}$$

filter $m$ having its center frequency $f_m$ on the Mel axis, with a response that rises linearly to unity at $f_m$ and falls linearly to zero at the neighboring edges $f_{m-1}$ and $f_{m+1}$. The energy captured by filter $m$ in frame $i$ is $E_m[i] = \sum_k S_i[k]\,H_m[k]$, and a small additive constant ($10^{-10}$) was applied before the natural logarithm for numerical stability.

Finally, the 26-dimensional log-Mel vector of each frame was decorrelated by the orthonormal discrete cosine transform of type II (DCT-II):

$$c_j[i] = k_j \sum_{m=0}^{K-1} \log E_m[i] \cos\!\left(\frac{\pi j (2m+1)}{2K}\right), \quad k_j = \begin{cases} \sqrt{1/K}, & j = 0 \\ \sqrt{2/K}, & j \geq 1 \end{cases} \tag{7}$$

with $K = 26$. The zeroth coefficient $c_0$ was discarded: it represents the mean log-energy of the frame and is dominated by overall intensity and recording conditions rather than by the shape of the spectral envelope; in the present pipeline the recording level is in any case fixed by the RMS normalization of Subsection 3.2, so $c_0$ carries no additional discriminative information. The twelve coefficients $C_1$–$C_{12}$ were retained — the conventional operating point for spectral-envelope representation in speech characterization [CIT: Davis & Mermelstein] — yielding a $T \times 12$ coefficient matrix per utterance ($T = 266$–$541$ for the pilot sample). The statistical aggregation of Subsection 3.5 reduces each of the twelve columns of this matrix to six markers, producing 72 MFCC features per recording.

### 3.4. Feature Extraction — Branch B: Packet Wavelet Transform (WPT)

The second branch employs the Packet Wavelet Transform (WPT). The standard wavelet decomposition (DWT) splits only the approximation branch at each level, producing octave frequency bands — fine frequency resolution at low frequencies and coarse at high frequencies. The WPT, in contrast, splits both the approximation and the detail branches recursively; a full level-$J$ decomposition yields $2^J$ packets of uniform bandwidth. Because clinically relevant spectral-marker information may reside anywhere in the speech spectrum, uniform frequency resolution is the appropriate choice. The decomposition level is set to $J = 5$, so that each packet spans $\Delta f = f_s/2^{J+1} = 16000/64 = 250$ Hz and the 32 packets partition the entire 0–8 kHz analysis range; packet $p$ covers the band $[(p-1)\cdot 250,\; p\cdot 250]$ Hz and is indexed P1–P32 in frequency order.

The WPT recursion is driven by the orthogonal filter pair — low-pass $h$ and high-pass $g$ — of the selected wavelet basis [CIT: Wickerhauser; Mallat]:

$$c_{j+1,\,2p}[k] = \sum_n h[n-2k]\,c_{j,p}[n], \qquad c_{j+1,\,2p+1}[k] = \sum_n g[n-2k]\,c_{j,p}[n] \tag{8}$$

where $c_{0,0}$ is the input signal (frame or full utterance) and $c_{J,p}$ are the coefficients of packet $p$ at level $J = 5$. Boundary handling uses the periodic mode — the signal is treated as periodic — which keeps the coefficient count controlled without introducing boundary-extension artifacts. Consistent with the shared preprocessing design (Subsection 3.2), the WPT frames are computed from the RMS-normalized signal without pre-emphasis and without an additional window (rectangular), in contrast to the Fourier-analysis convention of the MFCC route.

Four orthogonal wavelet bases are evaluated as candidate parent decompositions: Haar, Meyer, Daubechies, and Symlet (Table 3). Together they span two poles of filter design — Haar with the shortest time support (2-tap) and the smooth Meyer (a 62-tap FIR approximation of the exact Meyer) — plus two practical compact bases, db4 and sym4, an asymmetric versus least-asymmetric pair with equal vanishing moments. In the computational environment, the exact Meyer is unavailable and is represented by the discrete approximation dmey in PyWavelets 1.8 [CIT: PyWavelets].

**Table 3. Properties of the four wavelet bases (following PyWavelets 1.8)**

| Basis (PyWT) | Filter length (taps) | Vanishing moments (ψ) | Symmetry | Unit of analysis |
|---|---|---|---|---|
| Haar | 2 | 1 | asymmetric | per-frame |
| Meyer (dmey) | 62 | — | symmetric | full utterance |
| Daubechies (db4) | 8 | 4 | asymmetric | per-frame |
| Symlet (sym4) | 8 | 4 | near symmetric | per-frame |

The unit of analysis of each basis is not a free choice: it is determined by the mathematical feasibility of a five-level decomposition at the input signal length. The maximum valid decomposition level for a signal of length $N$ with a filter of $K$ taps is

$$L_{\max}(N, K) = \left\lfloor \log_2 \frac{N}{K-1} \right\rfloor \tag{9}$$

At the frame length $N = 400$ samples, Haar ($K = 2$) yields $L_{\max} = 8$ and db4/sym4 ($K = 8$) yield $L_{\max} = 5$ — exactly at the feasibility limit — so per-frame five-level decomposition is valid for all three. Conversely, Meyer/dmey ($K = 62$) yields only $L_{\max} = 2$ at the frame length, rendering per-frame five-level decomposition invalid for this basis; the Meyer route is therefore computed on the full utterance ($N = 42{,}920$–$86{,}920$ samples, $L_{\max} = 9$–$10$) and is the only route with a full-utterance unit. This difference in analysis unit is a forced consequence of filter support rather than a design preference, and it is reported explicitly for methodological transparency: the coefficients per packet per frame are 13 for Haar and 19 for db4/sym4 (periodic mode), whereas a Meyer packet on the full utterance holds 1,400–2,775 coefficients; the pooling implications are discussed in Subsection 3.5.

Each utterance is thus represented by 32 packets per basis, and the statistical aggregation of Subsection 3.5 reduces every packet to six markers — 192 features per recording per basis (32 × 6). Branch B thereby produces four feature sets, one per basis, all built on identical preprocessing, alongside the 72 features of Branch A, so that all five routes can be compared fairly at the standardization stage.

### 3.5. Statistical Markers and Aggregation

The two branches produce per-utterance coefficients — the MFCC route a $T \times 12$ matrix and each WPT basis 32 packets of coefficients — whose structures differ and cannot yet be compared across routes. The aggregation stage therefore reduces every channel to six statistical markers, a channel being an MFCC coefficient column ($C_1$–$C_{12}$) or a WPT packet ($P_1$–$P_{32}$), so that each recording is represented by a fixed-length feature vector of uniform structure across all five routes.

For each channel, all coefficients of the utterance are pooled across frames into a single set $\{v_1, \ldots, v_n\}$: the MFCC route contributes one value per frame per channel ($n = T = 266$–$541$), Haar $n = T \times 13 = 3{,}458$–$7{,}033$, db4/sym4 $n = T \times 19 = 5{,}054$–$10{,}279$, and Meyer $n = 1{,}400$–$2{,}775$ full-utterance coefficients per packet. Pooling is applied because higher-order moments are meaningless on small samples: skewness and kurtosis estimated from the 13–19 coefficients of a single frame are highly unstable; after pooling, the sample sizes are on the order of thousands and all four moment estimates become reliable.

The six markers are computed on the pooled set of every channel with definitions identical across the five routes, so route comparison is not biased by differences in feature definition. Location and scale are summarized by the mean and the sample standard deviation (divisor $n-1$):

$$\mu = \frac{1}{n}\sum_{t=1}^{n} v_t \tag{10}$$

$$s = \sqrt{\frac{1}{n-1}\sum_{t=1}^{n} (v_t - \mu)^2} \tag{11}$$

Distribution shape is summarized by two normalized moments; with central moments $m_r = \frac{1}{n}\sum_{t=1}^{n} (v_t - \mu)^r$:

$$g_1 = \frac{m_3}{m_2^{3/2}} \tag{12}$$

$$\beta_2 = \frac{m_4}{m_2^2} \tag{13}$$

Kurtosis uses the Pearson non-excess form: $\beta_2 = 3$ for a Gaussian distribution and $\beta_2 > 3$ indicates heavier tails; this convention is stated explicitly to avoid confusion with the excess kurtosis $\gamma_2 = \beta_2 - 3$. Channel energy is computed as the uncentered mean square — the uncentered second moment, which preserves level information and, through Parseval's relation, remains traceable to the time-domain energy:

$$\bar{E} = \frac{1}{n}\sum_{t=1}^{n} v_t^2 \tag{14}$$

Finally, the uniformity of energy spread across coefficients is summarized by the normalized Shannon entropy. With $p_t = v_t^2 / \sum_t v_t^2$ and a small constant $10^{-30}$ applied in the normalization and inside the logarithm for numerical stability:

$$H = -\frac{1}{\ln n} \sum_{t=1}^{n} p_t \ln p_t \tag{15}$$

so that $H \in [0, 1]$: it approaches zero when the energy is concentrated in few coefficients and approaches one when the energy is spread evenly.

The six markers form a systematic description of a distribution: location ($\mu$), scale ($s$), asymmetry ($g_1$), tail weight ($\beta_2$), level/energy ($\bar{E}$), and uniformity of energy spread ($H$) — covering moments of orders one through four plus two energy descriptors without overlapping definitions.

The channel minimum and maximum statistics are deliberately excluded from the core set. Both are order statistics — the most sensitive to recording artifacts and the least stable on short utterances — and most of their information overlaps with the scale ($s$) and tail weight ($\beta_2$), so they would add dimensions without new discriminative power.

Aggregation yields a per-recording feature vector: 12 channels × 6 markers = **72 features** on the MFCC route and 32 packets × 6 markers = **192 features** on each WPT basis. The five vectors — one per route — share an identical definitional structure and are built on the same preprocessing, and then enter the standardization stage (Subsection 3.6) on a uniform scale.

### 3.6. Z-Score Standardization

The final stage equalizes the scale across markers. The six markers occupy very different ranges — Pearson kurtosis takes values in the tens, entropy is bounded to $[0, 1]$, and the mean approaches zero — so without standardization, large-scale markers would dominate any subsequent multivariate analysis. Each feature $j$ of a route's feature vector is standardized as

$$z_j = \frac{x_j - \mu_j}{\sigma_j} \tag{16}$$

where $\mu_j$ and $\sigma_j$ — the mean and the population standard deviation (divisor $n$) — are computed over all recordings of the analysis sample (the six pilot recordings, Table 2) for the route concerned. The divisor-$n$ convention is adopted because the standardization parameters are computed over the entire population of analyzed recordings rather than estimated from a sample of coefficients, as in Equation (11).

Standardization is applied separately for each route: the 72-feature MFCC vector and each 192-feature WPT vector use their own parameters $\mu_j$, $\sigma_j$, placing the five standardized feature sets on a common dimensionless scale. A feature that is constant across all recordings ($\sigma_j = 0$) is mapped to zero. The parameters $\mu_j$ and $\sigma_j$ are stored alongside the standardized vector so that the transformation is reproducible and invertible.

The research program concludes at the standardized representation. The final output of the methods stage is five sets of Z-score vectors — 72 MFCC features and $4 \times 192 = 768$ WPT features, 840 dimensionless features in total — ready to serve as input for cross-route comparison analysis and, in subsequent work, for the classification stage. With every variable other than the transformation held identical — dataset, preprocessing, marker definitions, and standardization — differences in marker behaviour across these five feature sets can be attributed purely to the choice of extraction route.

---

**Catatan review Tahap 1** (bukan bagian naskah):

1. Nomor ethical clearance mengikuti praktik PDF lama (sudah terbit); penanda `[review]` menunggu keputusan akhir Bapak: dicantumkan atau dianonimkan.
2. Bit-depth ditulis 24-bit PCM sesuai konfirmasi Bapak — PDF lama (16-bit) perlu dikoreksi bila kelak dipublikasikan.
3. Kolom tabel durasi: singkatan "MD" (mean duration) di PDF lama bertabrakan dengan "MD" (kelas) — di draft ini sudah menjadi "Mean"/"Std".
4. Kalimat sampel (butir paling sensitif): framing "pilot / feasibility stage + subsequent stage". Alternatif frasa bisa disiapkan bila Bapak menghendaki penegasan lain.
5. Nama rumah sakit tidak disebut di Methods (mengikuti PDF lama; nama hanya muncul di Acknowledgments).
6. Sitasi ICD-10 & versi perangkat lunak bertanda `[CIT]`/`[review]`; nomor sitasi final ditugaskan pada tahap formatting.

**Catatan review Tahap 2** (bukan bagian naskah):

1. Persamaan (1)–(3) ditulis dalam notasi LaTeX pada draft markdown; pada tahap formatting dipindahkan ke Word Equation Editor dengan nomor (1), (2), … rata kanan sesuai aturan template.
2. Keputusan desain yang dinyatakan eksplisit: **tanpa VAD** (alasan: ujaran scenario pendek, ruang kedap suara, satu frasa tetap); **pre-emphasis & jendela bukan bagian 3.2** — milik cabang MFCC (3.3), karena jalur WPT mengolah frame mentah pasca-RMS (sesuai eksekusi notebook & benchmark).
3. Angka $N$ (42.920–86.920 sampel) dan $T$ (266–541) diverifikasi langsung dari pembacaan WAV keenam file pilot (7 Des).
4. Nilai $-23$ dBFS disajikan sebagai **keputusan desain internal** dengan alasan fungsional, tanpa klaim standar eksternal. Bila Bapak ingin rujukan normatif untuk angkanya, perlu dipilih sitasi yang tepat — bukan EBU R128 (satuan LUFS, berbeda dari RMS dBFS).
5. Rujukan silang Parseval → Results ditunda nomornya (`[review]`) karena bagian Result memang dipending.

**Catatan review Tahap 3** (bukan bagian naskah):

1. Setiap persamaan diverifikasi terhadap kode notebook MFCC resmi (`docs-mfcc/MFCC.ipynb`, config + cell ekstraksi): α = 0,97; jendela Hamming periodic (`sym=False` → penyebut M); power spectrum dinormalisasi /512; rumus mel 2595·log10(1 + f/700); logaritma natural dengan konstanta 10⁻¹⁰ (`np.log(mel_energi + 1e-10)`); DCT-II orthonormal; pemilihan koefisien `c[:, 1:13]` = C1–C12 dengan C0 dibuang (config `n_mfcc = 12`). **Naskah dan kode identik, tanpa penyimpangan.**
2. Alasan pembuangan C0 ditulis dua lapis: (i) alasan klasik — c0 mewakili mean log-energy yang didominasi intensitas & kondisi rekaman, bukan bentuk envelope; (ii) koherensi internal — level rekaman sudah dikunci oleh normalisasi RMS 3.2 sehingga c0 redundan. Reviewer yang membaca lintas-subbab akan melihat konsistensi desain ini.
3. Jumlah filter (26) dan jumlah koefisien (12) disajikan sebagai parameter desain mengikuti praktik baku dengan sitasi pendamping `[CIT]`. Bila Bapak menghendaki justifikasi tambahan untuk angka 26/12, dapat dibahas terpisah.
4. Paragraf penutup menjembatani ke 3.5: matriks T×12 → 72 fitur per rekaman (12 kanal × 6 penanda) — konsisten dengan route-facts (dimensi 72 jalur MFCC).
5. Penomoran persamaan berlanjut dari 3.2: Eq. (4)–(7) di subbab ini; subbab 3.4 nanti mulai dari Eq. (8).
6. Atas permintaan Bapak (7 Des: "bahasa Indonesia dulu"), draf kerja kini dwibahasa: **Bagian A** = Bahasa Indonesia (lapisan review, desimal koma), **Bagian B** = Bahasa Inggris (dibekukan, desimal titik). Subbab 3.4 dst. didraft langsung dwibahasa; Bagian B disinkronkan dengan hasil review sebelum tahap formatting.

**Catatan review Tahap 4** (bukan bagian naskah):

1. **Semua angka kelayakan diverifikasi langsung dari pywt 1.8** (eksekusi nyata, bukan hitungan tangan): `dwt_max_level(400)` → Haar 8, db4/sym4 5 (tepat batas), dmey 2 (per-frame L5 tidak sah); dmey ujaran penuh (42.920–86.920 sampel) → L_max 9–10; koefisien per paket level-5 periodic → Haar 13, db4/sym4 19, Meyer 1.400–2.775 — semuanya persis dengan route-facts.
2. **Tabel 3 mengikuti properti pywt**: panjang filter `dec_len`; momen hilang `vanishing_moments_psi` (dmey tidak dilaporkan pywt → kolom "—"); klasifikasi simetri persis dari atribut `symmetry` (Haar & db4 *asymmetric*, sym4 *near symmetric*, dmey *symmetric*). Catatan kaki menyatakan klasifikasi mengikuti PyWavelets — Haar kadang disebut simetrik di literatur klasik, naskah mengikuti implementasi.
3. Lebar band diverifikasi dua rumus ekuivalen: Δf = fs/2^(J+1) = 16.000/64 = 250 Hz = 8.000/32.
4. **Kalimat kunci metodologis**: unit Meyer berbeda = "konsekuensi wajib dari dukungan filter, bukan preferensi desain" — perlindungan dari kesan inkonsistensi saat reviewer membandingkan unit antar-basis; angka koefisien 13/19/1.400–2.775 menjembatani ke pooling di 3.5.
5. Meyer eksak tidak tersedia di pywt (hanya aproksimasi dmey) — dinyatakan terbuka di naskah dengan [CIT: PyWavelets].
6. Penomoran persamaan berlanjut: (8) rekursi WPT, (9) kelayakan level; subbab 3.5 nanti mulai dari Eq. (10).

**Catatan review Tahap 5** (bukan bagian naskah):

1. **Definisi diverifikasi baris-per-baris terhadap fungsi `penanda_kanal` notebook** (`docs-mfcc/MFCC.ipynb` cell 18): momen terpusat `m_r = mean((v−μ)^r)`; STD `ddof=1`; skewness `m₃/m₂^1,5`; kurtosis Pearson `m₄/m₂²` (non-excess, tanpa pengurangan 3); energi `mean(v²)` tak terpusat; entropi `−Σp·ln(p+1e−30)/ln(n)` dengan pelindung `1e-30` pada normalisasi `p = v²/(Σv²+1e-30)` dan di dalam logaritma — Eq. (10)–(15) naskah identik dengan kode.
2. **Angka pooling diverifikasi aritmetika** (T × koef/paket): MFCC 266–541; Haar 266×13=3.458 s.d. 541×13=7.033; db4/sym4 266×19=5.054 s.d. 541×19=10.279; Meyer 1.400–2.775 (ukuran paket aktual dari eksekusi pywt Tahap 4) — konsisten route-facts.
3. **Kurtosis non-excess ditegaskan eksplisit** (β₂ Gaussian = 3, γ₂ = β₂−3) — pencegahan salah-baca reviewer yang terbiasa dengan konvensi scipy `kurtosis` (yang default-nya excess).
4. **Pengecualian min/max** ditulis sebagai keputusan desain beralasan (statistik urutan paling sensitif artefak, tumpang tindih dengan s dan β₂) — sesuai keputusan terkunci, tanpa mengusulkan kembali.
5. Kalimat "keenam penanda = deskripsi sistematis satu distribusi (lokasi–skala–asimetri–ekor–level–penyebaran)" menjadi payung justifikasi set fitur — menjawab pertanyaan reviewer "kenapa enam ini?" tanpa membutuhkan hasil.
6. Penomoran persamaan berlanjut: (10)–(15) di subbab ini; subbab 3.6 (terakhir) mulai dari Eq. (16).

**Catatan review Tahap 6** (bukan bagian naskah):

1. **Diverifikasi terhadap sel standardisasi notebook** (`docs-mfcc/MFCC.ipynb`, sel Z-score): `mu = mean()` dan `sigma = std(ddof=0)` atas keenam rekaman — bentuk **populasi (pembagi n)**, berbeda dari ddof=1 pada penanda STD Eq. (11) yang beroperasi atas himpunan ter-pool koefisien. Naskah menyatakan kedua konvensi eksplisit + satu kalimat penjelas perbedaannya — mencegah salah-baca reviewer yang membandingkan Eq. (11) dan (16).
2. Guard implementasi juga dicatat: fitur konstan (σ=0) dipetakan ke nol; parameter μ/σ disimpan bersama vektor Z (sheet MuSigma) sehingga transformasi reproduktif dan dapat dibalik.
3. **Dimensi total diverifikasi aritmetika**: 72 + 4×192 = 72 + 768 = 840 fitur tanpa dimensi.
4. **Pernyataan lingkup** sesuai keputusan terkunci: program berhenti pada representasi ternormalisasi; klasifikasi hanya disebut sebagai arah studi lanjutan.
5. Kalimat penutup memantulkan kembali klaim desain pembuka Section 3 (variabel selain transformasi dijaga identik) — penutup metodologis yang simetris.

**REKAP SECTION 3 (untuk review penutup):**
- Struktur lengkap: pembuka + 3.1 Dataset & Etika → 3.2 Preprocessing → 3.3 Cabang A MFCC → 3.4 Cabang B WPT (4 basis) → 3.5 Penanda Statistik & Agregasi → 3.6 Standardisasi Z-Score; dwibahasa (Bagian A Indonesia / Bagian B Inggris).
- **16 persamaan (1)–(16)**, semuanya terverifikasi terhadap kode notebook/pywt; **3 tabel** (durasi korpus, sampel pilot, properti basis wavelet); **1 gambar** (workflow — raster, wajib digambar ulang vektor saat formatting).
- Titik `[review]` terbuka menunggu keputusan Bapak: (a) nomor ethical clearance dicantumkan vs dianonimkan; (b) framing kalimat sampel pilot di 3.1; (c) nomor rujukan silang Parseval → Results (menunggu bagian Result disusun); (d) sitasi `[CIT]` (Davis & Mermelstein, WHO ICD-10, Wickerhauser/Mallat, PyWavelets) — nomor ditugaskan di tahap formatting.

<!-- STATUS: SECTION 3 LENGKAP & DISETUJUI PENUH BAPAK (7 Des) — tersinkron ke manuskrip Saputro-Fadlil-Murinto-Artikel-3A.docx (METHOD, OMML native) dan ter-push ke repo. Next: INTRODUCTION → RESULTS AND DISCUSSION → CONCLUSION → seluruh kalimat tercitasi → konversi template SSRG. -->
