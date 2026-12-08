# Penggunaan Euler Math Toolbox (EMT) Untuk Solusi Aljabar

## DAFTAR ISI

 1. **BAB 1: PENDAHULUAN DAN PENGENALAN EULER MATH TOOLBOX (EMT)**
    * 1.1 Sejarah Singkat dan Pengembang EMT
    * 1.2 Filosofi dan Arsitektur Sistem: Gabungan Numerik dan Simbolis (Maxima)
    * 1.3 Keunggulan EMT dalam Pembelajaran dan Riset Aljabar
    * 1.4 Antarmuka Pengguna dan Navigasi Dasar
    * 1.5 Sintaksis Dasar dan Aturan Penulisan Ekspresi Matematika

 2. **BAB 2: KONSEP DASAR OPERASI ALJABAR DALAM EMT**
    * 2.1 Variabel, Konstanta, dan Tipe Data
    * 2.2 Operasi Aritmatika dan Operasi Aljabar Dasar
    * 2.3 Manipulasi Ekspresi Aljabar
      * 2.3.1 Penyederhanaan Ekspresi (`simplify`)
      * 2.3.2 Ekspansi Bentuk Aljabar (`expand`)
      * 2.3.3 Faktorisasi Polinomial (`factor`)
      * 2.3.4 Penjabaran Pecahan Parsial (`partfrac`)
    * 2.4 Substitusi Nilai dan Variabel (`subst`)
    * 2.5 Contoh Soal Pembahasan & Latihan Mandiri BAB 2

 3. **BAB 3: PERSAMAAN DAN PERTIDAKSAMAAN ALJABAR**
    * 3.1 Penyelesaian Persamaan Linier Satu Variabel
    * 3.2 Penyelesaian Persamaan Kuadrat
    * 3.3 Penyelesaian Persamaan Polinomial Derajat Tinggi
    * 3.4 Penyelesaian Persamaan Non-Linier dan Transendental
      * 3.4.1 Pendekatan Simbolis (`solve`)
      * 3.4.2 Pendekatan Numerik (`fsolve`, `bisection`, `secant`)
    * 3.5 Penyelesaian Pertidaksamaan Aljabar
    * 3.6 Penanganan Solusi Kompleks dan Imajiner
    * 3.7 Contoh Soal Pembahasan & Latihan Mandiri BAB 3

 4. **BAB 4: SISTEM PERSAMAAN ALJABAR (SPL DAN SPNL)**
    * 4.1 Sistem Persamaan Linier (SPL) Dua dan Tiga Variabel secara Simbolis
    * 4.2 Analisis Matriks untuk SPL ($Ax = b$)
    * 4.3 Metode Eliminasi Gauss dan Invers Matriks
    * 4.4 Sistem Persamaan Non-Linier (SPNL)
    * 4.5 Solusi Numerik SPL Skala Besar
    * 4.6 Contoh Soal Pembahasan & Latihan Mandiri BAB 4

 5. **BAB 5: ALJABAR MATRIKS DAN VEKTOR (ALJABAR LINIER)**
    * 5.1 Vektor: Deklarasi, Operasi Dot Product, dan Cross Product
    * 5.2 Matriks: Definisi, Transpose, Determinan, dan Invers
    * 5.3 Nilai Eigen dan Vektor Eigen (Eigenvalues & Eigenvectors)
    * 5.4 Dekomposisi Matriks (LU, QR, SVD)
    * 5.5 Penerapan Aljabar Linier dalam Transformasi Geometri
    * 5.6 Contoh Soal Pembahasan & Latihan Mandiri BAB 5

 6. **BAB 6: ALJABAR POLINOMIAL LANJUTAN**
    * 6.1 Operasi Polinomial (Penjumlahan, Perkalian, Pembagian)
    * 6.2 Akar-Akar Polinomial dan Teorema Sisa
    * 6.3 Interpolasi Polinomial (Lagrange dan Newton)
    * 6.4 Fitting Kurva Aljabar (Regresi Polinomial)
    * 6.5 Contoh Soal Pembahasan & Latihan Mandiri BAB 6

 7. **BAB 7: VISUALISASI DAN GRAFIK FUNGSI ALJABAR**
    * 7.1 Plotting Fungsi Aljabar 2D (`plot2d`)
    * 7.2 Plotting Fungsi Implisit
    * 7.3 Visualisasi Daerah Penyelesaian Pertidaksamaan
    * 7.4 Visualisasi Permukaan Aljabar 3D (`plot3d`)
    * 7.5 Kustomisasi Tampilan Grafik untuk Laporan dan Publikasi

 8. **BAB 8: STUDI KASUS DAN APLIKASI ALJABAR DALAM KEHIDUPAN NYATA**
    * 8.1 Aplikasi Aljabar dalam Ekonomi: Analisis Break-Even dan Keseimbangan Pasar
    * 8.2 Aplikasi dalam Teknik: Analisis Rangkaian Listrik dan Beban Struktur
    * 8.3 Aplikasi dalam Sains Data: Optimization dan Curve Fitting
    * 8.4 Model Matematika Pertumbuhan dan Peluruhan

 9. **BAB 9: KUNCI JAWABAN LATIHAN MANDIRI (BAB 2 - BAB 6)**

10. **BAB 10: TIPS, TRICK, DAN BEST PRACTICES DENGAN EMT**
    * 10.1 Memilih Antara Modus Numerik vs Modus Simbolis Maxima
    * 10.2 Penanganan Error Umum (Syntax Error, Convergence Failure)
    * 10.3 Otomatisasi Perhitungan dengan Script `.e`
    * 10.4 Ekspor Hasil dan Grafik ke Format Word/LaTeX

11. **DAFTAR PUSTAKA**

---

# BAB 1: PENDAHULUAN DAN PENGENALAN EULER MATH TOOLBOX (EMT)

## 1.1 Sejarah Singkat dan Pengembang EMT
Euler Math Toolbox (EMT) diciptakan oleh Prof. Dr. René Grothmann dari Katholische Universität Eichstätt-Ingolstadt, Jerman. Aplikasi ini terus dikembangkan selama puluhan tahun sebagai perangkat lunak bebas (*open-source*) berlisensi GNU General Public License. Niat utama pembuatan EMT adalah menyediakan lingkungan komputasi matematika yang fleksibel, ringan, ramah pengoperasiannya, dan mencakup fungsionalitas numerik maupun komputasi aljabar simbolis.

## 1.2 Filosofi dan Arsitektur Sistem
EMT mengintegrasikan dua inti komputasi matematika utama:
1. **Mesin Numerik Euler (Core Numeric Engine):** Ditulis dalam C++, dirancang untuk manipulasi matriks, perhitungan vektor berkecepatan tinggi, optimasi numerik, simulasi, dan grafik 2D/3D.
2. **Mesin Simbolis Maxima (Computer Algebra System - CAS):** Terintegrasi penuh di dalam EMT. Maxima adalah sistem CAS legendaris yang dikembangkan di MIT, bertugas menangani penyederhanaan simbolis, diferensiasi, integrasi analitis, pemfaktoran aljabar, dan penyelesaian persamaan secara presisi/eksak.

Sinergi antara operasi numerik serbaguna dan kekuatan simbolis CAS Maxima menjadikan EMT alat yang ideal untuk menyelesaikan masalah aljabar dari tingkat sekolah menengah hingga riset akademik lanjutan.

## 1.3 Keunggulan EMT dalam Pembelajaran dan Riset Aljabar
* **Gratis dan Open-Source:** Tanpa lisensi komersial mahal.
* **Ringan dan Cepat:** Konsumsi memori sangat kecil dibanding software sejenis (seperti MATLAB, Mathematica, atau Maple).
* **Dualitas Mode:** Mengakomodasi komputasi numerik presisi tinggi dan analisis simbolis tanpa perlu berpindah program.
* **Integrasi Dokumen:** Hasil perhitungan dan grafik dapat langsung dicetak atau disalin dalam format LaTeX, HTML, atau dimasukkan ke dalam MS Word.

## 1.4 Antarmuka Pengguna dan Navigasi Dasar
Antarmuka EMT terdiri atas:
* **Notebook/Command Line:** Area utama untuk mengetikkan perintah dan melihat output teks.
* **Graphics Window:** Jendela khusus untuk menampilkan visualisasi grafik 2D dan 3D.
* **Status Bar & Menu:** Menyediakan akses cepat ke dokumentasi, pengaturan presisi, dan ekspor data.

Perintah berbasis simbolis dicirikan oleh perintah yang diawali dengan tanda `&` atau dijalankan di dalam blok `&...`.

## 1.5 Sintaksis Dasar dan Aturan Penulisan Ekspresi Matematika
Secara umum, ekspresi ditulis menggunakan standar aritmatika komputer:
* Penjumlahan: `+`, Pengurangan: `-`
* Perkalian: `*` (Wajib ditulis eksplisit, misal `2*x` bukan `2x`)
* Pembagian: `/`
* Perpangkatan: `^` atau `**`

---

# BAB 2: KONSEP DASAR OPERASI ALJABAR DALAM EMT

## 2.1 Variabel, Konstanta, dan Tipe Data
Di dalam EMT, Anda dapat mendefinisikan variabel numerik secara langsung:
```
> x = 5.2
> y = 2 * x + 3
```

Untuk konstanta standar matematika:
* $\pi$ disimbolkan dengan `pi`
* $e$ disimbolkan dengan `E` atau `exp(1)`
* $i$ (imajiner) disimbolkan dengan `I` atau `1i`

Dalam mode simbolis Maxima, variabel tidak perlu diberi nilai angka terlebih dahulu:
```
>& x + y + 2*x
```
**Output:**
$$3x + y$$

## 2.2 Operasi Aritmatika dan Operasi Aljabar Dasar
Operasi dasar pada ekspresi aljabar dilakukan secara otomatis oleh Maxima.
```
>& (a + b)^2 - (a - b)^2
```
**Output:**
$$4ab$$

## 2.3 Manipulasi Ekspresi Aljabar

### 2.3.1 Penyederhanaan Ekspresi (`simplify`)
Untuk menyederhanakan ekspresi aljabar rumit, gunakan `&simplify(...)`:
```
>& simplify(((x^2 - 1)/(x - 1)))
```
**Output:**
$$x + 1$$

### 2.3.2 Ekspansi Bentuk Aljabar (`expand`)
Membuka tanda kurung dan mengekspansi perkalian suku:
```
>& expand((x + 2)*(x - 3)*(x + 5))
```
**Output:**
$$x^3 + 4x^2 - 11x - 30$$

### 2.3.3 Faktorisasi Polinomial (`factor`)
Mengubah polinomial menjadi perkalian faktor-faktor primanya:
```
>& factor(x^4 - 16)
```
**Output:**
$$(x - 2)(x + 2)(x^2 + 4)$$

### 2.3.4 Penjabaran Pecahan Parsial (`partfrac`)
Digunakan untuk memecah rasional polinomial menjadi suku-suku parsial:
```
>& partfrac((3*x + 5)/(x^2 + 3*x + 2), x)
```
**Output:**
$$\frac{2}{x + 1} + \frac{1}{x + 2}$$

## 2.4 Substitusi Nilai dan Variabel (`subst`)
Fungsi `subst` menggantikan variabel atau ekspresi dengan nilai/variabel lain:
```
>& expr := x^2 + 3*x + 2
>& subst(expr, x=4)
```
**Output:**
$$30$$

## 2.5 Contoh Soal Pembahasan & Latihan Mandiri BAB 2

### Contoh Soal & Pembahasan

**Soal Contoh 2.1:**  
Jabarkan pecahan parsial berikut menggunakan EMT:
$$\frac{5x + 7}{x^2 + 4x + 3}$$

*Pembahasan:*
Perintah EMT:
```
>& partfrac((5*x + 7)/(x^2 + 4*x + 3), x)
```
*Langkah pengerjaan Maxima:*  
Faktorkan penyebut: $x^2 + 4x + 3 = (x+1)(x+3)$.  
Bentuk pecahan parsial: $\frac{A}{x+1} + \frac{B}{x+3}$.  
Dengan metode eliminasi/substitusi didapatkan $A = 1$ dan $B = 4$.  
*Output EMT:*
$$\frac{1}{x + 1} + \frac{4}{x + 3}$$

---

### Latihan Mandiri BAB 2
1. Sederhanakan bentuk aljabar $\frac{x^3 - 8}{x - 2}$ menggunakan perintah `simplify`.
2. Ekspansi bentuk aljabar $(2x - 3y)^3$ menggunakan perintah `expand`.
3. Faktorkan secara sempurna polinomial $2x^3 - 8x^2 + 2x - 8$ menggunakan `factor`.
4. Hitunglah nilai ekspresi $f(x, y) = 3x^2y - 2xy^2 + 5$ jika $x = 2$ dan $y = -3$ menggunakan `subst`.

---

# BAB 3: PERSAMAAN DAN PERTIDAKSAMAAN ALJABAR

## 3.1 Penyelesaian Persamaan Linier Satu Variabel
Persamaan linier diselesaikan dengan perintah `solve`:
```
>& solve(3*x + 7 = 2*x - 5, x)
```
**Output:**
$$[x = -12]$$

## 3.2 Penyelesaian Persamaan Kuadrat
Perhitungan akar-akar eksak persamaan kuadrat $ax^2 + bx + c = 0$:
```
>& solve(2*x^2 - 8*x + 6 = 0, x)
```
**Output:**
$$[x = 1, x = 3]$$

Jika persamaan memiliki akar-akar berupa variabel konstan:
```
>& solve(a*x^2 + b*x + c = 0, x)
```
**Output:**
$$\left[ x = \frac{-\sqrt{b^2 - 4ac} - b}{2a}, x = \frac{\sqrt{b^2 - 4ac} - b}{2a} \right]$$

## 3.3 Penyelesaian Persamaan Polinomial Derajat Tinggi
```
>& solve(x^3 - 6*x^2 + 11*x - 6 = 0, x)
```
**Output:**
$$[x = 1, x = 2, x = 3]$$

## 3.4 Penyelesaian Persamaan Non-Linier dan Transendental

### 3.4.1 Pendekatan Simbolis (`solve`)
```
>& solve(exp(x) - 5 = 0, x)
```
**Output:**
$$[x = \ln(5)]$$

### 3.4.2 Pendekatan Numerik
* **Metode Biseksi / Secant (`solve` numerik):**
```
> solve("x^5 + x - 3", 1, 2)
```
**Output:**
$$1.134724138401519$$

* **Fungsi `fsolve`:**
```
> fsolve("cos(x) - x", 0.5)
```
**Output:**
$$0.7390851332151607$$

## 3.5 Penyelesaian Pertidaksamaan Aljabar
Menggunakan pustaka `fourier_elim` di Maxima:
```
>& load("fourier_elim");
>& fourier_elim([x^2 - 4 < 0], [x])
```
**Output:**
$$-2 < x \text{ AND } x < 2$$

## 3.6 Penanganan Solusi Kompleks dan Imajiner
Bila persamaan tidak memiliki akar real:
```
>& solve(x^2 + 9 = 0, x)
```
**Output:**
$$[x = -3i, x = 3i]$$

## 3.7 Contoh Soal Pembahasan & Latihan Mandiri BAB 3

### Contoh Soal & Pembahasan

**Soal Contoh 3.1:**  
Tentukan seluruh akar real dan kompleks dari persamaan $x^4 - 5x^2 - 36 = 0$.

*Pembahasan:*  
Sintaks EMT:
```
>& solve(x^4 - 5*x^2 - 36 = 0, x)
```
*Langkah Analitis:*  
Misalkan $u = x^2$, maka persamaan menjadi $u^2 - 5u - 36 = 0$.  
Faktorkan: $(u - 9)(u + 4) = 0 \implies u = 9 \text{ atau } u = -4$.  
Untuk $x^2 = 9 \implies x = \pm 3$.  
Untuk $x^2 = -4 \implies x = \pm 2i$.  
*Output EMT:*
$$[x = -3, x = 3, x = -2i, x = 2i]$$

---

### Latihan Mandiri BAB 3
1. Selesaikan persamaan aljabar $\frac{2x - 1}{3} + \frac{x + 2}{2} = 4$ secara simbolis.
2. Cari solusi eksak dari persamaan $3x^2 - 5x - 2 = 0$.
3. Gunakan metode numerik `fsolve` untuk mencari nilai $x > 0$ yang memenuhi $e^{-x} = \sin(x)$.
4. Tentukan himpunan penyelesaian pertidaksamaan $\frac{x - 1}{x + 3} \ge 0$ dengan `fourier_elim`.

---

# BAB 4: SISTEM PERSAMAAN ALJABAR (SPL DAN SPNL)

## 4.1 Sistem Persamaan Linier (SPL) Dua dan Tiga Variabel secara Simbolis
Diberikan sistem persamaan linier:
$$
\begin{cases} 2x + 3y = 8 \\ 5x - y = 3 \end{cases}
$$

Penyelesaian di EMT:
```
>& solve([2*x + 3*y = 8, 5*x - y = 3], [x, y])
```
**Output:**
$$[[x = 1, y = 2]]$$

SPL Tiga Variabel:
```
>& solve([x + y + z = 6, 2*x - y + z = 3, 3*x + 0*y - z = 0], [x, y, z])
```
**Output:**
$$[[x = 1, y = 2, z = 3]]$$

## 4.2 Analisis Matriks untuk SPL ($Ax = b$)
Sistem $Ax = b$ dapat diselesaikan menggunakan operasi matriks numerik maupun simbolis.

Misal:
$$
A = \begin{pmatrix} 2 & 3 \\ 5 & -1 \end{pmatrix}, \quad b = \begin{pmatrix} 8 \\ 3 \end{pmatrix}
$$

Di EMT (Mode Numerik):
```
> A = [2, 3; 5, -1];
> b = [8; 3];
> x = A \ b
```
**Output:**
```
1
2
```

## 4.3 Metode Eliminasi Gauss dan Invers Matriks
Formulasi penyelesaian via invers:
$$x = A^{-1} \cdot b$$
```
> inv(A) . b
```

## 4.4 Sistem Persamaan Non-Linier (SPNL)
```
>& solve([x^2 + y^2 = 25, x - y = 1], [x, y])
```
**Output:**
$$[[x = 4, y = 3], [x = -3, y = -4]]$$

## 4.5 Solusi Numerik SPL Skala Besar
Untuk SPL dengan puluhan variabel, metode iteratif atau solver matriks cepat sangat dianjurkan:
```
> A = random(10, 10); // Matriks acak 10x10
> b = random(10, 1);
> x = A \ b;
```

## 4.6 Contoh Soal Pembahasan & Latihan Mandiri BAB 4

### Contoh Soal & Pembahasan

**Soal Contoh 4.1:**  
Selesaikan Sistem Persamaan Non-Linier berikut:
$$
\begin{cases} x^2 + y = 7 \\ x + y^2 = 11 \end{cases}
$$

*Pembahasan:*  
Perintah EMT:
```
>& solve([x^2 + y = 7, x + y^2 = 11], [x, y])
```
*Output EMT:*  
Memberikan 4 pasangan solusi (termasuk solusi bulat $x=2, y=3$ dan akar-akar real/kompleks lainnya secara presisi).

---

### Latihan Mandiri BAB 4
1. Selesaikan SPL3V berikut dengan metode simbolis `solve`:
   $$
   \begin{cases} x + 2y - z = 3 \\ 2x - y + 3z = 11 \\ 3x + y + z = 10 \end{cases}
   $$
2. Diberikan matriks $A = \begin{pmatrix} 1 & 2 & -1 \\ 2 & 0 & 1 \\ 0 & 1 & 2 \end{pmatrix}$ dan $b = \begin{pmatrix} 2 \\ 5 \\ 3 \end{pmatrix}$. Tentukan $x$ menggunakan operator `\`.
3. Tentukan titik potong lingkaran $x^2 + y^2 = 13$ dan garis $2x - y = 1$.

---

# BAB 5: ALJABAR MATRIKS DAN VEKTOR (ALJABAR LINIER)

## 5.1 Vektor: Deklarasi, Operasi Dot Product, dan Cross Product
* **Vektor Baris:** `v = [1, 3, 5]`
* **Vektor Kolom:** `w = [1; 3; 5]`
* **Dot Product (Perkalian Titik):** `v . w`
* **Cross Product (Perkalian Silang):** `cross(v, w)`

## 5.2 Matriks: Definisi, Transpose, Determinan, dan Invers
Definisi matriks $2 \times 2$ secara simbolis dalam Maxima:
```
>& M := [a, b; c, d]
>& det(M)
```
**Output:**
$$ad - bc$$

```
>& invert(M)
```
**Output:**
$$\begin{pmatrix} \frac{d}{ad - bc} & -\frac{b}{ad - bc} \\ -\frac{-c}{ad - bc} & \frac{a}{ad - bc} \end{pmatrix}$$

## 5.3 Nilai Eigen dan Vektor Eigen
```
> A = [4, -2; 1, 1];
> eigenvalues(A)
```
**Output:**
$$\lambda_1 = 3, \quad \lambda_2 = 2$$

Vektor Eigen:
```
> {vals, vecs} = eigen(A);
```

## 5.4 Dekomposisi Matriks
* **Dekomposisi LU:** `{L, R, P} = lu(A);`
* **Dekomposisi QR:** `{Q, R} = qr(A);`
* **Singular Value Decomposition (SVD):** `{U, s, V} = svd(A);`

## 5.5 Penerapan Aljabar Linier dalam Transformasi Geometri
Transformasi rotasi titik $(x, y)$ sebesar sudut $\theta$:
$$
\begin{pmatrix} x' \\ y' \end{pmatrix} = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix}
$$

## 5.6 Contoh Soal Pembahasan & Latihan Mandiri BAB 5

### Contoh Soal & Pembahasan

**Soal Contoh 5.1:**  
Carilah nilai eigen dan vektor eigen dari matriks $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$.

*Pembahasan:*  
Perintah EMT:
```
> A = [2, 1; 1, 2];
> {vals, vecs} = eigen(A)
```
*Langkah Analitis:*  
Persamaan karakteristik: $\det(A - \lambda I) = 0 \implies (2-\lambda)^2 - 1 = 0$.  
$\lambda^2 - 4\lambda + 3 = 0 \implies (\lambda - 3)(\lambda - 1) = 0$.  
Diperoleh $\lambda_1 = 3$ dan $\lambda_2 = 1$.  
Vektor eigen untuk $\lambda_1 = 3$: $(A - 3I)v = 0 \implies \begin{pmatrix}-1 & 1 \\ 1 & -1\end{pmatrix}\begin{pmatrix}x \\ y\end{pmatrix} = 0 \implies x = y \implies v_1 = \begin{pmatrix}1 \\ 1\end{pmatrix}$.  
*Output EMT:*  
`vals = [3, 1]`  
`vecs = [0.7071, -0.7071; 0.7071, 0.7071]` (vektor eigen yang dinormalisasi).

---

### Latihan Mandiri BAB 5
1. Hitunglah hasil kali silang (cross product) dari vektor $u = [2, -1, 4]$ dan $v = [1, 3, -2]$.
2. Hitung determinan dan invers dari matriks $B = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 4 \\ 5 & 6 & 0 \end{pmatrix}$.
3. Tentukan dekomposisi LU dari matriks $C = \begin{pmatrix} 4 & 3 \\ 6 & 3 \end{pmatrix}$.

---

# BAB 6: ALJABAR POLINOMIAL LANJUTAN

## 6.1 Operasi Polinomial
Penjumlahan dan perkalian polinomial simbolis:
```
>& p1 := 2*x^2 + 3*x + 1;
>& p2 := x - 4;
>& expand(p1 * p2)
```
**Output:**
$$2x^3 - 5x^2 - 11x - 4$$

## 6.2 Akar-Akar Polinomial dan Teorema Sisa
Mencari seluruh akar polinomial secara numerik (termasuk akar kompleks):
```
> polysolve([1, 3, 2])
```
*(Akar dari $2x^2 + 3x + 1 = 0$)*  
**Output:**
```
-1
-0.5
```

## 6.3 Interpolasi Polinomial (Lagrange dan Newton)
Diberikan titik data $(1,2), (2,3), (3,5)$. EMT dapat membentuk polinomial interpolasi:
```
> x = [1, 2, 3]; y = [2, 3, 5];
> p = polyfit(x, y, 2)
```

## 6.4 Fitting Kurva Aljabar (Regresi Polinomial)
Mencocokkan titik data acak dengan kurva polinomial derajat $n$ untuk analisis tren.

## 6.5 Contoh Soal Pembahasan & Latihan Mandiri BAB 6

### Contoh Soal & Pembahasan

**Soal Contoh 6.1:**  
Tentukan polinomial derajat 2 yang melewati titik-titik $(-1, 4)$, $(0, 1)$, dan $(2, 7)$.

*Pembahasan:*  
Sintaks EMT:
```
> x = [-1, 0, 2]; y = [4, 1, 7];
> p = polyfit(x, y, 2)
```
*Pengerjaan Manual (Sistem Persamaan):*  
Bentuk umum: $P(x) = ax^2 + bx + c$.  
Substitusi titik:  
1. $a(-1)^2 + b(-1) + c = 4 \implies a - b + c = 4$  
2. $a(0)^2 + b(0) + c = 1 \implies c = 1$  
3. $a(2)^2 + b(2) + c = 7 \implies 4a + 2b + c = 7$  
Substitusi $c=1$:  
$a - b = 3$ dan $4a + 2b = 6 \implies 2a + b = 3$.  
Jumlahkan kedua persamaan: $3a = 6 \implies a = 2$, maka $b = -1$.  
Diperoleh polinomial: $P(x) = 2x^2 - x + 1$.  
*Output EMT:*  
`p = [1, -1, 2]` *(diurutkan dari konstanta suku terendah hingga tertinggi)*.

---

### Latihan Mandiri BAB 6
1. Carilah sisa pembagian dari polinomial $P(x) = x^4 - 3x^3 + 2x^2 - 5$ oleh $(x - 2)$.
2. Carilah seluruh akar-akar dari polinomial $x^3 - 2x^2 - 5x + 6 = 0$ menggunakan fungsi `polysolve`.
3. Buatlah kurva interpolasi untuk titik-titik $(0,0), (1,1), (2,8), (3,27)$ dan tunjukkan polinomial hasilnya.

---

# BAB 7: VISUALISASI DAN GRAFIK FUNGSI ALJABAR

## 7.1 Plotting Fungsi Aljabar 2D (`plot2d`)
```
> plot2d("x^3 - 3*x + 1", r=3):
```
Perintah di atas menggambarkan fungsi $f(x) = x^3 - 3x + 1$ dalam rentang $x \in [-3, 3]$.

## 7.2 Plotting Fungsi Implisit
Untuk grafik persamaan aljabar non-fungsi seperti lingkaran $x^2 + y^2 = 25$:
```
> plot2d("x^2 + y^2 - 25", r=6, level=0):
```

## 7.3 Visualisasi Daerah Penyelesaian Pertidaksamaan
Menampilkan grafik pertidaksamaan dengan arsir daerah penyelesaian.

## 7.4 Visualisasi Permukaan Aljabar 3D (`plot3d`)
Visualisasi persamaan aljabar dua variabel $z = f(x,y)$:
```
> plot3d("x^2 - y^2", r=2):
```
Perintah ini menghasilkan grafik hiperboloid paraboloid 3D interaktif.

## 7.5 Kustomisasi Tampilan Grafik untuk Laporan dan Publikasi
Mengatur warna, judul, garis kisi (grid), dan label sumbu pada grafik.

---

# BAB 8: STUDI KASUS DAN APLIKASI ALJABAR DALAM KEHIDUPAN NYATA

## 8.1 Aplikasi Ekonomi: Keseimbangan Pasar
Diberikan fungsi permintaan ($Q_d$) dan penawaran ($Q_s$):
$$Q_d = 100 - 2P$$
$$Q_s = 20 + 3P$$

Mencari harga keseimbangan ($P$) dan kuantitas ($Q$):
```
>& solve([Q = 100 - 2*P, Q = 20 + 3*P], [P, Q])
```
**Output:**
$$[[P = 16, Q = 68]]$$

## 8.2 Aplikasi Teknik: Analisis Rangkaian Listrik
Sistem 3 loop rangkaian listrik menghasilkan SPL:
$$
\begin{cases} 10 I_1 - 2 I_2 = 12 \\ -2 I_1 + 8 I_2 - 3 I_3 = 0 \\ -3 I_2 + 6 I_3 = 6 \end{cases}
$$

Solusi langsung di EMT:
```
> A = [10, -2, 0; -2, 8, -3; 0, -3, 6];
> B = [12; 0; 6];
> I = A \ B
```
**Output:**
```
1.3652
0.8260
1.4130
```
Sehingga diperoleh $I_1 = 1.365\text{ A}$, $I_2 = 0.826\text{ A}$, dan $I_3 = 1.413\text{ A}$.

## 8.3 Aplikasi Sains Data: Optimization dan Curve Fitting
Memodelkan penyebaran tren atau prediksi berdasarkan sampel data lapangan.

## 8.4 Model Matematika Pertumbuhan dan Peluruhan
Pemodelan eksponensial aljabar untuk pertumbuhan populasi dan peluruhan zat radioaktif.

---

# BAB 9: KUNCI JAWABAN LATIHAN MANDIRI (BAB 2 - BAB 6)

### Kunci Jawaban BAB 2
1. **Perintah:** `>& simplify((x^3 - 8)/(x - 2))`  
   **Hasil:** $x^2 + 2x + 4$
2. **Perintah:** `>& expand((2*x - 3*y)^3)`  
   **Hasil:** $8x^3 - 36x^2y + 54xy^2 - 27y^3$
3. **Perintah:** `>& factor(2*x^3 - 8*x^2 + 2*x - 8)`  
   **Hasil:** $2(x - 4)(x^2 + 1)$
4. **Perintah:** `>& subst(3*x^2*y - 2*x*y^2 + 5, [x=2, y=-3])`  
   **Hasil:** $-103$

### Kunci Jawaban BAB 3
1. **Perintah:** `>& solve((2*x - 1)/3 + (x + 2)/2 = 4, x)`  
   **Hasil:** $[x = 28/7] \implies [x = 4]$
2. **Perintah:** `>& solve(3*x^2 - 5*x - 2 = 0, x)`  
   **Hasil:** $[x = -1/3, x = 2]$
3. **Perintah:** `> fsolve("exp(-x) - sin(x)", 0.5)`  
   **Hasil:** $x \approx 0.5885327301550921$
4. **Perintah:**  
   `>& load("fourier_elim");`  
   `>& fourier_elim([(x - 1)/(x + 3) >= 0], [x])`  
   **Hasil:** $x < -3 \text{ OR } x \ge 1$

### Kunci Jawaban BAB 4
1. **Perintah:** `>& solve([x + 2*y - z = 3, 2*x - y + 3*z = 11, 3*x + y + z = 10], [x, y, z])`  
   **Hasil:** $[[x = 2, y = 1, z = 1]]$
2. **Perintah:** `> A=[1,2,-1; 2,0,1; 0,1,2]; b=[2;5;3]; A\b`  
   **Hasil:**  
   `x = [2; 1; 1]`
3. **Perintah:** `>& solve([x^2 + y^2 = 13, 2*x - y = 1], [x, y])`  
   **Hasil:** $[[x = -7/5, y = -19/5], [x = 3, y = 5]]$

### Kunci Jawaban BAB 5
1. **Perintah:** `> cross([2, -1, 4], [1, 3, -2])`  
   **Hasil:** `[-10, 8, 7]`
2. **Perintah:**  
   `>& det([1, 2, 3; 0, 1, 4; 5, 6, 0])` $\rightarrow$ **Hasil:** $9$  
   `>& invert([1, 2, 3; 0, 1, 4; 5, 6, 0])` $\rightarrow$ **Hasil Invers Matriks $3\times3$**.
3. **Perintah:** `> {L, R, P} = lu([4, 3; 6, 3])`  
   **Hasil:** Menghasilkan matriks segitiga bawah $L$ dan segitiga atas $R$.

### Kunci Jawaban BAB 6
1. **Perintah:** `>& rem(x^4 - 3*x^3 + 2*x^2 - 5, x - 2)` atau menggunakan Teorema Sisa `subst(..., x=2)`.  
   **Hasil:** Sisa $=-3$.
2. **Perintah:** `> polysolve([6, -5, -2, 1])`  
   **Hasil:** `[-2, 1, 3]` (Akar-akarnya adalah $x = -2, 1, 3$).
3. **Perintah:** `> polyfit([0, 1, 2, 3], [0, 1, 8, 27], 3)`  
   **Hasil:** `[0, 0, 0, 1]` yang berarti $P(x) = x^3$.

---

# BAB 10: TIPS, TRICK, DAN BEST PRACTICES DENGAN EMT

## 10.1 Memilih Mode: Numerik vs Maxima Simbolis
* Gunakan **Maxima (`&`)** ketika Anda membutuhkan penyelesaian dalam bentuk eksak (pecahan, bentuk akar, variabel bebas), penyederhanaan rumus, atau pembuktian aljabar.
* Gunakan **Mode Numerik (tanpa `&`)** ketika berhadapan dengan data berukuran besar, persamaan transendental rumit yang tidak punya solusi eksak, atau ketika memerlukan kecepatan komputasi.

## 10.2 Penanganan Error Umum (Syntax Error, Convergence Failure)
* Lupa menuliskan operator perkalian `*` (misal mengetik `2x` alih-alih `2*x`).
* Salah memasukkan rentang/tebakan awal pada fungsi numerik seperti `fsolve` atau `solve`.

## 10.3 Otomatisasi Perhitungan dengan Script `.e`
Anda dapat menyimpan urutan perintah ke dalam berkas teks bersambungan `.e` untuk dijalankan kembali secara otomatis.

## 10.4 Ekspor Hasil dan Grafik ke Format Word/LaTeX
1. **Copy As Image:** Klik kanan pada jendela grafik di EMT $\rightarrow$ *Copy Image*, lalu *paste* (`Ctrl+V`) di Microsoft Word.
2. **Ekspor LaTeX:** Gunakan fungsi ekspor ke LaTeX dalam EMT untuk mengutip rumus-rumus aljabar hasil komputasi.
3. **Save Notebook:** Anda dapat menyimpan seluruh sesi kerja ke dalam format HTML dan membukanya di MS Word untuk diubah menjadi laporan dokumen resmi.

---

# DAFTAR PUSTAKA

1. Grothmann, R. (2023). *Euler Math Toolbox: Documentation and User Manual*. Katholische Universität Eichstätt-Ingolstadt.
2. Maxima CAS Development Team. (2023). *Maxima A Computer Algebra System Manual*.
3. Anton, H., & Rorres, C. (2014). *Elementary Linear Algebra: Applications Version*. John Wiley & Sons.
4. Burden, R. L., & Faires, J. D. (2011). *Numerical Analysis*. Cengage Learning.