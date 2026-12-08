# TugasAplikom7 belum jadi
==========================================


Nama  : Halimah Sa'adatur Rahmah


NIM   : 25030630034


==========================================


# EMT untuk Statistika

1. Pengolahan &amp; Input Data: Menyimpan data dalam bentuk matriks,
membangkitkan data acak (simulasi) berdasarkan distribusi tertentu,
membaca data dari berkas lokal (teks biasa, CSV, dll.), maupun
mengambil data langsung dari internet.


2. Statistika Deskriptif: Menghitung distribusi frekuensi, rata-rata,
simpangan baku, median, kuartil, dan ukuran statistik lainnya.


3. Visualisasi Grafik Statistika: Membuat berbagai grafik seperti
diagram kotak (boxplot), diagram batang, diagram lingkaran, diagram
bintang, diagram impuls, histogram, kurva fungsi kerapatan
probabilitas (PDF), kurva distribusi kumulatif (CDF), diagram titik,
diagram garis, hingga kurva regresi.


4. Tabel, Uji Statistika &amp; Ekspor Data: Menampilkan tabel frame data,
melakukan perhitungan uji statistika, serta menyimpan data dan hasil
analisis ke dalam berbagai format berkas.


## 1. Pengolahan & Input Data

A. Menyimpan Data dalam Bentuk Matriks &amp; Vektor


Dalam EMT, struktur data utama untuk analisis statistika adalah vektor
(matriks 1 baris atau 1 kolom) dan matriks (tabel angka 2 dimensi).


&gt; Koma (,) atau spasi digunakan untuk memisahkan kolom (elemen dalam
satu baris).


&gt; Titik koma (;) digunakan untuk berpindah ke baris berikutnya.


&gt; Tanda petik tunggal (') digunakan untuk mentranspos (mengubah baris
menjadi kolom atau sebaliknya), yang sangat penting karena fungsi
statistika EMT umumnya membaca setiap kolom sebagai satu variabel.


\>// 1. Membuat vektor baris dan mengubahnya menjadi vektor kolom

\>nilai = [75, 80, 85, 90, 95]'


               75 
               80 
               85 
               90 
               95 

\>// 2. Membuat matriks data (misal: kolom 1 = Tinggi Badan, kolom 2 = Berat Badan)

\>datasiswa = [165, 55; 170, 62; 160, 50; 175, 70; 168, 60]


              165            55 
              170            62 
              160            50 
              175            70 
              168            60 

\>// 3. Mengambil sebagian data (slicing)

\>tinggi = datasiswa[,1] // Mengambil seluruh baris pada kolom ke-1


              165 
              170 
              160 
              175 
              168 

\>berat = datasiswa[,2]  // Mengambil seluruh baris pada kolom ke-2


               55 
               62 
               50 
               70 
               60 

\>// 4. Menyimpan dan membaca kembali matriks dari file biner EMT (.dat)

\>writematrix(datasiswa, "datakesehatan.dat");

\>databaca = readmatrix("datakesehatan.dat")


              165            55 
              170            62 
              160            50 
              175            70 
              168            60 

B. Membangkitkan Data Acak (Simulasi Distribusi)


EMT menyediakan generator bilangan acak untuk melakukan simulasi
eksperimen statistika berdasarkan berbagai distribusi probabilitas:  


&gt; random(m, n): Membangkitkan matriks berukuran $m \times n$ berisi
bilangan acak distribusi Seragam (Uniform) pada interval $[0, 1]$.


&gt; normal(m, n): Membangkitkan matriks berukuran $m \times n$ berisi
bilangan acak distribusi Normal Baku ($\mu = 0, \sigma = 1$). Untuk
mean $\mu$ dan simpangan baku $\sigma$ tertentu, gunakan rumus: $\mu +
\sigma \cdot \text{normal}(m, n)$.


&gt; intrandom(m, n, k): Membangkitkan bilangan bulat acak dari $1$
sampai $k$ (misalnya simulasi pelemparan dadu dengan $k = 6$).


&gt; binomial(m, n, N, p): Membangkitkan data acak distribusi Binomial
dengan $N$ percobaan dan peluang sukses $p$.


\>// 1. Simulasi 100 data nilai ujian berdistribusi Normal (mean = 75, std = 8)

\>simulasinilai = 75 + 8 \* normal(100, 1);

\>mean(simulasinilai), dev(simulasinilai)


    Real 100 x 1 matrix
    
          79.6352 
          66.0823 
           79.542 
          72.4832 
           77.112 
          59.2975 
          71.0111 
          60.5578 
          72.1921 
          79.9517 
          66.6633 
          82.4388 
          63.3161 
          72.7387 
          72.9791 
          79.3726 
          63.9636 
          73.6813 
          68.3131 
          76.5694 
        ...
    0

\>// 2. Simulasi pelemparan dadu sebanyak 50 kali (angka 1 sampai 6)

\>lempardadu = intrandom(1, 50, 6);

\>matadadu = 1:6;

\>frekuensi = getmultiplicities(matadadu, lempardadu)


    [6,  12,  12,  7,  6,  7]

\>// 3. Simulasi 20 data distribusi Seragam antara 10 sampai 50

\>acakseragam = 10 + (50 - 10) \* random(20, 1)


          44.6184 
          45.3527 
          20.8422 
          19.2469 
          25.7805 
          41.2178 
          33.2492 
          33.7221 
          19.8494 
          28.2172 
          19.0678 
          48.5982 
          11.7761 
          27.8164 
          42.7494 
          21.3654 
          47.0407 
          17.8057 
          48.1358 
          17.4778 

3. Membaca Data dari Berkas Lokal (Teks Biasa, CSV, dll.)


Untuk mengolah dataset berukuran besar dari luar EMT, kita dapat
mengimpor berkas teks (.txt) maupun Comma Separated Values (.csv):  


&gt; readmatrix("nama_file.txt"): Membaca file teks biasa yang berisi
angka yang dipisahkan spasi atau tab. 


&gt; readtable("nama_file.csv"): Membaca file CSV atau tabel terstruktur
yang memiliki header (judul kolom) maupun data campuran teks dan
angka.


\>// Membuat file teks dan CSV contoh terlebih dahulu di folder kerja EMT

\>M = [1, 82.5; 2, 76.0; 3, 91.5; 4, 88.0]


                1          82.5 
                2            76 
                3          91.5 
                4            88 

\>writematrix(M, "skorkuis.txt");

\>cekfile = readmatrix("skorkuis.txt")


                1          82.5 
                2            76 
                3          91.5 
                4            88 

\>// 1. Membaca data dari file teks biasa (.txt)

\>datatxt = readmatrix("skorkuis.txt")


                1          82.5 
                2            76 
                3          91.5 
                4            88 

## Latihan Soal dan Penyelesaiannya

Soal 1 (Matriks &amp; Manipulasi Data)


ebuah toko mencatat penjualan 3 jenis barang selama 4 hari
berturut-turut dalam matriks berikut (baris = hari ke-1 s.d. ke-4;
kolom = Barang A, Barang B, Barang C):


Hari 1: 12, 15, 9


Hari 2: 14, 18, 11


Hari 3: 10, 12, 15


Hari 4: 16, 20, 14


Buatlah matriks penjualannya di EMT, hitung rata-rata penjualan untuk
masing-masing barang (per kolom), serta simpan matriks tersebut ke
dalam berkas bernama penjualan.txt.


\>// 1. Menyimpan data ke dalam matriks P (4 baris x 3 kolom)

\>P = [12, 15, 9; 14, 18, 11; 10, 12, 15; 16, 20, 14];

\>// 2. Menghitung rata-rata penjualan tiap barang (menggunakan transpos P' agar mean dihitung per barang)

\>ratabarang = mean(P')'


    [13,  16.25,  12.25]

\>// 3. Menyimpan matriks P ke berkas teks lokal

\>writematrix(P, "penjualan.txt");

\>cekfile = readmatrix("penjualan.txt")


               12            15             9 
               14            18            11 
               10            12            15 
               16            20            14 

Soal 2 (Simulasi Data Acak &amp; Penggabungan Matriks)


Bangkitkan 50 data simulasi tinggi badan mahasiswa (dalam cm) yang
berdistribusi Normal dengan rata-rata $\mu = 168$ dan simpangan baku
$\sigma = 5$, serta 50 data acak untuk kode jenis kelamin ($1$ =
Laki-laki, $2$ = Perempuan). Gabungkan kedua data tersebut menjadi
satu matriks 2 kolom berukuran $50 \times 2$, lalu tampilkan 5 baris
pertamanya.


\>// 1. Membangkitkan 50 data tinggi badan (Normal: mean=168, std=5)

\>tinggi = round(168 + 5 \* normal(50, 1), 1)


    Real 50 x 1 matrix
    
            172.5 
            173.5 
            162.9 
              164 
            168.7 
              166 
            160.7 
            167.6 
            167.3 
            165.8 
            169.2 
              176 
            168.9 
            178.6 
            178.8 
            166.4 
            175.7 
            172.1 
            162.6 
            171.1 
        ...

\>// 2. Membangkitkan 50 data kode jenis kelamin (1 atau 2)

\>gender = intrandom(50, 1, 2)


    Real 50 x 1 matrix
    
                1 
                2 
                2 
                1 
                1 
                2 
                2 
                2 
                1 
                1 
                2 
                2 
                1 
                2 
                2 
                1 
                2 
                2 
                2 
                1 
        ...

\>// 3. Menggabungkan menjadi matriks 50x2 menggunakan operator '|'

\>datamhs = gender | tinggi


    Real 50 x 2 matrix
    
                1         172.5 
                2         173.5 
                2         162.9 
                1           164 
                1         168.7 
                2           166 
                2         160.7 
                2         167.6 
                1         167.3 
                1         165.8 
                2         169.2 
                2           176 
                1         168.9 
                2         178.6 
                2         178.8 
                1         166.4 
                2         175.7 
                2         172.1 
                2         162.6 
                1         171.1 
        ...

\>// 4. Menampilkan 5 baris pertama

\>datamhs[1:5, ]


                1         172.5 
                2         173.5 
                2         162.9 
                1           164 
                1         168.7 

## 2. Statistika Deskriptif



A. Ukuran Pemusatan Data (Mean, Median, Kuartil)


Dalam EMT, data tunggal paling aman disimpan dalam bentuk vektor baris
[x1, x2, ..., xn] agar fungsi-fungsi statistika membacanya sebagai
satu kumpulan data utuh.


&gt; mean(x):Menghitung rata-rata aritmetika ($\bar{x}$).


&gt; median(x): Menghitung nilai tengah ($Q_2$) setelah data diurutkan.


&gt; quartiles(x): Menghitung nilai minimum, kuartil bawah ($Q_1$),
median ($Q_2$), kuartil atas ($Q_3$), dan nilai maksimum secara
sekaligus (5-number summary).


&gt; quantile(x, p): Menghitung persentil atau kuartil pada proporsi $p$
tertentu ($0 \le p \le 1$, misalnya 0.25 untuk $Q_1$).


\>// Data nilai ujian 12 mahasiswa (vektor baris)

\>nilai = [65, 70, 72, 75, 78, 80, 80, 82, 85, 88, 90, 95]


    [65,  70,  72,  75,  78,  80,  80,  82,  85,  88,  90,  95]

\>// 1. Menghitung rata-rata dan median

\>ratarata = mean(nilai)


    80

\>nilaitengah = median(nilai)


    80

\>// 2. Menghitung ringkasan 5 angka (Min, Q1, Median, Q3, Max)

\>ringkasan = quartiles(nilai)


    [65,  73.5,  80,  86.5,  95]

\>// 3. Menghitung kuartil 1 (25%) dan kuartil 3 (75%) secara terpisah

\>Q1 = quantile(nilai, 0.25)


    74.25

\>Q3 = quantile(nilai, 0.75)


    85.75

B. Ukuran Penyebaran Data (Simpangan Baku, Varians, Jangkauan)


Ukuran penyebaran menunjukkan seberapa jauh data menyebar dari nilai
pusatnya:


&gt; dev(x): Menghitung simpangan baku sampel ($s$, dengan pembagi
$n-1$).


&gt; var(x) atau dev(x)^2: Menghitung varians sampel ($s^2$).


&gt; min(x) dan max(x): Mencari nilai terkecil dan terbesar; jangkauan
(range) dihitung dengan max(x) - min(x).


&gt; iqr(x): Menghitung jangkauan interkuartil ($Q_3 - Q_1$).


\>nilai = [65, 70, 72, 75, 78, 80, 80, 82, 85, 88, 90, 95];

\>// 1. Simpangan baku dan varians sampel

\>simpanganbaku = dev(nilai)


    8.71779788708

\>varians = dev(nilai)^2


    76

\>// 2. Nilai minimum, maksimum, jangkauan (range), dan IQR

\>minimum = min(nilai)


    65

\>maksimum = max(nilai)


    95

\>jangkauaninterkuartil = quantile(nilai, 0.75) - quantile(nilai, 0.25)


    11.5

\>q = quartiles(nilai);

\>jangkauaninterkuartil = q[4] - q[2]


    13

C. Distribusi Frekuensi (Data Tunggal &amp; Data Berkelompok)


Untuk mengelompokkan data dan menghitung frekuensi kemunculannya, EMT
menyediakan fungsi berikut:


&gt; getmultiplicities(nilai_unik, x): Menghitung frekuensi masing-masing
nilai unik pada data diskrit/tunggal.


&gt; {batas, frek} = histo(x, kelas): Mengelompokkan data kontinu ke
dalam interval kelas tertentu (dengan interval setengah terbuka $[a,
b)$) dan mengembalikan batas kelas beserta frekuensinya.


\>// A. Distribusi Frekuensi Data Tunggal (misal: jumlah buku yang dibaca 15 siswa)

\>buku = [1, 2, 2, 3, 1, 4, 2, 3, 3, 5, 2, 1, 4, 3, 2];

\>kategori = 1:5;

\>frektunggal = getmultiplicities(kategori, buku);

\>writetable(kategori' | frektunggal', labc=["Jumlah Buku", "Frekuensi"])


     Jumlah Buku Frekuensi
               1         3
               2         5
               3         4
               4         2
               5         1

\>// 1. Data ujian

\>skor = floor(50 \* random(1, 40)) + 50;

\>bataskelas = 50:10:100


    [50,  60,  70,  80,  90,  100]

\>// 2. Menghitung frekuensi tiap interval

\>frekkelompok = zeros(1, 5);

\>for i=1 to 5; frekkelompok[i] = sum((skor \>= bataskelas[i]) \* (skor < bataskelas[i+1])); end;

\>// 3. Menampilkan tabel

\>tabelfrek = bataskelas[1:5]' | bataskelas[2:6]' | frekkelompok';

\>writetable(tabelfrek, labc=["Batas Bawah", "Batas Atas", "Frekuensi"])


     Batas Bawah Batas Atas Frekuensi
              50         60         8
              60         70        11
              70         80         9
              80         90         7
              90        100         5

## Latihan Soal dan Penyelesaiannya

Soal 1 (Ukuran Pemusatan &amp; Penyebaran Data)


Diketahui data waktu tempuh (dalam menit) 15 karyawan menuju kantor
sebagai berikut:25, 30, 35, 20, 45, 50, 30, 35, 40, 25, 60, 35, 30,
45, 55


Gunakan EMT untuk menghitung:a) Rata-rata, median, dan modus (nilai
yang paling sering muncul).b) Simpangan baku, varians, kuartil 1
($Q_1$), dan kuartil 3 ($Q_3$).


\>// 1. Input data waktu tempuh

\>waktu = [25, 30, 35, 20, 45, 50, 30, 35, 40, 25, 60, 35, 30, 45, 55]


    [25,  30,  35,  20,  45,  50,  30,  35,  40,  25,  60,  35,  30,  45,
    55]

\>// a) Rata-rata dan Median

\>rata2 = mean(waktu)


    37.3333333333

\>med = median(waktu)


    35

\>// Mencari modus (nilai dengan frekuensi tertinggi)

\>unik = unique(waktu)


    [20,  25,  30,  35,  40,  45,  50,  55,  60]

\>frek = getmultiplicities(unik, waktu)


    [1,  2,  3,  3,  1,  2,  1,  1,  1]

\>modus = unik[argmax(frek)]


    Function argmax not found.
    Try list ... to find functions!
    Error in:
    modus = unik[argmax(frek)] ...
                             ^

\>// b) Simpangan baku, varians, Q1, dan Q3

\>stdwaktu = dev(waktu)


    11.6291915127

\>varwaktu = var(waktu)


    Function var not found.
    Try list ... to find functions!
    Error in:
    varwaktu = var(waktu) ...
                         ^

\>Q1 = quantile(waktu, 0.25)


    30

\>Q3 = quantile(waktu, 0.75)


    45

Soal 2 (Distribusi Frekuensi Data Berkelompok &amp; Frekuensi Relatif)


Bangkitkan 50 data simulasi berat badan (dalam kg) yang berdistribusi
Normal dengan rata-rata $\mu = 62$ dan simpangan baku $\sigma = 6$.
Buatlah tabel distribusi frekuensi berkelompok dengan batas interval
45, 50, 55, 60, 65, 70, 75, 80, lengkap dengan kolom Frekuensi dan
Frekuensi Relatif (%).


\>// 1. Simulasi 50 data berat badan (Normal: mean=62, std=6)

\>berat = round(62 + 6 \* normal(1, 50), 1)


    [53.1,  66.6,  58.3,  64.5,  59.8,  67.4,  62.6,  58.4,  50.7,  58.6,
    66.2,  67.6,  68.6,  70.3,  62.1,  67,  52,  59.1,  69.8,  60.7,
    58.4,  53.6,  70.6,  72.1,  75.2,  63,  61.5,  61.5,  56.2,  63,
    69.3,  69.3,  63.7,  57.1,  62.6,  63.9,  56.4,  66.1,  65,  57.3,
    66.1,  63.3,  56.9,  59.3,  75.6,  59,  57.3,  63.4,  59.5,  56.5]

\>// 2. Mengelompokkan ke dalam interval kelas lebar 5 kg

\>kelas = 45:5:80


    [45,  50,  55,  60,  65,  70,  75,  80]

\>nkelas = length(kelas) - 1


    7

\>f = zeros(1, nkelas)


    [0,  0,  0,  0,  0,  0,  0]

\>for i=1 to nkelas; f[i] = sum((berat \>= kelas[i]) \* (berat < kelas[i+1])); end;

\>// 3. Menghitung frekuensi relatif dalam persen (%)

\>frelatif = (f / sum(f)) \* 100


    [0,  8,  32,  26,  24,  6,  4]

\>// 4. Menyusun dan menampilkan tabel distribusi frekuensi

\>nkelas = length(f)


    7

\>hasiltabel = kelas[1:nkelas]' | kelas[2:nkelas+1]' | f' | round(frelatif', 1);

\>writetable(hasiltabel, labc=["Bawah", "Atas", "Frekuensi", "Relatif (%)"])


         Bawah      Atas Frekuensi Relatif (%)
            45        50         0           0
            50        55         4           8
            55        60        16          32
            60        65        13          26
            65        70        12          24
            70        75         3           6
            75        80         2           4

Soal 3 (Perbandingan Dua Kelompok Data)


ua mesin pengisi botol minuman diuji kapasitas isinya (dalam ml)
masing-masing sebanyak 10 sampel:


Mesin A: 498, 501, 500, 499, 502, 500, 497, 501, 500, 502


Mesin B: 490, 510, 495, 505, 500, 488, 512, 498, 502, 500


Hitung rata-rata dan simpangan baku kedua mesin tersebut menggunakan
matriks di EMT untuk menentukan mesin mana yang lebih konsisten
(memiliki simpangan baku lebih kecil).


\>// 1. Menyimpan kedua data ke dalam matriks (tiap kolom = 1 mesin)

\>mesinA = [498, 501, 500, 499, 502, 500, 497, 501, 500, 502]'


              498 
              501 
              500 
              499 
              502 
              500 
              497 
              501 
              500 
              502 

\>mesinB = [490, 510, 495, 505, 500, 488, 512, 498, 502, 500]'


              490 
              510 
              495 
              505 
              500 
              488 
              512 
              498 
              502 
              500 

\>datamesin = mesinA | mesinB


              498           490 
              501           510 
              500           495 
              499           505 
              502           500 
              500           488 
              497           512 
              501           498 
              500           502 
              502           500 

\>// 2. Menghitung rata-rata dan simpangan baku tiap mesin (per kolom)

\>ratamesin = mean(datamesin')'


    [500,  500]

\>stdmesin = dev(datamesin')'


    [1.63299,  7.78888]

\>// 3. Menampilkan perbandingan dalam tabel

\>writetable(ratamesin' | stdmesin', labc=["Ratarata","SimpanganBaku"])


      Ratarata SimpanganBaku
           500          1.63
           500          7.79

## 3. Visualisasi Grafik Statistika

A. Diagram Kotak (Boxplot)


Digunakan untuk melihat sebaran data berdasarkan ringkasan 5 angka
(Minimum, $Q_1$, Median, $Q_3$, Maksimum) serta mendeteksi pencilan
(outlier).


&gt; Fungsi EMT: boxplot(x) (menerima vektor atau matriks).


\>// Data nilai ujian dua kelas (tiap baris = 1 kelompok data)

\>kelasA = [65, 70, 75, 78, 80, 82, 85, 88, 90, 95]


    [65,  70,  75,  78,  80,  82,  85,  88,  90,  95]

\>kelasB = [55, 60, 62, 68, 70, 72, 75, 80, 85, 98]


    [55,  60,  62,  68,  70,  72,  75,  80,  85,  98]

\>clg;

\>boxplot(kelasA ; kelasB, lab=["KelasA","KelasB"]):


![images/TugasAplikom7%20belum%20jadi-001.png](images/TugasAplikom7%20belum%20jadi-001.png)

B. Diagram Batang (Bar Chart) &amp; Diagram Lingkaran (Pie Chart)


Digunakan untuk menyajikan data kategorik atau frekuensi masing-masing
kategori.


&gt; Fungsi EMT: columnsplot(y, lab) untuk diagram batang vertikal, dan
piechart(y, lab) untuk diagram lingkaran.


\>// Data jumlah mahasiswa per peminatan

\>jumlah = [45, 30, 25, 20]


    [45,  30,  25,  20]

\>prodi = ["Statistika", "Matematika", "Komputer", "Fisika"]


    Statistika
    Matematika
    Komputer
    Fisika

\>// A. Diagram Batang

\>clg;

\>columnsplot(jumlah, lab=prodi, color=blue);

\>title("Jumlah Mahasiswa per Peminatan"):


![images/TugasAplikom7%20belum%20jadi-002.png](images/TugasAplikom7%20belum%20jadi-002.png)

\>// B. Diagram Lingkaran

\>clg;

\>piechart(jumlah, lab=prodi);

\>title("Proporsi Mahasiswa"):


![images/TugasAplikom7%20belum%20jadi-003.png](images/TugasAplikom7%20belum%20jadi-003.png)

C. 3. Diagram Bintang (Star Plot)


Digunakan untuk membandingkan data multivariat (beberapa variabel
sekaligus) pada setiap objek dalam bentuk jaring/bintang.


&gt;Fungsi EMT: starplot(M, labr=..., labc=...).


Plaintext


\>// Data penilaian 3 kandidat (baris) pada 4 kriteria (kolom)

\>skorkandidat = [85, 90, 75, 80; 70, 85, 95, 88; 92, 78, 82, 90]


               85            90            75            80 
               70            85            95            88 
               92            78            82            90 

\>kandidat = ["Andi", "Budi", "Citra"]


    Andi
    Budi
    Citra

\>kriteria = ["Logika", "Komunikasi", "Teknis", "Kerjasama"]


    Logika
    Komunikasi
    Teknis
    Kerjasama

\>clg;

\>starplot(skorkandidat[1], lab=kriteria, color=red);

\>insimg


![images/TugasAplikom7%20belum%20jadi-004.png](images/TugasAplikom7%20belum%20jadi-004.png)

\>starplot(skorkandidat[2], lab=kriteria, color=blue);

\>insimg


![images/TugasAplikom7%20belum%20jadi-005.png](images/TugasAplikom7%20belum%20jadi-005.png)

\>starplot(skorkandidat[3], lab=kriteria, color=green);

\>insimg


![images/TugasAplikom7%20belum%20jadi-006.png](images/TugasAplikom7%20belum%20jadi-006.png)

D. Diagram Impuls (Impulse / Stem Plot)


Digunakan untuk menampilkan distribusi probabilitas diskrit atau deret
nilai diskrit sebagai garis tegak dari sumbu mendatar.


Fungsi EMT: plot2d(x, y, &gt;impulses).


\>// Distribusi Binomial B(n=10, p=0.4)

\>k = 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>bin(10,k)


    [1,  10,  45,  120,  210,  252,  210,  120,  45,  10,  1]

\>probk = bin(10,k) \* 0.4^k \* 0.6^(10-k)


    [0.00604662,  0.0403108,  0.120932,  0.214991,  0.250823,  0.200658,
    0.111477,  0.0424673,  0.0106168,  0.00157286,  0.000104858]

\>clg;

\>plot2d(k, probk, \>bar, color=red, a=-0.5, b=10.5, c=0, d=0.3, title="Diagram Batang Binomial");

\>plot2d(k, probk, \>points, style="o", color=blue, \>add);

\>insimg


![images/TugasAplikom7%20belum%20jadi-007.png](images/TugasAplikom7%20belum%20jadi-007.png)

E. Histogram


Digunakan untuk melihat bentuk distribusi frekuensi data kontinu yang
dikelompokkan ke dalam interval kelas.


Fungsi EMT: plot2d(x, &gt;histogram, n=jumlah_kelas) atau menggunakan
matriks batas dan frekuensi.


\>// Membangkitkan 200 data acak berdistribusi Normal

\>datanorm = 50 + 10 \* normal(1, 200)


    [62.28,  66.0588,  51.1071,  36.7178,  50.9107,  27.4519,  47.8037,
    44.8462,  47.2619,  60.462,  27.1429,  39.7459,  52.9993,  53.5877,
    78.1555,  45.5729,  56.7174,  51.0113,  44.2842,  44.4742,  52.4241,
    54.5372,  51.8334,  53.2893,  44.186,  59.7388,  50.0784,  48.1024,
    50.7026,  39.8657,  45.5285,  55.0814,  58.436,  52.8775,  48.4995,
    63.126,  53.2683,  54.229,  51.9588,  38.1885,  60.0313,  52.4047,
    49.9176,  40.4953,  46.0656,  58.3315,  37.1906,  53.2136,  47.763,
    45.5102,  50.8802,  54.7724,  58.7144,  45.8036,  45.8199,  47.4466,
    55.23,  35.2493,  55.313,  59.4043,  29.3959,  50.1618,  50.7146,
    45.8764,  59.5899,  40.2795,  61.1918,  43.0907,  67.6716,  42.7432,
    52.8453,  45.986,  50.9388,  49.2347,  57.0697,  47.0951,  57.7521,
    50.9117,  44.5287,  36.8966,  61.9187,  51.7011,  47.9997,  68.1232,
    31.241,  54.2715,  67.7516,  35.508,  46.402,  52.0888,  44.7507,
    34.9097,  53.0051,  49.9062,  42.3182,  51.4407,  48.3036,  34.9222,
    34.4995,  48.5581,  31.6298,  32.6778,  68.8676,  41.04,  55.636,
    53.3737,  41.0039,  57.3488,  42.514,  14.9826,  43.5151,  48.053,
    46.0077,  60.6034,  53.649,  58.0849,  44.6132,  53.3485,  53.5824,
    50.216,  45.3557,  23.235,  48.3019,  53.59,  54.5024,  45.2503,
    31.3305,  59.265,  57.5542,  36.1671,  46.7489,  43.8054,  42.0048,
    45.8105,  39.199,  39.4774,  64.0348,  70.2315,  56.1197,  55.4941,
     ... ]

\>clg;

\>plot2d(datanorm, \>histogram, n=10, color=lightblue, title="Histogram Data Normal");

\>insimg


![images/TugasAplikom7%20belum%20jadi-008.png](images/TugasAplikom7%20belum%20jadi-008.png)

F. Kurva Fungsi Kerapatan Probabilitas (PDF) &amp; Distribusi Kumulatif
(CDF)


Digunakan untuk memvisualisasikan fungsi teoretis distribusi kontinu
(seperti distribusi Normal).


&gt;Fungsi EMT: normaldis(x, mu, sigma) untuk PDF Normal, dan
cumulnormal(x, mu, sigma) (atau normalcdf / 1 - qnormal((x-mu)/sigma))
untuk CDF Normal.


\>// Parameter distribusi Normal: mu = 0, sigma = 1

\>clg;

\>// A. Kurva PDF Normal Standar

\>plot2d("normaldis(x, 0, 1)", a=-4, b=4, c=0, d=0.45, color=blue, thickness=2, title="PDF Distribusi Normal Standar");

\>insimg


![images/TugasAplikom7%20belum%20jadi-009.png](images/TugasAplikom7%20belum%20jadi-009.png)

\>// B. Kurva CDF Normal Standar (Peluang Kumulatif)

\>clg;

\>plot2d("1 - qnormal(x)", a=-4, b=4, c=0, d=1.05, color=green, thickness=2, title="CDF Normal Standar");

\>insimg


![images/TugasAplikom7%20belum%20jadi-010.png](images/TugasAplikom7%20belum%20jadi-010.png)

G. Diagram Titik (Scatter Plot) &amp; Diagram Garis (Line Plot)


&gt; Diagram Titik (&gt;points): Melihat hubungan/korelasi antara dua
variabel numerik ($X$ dan $Y$).


&gt; Diagram Garis (plot2d(x, y)): Melihat tren perubahan data dari waktu
ke waktu (time series).


\>// A. Diagram Titik (Hubungan Jam Belajar vs Nilai Ujian)

\>jambelajar = [1, 2, 2.5, 3, 4, 4.5, 5, 6, 7, 8]


    [1,  2,  2.5,  3,  4,  4.5,  5,  6,  7,  8]

\>nilaiujian = [52, 58, 61, 65, 72, 74, 80, 85, 91, 95]


    [52,  58,  61,  65,  72,  74,  80,  85,  91,  95]

\>clg;

\>plot2d(jambelajar, nilaiujian, \>points, style="o#", color=blue, a=0, b=9, c=45, d=100, title="Scatter Plot: Jam Belajar vs Nilai");

\>insimg


![images/TugasAplikom7%20belum%20jadi-011.png](images/TugasAplikom7%20belum%20jadi-011.png)

\>// B. Diagram Garis (Tren Penjualan Bulanan)

\>bulan = 1:6


    [1,  2,  3,  4,  5,  6]

\>omzet = [120, 135, 128, 150, 165, 180]


    [120,  135,  128,  150,  165,  180]

\>clg;

\>plot2d(bulan, omzet, color=blue, thickness=2, a=1, b=6, c=100, d=200, title="Tren Penjualan Bulanan");

\>plot2d(bulan, omzet, \>points, style="o", color=blue, \>add);

\>insimg


![images/TugasAplikom7%20belum%20jadi-012.png](images/TugasAplikom7%20belum%20jadi-012.png)

H. Kurva Regresi Linear (Regression Line)


&gt; Menggabungkan diagram titik dengan garis regresi linear ($\hat{y} =
a + bx$) yang dihitung menggunakan fungsi polyfit(x, y, 1).


\>// 1. Data X (Biaya Iklan) dan Y (Penjualan)

\>iklan = [2, 3, 5, 7, 8, 10, 12, 14]


    [2,  3,  5,  7,  8,  10,  12,  14]

\>jual  = [15, 19, 25, 31, 36, 42, 47, 55]


    [15,  19,  25,  31,  36,  42,  47,  55]

\>// 2. Menghitung koefisien regresi linear (derajat 1: [intersep, kemiringan])

\>koef = polyfit(iklan, jual, 1)


    [8.77756,  3.27507]

\>areg = koef[1]


    8.7775571003

\>breg = koef[2]


    3.27507447865

\>// 3. Menggambar titik data asli dan menumpuk garis regresinya (\>add)

\>clg;

\>plot2d(iklan, jual, \>points, style="o#", color=black, a=0, b=16, c=10, d=60, title="Regresi Linear: Iklan vs Penjualan");

\>plot2d("areg + breg \* x", color=red, thickness=2, \>add);

\>insimg


![images/TugasAplikom7%20belum%20jadi-013.png](images/TugasAplikom7%20belum%20jadi-013.png)

\>// 1. Bangkitkan 500 data acak Normal (mean=100, std=15)

\>sampel = 100 + 15 \* normal(1, 500)


    [90.8997,  99.7468,  112.109,  95.7883,  107.705,  106.537,  110.58,
    86.0809,  83.5394,  116.07,  108.927,  102.979,  119.278,  113.606,
    103.436,  103.905,  120.416,  94.8844,  102.161,  100.372,  105.863,
    129.244,  103.751,  111.62,  89.1177,  95.2214,  105.755,  88.8326,
    75.7304,  85.761,  109.716,  77.7352,  93.5423,  112.979,  86.3033,
    98.5673,  112.109,  84.8045,  89.0401,  90.8882,  93.5713,  77.0226,
    116.006,  96.5331,  115.078,  82.3953,  92.1897,  98.3717,  95.8092,
    105.617,  111.1,  86.5967,  116.43,  55.5972,  98.8197,  75.2319,
    89.486,  103.601,  110.547,  74.203,  120.192,  86.4975,  110.465,
    87.9047,  119.994,  93.4867,  99.5268,  86.8302,  116.078,  83.2801,
    110.637,  79.7426,  120.317,  110.291,  106.98,  80.1735,  117.725,
    86.1002,  86.9763,  102.228,  117.489,  80.1986,  109.207,  110.556,
    96.3202,  98.0148,  109.49,  142.308,  101.994,  121.741,  84.6478,
    102.448,  108.956,  80.7162,  61.822,  116.482,  114.59,  87.8468,
    109.61,  123.264,  101.153,  141.929,  112.38,  89.0923,  107.756,
    100.047,  96.2604,  115.918,  113.089,  97.6078,  103.613,  78.764,
    119.949,  100.334,  113.141,  145.448,  101.672,  101.712,  107.585,
    105.474,  90.0241,  109.463,  86.5275,  96.3804,  89.8749,  87.2368,
    93.4064,  91.7557,  89.014,  110.355,  86.0333,  108.246,  124.54,
    101.559,  85.1771,  104.424,  113.042,  99.3771,  80.5827,  97.4968,
     ... ]

\>// 2. Gambar histogram dalam skala kerapatan (\>density) dan tumpuk kurva PDF-nya

\>clg;

\>plot2d(sampel, \>distribution, n=12, color=lightgray, a=50, b=150, c=0, d=0.035, title="Histogram vs Kurva PDF Normal");

\>plot2d("normaldis(x, 100, 15)", color=red, thickness=2, \>add);

\>insimg


![images/TugasAplikom7%20belum%20jadi-014.png](images/TugasAplikom7%20belum%20jadi-014.png)

## 4. Tabel, Uji Statistika & Ekspor Data

A. Menampilkan Tabel (Data Frame) di Layar EMT


Dalam EMT, kumpulan data numerik (matriks) dan label teks (vektor
string) dapat digabungkan dan ditampilkan sebagai tabel yang rapi
menggunakan writetable() atau table().


\>// 1. Menyiapkan data (5 sampel mahasiswa: Jam Belajar, Kehadiran %, Nilai Ujian)

\>datamhs = [4, 90, 78; 6, 95, 85; 2, 70, 62; 8, 100, 94; 5, 85, 80]


                4            90            78 
                6            95            85 
                2            70            62 
                8           100            94 
                5            85            80 

\>// 2. Menampilkan matriks data sebagai tabel dengan header kolom

\>writetable(datamhs, labc=["JamBelajar", "Kehadiran", "NilaiUjian"])


     JamBelajar Kehadiran NilaiUjian
              4        90         78
              6        95         85
              2        70         62
              8       100         94
              5        85         80

\>// 3. Menghitung ringkasan statistik tiap kolom dan menampilkannya sebagai tabel

\>rata2 = mean(datamhs')


                5 
               88 
             79.8 

\>simpangan = dev(datamhs')


          2.23607 
          11.5109 
          11.7132 

\>tabelringkasan = rata2 | simpangan


                5       2.23607 
               88       11.5109 
             79.8       11.7132 

\>writetable(tabelringkasan, labc=["Ratarata", "SimpanganBaku"])


      Ratarata SimpanganBaku
             5          2.24
            88         11.51
          79.8         11.71

B. Perhitungan Uji Statistika Dasar


EMT menyediakan fungsi uji hipotesis parametrik dan non-parametrik
bawaan (biasanya mengembalikan nilai p-value sebagai indikator
keputusan: jika $p &lt; 0,05$, maka $H_0$ ditolak).


1.  Uji-t Satu Sampel (One-Sample t-Test)


Menguji apakah rata-rata suatu sampel berbeda signifikan dari nilai
target tertentu ($\mu_0$).


&gt; Fungsi EMT: ttest(x, mu0) $\rightarrow$ mengembalikan nilai p-value
dua arah.


\>// Menguji apakah rata-rata isi botol berbeda dari target 500 ml (alpha = 0.05)

\>isibotol = [498, 497, 501, 496, 499, 495, 498, 497, 500, 496]


    [498,  497,  501,  496,  499,  495,  498,  497,  500,  496]

\>m = mean(isibotol)


    497.7

\>d = dev(isibotol)


    1.88856206323

\>n = cols(isibotol)


    10

\>pval1 = ttest(m, d, n, 500)


    0.00194956410026

\>// Jika p\_val\_1 < 0.05, rata-rata isi botol berbeda signifikan dari 500 ml 


2. Uji-t Dua Sampel Independen (Two-Sample t-Test)


Menguji apakah terdapat perbedaan rata-rata yang signifikan antara dua
kelompok bebas.


&gt; Fungsi EMT: ttest2(x, y) $\rightarrow$ mengembalikan p-value.


\>// Membandingkan nilai ujian Kelas A (metode baru) vs Kelas B (metode lama)

\>nilaiA = [82, 85, 88, 90, 84, 87, 91, 86]


    [82,  85,  88,  90,  84,  87,  91,  86]

\>nilaiB = [75, 78, 72, 80, 76, 74, 79, 77]


    [75,  78,  72,  80,  76,  74,  79,  77]

\>ma=mean(nilaiA); mb=mean(nilaiB);

\>sa=dev(nilaiA); sb=dev(nilaiB);

\>na=length(nilaiA); nb=length(nilaiB);

\>se=sqrt(sa^2/na+sb^2/nb);

\>thit=(ma-mb)/se


    7.19187575832

\>df=(sa^2/na+sb^2/nb)^2/((sa^2/na)^2/(na-1)+(sb^2/nb)^2/(nb-1))


    13.791093495

\>pval2=ttest(ma-mb, se\*sqrt(na), na, 0)


    8.93570985711e-05

\>// Karena p\_val\_2 < 0.05, terdapat perbedaan signifikan antara kedua kelas


3. Uji Korelasi &amp; Signifikansinya (Pearson Correlation)


Mengukur kekuatan hubungan linear ($r$) sekaligus menguji signifikansi
korelasinya. 


&gt; Fungsi EMT: correl(x, y) (menghitung koefisien korelasi $r$) dan
cortest(x, y) (mengembalikan p-value uji korelasi).


\>// Hubungan antara Jam Belajar (X) dan Nilai Ujian (Y)

\>jam = [2, 3, 4, 5, 6, 7, 8, 9]


    [2,  3,  4,  5,  6,  7,  8,  9]

\>nilai = [60, 65, 68, 75, 80, 84, 90, 93]


    [60,  65,  68,  75,  80,  84,  90,  93]

\>r = correl(jam, nilai)


    0.997421548077

\>n=length(jam)


    8

\>thit=r\*sqrt(n-2)/sqrt(1-r^2)


    34.0439533857

\>pkorelasi=2\*(1-tdis(abs(thit),n-2))


    4.27737067987e-08

4. Uji Chi-Kuadrat (Chi-Square Goodness of Fit)


Menguji kecocokan frekuensi hasil pengamatan dengan frekuensi yang
diharapkan (expected).


&gt; Fungsi EMT: chitest(observed, expected) $\rightarrow$ mengembalikan
p-value.Plaintext


\>// Melempar dadu 60 kali: apakah dadu seimbang (harapan masing-masing sisi = 10)?

\>amati = [8, 12, 9, 11, 7, 13]


    [8,  12,  9,  11,  7,  13]

\>harapan = [10, 10, 10, 10, 10, 10]


    [10,  10,  10,  10,  10,  10]

\>pchi = chitest(amati, harapan)


    0.730786486589

\>// Karena p\_chi \> 0.05, dadu dianggap seimbang (fair)


## Latihan Soal dan Penyelesaiannya 



Sebuah tim peneliti menguji efektivitas dua jenis pupuk (Pupuk Organik
vs Pupuk Kimia) terhadap tinggi tanaman jagung (dalam cm) setelah 4
minggu:


Pupuk Organik: 112, 115, 118, 114, 120, 116, 119, 115


Pupuk Kimia: 108, 110, 105, 112, 109, 107, 111, 106


Tugas:Hitung rata-rata dan simpangan baku masing-masing kelompok
pupuk.Lakukan uji-t dua sampel (ttest2) pada taraf signifikansi
$\alpha = 0,05$ untuk mengetahui apakah ada perbedaan tinggi tanaman
yang signifikan.


\>// 1. Input data tinggi tanaman

\>organik = [112, 115, 118, 114, 120, 116, 119, 115]


    [112,  115,  118,  114,  120,  116,  119,  115]

\>kimia   = [108, 110, 105, 112, 109, 107, 111, 106]


    [108,  110,  105,  112,  109,  107,  111,  106]

\>// 2. Statistik deskriptif masing-masing pupuk

\>meanorg = mean(organik), stdorg = dev(organik)


    116.125
    2.6958963524

\>meankim = mean(kimia),   stdkim = dev(kimia)


    108.5
    2.44948974278

\>// 3. Uji-t dua sampel independen

\>na=length(organik); nb=length(kimia)


    8

\>se=sqrt(stdorg^2/na+stdkim^2/nb)


    1.28782069515

\>thit=(meanorg-meankim)/se


    5.92085530906

\>df=(stdorg^2/na+stdkim^2/nb)^2/((stdorg^2/na)^2/(na-1)+(stdkim^2/nb)^2/(nb-1))


    13.8733166993

