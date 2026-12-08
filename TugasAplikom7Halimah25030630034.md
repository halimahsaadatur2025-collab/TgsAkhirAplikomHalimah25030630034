# TugasAplikom6Halimah25030630034
==========================================


Nama  : Halimah Sa'adatur Rahmah


NIM   : 25030630034


==========================================


# Visualisasi dan Perhitungan Geometri dengan EMT

Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan
perhitungan geometri, baik secara numerik maupun analitik (seperti
biasanya tentunya, menggunakan Maxima). Fungsi-fungsi untuk
visualisasi dan perhitungan geometeri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum
menggunakan fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

**Fungsi-fungsi Geometri


Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=texteight()*1.5: nilai asli untuk parameter d  
  setPlotrange(x1,x2,y1,y2): menentukan jarak x dan y pada bidang  

koordinat


  setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas
sumbu-x dan y adalah -r sd r


  plotPoint (P, "P"): menggambar titik P dan diberi label "P"


  plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label
"AB" sejauh d


  plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d


  plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"


  plotLabel (label, P, V, d): menuliskan label pada posisi P


Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
  turnLeft(v): memutar vektor v ke kiri  
  turnRight(v): memutar vektor v ke kanan  
  normalisasi(v): ??vektor normal v  
  crossProduct(v, w): hasil kali silang vektorv dan w.  
  lineThrough(A,B): garis melalui A dan B, hasilnya [a,b,c] sdh.  

kapak+oleh=c.


  lineWithDirection(A,v): garis melalui A searah vektor v


  getLineDirection(g): vektor arah (gradien) garis g


  getNormal(g): vektor normal (tegak lurus) garis g


  getPointOnLine(g): titik pada garis g


  tegak lurus(A,g): garis melalui A tegak lurus g


  parallel (A,g): garis melalui A sejajar garis g


  lineIntersection(g, h): titik potong garis g dan h


  projectToLine(A, g): proyeksi titik A pada garis g


  distance(A,B): jarak titik A dan B


  distanceSquared(A, B): kuadrat jarak A dan B


  kuadran(A, B): kuadrat jarak A dan B


  luasSegitiga(A,B,C): luas segitiga ABC


  computeAngle(A, B, C): besar sudut &lt;ABC


  angleBisector(A, B, C): garis bagi sudut &lt;ABC


  lingkaranDenganTengah (A, r): lingkaran dengan pusat A dan jari-jari
r


  getCircleCenter(c): pusat lingkaran c


  getCircleRadius(c): jari-jari lingkaran c


  lingkaranMelalui(A,B,C): lingkaran melalui A, B, C


  middlePerpendicular(A,B): titik tengah AB


  lineCircleIntersections(g, c): titik potong garis g dan lingkran c


  lingkaranLingkaranPersimpangan (c1, c2): titik potong lingkaran c1
dan c2


  planeThrough(A, B, C): bidang melalui titik A, B, C


Fungsi-fungsi Khusus Untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
  getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan  

y dengan titik A pada


  sisi positif (kanan/atas) garis


  quad(A,B): kuadrat jarak AB


  spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni
sin(alpha)^2 dengan


  alpha sudut yang menghadap sisi a.


  crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga
dengan panjang sisi a, b, c.


  triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang memebntuk
suatu segitiga


  doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan
sa=sin(phi)^2 spread a.


## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah
menentukan rentang sumbu-sumbu koordinat. Semua objek geometri akan
digambar pada satu bidang koordinat, sampai didefinisikan bidang
koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Sekarang tentukan tiga titik dan gambarkan titik-titik tersebut.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Lalu tiga segmen.


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi-fungsi geometri mencakup fungsi untuk membuat garis dan
lingkaran. Format untuk garis adalah [a,b,c], yang merepresentasikan
garis dengan persamaan ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis tegak lurus yang melalui A pada BC.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Dan perpotongannya dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambarkan itu.


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/TugasAplikom6Halimah25030630034-001.png](images/TugasAplikom6Halimah25030630034-001.png)

Hitung luas ABC:


\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi


    1.5

Cara lain menghitung luas segitigas ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Sudut di C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang, lingkaran luar segitiga tersebut.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/TugasAplikom6Halimah25030630034-002.png](images/TugasAplikom6Halimah25030630034-002.png)

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat lingkaran dalam adalah
titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

Masukkan semuanya ke dalam alur cerita.


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


![images/TugasAplikom6Halimah25030630034-003.png](images/TugasAplikom6Halimah25030630034-003.png)

## Latihan

1. Tentukan titik ketiga singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tidak ada garis bagi sudut yang ke tiga juga melalui titik pusat
lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


# Contoh 2: Geometri Smbolik

Kita dapat menghitung geometri eksak dan simbolik menggunakan Maxima.


File geometri.e menyediakan fungsi yang sama (dan lebih banyak lagi)
di Maxima. Namun, sekarang kita dapat menggunakan perhitungan
simbolik.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi-fungsi untuk garis dan lingkaran bekerja persis seperti
fungsi-fungsi Euler, namun menyediakan komputasi simbolis.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Kita bisa mendapatkan persamaan suatu garis dengan mudah.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c


$$\left[ y=\frac{x}{2}+1 \right] $$![images/TugasAplikom6Halimah25030630034-005.png](images/TugasAplikom6Halimah25030630034-005.png)

\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)


$$\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-  {\it x_2}\right)\,{\it y_1}}{{\it x_2}-{\it x_1}} \right] $$![images/TugasAplikom6Halimah25030630034-007.png](images/TugasAplikom6Halimah25030630034-007.png)

\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)


$$\left({\it x_1}-1\right)\,y-x\,{\it y_1}=-{\it y_1}$$\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC


$$\left[ \frac{2}{5} , \frac{6}{5} \right] $$\>$distance(A,Q) // jarak AQ


$$\frac{3}{\sqrt{5}}$$\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C


$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right] $$\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari


$$1.178511301977579$$![images/TugasAplikom6Halimah25030630034-013.png](images/TugasAplikom6Halimah25030630034-013.png)

\>$computeAngle(A,C,B) // nilai <ACB


$$\arccos \left(\frac{4}{5}\right)$$\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB


$$y=x$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2  }{6} \right] $$\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

## Garis dan Lingkaran yang Berpotongan

Tentu saja, kita juga dapat membuat garis berpotongan dengan
lingkaran, serta lingkaran berpotongan dengan lingkaran lainnya.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Perpotongan antara sebuah garis dan sebuah lingkaran menghasilkan dua
titik serta jumlah titik potong tersebut.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/TugasAplikom6Halimah25030630034-017.png](images/TugasAplikom6Halimah25030630034-017.png)

Sama halnya di Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}   , \sqrt{7}+1 \right]  \right] $$Akan ditunjukkan bahwa sudut-sudut yang menghadap bsuusr yang sama adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/TugasAplikom6Halimah25030630034-019.png](images/TugasAplikom6Halimah25030630034-019.png)

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melallui kedua titik potong kedua lingkaran tersebut.
Garis ini merupakan garis sumbu (melalui titik tengah dan tegak lurus)
AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/TugasAplikom6Halimah25030630034-020.png](images/TugasAplikom6Halimah25030630034-020.png)

Selanjutnya, kita melakukan hal yang sama di Maxima dengan koordinat
umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan untuk titik-titik potong tersebut cukup rumit. Namun, kita
bisa menyederhanakannya dengan mencari nilai y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}  ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}   \right] $$Hal ini memang sama dengan garis tegak lurus tengah, yang dihitung
dengan cara yang sepenuhnya berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}  ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}   \right] $$\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,  {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$Perhatikan hasil kali gradien garis g dan h adalah:


Artinya kedua garis tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a, b dan c adalah:


atau bisa ditulis dalam bentuk lain:


Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y), b=AC, c=AB. Luas segitiga
ABC adalah


Nilai y didapat dengan menyelesaikan sistem persamaan:


\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/TugasAplikom6Halimah25030630034-024.png](images/TugasAplikom6Halimah25030630034-024.png)

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                                      []
    

Ekstrak solusi y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ysol &amp;= y with sol[2][2]; $'y=sqrt(factor(ysol^2)) ...
                            ^

Kita memperoleh rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , \left[ 1 , 0 , 4 \right] \right)=\frac{a\,\left|   {\it ysol}\right| }{2}$$\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


$${\it Luas}=\left| {\it ysol}\right| $$Tentu saja, setiap segitiga siku-siku merupakan kasus yang sudah
dikenal dengan baik.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    Variable or function ysol not found.
    Try "trace errors" to inspect local variables after errors.
    H:
        useglobal; return a*abs(ysol)/2 
    Error in:
    H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5 ...
            ^

Dan jelas pula bahwa ini adalah segitiga dengan luas maksimal yang
memiliki dua sisi berukuran 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)


    Variable or function ysol not found.
    Error in expression: 3*abs(ysol)/2
     %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

Kasus umum pun bisa.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


    Maxima said:
    diff: second argument must be a variable; found [1,0,4]
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $solve(diff(H(a,b,c)^2,c)=0,c) ...
                                  ^

Sekarang, mari kita tentukan himpunan semua titik yang memenuhi
$b+c=d$ untuk suatu konstanta $d$. Sudah diketahui secara umum bahwa
himpunan ini merupakan sebuah elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    s1 &amp;= subst(d-c,b,sol[2]); $s1 ...
                             ^

Dan jadikan ini sebagai fungsi-fungsi.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


$$0$$![images/TugasAplikom6Halimah25030630034-028.png](images/TugasAplikom6Halimah25030630034-028.png)

Sekarang kita dapat menggambar himpunan tersebut. Sisi b bervariasi
dari 1 hingga 4. Sudah diketahui umum bahwa kita akan memperoleh
sebuah elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


![images/TugasAplikom6Halimah25030630034-029.png](images/TugasAplikom6Halimah25030630034-029.png)

Kita dapat meninjau persamaan umum untuk elips ini, yaitu:


$$\frac{(x-x_m)^2}{u^2}+\frac{(y-y_m)^2}{v^2}=1,$$dengan (xm, ym) sebagai pusatnya, serta u dan v sebagai setengah
panjang sumbu-sumbunya.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$$\frac{a^2}{d^2}$$Kita melihat bahwa tinggi, dan dengan demikian luas segitiga tersebut,
mencapai nilai maksimum saat x=0. Jadi, luas segitiga dengan a+b+c=d
akan maksimal jika segitiga tersebut merupakan segitiga sama sisi.
Kita akan menurunkan hasil ini secara analitis.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{a\,{\it ysol}^2}{2}=0 , 0=0 \right] $$Kita memperoleh beberapa nilai minimum yang berkaitan dengan
segitiga-segitiga dengan salah satu sisinya bernilai 0, serta solusi
a=b=c=d/3.


\>$solve(eqns,[a,b])


$$\left[ \left[ a=0 , b={\it \%r_1} \right]  \right] $$Terdapat pula metode Lagrange, yaitu memaksimalkan H(a,b,c)^2 dengan
kendala a+b+d=d.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    Maxima said:
    diff: second argument must be a variable; found [1,0,4]
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... la,    diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la]) ...
                                                         ^

Kita bisa membuat gambaran mengenai situasi tersebut.


Pertama, tetapkan titik-titik tersebut di Maxima.


\>A &= at([x,y],sol[2]); $A


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    A &amp;= at([x,y],sol[2]); $A ...
                         ^

\>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ a , 0 \right] $$![images/TugasAplikom6Halimah25030630034-035.png](images/TugasAplikom6Halimah25030630034-035.png)

Kemudian tetapkan rentang plot, lalu plot titik-titiknya.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


![images/TugasAplikom6Halimah25030630034-036.png](images/TugasAplikom6Halimah25030630034-036.png)

Gambarkan segmen-segmen tersebut.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


![images/TugasAplikom6Halimah25030630034-037.png](images/TugasAplikom6Halimah25030630034-037.png)

Hitung garis tegak lurus tengah di Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Dan pusat keliling lingkaran tersebut.


\>U &= lineIntersection(h,g);


Kita memperoleh rumus untuk jari-jari lingkaran luar.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$$\frac{\sqrt{a^2+2\,a+2}}{\sqrt{2}}$$Mari kita tambahkan ini ke dalam alur cerita.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


![images/TugasAplikom6Halimah25030630034-039.png](images/TugasAplikom6Halimah25030630034-039.png)

Dengan menggunakan geometri, kita menurunkan rumus sederhana


$$\frac{a}{\sin(\alpha)}=2r$$untuk jari-jari tersebut. Kita dapat memeriksa apakah rumus ini benar
menggunakan Maxima. Maxima hanya akan melakukan faktorisasi pada
persamaan ini jika kita menguadratkannya.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


$$\left[ 2 , 0 , 32 \right] $$# Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis yang ditentukan dari segitiga apa pun yang
bukan segitiga sama sisi. Ini adalah garis pusat segitiga, dan
melewati beberapa titik penting yang ditentukan dari segitiga,
termasuk ortosenter, sirkumsenter, sentroid, titik Exeter, dan pusat
lingkaran sembilan titik segitiga.


Sebagai demonstrasi, kita menghitung dan memplot garis Euler pada
sebuah segitiga.


Pertama, kita mendefinisikan sudut-sudut segitiga dalam garis Euler.
Kita menggunakan definisi, yang terlihat dalam ekspresi simbolik.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk memplot objek geometris, kita menyiapkan area plot dan
menambahkan titik-titik ke dalamnya. Semua plot objek geometris
ditambahkan ke plot yang sedang aktif.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga bisa menjumlahkan sisi-sisi segitiga tersebut.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/TugasAplikom6Halimah25030630034-042.png](images/TugasAplikom6Halimah25030630034-042.png)

Berikut adalah luas segitiga tersebut, dengan menggunakan rumus
determinan. Tentu saja, kita harus mengambil nilai mutlak dari hasil
ini.


\>$areaTriangle(A,B,C)


$$-\frac{7}{2}$$Kita dapat menghitung koefisien-koefisien untuk sisi c.


\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

Dan dapatkan juga rumus untuk garis ini.


\>$getLineEquation(c,x,y)


$$3\,y-x=-2$$Untuk bentuk Hesse, kita perlu menentukan suatu titik sedemikian rupa
sehingga titik tersebut berada di sisi positif dari bentuk Hesse
tersebut. Substitusi titik ini akan menghasilkan jarak positif ke
garis tersebut.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


$$\frac{7}{\sqrt{10}}$$![images/TugasAplikom6Halimah25030630034-046.png](images/TugasAplikom6Halimah25030630034-046.png)

Sekarang kita menghitung lingkaran luar ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{  325}{98}$$\>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$Gambarkan lingkaran tersebut beserta titik pusatnya. Cu dan U
merupakan simbol. Kami mengevaluasi ekspresi-ekspresi ini untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


![images/TugasAplikom6Halimah25030630034-049.png](images/TugasAplikom6Halimah25030630034-049.png)

Kita dapat menghitung titik potong garis-garis tinggi dalam ABC
(ortosenter) secara numerik dengan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$Sekarang kita dapat menghitung garis Euler dari segitiga tersebut.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$Tambahkan itu ke alur cerita kita.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/TugasAplikom6Halimah25030630034-052.png](images/TugasAplikom6Halimah25030630034-052.png)

Pusat gravitasi harus berada pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$$-\frac{1}{2}=-\frac{1}{2}$$\>plotPoint(M(),"M"): // titik berat


![images/TugasAplikom6Halimah25030630034-054.png](images/TugasAplikom6Halimah25030630034-054.png)

Teori tersebut menyatakan bahwa MH=2*MO. Kita perlu melakukan
penyederhanaan menggunakan `radcan` untuk memperoleh hasil ini.


\>$distance(M,H)/distance(M,O)|radcan


$$2$$Fungsi-fungsi tersebut mencakup fungsi untuk sudut juga.


\>$computeAngle(A,C,B), degprint(%())


$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$    60°15'18.43''

Persamaan untuk titik pusat lingkaran dalam tidaklah begitu bagus.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15  \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{  13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$Mari kita hitung pula ekspresi untuk jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115  \,\sqrt{2}+614}}{7\,\sqrt{2}}$$\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Mari kita tambahkan ini ke dalam alur cerita.


\>color(5); plotCircle(LD()):


![images/TugasAplikom6Halimah25030630034-059.png](images/TugasAplikom6Halimah25030630034-059.png)

## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang
mencapai sama ke titik C dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x  \right)^2}=0$$Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


![images/TugasAplikom6Halimah25030630034-061.png](images/TugasAplikom6Halimah25030630034-061.png)

Ini seharusnya merupakan suatu fungsi, namun pemecah (solver) bawaan
Maxima hanya dapat menemukan solusinya jika kita menguadratkan
persamaan tersebut. Akibatnya, kita memperoleh solusi semu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Solusi pertama adalah


$$y=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$Menambahkan solusi pertama ke dalam plot menunjukkan bahwa kurva
tersebut memang merupakan lintasan yang kita cari. Teori menyatakan
bahwa kurva ini adalah parabola yang dirotasi.


\>plot2d(&rhs(akar[1]),add=1):


![images/TugasAplikom6Halimah25030630034-063.png](images/TugasAplikom6Halimah25030630034-063.png)

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$2.135605779339061$$![images/TugasAplikom6Halimah25030630034-066.png](images/TugasAplikom6Halimah25030630034-066.png)

\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,  \sqrt{70}}{10} \right] $$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB


$$2.135605779339061$$![images/TugasAplikom6Halimah25030630034-069.png](images/TugasAplikom6Halimah25030630034-069.png)

Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik
T yang lain dan ulangi perhitungan-perhitungan di atas untuk
menunjukkan bahwa hasilnya juga sama.


# Contoh 5: Trigonometri Rasional

Bagian ini terinspirasi oleh sebuah ceramah dari N.J. Wildberger.
Dalam bukunya yang berjudul "Divine Proportions", Wildberger
mengusulkan untuk mengganti konsep jarak dan sudut klasik dengan
*quadrance* (kuadrans) dan *spread* (sebaran). Dengan menggunakan
konsep-konsep ini, kita dapat menghindari fungsi trigonometri dalam
banyak contoh dan tetap berada dalam ranah "rasional".


Berikut ini, saya akan memperkenalkan konsep-konsep tersebut dan
menyelesaikan beberapa persoalan. Di sini saya menggunakan perangkat
lunak komputasi simbolik Maxima; padahal, keunggulan utama dari
trigonometri rasional justru terletak pada kemampuannya untuk
menyelesaikan perhitungan hanya dengan menggunakan kertas dan pensil.
Anda dipersilakan untuk memeriksa hasil-hasil tersebut tanpa bantuan
komputer.


Intinya, perhitungan rasional simbolik sering kali menghasilkan
jawaban yang sederhana. Sebaliknya, trigonometri klasik cenderung
menghasilkan bentuk-bentuk trigonometri yang rumit, yang pada akhirnya
hanya memberikan nilai pendekatan numerik.


\>load geometry;


Sebagai pengenalan awal, kita menggunakan segitiga siku-siku dengan
proporsi Mesir yang terkenal, yaitu 3, 4, dan 5. Perintah-perintah
berikut merupakan perintah Euler untuk menggambar geometri bidang yang
terdapat dalam berkas Euler bernama "geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/TugasAplikom6Halimah25030630034-070.png](images/TugasAplikom6Halimah25030630034-070.png)

Tentu saja,


$$\sin(w_a)=\frac{a}{c},$$dengan $w_a$ adalah sudut di titik A. Cara yang lazim untuk menghitung
sudut ini adalah dengan menggunakan invers dari fungsi sinus. Hasilnya
berupa nilai sudut yang sulit dinyatakan secara eksak, sehingga hanya
dapat ditampilkan sebagai nilai pendekatan.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berupaya menghindari hal ini.


Konsep pertama dalam trigonometri rasional adalah *quadrance*, yang
menggantikan konsep jarak. Sebenarnya, ini hanyalah kuadrat dari jarak
tersebut. Selanjutnya, a, b, dan c digunakan untuk melambangkan
*quadrance* dari sisi-sisi yang ada.


Dengan demikian, teorema Pythagoras menjadi sekadar a + b = c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

Konsep kedua dalam trigonometri rasional adalah *spread* (sebaran).
*Spread* mengukur bukaan di antara garis-garis. Nilainya adalah 0 jika
garis-garis tersebut sejajar, dan 1 jika garis-garis tersebut saling
tegak lurus. *Spread* merupakan kuadrat dari sinus sudut di antara
kedua garis tersebut.


*Spread* dari garis AB dan AC pada gambar di atas didefinisikan
sebagai


$$s_a = \sin(\alpha)^2 = \frac{a}{c},$$dengan *a* dan *c* masing-masing merupakan *quadrance* (kuadrat jarak)
dari segitiga siku-siku yang salah satu sudutnya berada di titik A.


\>sa &= a/c; $sa


$$\frac{9}{25}$$Tentu saja, nilai ini lebih mudah dihitung daripada sudutnya. Namun,
Anda kehilangan sifat di mana sudut-sudut dapat dijumlahkan dengan
mudah.


Tentu saja, kita dapat mengonversi nilai perkiraan sudut $w_a$ menjadi
*sprad*, lalu menampilkannya dalam bentuk pecahan.


\>fracprint(sin(wa)^2)


    9/25

Hukum kosinus dalam trigonometri klasik dapat diterjemahkan menjadi
"hukum silang" (*cross law*) berikut:


$$(c+b-a)^2 = 4 b c \, (1-s_a)$$Di sini, a, b, dan c merupakan kuadrans (*quadrance*) dari sisi-sisi
suatu segitiga, sedangkan s_a adalah *spread* (ukuran sudut) pada
titik sudut A. Sisi a, sebagaimana lazimnya, terletak di hadapan titik
sudut A.


Hukum-hukum ini diimplementasikan dalam berkas geometry.e yang telah
kita muat ke dalam Euler.


\>$crosslaw(aa,bb,cc,saa)


$$\left[ \left({\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left(  {\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left({\it bb}-{\it aa}+  \frac{5}{3\,\sqrt{2}}\right)^2 \right] =\left[ \frac{14\,{\it bb}\,  \left(1-{\it saa}\right)}{3} , \frac{14\,{\it bb}\,\left(1-{\it saa}  \right)}{3} , \frac{5\,2^{\frac{3}{2}}\,{\it bb}\,\left(1-{\it saa}  \right)}{3} \right] $$Dalam kasus kami, kita memperoleh


\>$crosslaw(a,b,c,sa)


$$1024=1024$$Mari kita gunakan hukum silang (*crosslaw*) ini untuk menentukan
*spread* di titik A. Untuk melakukannya, kita susun hukum silang bagi
*quadrance* a, b, dan c, lalu menyelesaikannya untuk mencari *spread*
sa yang belum diketahui.


Anda dapat melakukannya secara manual dengan mudah, namun saya
menggunakan Maxima. Tentu saja, kita memperoleh hasil yang sama dengan
yang telah kita dapatkan sebelumnya.


\>$crosslaw(a,b,c,x), $solve(%,x)


$$\left[ x=\frac{9}{25} \right] $$![images/TugasAplikom6Halimah25030630034-078.png](images/TugasAplikom6Halimah25030630034-078.png)

Kita sudah mengetahui hal ini. Definisi *spread* merupakan kasus
khusus dari *crosslaw*.


Kita juga dapat menyelesaikannya untuk nilai $a, b, c$ secara umum.
Hasilnya adalah sebuah rumus yang menghitung *spread* dari suatu sudut
dalam segitiga, berdasarkan *quadrance* dari ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ \left[ \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,  {\it aa}-84\right)\,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} ,   \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,{\it aa}-84\right)  \,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , \frac{15\,2^{\frac{  5}{2}}\,{\it bb}\,x+18\,{\it bb}^2+\left(-36\,{\it aa}-15\,2^{\frac{  3}{2}}\right)\,{\it bb}+18\,{\it aa}^2-15\,2^{\frac{3}{2}}\,{\it aa}  +25}{18} \right] =0 \right] $$Kita bisa membuat fungsi dari hasil tersebut. Fungsi semacam itu sudah
didefinisikan di dalam berkas geometry.e milik Euler.


\>$spread(a,b,c)


$$\frac{9}{25}$$Sebagai contoh, kita dapat menggunakannya untuk menghitung sudut suatu
segitiga dengan sisi-sisi


$$a, \quad a, \quad \frac{4a}{7}$$Hasilnya berupa bilangan rasional, sesuatu yang tidak mudah diperoleh
jika kita menggunakan trigonometri klasik.


\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$Ini adalah sudut dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lainnya

Sekarang, mari kita coba contoh yang lebih lanjut.


Kita tentukan tiga sudut segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom6Halimah25030630034-083.png](images/TugasAplikom6Halimah25030630034-083.png)

Dengan menggunakan teorema Pythagoras, jarak antara dua titik dapat
dihitung dengan mudah. ??Saya menggunakan fungsi `distance` dari
berkas `Euler` yang ditujukan untuk geometri. Fungsi `distance`
tersebut menerapkan prinsip geometri klasik.


\>$distance(A,B)


$$\sqrt{10}$$Euler juga memuat fungsi-fungsi untuk menghitung *quadrance* (kuadrat
jarak) antara dua titik.


Pada contoh berikut, karena c+b tidak sama dengan a, maka segitiga
tersebut bukan segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


$$17$$![images/TugasAplikom6Halimah25030630034-086.png](images/TugasAplikom6Halimah25030630034-086.png)

![images/TugasAplikom6Halimah25030630034-087.png](images/TugasAplikom6Halimah25030630034-087.png)

Pertama, mari kita hitung sudut secara konvensional. Fungsi
`computeAngle` menggunakan metode yang lazim, yaitu berdasarkan
perkalian titik (dot product) dari dua vektor. Hasilnya berupa nilai
hampiran dalam bentuk bilangan titik mengambang (floating point).


$$A=<1,2>\quad B=<4,3>,\quad C=<0,4>$$$$\mathbf{a}=C-B=<-4,1>,\quad \mathbf{c}=A-B=<-3,-1>,\quad \beta=\angle ABC$$$$\mathbf{a}.\mathbf{c}=|\mathbf{a}|.|\mathbf{c}|\cos \beta$$$$\cos \angle ABC =\cos\beta=\frac{\mathbf{a}.\mathbf{c}}{|\mathbf{a}|.|\mathbf{c}|}=\frac{12-1}{\sqrt{17}\sqrt{10}}=\frac{11}{\sqrt{17}\sqrt{10}}$$\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$    32.4711922908

Dengan menggunakan pensil dan kertas, kita dapat melakukan hal yang
sama menggunakan hukum silang (cross law). Kita masukkan nilai
kuadrans a, b, dan c ke dalam hukum silang tersebut, lalu mencari
nilai x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


$$\left[ x=\frac{49}{50} \right] $$![images/TugasAplikom6Halimah25030630034-094.png](images/TugasAplikom6Halimah25030630034-094.png)

Itulah yang dilakukan oleh fungsi `spread` yang didefinisikan dalam
"geometry.e".


\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$Maxima menghasilkan jawaban yang sama dengan menggunakan trigonometri
biasa, jika kita memaksanya. Perangkat lunak ini mampu menyederhanakan
suku sin(arccos(...)) menjadi suatu bentuk pecahan. Kebanyakan siswa
tidak akan mampu melakukan hal ini.


\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$Setelah kita memperoleh nilai *spread* di titik B, kita dapat
menghitung tinggi $h_a$ pada sisi $a$. Ingatlah bahwa


$$s_b=\frac{h_a}{c}$$berdasarkan definisinya.


\>ha &= c\*sb; $ha


$$\frac{49}{17}$$Gambar berikut dibuat menggunakan program geometri C.a.R., yang mampu
melukis *quadrance* dan *spread*.


gambar: (20) Rational_Geometry_CaR.png


Berdasarkan definisinya, panjang $h_a$ adalah akar kuadrat dari
*quadrance*-nya.


\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$Sekarang kita dapat menghitung luas segitiga tersebut. Jangan lupa
bahwa kita sedang berurusan dengan kuadrans!


\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$Rumus determinan yang lazim digunakan menghasilkan hasil yang sama.


\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$## Rumus Heron

Sekarang, mari kita selesaikan masalah ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama, kita hitung *spread* di titik B untuk sebuah segitiga dengan
sisi-sisi a, b, dan c. Kemudian, kita hitung kuadrat luasnya (mungkin
bisa disebut "kuadrea"?), memfaktorkannya menggunakan Maxima, dan kita
pun memperoleh rumus Heron yang terkenal itu.


Harus diakui, hal ini cukup sulit dilakukan hanya dengan pensil dan
kertas.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,  \left(c+b+a\right)}{16}$$![images/TugasAplikom6Halimah25030630034-103.png](images/TugasAplikom6Halimah25030630034-103.png)

## Aturan *Triple Spread*

Kekurangan dari *spread* (ukuran sudut dalam trigonometri rasional)
adalah nilai-nilainya tidak sekadar dijumlahkan seperti halnya sudut
biasa.


Akan tetapi, ketiga *spread* pada sebuah segitiga memenuhi aturan
"*triple spread*" berikut ini.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+  {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$Aturan ini berlaku untuk setiap tiga sudut yang jumlahnya 180°.


$$\alpha+\beta+\gamma=\pi$$Karena nilai *spread* dari


$$\alpha, \pi-\alpha$$adalah sama, maka aturan *triple spread* juga berlaku jika


$$\alpha+\beta=\gamma$$Karena *spread* dari sudut negatif adalah sama, aturan *triple spread*
pun tetap berlaku jika


$$\alpha+\beta+\gamma=0$$Sebagai contoh, kita dapat menghitung *spread* untuk sudut 60°, yaitu
3/4. Akan tetapi, persamaan-persamaan tersebut memiliki solusi kedua,
di mana semua nilai *spread* adalah 0.


\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$Spread untuk 90° jelas bernilai 1. Jika dua sudut berjumlah 90°, maka
spread keduanya memenuhi persamaan spread rangkap tiga dengan nilai a,
b, dan 1. Melalui perhitungan berikut, kita memperoleh a+b=1.


\>$triplespread(x,y,1), $solve(%,x)


$$\left[ x=1-y \right] $$![images/TugasAplikom6Halimah25030630034-111.png](images/TugasAplikom6Halimah25030630034-111.png)

Karena sebaran (spread) dari 180°-t sama dengan sebaran dari t, maka
rumus sebaran rangkap tiga (triple spread formula) juga berlaku jika
salah satu sudut merupakan jumlah atau selisih dari dua sudut lainnya.


Dengan demikian, kita dapat menentukan sebaran dari sudut ganda. Perlu
dicatat bahwa sekali lagi terdapat dua solusi. Kita jadikan ini
sebagai sebuah fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$    
                                - 4 (a - 1) a
    

## Garis Bagi Sudut

Beginilah situasinya, seperti yang sudah kita ketahui.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom6Halimah25030630034-113.png](images/TugasAplikom6Halimah25030630034-113.png)

Mari kita hitung panjang garis bagi sudut di titik A. Namun, kita
ingin menyelesaikannya untuk nilai a, b, dan c secara umum.


\>&remvalue(a,b,c);


Jadi, pertama-tama kita menghitung *spread* dari sudut yang dibelah
dua di titik A, dengan menggunakan rumus *triple spread*.


Masalah yang berkaitan dengan rumus ini muncul kembali. Rumus tersebut
menghasilkan dua solusi. Kita harus memilih solusi yang tepat. Solusi
lainnya merujuk pada sudut yang dibelah dua sebesar 180° - wa.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$0$$![images/TugasAplikom6Halimah25030630034-115.png](images/TugasAplikom6Halimah25030630034-115.png)

![images/TugasAplikom6Halimah25030630034-116.png](images/TugasAplikom6Halimah25030630034-116.png)

Mari kita periksa persegi panjang Mesir tersebut.


\>$sa2 with [a=3^2,b=4^2]


$$\frac{1}{10}$$Kita dapat mencetak sudut tersebut dalam format Euler, setelah
mengonversi sebaran (spread) ke dalam satuan radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P merupakan perpotongan antara garis bagi sudut dengan sumbu y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


    Function plotPoint not found.
    Try list ... to find functions!
    Error in:
    plotPoint(P,"P"); plotSegment(A,P): ...
                    ^

Mari kita periksa sudut-sudut dalam contoh khusus kita.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    Variable or function C not found.
    Error in:
    computeAngle(C,A,P), computeAngle(P,A,B) ...
                  ^

Sekarang kita menghitung panjang garis bagi AP.


Kita menggunakan teorema sinus pada segitiga APC. Teorema ini
menyatakan bahwa


$$\frac{BC}{\sin(w_a)} = \frac{AC}{\sin(w_b)} = \frac{AB}{\sin(w_c)}$$berlaku dalam segitiga apa pun. Jika dikuadratkan, persamaan ini
berubah menjadi apa yang disebut sebagai "hukum *spread*" (spread
law):


$$\frac{a}{s_a} = \frac{b}{s_b} = \frac{c}{s_b}$$dengan a, b, dan c melambangkan *quadrance* (kuadrat panjang sisi).


Karena *spread* dari sudut CPA adalah $1-s_a^2$, kita memperoleh
hubungan $s_a/1 = b/(1-s_a^2)$ dan dapat menghitung $s_a$ (*quadrance*
dari garis bagi sudut tersebut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$b$$Mari kita periksa rumus ini untuk nilai-nilai Mesir kita.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4
    Variable or function A not found.
    Error in:
    ... rt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P) ...
                                                         ^

Kita juga dapat menghitung P menggunakan rumus selisih (spread).


\>py&=factor(ratsimp(sa2\*bisa)); $py


$$0$$Nilainya sama dengan yang kita peroleh menggunakan rumus-rumus
trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    0

## Sudut Tali Busur

Perhatikan situasi berikut ini.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


    Function setPlotRange not found.
    Try list ... to find functions!
    Error in:
    setPlotRange(1.2); color(1); plotCircle(circleWithCenter([0,0] ...
                     ^

Kita dapat menggunakan Maxima untuk menyelesaikan rumus *triple
spread* guna mencari nilai $r$ yang berkaitan dengan sudut-sudut di
pusat $O$. Dengan demikian, kita memperoleh rumus untuk kuadrat
jari-jari lingkaran luar (*pericircle*) yang dinyatakan dalam kuadrans
sisi-sisinya.


Kali ini, Maxima menghasilkan beberapa akar kompleks, yang kemudian
kita abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc ...
                                                         ^

Kita bisa menjadikannya fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasil untuk titik-titik A, B, dan C kita.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


    Variable or function B not found.
    Error in:
    a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B); ...
                  ^

Jari-jarinya memang 1.


\>periradius(a,b,c)


    Variable or function a not found.
    Error in:
    periradius(a,b,c) ...
                ^

Faktanya, besar sudut CBA hanya bergantung pada b dan c. Inilah yang
disebut sebagai teorema sudut tali busur.


\>$spread(b,a,c)\*rabc | ratsimp


$${\it spread}\left(b , a , c\right)\,{\it rabc}$$Faktanya, rentang tersebut adalah b/(4r), dan kita dapat melihat bahwa
sudut tali busur untuk tali busur b adalah setengah dari sudut
pusatnya.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$${\it doublespread}\left(\frac{b}{4\,r}\right)-{\it spread}\left(b   , r , r\right)$$# Contoh 6: Jarak Minimal pada Bidang

## Catatan Pendahuluan

Fungsi yang, pada suatu titik M di bidang, menetapkan jarak AM antara
titik tetap A dan M, memiliki garis level yang cukup sederhana:
lingkaran yang berpusat di A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="If you see ellipses, please set your window square"):


![images/TugasAplikom6Halimah25030630034-124.png](images/TugasAplikom6Halimah25030630034-124.png)

dan grafiknya pun cukup sederhana: bagian atas dari sebuah kerucut:


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/TugasAplikom6Halimah25030630034-125.png](images/TugasAplikom6Halimah25030630034-125.png)

Tentu saja, nilai minimum 0 tercapai di titik A.


## Dua titik

Sekarang kita perhatikan fungsi MA+MB, dengan A dan B sebagai dua
titik (yang tetap). Merupakan "fakta yang sudah umum diketahui" bahwa
kurva ketinggiannya (level curves) berbentuk elips, dengan A dan B
sebagai titik-titik fokusnya; kecuali untuk nilai minimum AB, yang
bernilai konstan di sepanjang segmen [AB]:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/TugasAplikom6Halimah25030630034-126.png](images/TugasAplikom6Halimah25030630034-126.png)

Grafik tersebut lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/TugasAplikom6Halimah25030630034-127.png](images/TugasAplikom6Halimah25030630034-127.png)

Pembatasan pada garis (AB) lebih dikenal:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/TugasAplikom6Halimah25030630034-128.png](images/TugasAplikom6Halimah25030630034-128.png)

## Tiga poin

Kini situasinya menjadi sedikit lebih rumit: Tidak banyak yang
mengetahui bahwa nilai MA+MB+MC mencapai titik minimumnya di suatu
titik pada bidang tersebut, namun menentukan titik ini tidaklah
sederhana:


1) Jika salah satu sudut segitiga ABC lebih besar dari 120° (misalnya
sudut A), maka nilai minimum tersebut tercapai tepat di titik sudut
itu (dalam hal ini, nilai minimumnya adalah AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/TugasAplikom6Halimah25030630034-129.png](images/TugasAplikom6Halimah25030630034-129.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom6Halimah25030630034-130.png](images/TugasAplikom6Halimah25030630034-130.png)

2) Namun, jika semua sudut segitiga ABC kurang dari 120°, nilai
minimumnya terletak pada suatu titik F di bagian dalam segitiga
tersebut; titik ini merupakan satu-satunya titik yang melihat
sisi-sisi segitiga ABC dengan sudut yang sama besar (yaitu
masing-masing 120°):


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/TugasAplikom6Halimah25030630034-131.png](images/TugasAplikom6Halimah25030630034-131.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom6Halimah25030630034-132.png](images/TugasAplikom6Halimah25030630034-132.png)

Merupakan kegiatan yang menarik untuk merepresentasikan gambar di atas
menggunakan perangkat lunak geometri; sebagai contoh, saya mengetahui
sebuah perangkat lunak yang ditulis dalam bahasa Java yang memiliki
fitur "garis kontur"...


Semua hal di atas ditemukan oleh seorang hakim asal Prancis bernama
Pierre de Fermat; ia sering berkirim surat dengan rekan-rekan peminat
ilmu pengetahuan lainnya, seperti seorang imam bernama Marin Mersenne
dan Blaise Pascal yang bekerja di bidang perpajakan. Titik unik F yang
membuat jumlah jarak FA+FB+FC mencapai nilai minimum disebut sebagai
titik Fermat dari segitiga tersebut. Namun, tampaknya beberapa tahun
sebelumnya, seorang ilmuwan Italia bernama Torricelli telah menemukan
titik ini lebih dulu daripada Fermat! Bagaimanapun, dalam tradisi
matematika, titik ini lazim diberi simbol F...


## Empat titik

Langkah selanjutnya adalah menambahkan titik keempat, D, dan mencoba
meminimalkan jumlah jarak MA+MB+MC+MD. Bayangkan Anda adalah seorang
operator TV kabel yang harus menentukan lokasi pemasangan antena untuk
melayani empat desa, dengan tujuan agar panjang kabel yang digunakan
seminimal mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/TugasAplikom6Halimah25030630034-133.png](images/TugasAplikom6Halimah25030630034-133.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/TugasAplikom6Halimah25030630034-134.png](images/TugasAplikom6Halimah25030630034-134.png)

Masih terdapat nilai minimum, dan nilai tersebut tidak dicapai pada
titik sudut A, B, C, maupun D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya dalam kasus ini, koordinat titik optimal tersebut bersifat
rasional atau mendekati rasional...


Karena ABCD merupakan sebuah persegi, kita dapat memperkirakan bahwa
titik optimalnya adalah pusat dari ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/TugasAplikom6Halimah25030630034-135.png](images/TugasAplikom6Halimah25030630034-135.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/TugasAplikom6Halimah25030630034-136.png](images/TugasAplikom6Halimah25030630034-136.png)

# Contoh 7: Bola Dandelin dengan Povray

Anda dapat menjalankan demonstrasi ini jika telah menginstal Povray
dan file pvengine.exe tersedia di dalam jalur program (program path)
Anda.


Pertama, kita hitung jari-jari bola-bola tersebut.


Jika Anda memperhatikan gambar di bawah, Anda akan melihat bahwa kita
memerlukan dua lingkaran yang bersinggungan dengan dua garis pembentuk
kerucut, serta satu garis yang membentuk bidang pemotong kerucut
tersebut.


Untuk keperluan ini, kita menggunakan file geometry.e dari Euler.


\>load geometry;


Pertama, dua garis yang membentuk kerucut tersebut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Lalu baris ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Kita memetakan semuanya sejauh ini.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/TugasAplikom6Halimah25030630034-137.png](images/TugasAplikom6Halimah25030630034-137.png)

Sekarang kita ambil suatu titik sembarang pada sumbu y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jarak ke g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a  ^2+1\right)^2}}$$Hitung jarak ke g.


\>d &= distance(P,projectToLine(P,g)); $d


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{  25}}$$Dan temukan titik-titik pusat dari kedua lingkaran tersebut, di mana
jarak-jaraknya sama.


\>sol &= solve(d1^2=d^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=  \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$Terdapat dua solusi.


Kami mengevaluasi solusi-solusi simbolis tersebut, lalu menemukan
kedua titik pusat serta kedua jaraknya.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Gambarkan lingkaran-lingkaran tersebut ke dalam gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/TugasAplikom6Halimah25030630034-141.png](images/TugasAplikom6Halimah25030630034-141.png)

## Membuat Plot dengan Povray

Selanjutnya, kita membuat plot untuk semuanya menggunakan Povray.
Perlu dicatat bahwa Anda dapat mengubah perintah apa pun dalam
rangkaian perintah Povray berikut, lalu menjalankan ulang seluruh
perintah tersebut dengan menekan Shift-Return.


Pertama, kita memuat fungsi-fungsi Povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Kami menyiapkan latar tersebut dengan tepat.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Selanjutnya, kita menuliskan kedua bola tersebut ke dalam berkas
Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Dan kerucut itu, transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kami membuat bidang yang dibatasi pada kerucut tersebut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita menentukan dua titik pada lingkaran-lingkaran tersebut,
yakni tempat bola-bola bersinggungan dengan kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian, kita tentukan dua titik tempat bola-bola tersebut
bersentuhan dengan bidang. Titik-titik ini merupakan fokus dari elips
tersebut.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya, kita hitung perpotongan antara P1P2 dengan bidang
tersebut.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita menghubungkan titik-titik tersebut dengan segmen garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Kini kita membuat pita berwarna abu-abu, di bagian tempat bola-bola
tersebut bersentuhan dengan kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program Povray.


\>povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Untuk mendapatkan Anaglyph dari ini, kita perlu memasukkan semuanya ke
dalam sebuah fungsi adegan. Fungsi ini nantinya akan digunakan dua
kali.


\>function scene () ...


    global a,u,dd,g,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=g();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
    writeln(povpoint(P4,povlook(yellow)));
    t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
    writeln(povpoint(P5,povlook(yellow)));
    writeln(povsegment(P1,P2,povlook(yellow)));
    writeln(povsegment(P5,P3,povlook(yellow)));
    writeln(povsegment(P5,P4,povlook(yellow)));
    pcw=povcone([0,0,0],0,[0,0,a],1.01);
    pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc1],povlook(gray)));
    pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc2],povlook(gray)));
    endfunction
</pre>
Anda memerlukan kacamata merah/sian untuk menikmati efek berikut.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povanaglyph:
        povray(currentfile,w,h,aspect,exit); 

# Contoh 8: Geometri Bumi

Dalam buku catatan (notebook) ini, kita akan melakukan beberapa
perhitungan bola (sferis). Fungsi-fungsi yang diperlukan terdapat
dalam berkas "spherical.e" di dalam folder contoh. Kita perlu memuat
berkas tersebut terlebih dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita menggunakan vektor dengan dua
koordinat dalam satuan radian (utara dan timur; nilai negatif
digunakan untuk selatan dan barat). Berikut adalah koordinat untuk
Kampus FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Anda dapat mencetak posisi ini dengan sposprint (pencetakan posisi
bola).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Mari kita tambahkan dua kota lagi, Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama, kita menghitung vektor dari satu titik ke titik lainnya pada
bola ideal. Vektor ini dinyatakan sebagai [arah, jarak] dalam satuan
radian. Untuk menghitung jarak di permukaan bumi, kita mengalikannya
dengan jari-jari bumi pada garis lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Ini adalah pendekatan yang cukup baik. Rutinitas-rutinitas berikut
menggunakan pendekatan yang bahkan lebih baik. Untuk jarak sedekat
itu, hasilnya hampir sama.


\>esdist(FMIPA,Semarang)-\>" km" // perkiraan jarak FMIPA-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak FMIPA-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(FMIPA,Semarang)-&gt;" km" // perkiraan jarak FMIPA-Semaran ...
                                 ^

Terdapat fungsi untuk penentuan arah (heading) yang memperhitungkan
bentuk elips bumi. Sekali lagi, kami melakukan pencetakan dengan cara
yang canggih.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Sudut suatu segitiga pada bola melebihi 180°.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Ini dapat digunakan untuk menghitung luas segitiga. Catatan: Untuk
segitiga berukuran kecil, metode ini tidak akurat karena adanya galat
pengurangan dalam `asum-pi`.


\>(asum-pi)\*rearth(48°)^2-\>" km^2" // perkiraan luas segitiga FMIPA-Solo-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan luas segitiga FMIPA-Solo-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    (asum-pi)*rearth(48°)^2-&gt;" km^2" // perkiraan luas segitiga FM ...
                                    ^

Terdapat fungsi untuk keperluan ini, yang menggunakan garis lintang
rata-rata dari segitiga tersebut untuk menghitung jari-jari bumi,
serta menangani galat pembulatan untuk segitiga yang berukuran sangat
kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor ke posisi. Sebuah vektor memuat
arah dan jarak, keduanya dalam satuan radian. Untuk mendapatkan
vektor, kita menggunakan `svector`. Untuk menambahkan vektor ke suatu
posisi, kita menggunakan `saddvector`.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi ini mengasumsikan bola yang ideal. Begitu pula di Bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Mari kita lihat contoh yang lebih besar, Tugu Jogja dan Monas Jakarta
(menggunakan Google Earth untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya adalah 429,66 km. Kita mendapatkan
perkiraan yang cukup akurat.


\>esdist(Tugu,Monas)-\>" km" // perkiraan jarak Tugu Jogja - Monas Jakarta


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak Tugu Jogja - Monas Jakarta (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(Tugu,Monas)-&gt;" km" // perkiraan jarak Tugu Jogja - Mona ...
                             ^

Arah (heading) tersebut sama dengan yang dihitung di Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Akan tetapi, kita tidak lagi memperoleh posisi target yang tepat jika
kita menambahkan arah (heading) dan jarak ke posisi awal. Hal ini
dikarenakan kita tidak menghitung fungsi kebalikannya secara eksak,
melainkan menggunakan pendekatan untuk jari-jari bumi di sepanjang
lintasan tersebut.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Namun, kesalahannya tidak besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak bisa berlayar dengan arah yang sama dari satu
tujuan ke tujuan lain jika kita ingin menempuh jalur terpendek.
Bayangkan Anda terbang ke arah timur laut (NE) dari titik mana pun di
bumi; Anda justru akan bergerak melingkar menuju kutub utara. Jalur
lingkaran besar (great circle) tidak mengikuti arah yang konstan!


Perhitungan berikut menunjukkan bahwa kita akan melenceng jauh dari
tujuan yang seharusnya jika kita mempertahankan arah yang sama selama
perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita tambahkan 10 kali sepersepuluh dari jarak tersebut,
dengan menggunakan arah menuju Monas yang kita peroleh di Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya masih jauh.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, mari kita ambil dua titik di bumi yang berada
pada garis lintang yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Jalur terpendek dari P1 ke P2 bukanlah lingkaran garis lintang 30°,
melainkan jalur yang lebih pendek yang dimulai 10° lebih jauh ke utara
di titik P1.


\>sdegprint(esdir(P1,P2))


         79.69°

Namun, jika kita mengikuti pembacaan kompas ini, kita akan bergerak
melingkar menuju kutub utara! Jadi, kita harus menyesuaikan arah
perjalanan kita di tengah jalan. Sebagai perkiraan kasar, kita
melakukan penyesuaian tersebut pada jarak 1/10 dari total jarak
tempuh.


\>p=P1;  dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


         79.69°
         81.67°
         83.71°
         85.78°
         87.89°
         90.00°
         92.12°
         94.22°
         96.29°
         98.33°

Jarak-jaraknya tidak tepat, karena akan muncul sedikit kesalahan jika
kita mengikuti arah yang sama terlalu lama.


\>skmprint(esdist(p,P2))


         0.203km

Kita memperoleh perkiraan yang cukup akurat jika kita menyesuaikan
arah perjalanan setelah menempuh setiap 1/100 dari total jarak antara
Tugu dan Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, kita bisa mendapatkan rangkaian posisi GPS
di sepanjang lingkaran besar (great circle) menuju Monas dengan
menggunakan fungsi navigate.


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


    S 7°46.998' E 110°21.966'
    S 7°37.422' E 110°0.573'
    S 7°27.829' E 109°39.196'
    S 7°18.219' E 109°17.834'
    S 7°8.592' E 108°56.488'
    S 6°58.948' E 108°35.157'
    S 6°49.289' E 108°13.841'
    S 6°39.614' E 107°52.539'
    S 6°29.924' E 107°31.251'
    S 6°20.219' E 107°9.977'
    S 6°10.500' E 106°48.717'

Kami menulis sebuah fungsi yang memplot bumi, kedua posisi tersebut,
serta posisi-posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang, petakan semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


![images/TugasAplikom6Halimah25030630034-142.png](images/TugasAplikom6Halimah25030630034-142.png)

Atau gunakan plot3d untuk mendapatkan tampilan anaglif darinya.
Tampilan ini akan terlihat sangat bagus jika dilihat dengan kacamata
merah/sian.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/TugasAplikom6Halimah25030630034-143.png](images/TugasAplikom6Halimah25030630034-143.png)

# Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan
jarak titik pusat ke titik-titik sudut segi-n tersebut (jari-jari
lingkaran luar segi-n), r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah
* (360/n).

* 
Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n
* dan garis-garis yang melalui pusat dan saling membentuk sudut sebesar
* kelipatan (360/n).

* 
Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

* 
Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik
* pusat.

* 
Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan
tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya,
misalnya A, B, C, D.


   - Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung
(sisinya-sisintya merupakan garis singgung lingkaran yang sama yakni
lingkaran dalam segi-4 tersebut).


   - Suatu segi-4 merupakan segi-4 garis singgung apabila keempat
garis bagi sudutnya bertemu di satu titik.


   - Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar
lingkaran dalamnya.


   - Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis
singgung apabila hasil kali panjang sisi-sisi yang berhadapan sama.


4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang jumlah jarak ke P dan ke Q selalu sama
(konstan).


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang selisih jarak ke P dan ke Q selalu sama
(konstan).


\>load geometry;


## 1. Menggambar Segi-$n$ Beraturan



A. Contoh Segi-5 Beraturan (n = 5, ganjil — titik puncak di atas):


\>setPlotRange(-5,5,-5,5);

\>O=[0,0]; r=4; n=5;

\>c=circleWithCenter(O,r);

\>plotCircle(c); plotPoint(O,"O");

\>sudut=90 + (0:n-1)\*(360/n);

\>P=zeros(n,2);

\>for k=1 to n; ...  
\>   P[k]=[O[1]+r\*cos(rad(sudut[k])), O[2]+r\*sin(rad(sudut[k]))]; ...  
\>   plotPoint(P[k],"P"+k); ...  
\>   end;

\>for k=1 to n-1; plotSegment(P[k],P[k+1]); end;

\>plotSegment(P[n],P[1]):


![images/TugasAplikom6Halimah25030630034-144.png](images/TugasAplikom6Halimah25030630034-144.png)

B. Contoh Segi-6 Beraturan (n = 6, genap — titik di kanan &amp; kiri lurus
pusat):


\>setPlotRange(-5,5,-5,5);

\>O=[0,0]; r=4; n=6;

\>c=circleWithCenter(O,r);

\>plotCircle(c); plotPoint(O,"O");

\>sudut=(0:n-1)\*(360/n);

\>P=zeros(n,2);

\>for k=1 to n; ...  
\>   P[k]=[O[1]+r\*cos(rad(sudut[k])), O[2]+r\*sin(rad(sudut[k]))]; ...  
\>   plotPoint(P[k],"P"+k); ...  
\>   end;

\>for k=1 to n-1; plotSegment(P[k],P[k+1]); end;

\>plotSegment(P[n],P[1]):


![images/TugasAplikom6Halimah25030630034-145.png](images/TugasAplikom6Halimah25030630034-145.png)

## 2. Menggambar Parabola Melalui 3 Titik yang Diketahui



(Menggunakan contoh titik $A(-1,6)$, $B(1,2)$, dan $C(2,3)$):


\>A=[-1,6]; B=[1,2]; C=[2,3];

\>M=[A[1]^2, A[1], 1; B[1]^2, B[1], 1; C[1]^2, C[1], 1];

\>Y=[A[2]; B[2]; C[2]];

\>koef=M\\Y;

\>a=koef[1], b=koef[2], c=koef[3]


    1
    -2
    3

\>setPlotRange(-3,5,-2,8);

\>plot2d("a\*x^2+b\*x+c", -3, 5);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"):


![images/TugasAplikom6Halimah25030630034-146.png](images/TugasAplikom6Halimah25030630034-146.png)

## 3. Menggambar Segi-4 Garis Singgung & Lingkaran Dalamnya



(Menggunakan contoh trapesium sama kaki $A(0,0), B(6,0), C(5,4),
D(1,4)$):


\>setPlotRange(-1,7,-1,6);

\>A=[0,0]; B=[6,0]; C=[5,4]; D=[1,4];

\>plotSegment(A,B); plotSegment(B,C); plotSegment(C,D); plotSegment (D,A);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");

\>bA=angleBisector(D,A,B);

\>bB=angleBisector(A,B,C);

\>bC=angleBisector(B,C,D);

\>bD=angleBisector(C,D,A);

\>plotLine(bA); plotLine(bB); plotLine(bC); plotLine(bD);

\>I=lineIntersection(bA,bB);

\>plotPoint(I,"I");

\>sisiAB=lineThrough(A,B);

\>P=projectToLine(I,sisiAB);

\>rdalam=norm(I-P);

\>cdalam=circleWithCenter(I,rdalam);

\>plotCircle(cdalam)

\>insimg


![images/TugasAplikom6Halimah25030630034-147.png](images/TugasAplikom6Halimah25030630034-147.png)

## 4. Menggambar Ellips dari Kedua Titik Fokus



(Menggunakan fokus $P(-3,0)$ dan $Q(3,0)$ dengan jumlah jarak konstan
$= 10$):


\>setPlotRange(-6,6,-5,5);

\>P=[-3,0]; Q=[3,0];

\>plot2d("sqrt((x+3)^2+y^2)+sqrt((x-3)^2+y^2)-10", r=6, level=0);

\>plotPoint(P,"P"); plotPoint(Q,"Q"):


![images/TugasAplikom6Halimah25030630034-148.png](images/TugasAplikom6Halimah25030630034-148.png)

## 5. Menggambar Hiperbola dari Kedua Titik Fokus



(Menggunakan fokus $P(-5,0)$ dan $Q(5,0)$ dengan selisih jarak konstan
$= 6$):


\>setPlotRange(-8,8,-6,6);

\>P=[-5,0]; Q=[5,0];

\>plot2d("abs(sqrt((x+5)^2+y^2)-sqrt((x-5)^2+y^2))-6", r=8, level=0);

\>plotPoint(P,"P"); plotPoint(Q,"Q"):


![images/TugasAplikom6Halimah25030630034-149.png](images/TugasAplikom6Halimah25030630034-149.png)

## Latihan

1. Tentukan titik ketiga singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tidak ada garis bagi sudut yang ke tiga juga melalui titik pusat
lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


\>load geometry;

\>setPlotRange(-2,8,-3,7);

\>A=[0,0]; B=[6,0]; C=[2,4];

\>clg;

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");

\>plotSegment(A,B); plotSegment(B,C); plotSegment(C,A);

\>a=norm(B-C); b=norm(C-A); c=norm(A-B);

\>I=(a\*A+b\*B+c\*C)/(a+b+c)


    [2.40764,  1.488]

\>s=(a+b+c)/2;

\>luas=sqrt(s\*(s-a)\*(s-b)\*(s-c));

\>rdalam=luas/s


    1.4880038797

\>plotCircle(circleWithCenter(I,rdalam));

\>plotPoint(I,"I");

\>insimg


![images/TugasAplikom6Halimah25030630034-150.png](images/TugasAplikom6Halimah25030630034-150.png)

## 1. Menentukan Ketiga Titik Singgung Lingkaran Dalam dengan

Sisi-Sisi Segitiga ABC


Secara geometris, titik singgung lingkaran dalam pada masing-masing
sisi segitiga adalah proyeksi tegak lurus titik pusat $I$ ke ketiga
sisi tersebut (projectToLine).


\>function kaki(P,Q,I) ...


    d=Q-P;
    return P+sum((I-P)*d)/sum(d*d)*d;
    endfunction
</pre>
\>TAB=kaki(A,B,I)


    [2.40764,  0]

\>TBC=kaki(B,C,I)


    [3.45982,  2.54018]

\>TCA=kaki(C,A,I)


    [1.07673,  2.15346]

\>plotPoint(TAB,"T1"); plotPoint(TBC,"T2"); plotPoint(TCA,"T3");

\>plotSegment(I,TAB); plotSegment(I,TBC); plotSegment(I,TCA);

\>insimg


![images/TugasAplikom6Halimah25030630034-151.png](images/TugasAplikom6Halimah25030630034-151.png)

Penjelasan: Titik T_1, T_2, dan T_3 adalah ketiga titik singgung
lingkaran dalam pada sisi AB, BC, dan CA.


## 2. Menggambar Segitiga Titik Singgung (Contact Triangle) & Jenis

Segitiganya


\>plotSegment(TAB,TBC,"r"); plotSegment(TBC,TCA,"r"); plotSegment(TCA,TAB,"r");

\>insimg


![images/TugasAplikom6Halimah25030630034-152.png](images/TugasAplikom6Halimah25030630034-152.png)

Merupakan segitiga apakah itu?


Segitiga T_1T_2T_3 yang dibentuk oleh ketiga titik singgung lingkaran
dalam disebut segitiga kontak (contact triangle / intouch triangle).
Segitiga ini selalu merupakan segitiga lancip (apa pun bentuk segitiga
awalnya—baik lancip, siku-siku, maupun tumpul), karena ketiga sudutnya
berturut-turut besarnya adalah


$90^\circ - \frac{A}{2}$, $90^\circ - \frac{B}{2}$, dan $90^\circ -
\frac{C}{2}$


yang semuanya pasti kurang dari $90^\circ$.


## 3. Menghitung Luas Segitiga Titik Singgung

\>function luasSegitiga(P,Q,R) ...


    return abs((Q[1]-P[1])*(R[2]-P[2])-(R[1]-P[1])*(Q[2]-P[2]))/2;
    endfunction
</pre>
\>luassegitigasinggung=luasSegitiga(TAB,TBC,TCA)


    2.82328885622

## 4. Membuktikan Garis Bagi Sudut Ketiga Juga Melalui Pusat Lingkaran

Dalam


\>Da=(b\*B+c\*C)/(b+c);

\>Eb=(c\*C+a\*A)/(a+c);

\>Fc=(a\*A+b\*B)/(a+b);

\>plotSegment(A,Da); plotSegment(B,Eb); plotSegment(C,Fc);

\>function jarakGaris(P,Q,X) ...  
\>  
<pre class="udf">    d=Q-P; v=X-P;
    return abs(d[1]*v[2]-d[2]*v[1])/norm(d);
    endfunction
</pre>
\>jarakIkebC=jarakGaris(C,Fc,I)


    0

\>insimg


![images/TugasAplikom6Halimah25030630034-153.png](images/TugasAplikom6Halimah25030630034-153.png)

Penjelasan: Secara visual, ketiga garis bagi (bA, bB, bC) tampak
berpotongan tepat di satu titik yang sama yaitu $I$. Secara numerik,
perintah distance(I,bC) menghasilkan nilai 0 (atau mendekati nol dalam
presisi mesin seperti 1e-16), membuktikan bahwa pusat lingkaran dalam
$I$ terletak tepat pada garis bagi sudut ketiga ($b_C$).


## 5. Menggambar Jari-Jari Lingkaran DalamJari-jari lingkaran dalam

adalah ruas garis yang menghubungkan titik pusat $I$ ke salah satu
(atau ketiga) titik singgung pada sisi segitiga, sehingga tegak lurus
terhadap sisi segitiga.Cuplikan kode


\>plotSegment(I,TAB);

\>plotSegment(I,TBC);

\>plotSegment(I,TCA);

\>insimg


![images/TugasAplikom6Halimah25030630034-154.png](images/TugasAplikom6Halimah25030630034-154.png)

Penjelasan: Ketiga ruas garis tersebut merupakan jari-jari lingkaran
dalam ($r$) yang tegak lurus terhadap sisi $AB$, $BC$, dan $CA$.


## 6. Luas Lingkaran Luar, Luas Lingkaran Dalam, dan Hubungannya

dengan Luas Segitiga $ABC$


\>load geometry;

\>cluar=circleThrough(A,B,C);

\>Rluar=getCircleRadius(cluar)


    3.16227766017

\>luaslingkaranluar=pi\*Rluar^2


    31.4159265359

\>luaslingkarandalam=pi\*rdalam^2


    6.95597479727

\>luasABC=luasSegitiga(A,B,C)


    12

## 1. Memanggil Program 

EMT memiliki pustaka tambahan (library) khusus untuk geometri analitik
dan geometri Euclid bidang bernama geometry.e. Pustaka ini harus
dimuat terlebih dahulu ke dalam memori agar fungsi-fungsi seperti
pembuatan titik, garis, lingkaran, dan irisan kerucut dapat dikenali.


\>load geometry;


enjelasan Hasil: Sistem memuat seluruh fungsi geometri tanpa
menampilkan output grafik, menandakan perintah geometri siap
digunakan.


## 2. Mengatur Luas Bidang KoordinatUraian Teori: Bidang Kartesius dua

dimensi memerlukan batas sumbu mendatar ($x_{\min}, x_{\max}$) dan
sumbu tegak ($y_{\min}, y_{\max}$) agar objek geometri yang digambar
proporsional (skala $1:1$) dan tidak terpotong.


\>setPlotRange(-5,5,-5,5);

\>insimg


![images/TugasAplikom6Halimah25030630034-155.png](images/TugasAplikom6Halimah25030630034-155.png)

Penjelasan : Mengatur area tampilan grafik pada rentang $-5 \le x \le
5$ dan $-5 \le y \le 5$.


## 3. Menggambar Titik, Ruas Garis, Garis, dan Segi BanyakUraian

Teori: Titik direpresentasikan sebagai pasangan koordinat $(x,y)$,
ruas garis (segment) menghubungkan dua titik terbatas, garis (line)
memanjang tak hingga melalui dua titik, dan segi banyak (polygon)
adalah kurva tertutup yang dibentuk oleh gabungan ruas garis.


\>load geometry;

\>setPlotRange(-1,6,-1,6);

\>A=[1,1]; B=[5,1]; C=[3,4];

\>clg;

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");

\>plotSegment(A,B); plotSegment(B,C); plotSegment(C,A);

\>insimg


![images/TugasAplikom6Halimah25030630034-156.png](images/TugasAplikom6Halimah25030630034-156.png)

Penjelasan Hasil: Muncul gambar segitiga $ABC$ beserta label
titik-titik sudutnya di dalam halaman notebook.


## 4. Titik Tengah Ruas Garis & Titik Potong (Garis-Garis,

Garis-Lingkaran, Dua Lingkaran)Uraian Teori: Titik tengah ruas garis
$AB$ dirumuskan sebagai $\left(\frac{x_A+x_B}{2},
\frac{y_A+y_B}{2}\right)$. Sementara itu, perpotongan dua objek
geometri adalah himpunan titik yang memenuhi kedua persamaan objek
tersebut secara bersamaan.


\>load geometry;

\>clg;

\>setPlotRange(-5,5,-5,5);

\>A=[-4,0]; B=[4,0]; C=[0,-3]; D=[0,4];

\>M=(A+B)/2


    [0,  0]

\>P=[0,0]


    [0,  0]

\>plot2d([A[1],B[1]],[A[2],B[2]],\>add,color=blue);

\>plot2d([C[1],D[1]],[C[2],D[2]],\>add,color=red);

\>t=linspace(0,2pi,200);

\>plot2d(3\*cos(t),3\*sin(t),\>add,color=black);

\>P1=[0,3]; P2=[0,-3];

\>plot2d([M[1],P1[1],P2[1]],[M[2],P1[2],P2[2]],\>points,\>add,style="o");

\>label("M",M[1],M[2]); label("P1",P1[1],P1[2]); label("P2",P2[1],P2[2]);

\>insimg


![images/TugasAplikom6Halimah25030630034-157.png](images/TugasAplikom6Halimah25030630034-157.png)

Penjelasan Hasil: Ditampilkan titik tengah $M(0,0)$ serta dua titik
potong antara garis vertikal $CD$ dan lingkaran berjari-jari 3, yaitu
$P_1(0,-3)$ dan $P_2(0,3)$.


## 5. Garis Melalui Dua Titik, Garis Sumbu, Garis Bagi Sudut, dan

Garis Berat Segitiga


a. Garis sumbu (perpendicular bisector): Garis yang tegak lurus
membagi dua sama panjang suatu ruas garis.


b. Garis bagi (angle bisector): Garis yang membagi sebuah sudut
menjadi dua bagian sama besar.


c. Garis berat (median): Garis yang menghubungkan titik sudut segitiga
ke titik tengah sisi di hadapannya.


\>clg;

\>setPlotRange(-1,7,-1,6);

\>A=[0,0]; B=[6,0]; C=[2,5];

\>plotSegment(A,B); plotSegment(B,C); plotSegment(C,A);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");

\>M=(A+B)/2


    [3,  0]

\>b=norm(C-A); c=norm(A-B);

\>Da=(c\*C+b\*B)/(b+c)


    [3.89199,  2.63501]

\>plotSegment(M,[M[1],5],"r");

\>plotSegment(A,Da);

\>plotSegment(C,M);

\>plotPoint(M,"M"); plotPoint(Da,"D");

\>insimg


![images/TugasAplikom6Halimah25030630034-158.png](images/TugasAplikom6Halimah25030630034-158.png)

Penjelasan Hasil: Ketiga garis istimewa tergambar pada segitiga $ABC$
sesuai definisinya masing-masing.


## 6. Menentukan Titik Pusat dan Jari-Jari Lingkaran

 Lingkaran adalah tempat kedudukan titik-titik yang berjarak sama  

(jari-jari $r$) terhadap suatu titik tetap (pusat $O(h,k)$), dengan
persamaan $(x-h)^2 + (y-k)^2 = r^2$.


\>c=circleWithCenter([2,-1],4);

\>pusat=getCircleCenter(c)


    [2,  -1]

\>jari2=getCircleRadius(c)


    4

Penjelasan Hasil: Keluaran teks menunjukkan koordinat pusat [2, -1]
dan nilai jari-jari 4.


## 7. Menentukan Persamaan Lingkaran Melalui Tiga Titik



Tiga titik yang tidak segaris (non-collinear) selalu menentukan tepat
satu lingkaran (lingkaran luar segitiga) yang memenuhi persamaan umum
$x^2 + y^2 + Ax + By + C = 0$.


\>setPlotRange(-2,8,-2,7);

\>A=[0,0]; B=[6,0]; C=[2,4];

\>c=circleThrough(A,B,C);

\>pusat=getCircleCenter(c), r=getCircleRadius(c)


    [3,  1]
    3.16227766017

\>plotCircle(c); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(pusat,"O"):


![images/TugasAplikom6Halimah25030630034-159.png](images/TugasAplikom6Halimah25030630034-159.png)

Penjelasan Hasil: Diperoleh pusat lingkaran $O(3,1)$ dan jari-jari $r
= \sqrt{10} \approx 3.162$, beserta gambar lingkaran yang melewati
ketiga titik tersebut.


## 8. Lingkaran Luar dan Lingkaran Dalam Segitiga



Pusat lingkaran luar (circumcenter) adalah perpotongan ketiga garis
sumbu segitiga, sedangkan pusat lingkaran dalam (incenter) adalah
perpotongan ketiga garis bagi sudut segitiga.


\>load geometry;

\>clg;

\>setPlotRange(-2,8,-3,7);

\>A=[0,0]; B=[6,0]; C=[2,4];

\>plotSegment(A,B); plotSegment(B,C); plotSegment(C,A);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");

\>a=norm(B-C); b=norm(C-A); c=norm(A-B);

\>I=(a\*A+b\*B+c\*C)/(a+b+c)


    [2.40764,  1.488]

\>s=(a+b+c)/2;

\>luas=sqrt(s\*(s-a)\*(s-b)\*(s-c));

\>rdalam=luas/s


    1.4880038797

\>cdalam=circleWithCenter(I,rdalam);

\>cluar=circleThrough(A,B,C);

\>plotCircle(cluar); plotCircle(cdalam);

\>plotPoint(I,"I");

\>insimg


![images/TugasAplikom6Halimah25030630034-160.png](images/TugasAplikom6Halimah25030630034-160.png)

Penjelasan Hasil: Lingkaran luar melingkupi ketiga titik sudut
segitiga, sementara lingkaran dalam menyinggung ketiga sisi bagian
dalam segitiga dengan pusat $I$.


## 9. Parabola dengan Titik Fokus dan Garis Arah (Directrix)



Parabola adalah tempat kedudukan titik-titik yang memiliki jarak sama
terhadap satu titik tetap (fokus $F$) dan satu garis tetap (direktriks
$d$).


\>setPlotRange(-5,5,-3,7);

\>F=[0,2];

\>d=lineThrough([-5,-2],[5,-2]); // Garis arah y = -2

\>plotPoint(F,"F"); plotLine(d);

\>// Persamaan parabola: jarak ke (0,2) = jarak ke y=-2 -\> x^2 = 8y

\>plot2d("x^2/8",-5,5):


![images/TugasAplikom6Halimah25030630034-161.png](images/TugasAplikom6Halimah25030630034-161.png)

Penjelasan Hasil: Tergambar kurva parabola terbuka ke atas dengan
puncak di $(0,0)$, fokus $F(0,2)$, dan garis direktriks $y = -2$.


## 10. Ellips dengan Diketahui Kedua Titik Fokus



Ellips adalah tempat kedudukan titik-titik yang jumlah jaraknya
terhadap dua titik fokus $F_1$ dan $F_2$ selalu konstan sebesar $2a$
(dengan $2a &gt; F_1F_2$).


\>setPlotRange(-6,6,-5,5);

\>F1=[-3,0]; F2=[3,0];

\>plotPoint(F1,"F1"); plotPoint(F2,"F2");

\>plot2d("sqrt((x+3)^2+y^2)+sqrt((x-3)^2+y^2)-10", r=6, level=0):


![images/TugasAplikom6Halimah25030630034-162.png](images/TugasAplikom6Halimah25030630034-162.png)

Penjelasan Hasil: Tergambar ellips horizontal dengan fokus $F_1(-3,0)$
dan $F_2(3,0)$, sumbu mayor sepanjang $10$ ($a=5$), dan sumbu minor
sepanjang $8$ ($b=4$).


## 11. Perhitungan Geometris (Jarak, Luas, dan Keliling)



Jarak antara dua titik $A(x_1,y_1)$ dan $B(x_2,y_2)$ dihitung dengan
rumus Euclidean $d = \sqrt{(x_2-x_1)^2+(y_2-y_1)^2}$. Luas lingkaran
dirumuskan $L = \pi r^2$ dan kelilingnya $K = 2\pi r$.


\>A=[0,0]; B=[6,0]; C=[0,8];

\>panjangAB=norm(B-A)


    6

\>kelilingsegitiga=norm(B-A)+norm(C-B)+norm(A-C)


    24

\>luassegitiga=abs((B[1]-A[1])\*(C[2]-A[2])-(C[1]-A[1])\*(B[2]-A[2]))/2


    24

\>r=5;

\>luaslingkaran=pi\*r^2


    78.5398163397

\>kelilinglingkaran=2\*pi\*r


    31.4159265359

Penjelasan Hasil: Menampilkan nilai perhitungan secara berurutan:
panjang $AB = 6$, keliling segitiga siku-siku $= 24$, luas segitiga $=
24$, luas lingkaran berjari-jari 5 $\approx 78.54$, dan keliling
lingkaran $\approx 31.42$.


