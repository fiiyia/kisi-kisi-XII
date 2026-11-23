# Product Requirements Document (PRD)
## Portal Kisi-Kisi & Latihan UAS Matematika Tingkat Lanjut Kelas XII

| Atribut | Detail |
| :--- | :--- |
| **Nama Produk** | MathPrep XII — Portal Kisi-Kisi & Latihan UAS Matematika Tingkat Lanjut |
| **Versi Dokumen** | 1.0 |
| **Target Pengguna** | Siswa SMA Kelas **XII-1** dan **XII-2** (serta Guru Pengampu) |
| **Cakupan Materi** | Limit Fungsi ($50\%$) dan Turunan Fungsi Aljabar ($50\%$) — Acuan Kurikulum Merdeka (Buku Erlangga) |
| **Status** | Siap untuk Pengembangan (*Ready for Development*) |

---

## 1. Ringkasan Eksekutif & Latar Belakang

Menjelang Ujian Akhir Semester (UAS) Matematika Tingkat Lanjut Kelas XII, siswa membutuhkan sarana belajar mandiri yang terstruktur agar dapat memahami ruang lingkup materi yang akan diujikan sekaligus melatih kemampuan pemecahan masalah. 

Aplikasi web ini dirancang sebagai portal interaktif yang menyajikan:
1. **Kisi-Kisi Resmi UAS** secara transparan (submateri, level kognitif, bobot, dan estimasi waktu) tanpa membocorkan butir soal UAS asli.
2. **Simulasi Latihan Soal Paralel (Isomorfik)** yang memiliki struktur, tingkat kesulitan, dan indikator yang selaras dengan kisi-kisi UAS, namun menggunakan **konteks cerita, fungsi matematika, variasi syarat, dan angka yang berbeda** agar siswa benar-benar menguasai konsep, bukan sekadar menghafal jawaban.
3. **Pencatatan Identitas Siswa** yang wajib diisi sebelum memulai latihan, dibatasi khusus untuk kelas **XII-1** dan **XII-2**.

---

## 2. Tujuan Produk & Indikator Keberhasilan

### 2.1 Tujuan Utama
* Memberikan panduan belajar yang jelas melalui tampilan kisi-kisi UAS yang mudah dibaca di perangkat *mobile* maupun *desktop*.
* Menyediakan pengalaman latihan interaktif yang mencakup tiga tipe soal persis seperti ujian sesungguhnya: **Isian Singkat Narasi (LKPD)**, **Menjodohkan**, dan **Uraian HOTS**.
* Memberikan umpan balik instan berupa skor otomatis (untuk Bagian I & II) serta kunci pembahasan terstruktur (untuk seluruh bagian) setelah siswa menyelesaikan latihan.
* Memudahkan siswa mengunduh atau mencetak bukti pengerjaan latihan yang memuat Nama, Kelas (`XII-1` / `XII-2`), dan hasil skor untuk diserahkan kepada guru.

### 2.2 Metrik Keberhasilan
* $\ge 90\%$ siswa kelas XII-1 dan XII-2 mengakses kisi-kisi dan menyelesaikan minimal $1$ kali sesi latihan sebelum hari UAS.
* Seluruh notasi matematika (*limit*, pecahan, akar, pangkat, trigonometri) ter-render dengan sempurna tanpa kode mentah di layar ponsel maupun laptop.
* Tidak ada kebocoran soal UAS asli (tingkat kemiripan angka dan konteks skenario $0\%$, kesesuaian indikator kompetensi $100\%$).

---

## 3. Pengguna & Alur Pengguna (*User Flow*)

### 3.1 Persona Pengguna
1. **Siswa Kelas XII-1 & XII-2**: Mengakses web melalui tautan yang dibagikan guru (mayoritas via *smartphone* atau laptop). Membutuhkan antarmuka yang bersih, tidak membingungkan, dan langsung menampilkan pembahasan setelah selesai mengerjakan.
2. **Guru Matematika**: Membutuhkan jaminan bahwa latihan sesuai kisi-kisi, data kelas siswa tertib (hanya `XII-1` dan `XII-2`), serta adanya rekap bukti pengerjaan siswa.

### 3.2 Alur Utama (*End-to-End User Flow*)
1. **Halaman Beranda & Registrasi Sesi**:
   * Siswa melihat judul portal, ringkasan materi, dan formulir identitas wajib: **Nama Lengkap** dan **Kelas** (`XII-1` atau `XII-2`).
   * Siswa tidak dapat masuk ke mode latihan sebelum kedua kolom tersebut terisi valid.
2. **Dasbor Utama (Navigasi 2 Tab)**:
   * **Tab 1 — Kisi-Kisi UAS**: Menampilkan tabel kisi-kisi lengkap, proporsi materi ($50\%$ Limit, $50\%$ Turunan), serta tips persiapan ujian $120$ menit.
   * **Tab 2 — Mulai Latihan Soal**: Siswa memilih mode **Latihan Bebas** (tanpa batas waktu) atau **Simulasi UAS** (*countdown timer* $120$ menit).
3. **Halaman Pengerjaan Latihan (3 Bagian)**:
   * Navigasi per bagian (*stepper* atau *tabs*): **Bagian I (Isian LKPD)** $\to$ **Bagian II (Menjodohkan)** $\to$ **Bagian III (Uraian HOTS)**.
   * Progres jawaban tersimpan otomatis di `localStorage` agar tidak hilang apabila halaman tidak sengaja dimuat ulang (*refresh*).
4. **Konfirmasi Pengumpulan & Halaman Hasil**:
   * Modal konfirmasi jika masih ada soal yang kosong.
   * Setelah klik **"Kumpulkan & Lihat Pembahasan"**, sistem menampilkan:
     * Kartu Identitas Siswa (Nama, Kelas `XII-1`/`XII-2`, Tanggal & Waktu Selesai).
     * Skor Otomatis Bagian I (maks. $20$ poin) & Bagian II (maks. $20$ poin).
     * Panduan *Self-Assessment* / Rubrik Penilaian Mandiri untuk Bagian III (maks. $60$ poin) lengkap dengan pembahasan langkah demi langkah.
     * Tombol **"Cetak / Simpan Bukti PDF"** dan tombol **"Ulangi Latihan"**.

---

## 4. Persyaratan Fungsional (*Functional Requirements*)

### FR-01: Formulir Identitas Siswa (Wajib)
| Komponen | Tipe Input | Aturan Validasi |
| :--- | :--- | :--- |
| **Nama Lengkap** | Text Input | Wajib diisi, minimal $3$ karakter, otomatis *trim* spasi berlebih. |
| **Kelas** | Dropdown (`<select>`) atau Radio Button | Wajib dipilih. Opsi dibatasi **hanya dua pilihan**: `XII-1` dan `XII-2`. Tidak diperbolehkan input bebas (*free text*). |

* Identitas siswa ditampilkan secara persisten di *header* halaman selama sesi latihan dan pada lembar hasil akhir/cetak PDF.
* Disediakan tombol **"Ganti Identitas"** (dengan konfirmasi reset jawaban) jika perangkat dipakai bergantian.

### FR-02: Modul Kisi-Kisi UAS Interaktif
Menampilkan kisi-kisi yang merujuk langsung pada struktur naskah UAS:
* Fitur **Filter Materi**: Semua Materi, Limit Fungsi ($50\%$), dan Turunan Fungsi ($50\%$).
* Menampilkan ringkasan distribusi waktu ($120$ menit) dan bobot nilai ($100$ poin).
* Menampilkan indikator kompetensi tiap bagian (lihat **Bagian 5**).

### FR-03: Modul Latihan Soal (3 Tipe Soal)
1. **Bagian I — Isian Singkat Terbimbing / LKPD ($10$ Isian, $20$ Poin)**:
   * Disajikan dalam $2$ studi kasus naratif (Kasus 1: Limit, Kasus 2: Turunan).
   * Kolom input teks (*inline input field*) diletakkan langsung di dalam paragraf narasi pada titik-titik bernomor `[1]` sampai `[10]`.
   * **Normalisasi Jawaban Otomatis**: Sistem harus mampu mengenali jawaban ekuivalen (tidak sensitif huruf besar/kecil, mengabaikan spasi, menerima koma maupun titik desimal, serta menerima pecahan maupun desimal seperti `-1/4` dan `-0,25` atau `-0.25`, serta variasi pangkat seperti `6t^2-18t+12` dan `6t²-18t+12`).
2. **Bagian II — Menjodohkan ($5$ Soal, $7$ Opsi `a`–`g`, $20$ Poin)**:
   * Kolom kiri menampilkan $5$ butir soal matematika.
   * Kolom kanan menampilkan daftar $7$ pilihan jawaban (`a` sampai `g`), dengan $2$ pilihan sebagai pengecoh.
   * Interaksi ramah *mobile*: Menggunakan *dropdown selector* per nomor atau sistem *click-to-pair* (klik soal lalu klik jawaban) agar mudah digunakan di layar sentuh.
3. **Bagian III — Uraian HOTS ($5$ Soal, $60$ Poin)**:
   * Setiap soal memiliki area teks (`<textarea>`) bagi siswa untuk mengetikkan langkah/hasil akhirnya (atau catatan pengerjaan jika mereka menghitung di kertas buram).
   * Setelah dikumpulkan, sistem menampilkan **Kunci Jawaban & Rubrik Skor per Sub-poin** berdampingan dengan jawaban siswa.
   * Siswa dapat mencentang/mengisi perkiraan skor mandiri berdasarkan rubrik (opsional, dibedakan labelnya sebagai *"Skor Mandiri"* agar guru dapat membedakan skor otomatis sistem dan skor uraian).

### FR-04: Rendering Persamaan Matematika
* Seluruh rumus matematika dalam kisi-kisi, soal, pilihan jawaban, dan pembahasan **wajib** di-render menggunakan pustaka **KaTeX** (disarankan karena ringan dan cepat) atau **MathJax**.

### FR-05: Bukti Pengerjaan & Integrasi Guru
* **Wajib (Fase 1 — Tanpa Backend)**: Fitur *Print-friendly View* (`window.print()` dengan CSS `@media print`) untuk menyimpan rekap hasil sebagai PDF yang memuat Nama, Kelas (`XII-1` / `XII-2`), Durasi, Rincian Jawaban, dan Skor.
* **Opsional (Fase 2 — Dengan Backend Ringan)**: Integrasi *webhook* ke **Google Sheets** (via Google Apps Script) sehingga saat siswa menekan tombol "Kumpulkan", data `[Timestamp, Nama, Kelas, Skor_Bag1, Skor_Bag2, Jawaban_Bag3]` otomatis masuk ke *spreadsheet* guru.

---

## 5. Konten Modul 1: Kisi-Kisi UAS

Tabel berikut ditampilkan pada **Tab Kisi-Kisi UAS** di aplikasi web:

| Bagian | Nomor | Materi & Submateri | Indikator Pencapaian Kompetensi | Level Kognitif | Jumlah Butir | Bobot Skor | Estimasi Waktu |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| **Bagian I** (Isian LKPD) | $1\text{--}5$ | **Limit Fungsi**: Aljabar, Kekontinuan, Tak Hingga, Asimtot Datar & Tegak, Trigonometri | Menentukan nilai limit aljabar pemfaktoran, konstanta syarat kontinu, limit di tak hingga, persamaan asimtot datar & tegak, serta limit trigonometri dasar dalam konteks terapan. | L1–L2 (Mudah–Sedang) | $5$ | $10$ | $15$ menit |
| **Bagian I** (Isian LKPD) | $6\text{--}10$ | **Turunan Fungsi**: Dalil Dasar, Nilai Turunan, Aturan Rantai, Gradien Singgung & Normal | Menentukan fungsi turunan polinomial, nilai turunan sesaat, turunan dengan aturan rantai, serta gradien garis singgung dan garis normal suatu kurva. | L1–L2 (Mudah–Sedang) | $5$ | $10$ | $15$ menit |
| **Bagian II** (Menjodohkan) | $1\text{--}3$ | **Limit Fungsi**: Bentuk Akar, Trigonometri ($1 - \cos ax$), Tak Hingga ($\infty - \infty$) | Menghitung nilai limit fungsi aljabar bentuk akar, limit trigonometri menggunakan identitas sudut rangkap, dan limit tak hingga selisih bentuk akar. | L2 (Sedang) | $3$ | $12$ | $15$ menit |
| **Bagian II** (Menjodohkan) | $4\text{--}5$ | **Turunan Fungsi**: Dalil Perkalian & Dalil Pembagian | Menentukan nilai turunan pertama fungsi hasil kali dan hasil bagi dua fungsi aljabar pada titik tertentu. | L2 (Sedang) | $2$ | $8$ | $10$ menit |
| **Bagian III** (Uraian HOTS) | $1\text{--}2$ | **Limit Fungsi**: Kekontinuan $2$ Parameter, Lubang vs Asimtot Tegak, Asimtot Datar, Trigonometri Lanjut | Menganalisis kekontinuan fungsi sepotong-potong dengan dua parameter, membedakan lubang (*removable discontinuity*) dan asimtot tegak, memaknai asimtot datar secara kontekstual, serta menyelesaikan limit selisih kosinus. | L3 (HOTS / Sulit) | $2$ | $28$ | $30$ menit |
| **Bagian III** (Uraian HOTS) | $3\text{--}5$ | **Turunan Fungsi**: Kombinasi $8$ Dalil, Garis Singgung (Sejajar/Tegak Lurus), Aplikasi Geometri Garis Singgung & Normal | Menggunakan kombinasi dalil perkalian, pembagian, dan aturan rantai; menentukan persamaan garis singgung & normal berdasarkan hubungan gradien garis lain; serta menghitung luas bangun datar yang dibentuk garis singgung, garis normal, dan sumbu koordinat. | L3 (HOTS / Sulit) | $3$ | $32$ | $35$ menit |
| **TOTAL** | **$20$ Butir** | **Limit: $50\%$ ($50$ poin) \| Turunan: $50\%$ ($50$ poin)** | **Mencakup seluruh capaian pembelajaran Semester Ganjil/Genap** | **L1–L3** | **$20$** | **$100$** | **$120$ Menit** |

---

## 6. Konten Modul 2: Spesifikasi Bank Soal Latihan (Paralel / Non-Identik)

Agar latihan benar-benar melatih penguasaan konsep tanpa membocorkan naskah UAS, seluruh soal latihan berikut dirancang **berbeda konteks, berbeda angka, dan memiliki variasi pendekatan** (misalnya: garis singgung *tegak lurus* sebagai variasi dari *sejajar*, serta perpotongan *sumbu-Y* sebagai variasi dari *sumbu-X*).

### 6.1 Bagian I: Isian Singkat Narasi / LKPD ($10$ Isian, $20$ Poin)

#### Studi Kasus 1 (Limit Fungsi) — Pengelolaan Kualitas Air Kolam Budidaya
Sebuah tambak modern memantau tingkat keasaman dan kejernihan air secara otomatis. Pada tahap penyaringan awal, indeks kejernihan air $P(t)$ pada menit ke-$t$ dimodelkan oleh fungsi sepotong-potong:
$$P(t) = \begin{cases} \dfrac{t^2 - 16}{t - 4}, & t \neq 4 \\ 3m - 1, & t = 4 \end{cases}$$
Untuk memeriksa kestabilan kejernihan menjelang menit ke-$4$, pengelola menghitung limit fungsi aljabar dengan memfaktorkan pembilang sehingga diperoleh $\lim_{t \to 4} \dfrac{t^2 - 16}{t - 4} = \lim_{t \to 4} (t + 4) =$ **`[1]`**. Agar sistem sensor tidak mendeteksi lonjakan sesaat (fungsi $P(t)$ harus kontinu di $t = 4$), maka nilai parameter $m$ yang harus diatur adalah **`[2]`**.

Setelah pompa filtrasi utama aktif (untuk $t > 3$), kadar oksigen terlarut (dalam satuan skala sensor) dinyatakan oleh $K(t) = \dfrac{60t + 15}{2t - 6}$. Apabila pompa bekerja terus-menerus dalam jangka waktu sangat lama ($t \to \infty$), kadar oksigen akan stabil mendekati nilai batas $\lim_{t \to \infty} K(t) =$ **`[3]`** (yang menjadi persamaan asimtot datar $y = 30$). Sementara itu, titik kritis lonjakan tak hingga pada kurva $y = K(t)$ terjadi pada asimtot tegak di garis $t =$ **`[4]`**.

Terakhir, kestabilan gelombang permukaan air pada sudut osilasi sangat kecil $x \to 0$ (radian) dievaluasi melalui faktor $F = \lim_{x \to 0} \dfrac{\tan 9x - \sin 3x}{2x}$. Nilai faktor $F$ tersebut adalah **`[5]`**.

* **Kunci Jawaban Studi Kasus 1**: `[1] 8` | `[2] 3` | `[3] 30` | `[4] 3` | `[5] 3`.

#### Studi Kasus 2 (Turunan Fungsi Aljabar) — Uji Terbang Drone Pengantar Paket
Sebuah tim riset menguji terbang *drone* logistik secara vertikal. Ketinggian *drone* $h(t)$ (dalam meter) pada detik ke-$t$ memenuhi persamaan $h(t) = 2t^3 - 9t^2 + 12t + 5$.

Menggunakan dalil-dalil turunan dasar, rumus kecepatan vertikal sesaat $v(t) = h'(t)$ adalah **`[6]`**. Berdasarkan rumus tersebut, besar kecepatan vertikal *drone* tepat pada detik ke-$3$ ($t = 3$) adalah $v(3) =$ **`[7]`** $\text{m/s}$.

Pada sistem daya baterai, fungsi pemakaian energi dimodelkan oleh $D(x) = (3x - 5)^3$. Dengan menerapkan dalil aturan rantai untuk mencari $D'(x)$, laju perubahan energi saat $x = 2$, yakni $D'(2)$, bernilai **`[8]`**.

Saat *drone* bermanuver mengikuti jalur parabolik $y = x^2 + 2x - 5$, kamera pemindai diarahkan menyinggung lintasan tepat di titik $Q(1, -2)$. Gradien garis singgung lintasan di titik $Q(1, -2)$ adalah $m_s = y'(1) =$ **`[9]`**. Untuk keperluan kalibrasi, dipancarkan sinar sensor tegak lurus lintasan sepanjang garis normal di titik $Q(1, -2)$, yang memiliki gradien $m_n =$ **`[10]`**.

* **Kunci Jawaban Studi Kasus 2**: `[6] 6t^2 - 18t + 12` | `[7] 12` | `[8] 9` | `[9] 4` | `[10] -1/4` (atau `-0,25`).

---

### 6.2 Bagian II: Menjodohkan ($5$ Soal, $7$ Opsi `a`–`g`, $20$ Poin)

| No | Kolom A (Soal Latihan) | Kunci | Kolom B (Pilihan Jawaban) |
| :---: | :--- | :---: | :--- |
| **1** | Nilai dari $\lim_{x \to 9} \dfrac{x - 9}{\sqrt{x} - 3}$ adalah $\dots$ | **f** ($6$) | **a.** $-7$ *(pengecoh)* |
| **2** | Nilai dari $\lim_{x \to 0} \dfrac{1 - \cos 6x}{3x \cdot \sin 2x}$ adalah $\dots$ | **d** ($3$) | **b.** $-3$ |
| **3** | Nilai dari $\lim_{x \to \infty} \left(\sqrt{9x^2 + 6x + 5} - (3x + 4)\right)$ adalah $\dots$ | **b** ($-3$) | **c.** $2$ *(pengecoh)* |
| **4** | Diketahui $f(x) = (x^2 + 2)(2x - 3)$. Nilai dari $f'(1)$ adalah $\dots$ | **e** ($4$) | **d.** $3$ |
| **5** | Diketahui $g(x) = \dfrac{3x - 1}{x + 2}$ untuk $x \neq -2$. Nilai dari $g'(-1)$ adalah $\dots$ | **g** ($7$) | **e.** $4$ |
| | | | **f.** $6$ |
| | | | **g.** $7$ |

---

### 6.3 Bagian III: Uraian HOTS ($5$ Soal, $60$ Poin)

1. **(Bobot $14$ Poin — Limit & Kekontinuan $2$ Parameter)**
   Sebuah penyedia layanan internet menetapkan biaya paket data fleksibel $T(x)$ (dalam ribuan rupiah) berdasarkan total pemakaian $x$ (dalam GB) sebagai berikut:
   $$T(x) = \begin{cases} 2x + p, & 0 < x < 3 \\ qx^2 - x + 4, & 3 \le x \le 6 \\ \dfrac{2x^2 - 72}{x - 6} + 10, & x > 6 \end{cases}$$
   Agar tidak terjadi lonjakan tagihan di batas kuota $x = 3$ GB dan $x = 6$ GB, fungsi $T(x)$ harus kontinu pada kedua titik tersebut.
   * **a.** Tentukan nilai $\lim_{x \to 6^+} T(x)$. *(Kunci: $34$)*
   * **b.** Tentukan nilai $q$ agar $T(x)$ kontinu di $x = 6$. *(Kunci: $q = 1$)*
   * **c.** Tentukan nilai $p$ agar $T(x)$ kontinu di $x = 3$, lalu hitung biaya pemakaian untuk kuota $2{,}5$ GB! *(Kunci: $p = 4$; biaya $=\text{Rp}9.000{,}00$)*

2. **(Bobot $14$ Poin — Asimtot Kurva & Limit Trigonometri Lanjut)**
   Dalam simulasi farmasi, konsentrasi larutan obat $K(t)$ (dalam $\text{mg/L}$) terhadap waktu $t$ (dalam jam, $t \ge 0$) dimodelkan oleh:
   $$K(t) = \frac{4t^2 - 4t - 8}{t^2 - 3t + 2}$$
   * **a.** Analisislah pembuat nol penyebut untuk menentukan letak **lubang (diskontinuitas dapat dihapus)** serta persamaan **asimtot tegak** kurva $K(t)$ menggunakan limit! *(Kunci: Lubang di $(2, 12)$; asimtot tegak $t = 1$)*
   * **b.** Tentukan persamaan **asimtot datar** kurva $K(t)$ dan jelaskan maknanya dalam jangka waktu sangat panjang! *(Kunci: $y = 4$; konsentrasi larutan stabil mendekati $4\text{ mg/L}$)*
   * **c.** Hitunglah nilai limit trigonometri $M = \lim_{\theta \to 0} \dfrac{\cos 4\theta - \cos 8\theta}{\theta \cdot \sin 6\theta}$! *(Kunci: $M = 4$)*

3. **(Bobot $10$ Poin — Kombinasi $8$ Dalil Turunan Fungsi Aljabar)**
   Diberikan dua fungsi:
   $$f(x) = (x^2 + 2x)\sqrt{3x + 4} \quad \text{dan} \quad g(x) = \left(\frac{2x - 1}{x + 1}\right)^3$$
   * **a.** Tentukan $f'(x)$ menggunakan dalil perkalian dan aturan rantai, lalu hitung nilai $f'(4)$! *(Kunci: $f'(4) = 49$)*
   * **b.** Tentukan $g'(x)$ menggunakan aturan rantai dan dalil pembagian, lalu hitung nilai $g'(0)$! *(Kunci: $g'(0) = 9$)*

4. **(Bobot $10$ Poin — Garis Singgung Tegak Lurus & Garis Normal)**
   Sebuah lintasan *roller coaster* mini mengikuti kurva $y = x^3 - 6x^2 + 3x + 10$. Teknisi akan memasang rel lurus yang menyinggung kurva tersebut dan **tegak lurus** terhadap tiang penyangga yang searah garis $x + 3y - 6 = 0$.
   * **a.** Tentukan koordinat semua titik singgung yang mungkin pada kurva tersebut! *(Kunci: $(0, 10)$ dan $(4, -10)$)*
   * **b.** Untuk titik singgung yang memiliki absis positif ($x > 0$), tentukan persamaan garis singgung dan persamaan garis normalnya! *(Kunci: Garis singgung $y = 3x - 22$; garis normal $x + 3y + 26 = 0$)*

5. **(Bobot $12$ Poin — Aplikasi Geometri Garis Singgung & Normal terhadap Sumbu-Y)**
   Diketahui kurva parabola $y = \frac{1}{2}x^2 - 2x + 8$ dengan titik $P(4, 8)$ terletak pada kurva.
   * **a.** Tentukan persamaan garis singgung dan persamaan garis normal kurva di titik $P(4, 8)$! *(Kunci: Garis singgung $y = 2x$; garis normal $y = -\frac{1}{2}x + 10$)*
   * **b.** Jika garis singgung memotong **sumbu-Y** di titik $Q$ dan garis normal memotong **sumbu-Y** di titik $R$, tentukan koordinat $Q$ dan $R$! *(Kunci: $Q(0, 0)$ dan $R(0, 10)$)*
   * **c.** Hitunglah luas segitiga $\Delta PQR$! *(Kunci: $20$ satuan luas)*

---

## 7. Persyaratan Non-Fungsional & Arsitektur Teknis

### 7.1 Desain Antarmuka (UI/UX)
* **Responsif (*Mobile-First*)**: Tata letak tabel kisi-kisi dapat digulir secara horizontal (*horizontal scroll*) atau berubah menjadi tampilan kartu (*card view*) pada layar sempit ($< 640\text{px}$).
* **Aksesibilitas & Keterbacaan**: Kontras warna tinggi (tema akademik bersih seperti biru *navy* / *slate* dengan latar putih bersih), ukuran huruf minimal $16\text{px}$ untuk teks bacaan dan rumus matematika.
* **Status Indikator Progres**: Menampilkan jumlah soal yang sudah dijawab secara *real-time* (misalnya: `Terjawab: 12 / 20`).

### 7.2 Struktur Data Sesi Siswa (JSON)
```json
{
  "student": {
    "name": "Budi Santoso",
    "class": "XII-1"
  },
  "mode": "simulation_120m",
  "startedAt": "2026-11-23T08:00:00+07:00",
  "submittedAt": "2026-11-23T09:42:15+07:00",
  "answers": {
    "part1": { "1": "8", "2": "3", "3": "30", "4": "3", "5": "3", "6": "6t^2-18t+12", "7": "12", "8": "9", "9": "4", "10": "-1/4" },
    "part2": { "1": "f", "2": "d", "3": "b", "4": "e", "5": "g" },
    "part3": { "1": "...", "2": "...", "3": "...", "4": "...", "5": "..." }
  },
  "scores": {
    "part1Auto": 20,
    "part2Auto": 20,
    "part3SelfCheck": 54
  }
}
```

### 7.3 Rekomendasi Teknologi (*Tech Stack*)
* **Frontend**: HTML5 / React (Single Page Application) dengan **Tailwind CSS**.
* **Math Renderer**: **KaTeX** (CDN atau modul npm) untuk rendering rumus $\LaTeX$ secara cepat tanpa lag.
* **Penyimpanan Lokal**: Browser `localStorage` untuk persistensi sesi siswa.
* **Deployment**: Dapat dijalankan langsung sebagai satu berkas HTML (*standalone*) atau di-hosting gratis melalui Vercel, Netlify, maupun GitHub Pages.

---

## 8. Kriteria Penerimaan (*Acceptance Criteria*)

1. **Validasi Kelas**: Pilihan kelas pada halaman awal hanya menampilkan `XII-1` dan `XII-2`. Siswa tidak bisa berpindah ke halaman latihan jika Nama kosong atau Kelas belum dipilih.
2. **Ketepatan Penilaian Otomatis**:
   * Bagian I nomor `[10]` menerima jawaban `-1/4`, `-0,25`, maupun `-0.25` sebagai benar.
   * Bagian I nomor `[6]` menerima `6t^2 - 18t + 12` tanpa terpengaruh spasi atau huruf kapital.
   * Bagian II menghitung $4$ poin untuk setiap pasangan yang benar.
3. **Kerahasiaan Kunci Jawaban**: Kunci jawaban dan pembahasan Bagian I, II, dan III **tidak boleh muncul** sebelum siswa menekan tombol konfirmasi pengumpulan akhir.
4. **Cetak Bukti Pengerjaan**: Saat tombol Cetak/Simpan PDF ditekan, hasil cetak rapi dalam $1\text{--}3$ halaman A4 dan menampilkan Nama, Kelas (`XII-1` / `XII-2`), serta rincian skor dengan jelas.