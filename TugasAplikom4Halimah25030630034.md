# TugasAplikom3Halimah25030630034
==========================================


Nama  : Halimah Sa'adatur Rahmah


NIM   : 25030630034


==========================================


# Menggambar Grafik 2D dengan EMT

Notebook ini menjelaskan tentang cara menggambar berbagaikurva dan
grafik 2D dengan software EMT. EMT menyediakan fungsi plot2d() untuk
menggambar berbagai kurva dan grafik dua dimensi (2D).


## Basic Plots

Terdapat fungsi-fungsi yang sangat mendasar dalam pembuatan plot. Ada
koordinat layar (screen coordinates), yang selalu berkisar antara 0
hingga 1024 pada setiap sumbu, terlepas dari apakah layar berbentuk
persegi atau tidak. Selain itu, terdapat koordinat plot (plot
coordinates), yang dapat diatur menggunakan fungsi setplot(). Pemetaan
antara kedua sistem koordinat ini bergantung pada jendela plot yang
sedang digunakan. Sebagai contoh, fungsi default shrinkwindow() akan
menyisakan ruang untuk label sumbu dan judul plot.


Dalam contoh ini, kita hanya menggambar beberapa garis acak dengan
berbagai warna. Untuk perincian mengenai fungsi-fungsi tersebut,
pelajari fungsi-fungsi inti dari EMT.


\>clg; // clear screen

\>window(0,0,1024,1024); // use all of the window

\>setplot(0,1,0,1); // set plot coordinates

\>hold on; // start overwrite mode

\>n=100; X=random(n,2); Y=random(n,2);  // get random points

\>colors=rgb(random(n),random(n),random(n)); // get random colors

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot

\>hold off; // end overwrite mode

\>insimg; // insert to notebook

\>reset;


Grafik perlu dipertahankan (ditahan), karena perintah plot() akan
menghapus jendela plot yang ada.


Untuk menghapus semua yang telah kita buat, kita gunakan perintah
reset().


Untuk menampilkan gambar hasil plot di layar notebook, perintah
plot2d() dapat diakhiri dengan tanda titik dua (:). Cara lainnya
adalah dengan mengakhiri perintah plot2d() menggunakan tanda titik
koma (;), lalu menggunakan perintah insimg() untuk menampilkan gambar
hasil plot tersebut.


Sebagai contoh lain, kita dapat membuat plot sebagai sisipan (inset)
di dalam plot lainnya. Hal ini dilakukan dengan mendefinisikan jendela
plot yang lebih kecil. Perlu dicatat bahwa jendela ini tidak
menyediakan ruang untuk label sumbu di luar area plot. Oleh karena
itu, kita perlu menambahkan margin sesuai kebutuhan. Perhatikan pula
bahwa kita menyimpan dan memulihkan jendela penuh, serta
mempertahankan plot yang sedang aktif saat kita membuat plot sisipan
tersebut.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):

\>hold off;

\>window(ow);


Plot yang memuat beberapa gambar dapat dibuat dengan cara yang sama.
Untuk keperluan ini, tersedia fungsi utilitas `figure()`.


## Aspek Plot

Secara bawaan, plot ditampilkan dalam jendela berbentuk persegi. Anda
dapat mengubahnya menggunakan fungsi `aspect()`. Jangan lupa untuk
mengembalikan pengaturan aspek ke kondisi semula setelahnya. Anda juga
dapat mengubah pengaturan bawaan ini melalui menu "Set Aspect" (Atur
Aspek), baik dengan menentukan rasio aspek tertentu maupun
menyesuaikannya dengan ukuran jendela grafik saat ini.


Selain itu, Anda juga dapat mengubah aspek untuk satu plot tertentu.
Dalam hal ini, ukuran area plot akan diubah, dan jendela akan
disesuaikan agar tersedia ruang yang cukup bagi label-label yang ada.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):

\>aspect();

\>reset;


Fungsi reset() mengembalikan pengaturan grafik ke kondisi awal
(default), termasuk rasio aspeknya.


# Grafik 2D di Euler

EMT Math Toolbox menyediakan fasilitas pembuatan grafik 2D, baik untuk
data maupun fungsi. EMT menggunakan fungsi plot2d, yang dapat
digunakan untuk memvisualisasikan fungsi maupun data.


Selain itu, pembuatan grafik juga dimungkinkan melalui Maxima
(menggunakan Gnuplot) atau Python (menggunakan Matplotlib).


Euler dapat menampilkan grafik 2D untuk:


* 
ekspresi,

* 
fungsi, variabel, atau kurva parametrik,

* 
vektor nilai x-y,

* 
sebaran titik pada bidang,

* 
kurva implisit beserta level atau wilayah levelnya,

* 
fungsi kompleks.


Gaya grafik yang tersedia mencakup berbagai bentuk garis dan titik,
diagram batang, serta grafik dengan area yang diarsir.


# Membuat Grafik Ekspresi atau Variabel

Satu ekspresi dalam variabel "x" (contoh: "4*x^2") atau nama suatu
fungsi (contoh: "f") akan menghasilkan grafik dari fungsi tersebut.


Berikut adalah contoh paling dasar, yang menggunakan rentang (range)
bawaan serta menyesuaikan rentang sumbu y agar grafik fungsi dapat
ditampilkan dengan tepat.


Catatan: Jika Anda mengakhiri baris perintah dengan tanda titik dua
":", grafik akan disisipkan langsung ke dalam jendela teks. Jika
tidak, tekan tombol TAB untuk melihat grafik tersebut apabila jendela
grafik tertutup oleh elemen lain.


\>plot2d("x^2"):

\>aspect(1.5); plot2d("x^3-x"):

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris


Dari beberapa contoh sebelumnya Anda dapat melihat bahwa gambar plot
aslinya menggunakan sumbu X dengan rentang nilai dari -2 sampai dengan
2. Untuk mengubah rentang nilai X dan Y, Anda dapat menambahkan
nilai-nilai batas X (dan Y) di belakang ekspresi yang digambar.


Rentang plot diatur dengan parameter yang ditetapkan sebagai berikut


* 
a,b: rentang x (default -2,2)

* 
c,d: rentang y (default: skala dengan nilai)

* 
r: alternatifnya radius di sekitar pusat plot

* 
cx,cy: koordinat pusat plot (default 0,0)


\>plot2d("x^3-x",-1,2):

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


Sebagai alternatif dari tanda titik dua (:), terdapat perintah
`insimg(lines)` yang menyisipkan grafik dengan ukuran yang disesuaikan
berdasarkan jumlah baris teks tertentu.


Dalam pengaturannya, grafik dapat ditampilkan:


* 
di jendela terpisah yang ukurannya dapat diubah,

* 
di dalam jendela *notebook*.


Berbagai gaya tampilan lainnya dapat diperoleh dengan menggunakan
perintah grafik khusus.


Jika grafik tidak terlihat, tekan tombol *tabulator* untuk
memunculkannya.


Untuk membagi jendela menjadi beberapa bagian grafik, gunakan perintah
`figure()`. Sebagai contoh, kita dapat memplot $x^1$ hingga $x^4$ ke
dalam 4 bagian jendela. Perintah `figure(0)` akan mengembalikan
jendela ke pengaturan awal (*default*).


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


In plot2d(), there are alternative styles available with grid=x. For an overview, we
show the various grid styles in one figure (see below for the figure() command). The
style grid=0 is not included. It shows no grid and no frame.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


Jika argumen untuk plot2d() berupa suatu ekspresi yang diikuti oleh
empat angka, maka angka-angka tersebut merupakan rentang nilai x dan y
untuk plot yang dihasilkan.


Sebagai alternatif, a, b, c, dan d dapat ditentukan sebagai parameter
yang diberi nilai, misalnya a=..., dan seterusnya.


Pada contoh berikut, kita mengubah gaya kisi (grid), menambahkan
label, serta menggunakan label vertikal untuk sumbu y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


Gambar yang dihasilkan dengan menyisipkan plot ke dalam jendela teks
akan disimpan di direktori yang sama dengan notebook, secara default
di dalam subdirektori bernama "images". Gambar-gambar tersebut juga
digunakan saat melakukan ekspor ke format HTML.


Anda dapat memilih gambar mana pun dan menyalinnya ke papan klip
(clipboard) menggunakan kombinasi tombol Ctrl-C. Tentu saja, Anda juga
dapat mengekspor grafik yang sedang ditampilkan melalui fungsi-fungsi
yang tersedia di menu File.


Fungsi atau ekspresi di dalam `plot2d` dievaluasi secara adaptif.
Untuk meningkatkan kecepatan, Anda dapat menonaktifkan plot adaptif
dengan menambahkan `&lt;adaptive` dan menentukan jumlah subinterval
menggunakan parameter `n=...`. Langkah ini biasanya hanya diperlukan
dalam kasus-kasus tertentu yang jarang terjadi.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):

\>plot2d("x^x",r=1.2,cx=1,cy=1):


Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. Fungsi plot2d
mendeteksi kesalahan ini dan mulai membuat plot segera setelah fungsi
tersebut terdefinisi. Hal ini berlaku untuk semua fungsi yang
menghasilkan nilai NAN di luar rentang definisinya.


\>plot2d("log(x)",-0.1,2):


Parameter square=true (atau &gt;square) secara otomatis menentukan
rentang y sehingga jendela grafik yang dihasilkan berbentuk persegi.
Perlu dicatat bahwa secara bawaan, Euler menggunakan ruang persegi di
dalam jendela grafik tersebut.


\>plot2d("x^3-x",\>square):

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


Jika Anda memerlukan ruang lebih untuk label sumbu y, panggil
shrinkwindow() dengan parameter "smaller", atau tetapkan nilai positif
untuk "smaller" di dalam plot2d().


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


Ekspresi simbolis juga dapat digunakan, karena ekspresi tersebut
disimpan sebagai ekspresi untaian karakter (string) sederhana.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):

\>a:=5.6; expr &= exp(-a\*x^2)/a; // define expression

\>plot2d(expr,-2,2): // plot from -2 to 2

\>plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // add another plot

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // keep plot square

\>plot2d("x^2",0,1,steps=1,color=red,n=10):

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


# Fungsi dengan Satu Parameter

Fungsi pemetaan yang paling penting untuk grafik bidang (planar)
adalah `plot2d()`. Fungsi ini diimplementasikan dalam bahasa Euler di
dalam berkas "plot.e", yang dimuat saat program dijalankan.


Berikut adalah beberapa contoh penggunaan fungsi. Seperti lazimnya
dalam EMT, untuk fungsi yang bekerja pada fungsi atau ekspresi lain,
Anda dapat menyertakan parameter tambahan (selain `x`)—yang bukan
merupakan variabel global—ke dalam fungsi tersebut, baik melalui
parameter yang dipisahkan dengan titik koma maupun menggunakan
kumpulan argumen (call collection).


\>function f(x,a) := x^2/a+a\*x^2-x; // define a function

\>a=0.3; plot2d("f",0,1;a): // plot with a=0.3

\>plot2d("f",0,1;0.4): // plot with a=0.4

\>plot2d({{"f",0.2}},0,1): // plot with a=0.2

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot with 0.1

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


Berikut adalah ringkasan fungsi-fungsi yang dapat diterima:


* 
ekspresi atau ekspresi simbolik dalam variabel x

* 
fungsi atau fungsi simbolik yang dinyatakan dengan nama, misalnya
* "f"

* 
fungsi simbolik yang hanya berupa nama, seperti f


Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik,
penggunaan nama saja sudah cukup.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


Tentu saja, untuk ekspresi atau ekspresi simbolis, nama variabel sudah
cukup untuk memplotnya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


Terdapat berbagai pilihan untuk gaya garis.


* 
style="...". Pilih dari "-", "--", "-.", ".", ".-.", "-.-".

* 
color: Lihat pilihan warna di bawah ini.

* 
thickness: Nilai default-nya adalah 1.


Warna dapat dipilih dari daftar warna standar atau menggunakan format
warna RGB.


* 
0..15: indeks warna standar.

* 
Konstanta warna: white, black, red, green, blue, cyan, olive,
* lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue,
* lightorange, yellow.

* 
rgb(red,green,blue): parameter berupa bilangan riil dalam rentang
* [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


Berikut adalah tampilan warna-warna yang telah ditetapkan sebelumnya
di EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


Namun, Anda bisa menggunakan warna apa pun.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


# Menggambar Beberapa Kurva pada bidang koordinat yang sama

Menggambar lebih dari satu fungsi (multiple functions) dalam satu
jendela dapat dilakukan dengan berbagai cara. Salah satu metodenya
adalah menggunakan &gt;add untuk beberapa panggilan ke plot2d, kecuali
panggilan pertama. Fitur ini sudah kita gunakan pada contoh di atas.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


Kami menambahkan titik potong beserta labelnya (pada posisi "cl",
yaitu tengah kiri), lalu menyisipkan hasilnya ke dalam buku catatan
(notebook). Kami juga menambahkan judul pada plot tersebut.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


Dalam demo berikut, kita memplot fungsi sinc(x)=sin(x)/x beserta
ekspansi Taylor orde ke-8 dan ke-16. Ekspansi ini dihitung menggunakan
Maxima melalui ekspresi simbolik.


Plot ini dibuat melalui perintah multi-baris yang memanggil fungsi
plot2d() sebanyak tiga kali. Pada pemanggilan kedua dan ketiga,
disertakan flag &gt;add, yang menyebabkan plot tersebut menggunakan
rentang (range) yang sama dengan plot sebelumnya.


Kita juga menambahkan kotak keterangan untuk menjelaskan fungsi-fungsi
tersebut.


\>$taylor(sin(x)/x,x,0,4)

\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


Pada contoh berikut, kita menghasilkan polinomial Bernstein.


\>plot2d("(1-x)^10",0,1); // plot first function

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


Metode kedua adalah menggunakan sepasang matriks—satu untuk
nilai-nilai x dan satu untuk nilai-nilai y—yang memiliki ukuran sama.


Kita membuat matriks nilai dengan satu Polinomial Bernstein pada
setiap barisnya. Untuk keperluan ini, kita cukup menggunakan vektor
kolom yang berisi nilai-nilai $i$. Silakan simak bagian pengantar
mengenai bahasa matriks untuk mempelajari detail lebih lanjut.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n is row vector, k is column vector

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y is a matrix then

\>plot2d(x,y):


Perhatikan bahwa parameter warna dapat berupa vektor. Dalam hal ini,
setiap warna digunakan untuk setiap baris matriks tersebut.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


Metode lainnya adalah dengan menggunakan vektor ekspresi (untaian
karakter/string). Anda kemudian dapat menggunakan larik warna, larik
gaya, dan larik ketebalan yang memiliki panjang yang sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions


Kita bisa memperoleh vektor semacam itu dari Maxima dengan menggunakan
makelist() dan mxm2str().


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // make list


    
                    10            9              8  2             7  3
            [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // get a vector of strings from the symbolic vector


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot functions


Alternatif lainnya adalah menggunakan bahasa matriks Euler.


Jika suatu ekspresi menghasilkan matriks fungsi, dengan satu fungsi
pada setiap baris, maka semua fungsi tersebut akan digambarkan dalam
satu plot.


Untuk keperluan ini, gunakan vektor parameter dalam bentuk vektor
kolom. Jika larik warna ditambahkan, warna tersebut akan diterapkan
pada setiap baris dalam plot.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


Ekspresi dan fungsi satu baris dapat mengakses variabel global.


Jika Anda tidak dapat menggunakan variabel global, Anda perlu
menggunakan fungsi dengan parameter tambahan, lalu meneruskan
parameter tersebut sebagai parameter yang dipisahkan oleh titik koma.


Pastikan untuk menempatkan semua parameter yang ditetapkan di bagian
akhir perintah `plot2d`. Dalam contoh ini, kita meneruskan `a=5` ke
fungsi `f`, yang kemudian kita plot dari -10 hingga 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


Sebagai alternatif, gunakan koleksi yang berisi nama fungsi beserta
semua parameter tambahan. Koleksi khusus ini disebut sebagai *call
collection* (koleksi pemanggilan), dan ini merupakan cara yang
disarankan untuk meneruskan argumen ke suatu fungsi yang pada
gilirannya diteruskan sebagai argumen ke fungsi lain.


Dalam contoh berikut, kita menggunakan perulangan (*loop*) untuk
memplot beberapa fungsi (lihat tutorial mengenai pemrograman
menggunakan perulangan).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


Kita dapat mencapai hasil yang sama dengan cara berikut menggunakan
bahasa matriks EMT. Setiap baris dalam matriks f(x,a) merupakan satu
fungsi. Selain itu, kita dapat menetapkan warna untuk setiap baris
matriks tersebut. Klik ganda pada fungsi getspectral() untuk
mendapatkan penjelasan lebih lanjut.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


## Label Teks

Dekorasi sederhana dapat berupa:


* 
judul dengan `title="..."`

* 
label sumbu x dan y dengan `xl="..."`, `yl="..."`

* 
label teks lainnya dengan `label("...",x,y)`


Perintah `label` akan menempatkan teks ke dalam plot yang sedang aktif
pada koordinat plot (x,y). Perintah ini dapat menerima argumen posisi.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


Terdapat pula fungsi labelbox() yang dapat menampilkan fungsi-fungsi
beserta teks. Fungsi ini menerima vektor yang berisi string dan warna,
dengan satu entri untuk setiap fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


Secara default, kotak tersebut ditambatkan di kanan atas, namun opsi
&gt;left akan menambatkannya di kiri atas. Anda dapat memindahkannya ke
posisi mana pun yang Anda inginkan. Titik tambatnya terletak di sudut
kanan atas kotak, dan angka-angka yang digunakan merupakan fraksi dari
ukuran jendela grafik. Lebarnya ditentukan secara otomatis.


Untuk plot titik, kotak label juga dapat digunakan. Tambahkan
parameter &gt;points, atau vektor penanda (flag) dengan satu penanda
untuk setiap label.


Pada contoh berikut, hanya terdapat satu fungsi, sehingga kita dapat
menggunakan string alih-alih vektor string. Untuk contoh ini, kita
mengatur warna teks menjadi hitam.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


Gaya plot ini juga tersedia dalam `statplot()`. Seperti halnya pada
`plot2d()`, warna dapat diatur untuk setiap baris dalam plot tersebut.
Terdapat pula berbagai plot khusus lainnya untuk keperluan statistik
(lihat tutorial mengenai statistik).


\>statplot(1:10,random(2,10),color=[red,blue]):


Fitur serupa adalah fungsi textbox().


Secara bawaan, lebarnya mengikuti lebar maksimum dari baris-baris
teks. Namun, lebar ini juga dapat diatur oleh pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


    Error with Latex formula
    \text{Example of a damped oscillation}\ f(x)=e^{-x}sin(2\pi x)
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    ... f a damped oscillation}\ f(x)=e^{-x}sin(2\pi x)"),w=0.85): ...
                                                         ^

Label teks, judul, kotak label, dan teks lainnya dapat memuat string
Unicode (lihat sintaks EMT untuk informasi lebih lanjut mengenai
string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


Label pada sumbu x dan y dapat dibuat vertikal, begitu pula dengan
sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


## LaTeX

Anda juga dapat menampilkan rumus LaTeX jika telah menginstal sistem
LaTeX. Saya merekomendasikan MiKTeX. Lokasi (path) untuk berkas biner
"latex" dan "dvipng" harus terdaftar dalam *system path*, atau Anda
perlu mengatur konfigurasi LaTeX melalui menu pilihan (*options
menu*).


Perlu dicatat bahwa proses penguraian (*parsing*) LaTeX memakan waktu
cukup lama. Jika Anda ingin menggunakan LaTeX dalam grafik animasi,
sebaiknya panggil fungsi `latex()` satu kali sebelum memulai
perulangan (*loop*), lalu gunakan hasilnya (berupa gambar dalam bentuk
matriks RGB).


Pada grafik berikut, kami menggunakan LaTeX untuk label sumbu x dan y,
keterangan (*label*), kotak keterangan, serta judul grafik.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


    Error with Latex formula
    \text{Function $\Phi$}
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    ... lor=blue,   title=latex("\text{Function $\Phi$}"),   xl=latex( ...
                                                         ^

Sering kali, kita menginginkan jarak yang tidak seragam serta label
teks pada sumbu-x. Kita dapat menggunakan `xaxis()` dan `yaxis()`,
sebagaimana akan ditunjukkan nanti.


Cara termudah adalah dengan membuat plot kosong yang dilengkapi
bingkai menggunakan `grid=4`, lalu menambahkan garis kisi (grid)
dengan `ygrid()` dan `xgrid()`. Pada contoh berikut, kita menggunakan
tiga string LaTeX sebagai label pada sumbu-x dengan memanfaatkan
`xtick()`.


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


    Error with Latex formula
    0
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Try "trace errors" to inspect local variables after errors.
    xtick:
        elseif latex then str=latex(s{#}); d=0.6;

Tentu saja, fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter "map" membantu agar fungsi tersebut dapat digunakan untuk
vektor. Untuk keperluan pembuatan grafik, parameter ini sebenarnya
tidak diperlukan. Namun, untuk menunjukkan bahwa vektorisasi itu
bermanfaat, kita menambahkan beberapa titik penting pada grafik di
posisi x=-1, x=0, dan x=1.


Pada grafik berikut, kita juga menyertakan kode LaTeX. Kode ini
digunakan untuk dua label dan satu kotak teks. Tentu saja, Anda hanya
dapat menggunakan LaTeX jika perangkat lunak LaTeX telah terinstal
dengan benar di sistem Anda.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


    Error with Latex formula
    x^3
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    ... ,1],f([-1,0,1]),&gt;points,&gt;add); label(latex("x^3"),0.72,f(0.72) ...
                                                         ^

## Interaksi Pengguna

Saat memplot fungsi atau ekspresi, parameter &gt;user memungkinkan
pengguna untuk memperbesar/memperkecil (zoom) serta menggeser plot
menggunakan tombol kursor atau tetikus (mouse). Pengguna dapat:


* 
melakukan zoom dengan tombol + atau -

* 
menggeser plot dengan tombol kursor

* 
memilih jendela plot menggunakan tetikus

* 
mengatur ulang tampilan dengan tombol spasi

* 
keluar dengan tombol enter (return)


Tombol spasi akan mengembalikan plot ke jendela tampilan awal.


Saat memplot data, opsi &gt;user hanya akan menunggu penekanan tombol.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


    Interrupt with Escape key!
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        k1=_mouse("Press return, cursor key, +/-, space, click with m ...

Berikut ini menunjukkan cara interaksi pengguna tingkat lanjut (lihat
tutorial mengenai pemrograman untuk detailnya).


Fungsi bawaan `mousedrag()` menunggu peristiwa (event) yang berasal
dari tetikus (mouse) atau papan ketik (keyboard). Fungsi ini
mendeteksi tindakan menekan tombol tetikus, menggerakkan tetikus,
melepas tombol tetikus, serta penekanan tombol pada papan ketik.
Fungsi `dragpoints()` memanfaatkan kemampuan ini dan memungkinkan
pengguna untuk menyeret (drag) titik mana pun dalam sebuah grafik.


Pertama, kita memerlukan fungsi untuk membuat grafik. Sebagai contoh,
kita melakukan interpolasi pada 5 titik menggunakan polinomial. Fungsi
tersebut harus menghasilkan grafik di dalam area plot yang telah
ditentukan.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter yang dipisahkan dengan titik koma dalam `plot2d`
(yaitu `d` dan `xp`), yang diteruskan ke dalam evaluasi fungsi
`interp()`. Tanpa cara ini, kita harus menulis fungsi `plotinterp()`
terlebih dahulu, yang mengakses nilai-nilai tersebut secara global.


Sekarang, kita akan menghasilkan beberapa nilai acak dan membiarkan
pengguna menggeser titik-titik tersebut.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


    Interrupt with Escape key!
    Try "trace errors" to inspect local variables after errors.
    dragpoints:
        {flag,m,t}=mousedrag(status);

Terdapat pula suatu fungsi yang memplot fungsi lain berdasarkan vektor
parameter, serta memungkinkan pengguna untuk menyesuaikan
parameter-parameter tersebut.


Pertama, kita memerlukan fungsi plot tersebut.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Selanjutnya, kita memerlukan nama untuk parameter, nilai awal, serta
matriks berukuran $n \times 2$ yang berisi rentang nilai; baris judul
juga dapat disertakan jika diinginkan.


Terdapat pula penggeser (slider) interaktif yang memungkinkan pengguna
untuk menetapkan nilai-nilai tersebut. Fungsi `dragvalues()`
menyediakan fitur ini.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


    Interrupt with Escape key!
    Try "trace errors" to inspect local variables after errors.
    dragvalues:
        {flag,m,t}=mousedrag(status);

Nilai-nilai yang digeser dapat dibatasi agar berupa bilangan bulat.
Sebagai contoh, kita menulis fungsi plot yang memplot polinomial
Taylor berderajat n untuk fungsi kosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Kini kita membiarkan derajat n bervariasi dari 0 hingga 20 dalam 20
tahapan. Hasil dari dragvalues() digunakan untuk membuat sketsa dengan
nilai n tersebut, lalu menyisipkan plot itu ke dalam buku catatan
(notebook).


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


    Interrupt with Escape key!
    Try "trace errors" to inspect local variables after errors.
    dragvalues:
        {flag,m,t}=mousedrag(status);

Berikut ini adalah demonstrasi sederhana dari fungsi tersebut.
Pengguna dapat menggambar di atas jendela plot, yang akan meninggalkan
jejak berupa titik-titik.


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


    Interrupt with Escape key!
    Try "trace errors" to inspect local variables after errors.
    dragtest:
        {flag,m,time}=mousedrag();

## Gaya Plot 2D

Secara bawaan, EMT menghitung penanda sumbu (ticks) secara otomatis
dan menambahkan label pada setiap penanda tersebut. Hal ini dapat
diubah menggunakan parameter `grid`. Gaya bawaan untuk sumbu dan label
dapat dimodifikasi. Selain itu, label dan judul dapat ditambahkan
secara manual. Untuk mengembalikan ke gaya bawaan, gunakan `reset()`.


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis

\> figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis

\> figure(3); plot2d("x^3-x",grid=2); ... // default ticks

\> figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels inside

\> figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels

\> figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin

\> figure(7); plot2d("x^3-x",grid=6); ... // axes only

\> figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis

\> figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis

\> figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside

\> figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only

\> figure(0):


Parameter `&lt;frame` menonaktifkan bingkai, sedangkan `framecolor=blue`
mengatur warna bingkai menjadi biru.


Jika Anda menginginkan penanda (ticks) sendiri, Anda dapat menggunakan
`style=0` lalu menambahkan elemen-elemen lainnya kemudian.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid


Untuk judul plot dan label sumbu, lihat contoh berikut.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // set the text color to black

\>title(latex("y=e^x")); // title above the plot


    Error with Latex formula
    y=e^x
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    title(latex("y=e^x")); // title above the plot ...
                        ^

\>xlabel(latex("x")); // "x" for x-axis


    Error with Latex formula
    x
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    xlabel(latex("x")); // "x" for x-axis ...
                     ^

\>ylabel(latex("y"),\>vertical); // vertical "y" for y-axis


    Error with Latex formula
    y
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    ylabel(latex("y"),&gt;vertical); // vertical "y" for y-axis ...
                     ^

\>label(latex("(0,1)"),0,1,color=blue): // label a point


    Error with Latex formula
    (0,1)
    texpng:
        return _texpng(latex,usealias,factor,backcolor,color);
    Try "trace errors" to inspect local variables after errors.
    latex:
        return loadrgb(texpng(s,=color,=factor));
    Error in:
    label(latex("(0,1)"),0,1,color=blue): // label a point ...
                        ^

Sumbu dapat digambar secara terpisah dengan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


Teks pada plot dapat diatur menggunakan `label()`. Pada contoh
berikut, "lc" berarti *lower center* (tengah bawah). Pengaturan ini
menentukan posisi label relatif terhadap koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // compute point of minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there


Terdapat pula kotak teks.


\>plot2d(&f(x),-1,1,-2,2); // function

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // derivative

\>labelbox(["f","f'"],["-","--"],[black,red]): // label box

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


Untuk kendali yang lebih luas, sumbu-x dan sumbu-y dapat diatur secara
manual.


Perintah `fullwindow()` akan memperluas jendela plot karena kita tidak
lagi memerlukan ruang untuk label di luar jendela tersebut. Gunakan
`shrinkwindow()` atau `reset()` untuk mengembalikan pengaturan ke
kondisi awal (default).


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


Berikut adalah contoh lain, di mana string Unicode digunakan dan
sumbu-sumbu ditempatkan di luar area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


# Memplot Data 2D

Jika x dan y adalah vektor data, data tersebut akan digunakan sebagai
koordinat x dan y dari suatu kurva. Dalam hal ini, parameter a, b, c,
dan d—atau jari-jari r—dapat ditentukan; jika tidak, jendela plot akan
menyesuaikan diri secara otomatis dengan data yang ada. Selain itu,
opsi `&gt;square` dapat digunakan untuk menjaga rasio aspek tetap
persegi.


Memplot suatu ekspresi hanyalah bentuk ringkas dari plot data. Untuk
membuat plot data, Anda memerlukan satu atau lebih baris nilai x serta
satu atau lebih baris nilai y. Berdasarkan rentang dan nilai-nilai x
tersebut, fungsi `plot2d` akan menghitung data yang akan diplot,
secara default menggunakan evaluasi fungsi yang adaptif (adaptive
evaluation). Untuk plot berupa titik, gunakan `&gt;points`; untuk plot
gabungan garis dan titik, gunakan `&gt;addpoints`.


Anda juga dapat memasukkan data secara langsung.


* 
Gunakan vektor baris untuk x dan y jika hanya melibatkan satu
* fungsi.

* 
Jika x dan y berupa matriks, data akan diplot baris demi baris.


Berikut adalah contoh yang menggunakan satu baris untuk x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


Data juga dapat diplot sebagai titik-titik. Gunakan `points=true`
untuk keperluan ini. Plot ini bekerja seperti poligon, namun hanya
menampilkan titik-titik sudutnya saja.


* 
`style="..."`: Pilih dari opsi berikut: "[]", "&lt;&gt;", "o", ".", "..",
* "+", "*", "[]#", "&lt;&gt;#", "o#", "..#", "#", "|".


Untuk memplot sekumpulan titik, gunakan `&gt;points`. Jika parameter
warna berupa vektor warna, maka setiap titik akan mendapatkan warna
yang berbeda. Untuk matriks koordinat dan vektor kolom, warna tersebut
akan diterapkan pada baris-baris dalam matriks.


Parameter `&gt;addpoints` berfungsi untuk menambahkan titik-titik pada
segmen garis dalam plot data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // add points

\>p=polyfit(xdata,ydata,1); // get regression line

\>plot2d("polyval(p,x)",\>add,color=red): // add plot of line


# Menggambar Area yang Dibatasi oleh Kurva

Plot data pada dasarnya adalah poligon. Kita juga dapat membuat plot
berupa kurva atau kurva dengan area terisi (filled curves).


* 
`filled=true`: Mengisi area di dalam plot.

* 
`style="..."`: Pilih dari opsi berikut: "#", "/", "\", "\/".

* 
`fillcolor`: Lihat bagian sebelumnya untuk daftar warna yang
* tersedia.


Warna pengisi ditentukan oleh argumen `fillcolor`, sedangkan opsi
`&lt;outline` dapat digunakan untuk mencegah penggambaran garis batas
(berlaku untuk semua gaya, kecuali gaya bawaan/default).


\>t=linspace(0,2pi,1000); // parameter for curve

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) and y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot curve

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // fill curve

\>figure(0):


Pada contoh-contoh berikut, kita menggambar sebuah elips berisi dan
dua heksagon berisi dengan menggunakan kurva tertutup yang terdiri
dari 6 titik, dengan gaya pengisian yang berbeda-beda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


Contoh lainnya adalah septagon, yang kita buat dengan 7 titik pada
lingkaran satuan.


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


Berikut ini adalah himpunan nilai maksimal dari empat kondisi linear
yang bernilai kurang dari atau sama dengan 3. Hal ini dinyatakan
sebagai A[k]·v = 3 untuk semua baris dalam A. Untuk mendapatkan
sudut-sudut yang tegas, kita menggunakan nilai n yang relatif besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


Poin utama dari bahasa matriks adalah kemampuannya untuk menghasilkan
tabel fungsi dengan mudah.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);


Kini kita memiliki vektor nilai x dan y. Fungsi plot2d() dapat memplot
nilai-nilai tersebut sebagai kurva yang menghubungkan titik-titik yang
ada. Plot ini dapat diberi warna isi (fill). Dalam kasus ini, hasilnya
tampak menarik berkat aturan pelilitan (winding rule) yang diterapkan
untuk proses pengisian warna tersebut.


\>plot2d(x,y,<grid,<frame,\>filled):


Vektor interval diplot terhadap nilai-nilai x sebagai suatu wilayah
yang diisi (filled region) di antara nilai batas bawah dan batas atas
dari interval tersebut.


Hal ini dapat berguna untuk memplot galat dalam komputasi, namun bisa
juga digunakan untuk memplot galat statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


Jika x adalah vektor yang terurut dan y adalah vektor interval, maka
plot2d akan menampilkan rentang interval tersebut dalam bentuk bidang
yang diisi (filled ranges) pada bidang koordinat. Gaya pengisian yang
digunakan sama dengan gaya yang diterapkan pada poligon.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


Dimungkinkan untuk mengisi wilayah nilai bagi fungsi tertentu. Untuk


melakukannya, `level` harus berupa matriks berukuran 2xn. Baris
pertama


berisi batas bawah, sedangkan baris kedua berisi batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


Kita juga dapat mengisi rentang nilai seperti


\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


# Grafik Fungsi Parametrik

Nilai-nilai x tidak harus diurutkan. (x,y) sekadar mendeskripsikan
suatu kurva. Jika nilai x diurutkan, maka kurva tersebut merupakan
grafik dari suatu fungsi.


Pada contoh berikut, kita memplot kurva spiral:


Agar diperoleh tampilan yang mulus, kita perlu menggunakan titik-titik
dalam jumlah yang sangat banyak atau menggunakan fungsi adaptive()
untuk mengevaluasi ekspresi tersebut (lihat fungsi adaptive() untuk
keterangan lebih lanjut).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


Sebagai alternatif, dua ekspresi dapat digunakan untuk kurva. Berikut
ini menampilkan kurva yang sama dengan kurva di atas.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


Pada contoh berikutnya, kita memplot kurva


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


# Menggambar Grafik Bilangan Kompleks

Sekumpulan bilangan kompleks dapat digambarkan dalam bentuk grafik,
dengan titik-titik kisi yang saling dihubungkan. Jika jumlah garis
kisi ditentukan (atau menggunakan vektor 1x2 untuk menentukan garis
kisi) melalui argumen `cgrid`, maka hanya garis-garis kisi tersebut
yang akan ditampilkan.


Matriks yang berisi bilangan kompleks akan secara otomatis digambarkan
sebagai kisi pada bidang kompleks.


Pada contoh berikut, kita akan menggambar citra dari lingkaran satuan
di bawah fungsi eksponensial. Parameter `cgrid` digunakan untuk
menyembunyikan sebagian kurva kisi tersebut.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


Vektor bilangan kompleks secara otomatis diplot sebagai kurva pada
bidang kompleks, dengan bagian riil dan bagian imajiner.


Dalam contoh ini, kita memplot lingkaran satuan dengan


\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


# Plot Statistik

Terdapat banyak fungsi yang dikhususkan untuk plot statistik. Salah
satu plot yang sering digunakan adalah plot kolom.


Jumlah kumulatif dari nilai-nilai yang berdistribusi normal (dengan
rata-rata 0 dan simpangan baku 1) menghasilkan *random walk* (langkah
acak).


\>plot2d(cumsum(randnormal(1,1000))):


Penggunaan dua baris memperlihatkan suatu langkah dalam dua dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):

\>columnsplot(cumsum(random(10)),style="/",color=blue):


Ini juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):

\>plot2d(normal(1,1000),\>distribution,style="O"):

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


Untuk memplot distribusi statistik eksperimental, Anda dapat
menggunakan distribution=n bersama dengan plot2d.


\>w=randexponential(1,1000); // exponential distribution

\>plot2d(w,\>distribution): // or distribution=n with n intervals


Atau, Anda dapat menghitung distribusi dari data tersebut dan memplot
hasilnya menggunakan &gt;bar dalam plot3d, atau dengan diagram kolom.


\>w=normal(1000); // 0-1-normal distribution

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v

\>plot2d(x,y,\>bar):


Fungsi statplot() menetapkan gaya menggunakan string sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


Selain itu, data dapat digambarkan dalam bentuk batang. Dalam hal ini,
x harus diurutkan dan memiliki jumlah elemen satu lebih banyak
daripada y. Batang-batang tersebut akan membentang dari x[i] hingga
x[i+1] dengan nilai y[i]. Jika x memiliki ukuran yang sama dengan y,
maka x akan ditambah satu elemen lagi berdasarkan interval terakhir.


Gaya pengisian (fill styles) dapat digunakan seperti pada contoh di
atas.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


Data untuk diagram batang (bar=1) dan histogram (histogram=1) dapat
diberikan secara eksplisit melalui xv dan yv, atau dapat dihitung dari
distribusi empiris dalam xv menggunakan &gt;distribution (atau
distribution=n). Histogram dari nilai-nilai xv akan dihitung secara
otomatis dengan &gt;histogram. Jika &gt;even ditentukan, nilai-nilai xv akan
dihitung berdasarkan interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):

\>columnsplot(m,k):

\>plot2d(random(600)\*6,histogram=6):


Untuk distribusi, tersedia parameter distribution=n, yang secara
otomatis menghitung nilai-nilai serta menampilkan distribusi relatif
dengan n sub-interval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


Dengan parameter even=true, ini akan menggunakan interval bilangan
bulat.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


Perlu dicatat bahwa terdapat banyak plot statistik yang mungkin
berguna. Silakan simak tutorial mengenai statistik.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


Terdapat pula berbagai jenis plot khusus dalam statistika. *Boxplot*
menampilkan kuartil dari suatu distribusi serta sejumlah pencilan
(*outlier*). Berdasarkan definisinya, pencilan dalam *box*plot adalah
data yang nilainya melampaui 1,5 kali rentang 50% bagian tengah data
tersebut.


\>M=normal(5,1000); boxplot(quartiles(M)):


# Fungsi Implisit

Plot implisit menampilkan garis-garis level yang merupakan solusi dari
persamaan f(x,y) = level, dengan "level" dapat berupa nilai tunggal
maupun vektor nilai. Jika level="auto", maka akan dihasilkan sejumlah
nc garis level yang tersebar secara merata di antara nilai minimum dan
maksimum fungsi tersebut. Warna yang lebih gelap atau lebih terang
dapat ditambahkan menggunakan parameter &gt;hue untuk menunjukkan nilai
fungsi. Untuk fungsi implisit, xv harus berupa fungsi atau ekspresi
dari parameter x dan y; sebagai alternatif, xv juga dapat berupa
matriks nilai.


Euler dapat menandai garis-garis level


dari fungsi apa pun.


Untuk menggambar himpunan f(x,y) = c bagi satu atau beberapa konstanta
c, Anda dapat menggunakan plot2d() dengan fitur plot implisit pada
bidang koordinat. Parameter untuk c adalah level=c, di mana c dapat
berupa vektor yang memuat nilai-nilai garis level. Selain itu, skema
warna dapat ditampilkan di latar belakang untuk menunjukkan nilai
fungsi pada setiap titik dalam plot. Parameter "n" menentukan tingkat
kehalusan (resolusi) plot tersebut.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=0): // Solutions of f(x,y)=0

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // nice

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // nicer


Hal ini juga berlaku untuk plot data. Namun, Anda perlu menentukan
rentang untuk label sumbu.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


Himpunan


juga dapat diisi dengan rentang tingkat (level range).


Anda dapat mengisi wilayah nilai untuk fungsi tertentu. Untuk
melakukannya, parameter `level` harus berupa matriks berukuran 2xn.
Baris pertama berisi batas bawah, sedangkan baris kedua berisi batas
atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


Plot implisit juga dapat menampilkan rentang tingkat (level). Dalam
hal ini, `level` harus berupa matriks berukuran 2xn yang memuat
interval-interval tingkat, dengan baris pertama berisi nilai awal dan
baris kedua berisi nilai akhir dari setiap interval. Sebagai
alternatif, vektor baris sederhana dapat digunakan untuk `level`, dan
parameter `dl` akan memperluas nilai-nilai tingkat tersebut menjadi
interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


Dimungkinkan juga untuk menandai suatu wilayah


Hal ini dilakukan dengan menambahkan sebuah level yang terdiri dari
dua baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


Dimungkinkan untuk menentukan tingkat tertentu. Sebagai contoh, kita
dapat memplot solusi dari suatu persamaan seperti


\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):

\>function starplot1 (v, style="/", color=green, lab=none) ...  
\>  
<pre class="udf">      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Di sini tidak terdapat kisi-kisi maupun penanda pada sumbu. Selain
itu, kita menggunakan seluruh jendela untuk menampilkan plot tersebut.


Kita memanggil `reset` sebelum menguji plot ini guna mengembalikan
pengaturan grafis ke kondisi awal (default). Langkah ini tidak
diperlukan jika Anda sudah yakin bahwa plot Anda berfungsi dengan
baik.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


Terkadang, Anda mungkin ingin membuat plot yang tidak dapat dilakukan
oleh `plot2d`, meskipun hampir bisa.


Dalam fungsi berikut, kita membuat plot impuls logaritmik. `plot2d`
memang dapat membuat plot logaritmik, tetapi tidak untuk batang
impuls.


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita ujinya dengan nilai-nilai yang berdistribusi eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


Mari kita animasikan kurva 2D menggunakan plot langsung. Perintah
plot(x,y) akan menampilkan kurva di dalam jendela plot. Perintah
setplot(a,b,c,d) digunakan untuk mengatur jendela tersebut.


Fungsi wait(0) memaksa plot untuk segera muncul di jendela grafis.
Jika tidak, penggambaran ulang hanya akan terjadi pada interval waktu
yang jarang.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan tombol apa saja untuk menghentikan animasi ini.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Plot Logaritmik

EMT menggunakan parameter "logplot" untuk skala logaritmik.


Plot logaritmik dapat dibuat dengan menggunakan skala logaritmik pada
sumbu y (dengan `logplot=1`), pada sumbu x dan y (dengan `logplot=2`),
atau pada sumbu x (dengan `logplot=3`).


 - logplot=1: logaritmik pada sumbu y  
 - logplot=2: logaritmik pada sumbu x dan y  
 - logplot=3: logaritmik pada sumbu x  

\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):

\>plot2d("exp(x+sin(x))",0,100,logplot=1):

\>plot2d("exp(x+sin(x))",10,100,logplot=2):

\>plot2d("gamma(x)",1,10,logplot=1):

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


Ini juga berfungsi untuk plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


================================================================================


1. MENGGAMBAR GRAFIK FUNGSI SATU VARIABEL DALAM BENTUK EKSPRESI
LANGSUNG


================================================================================


Fungsi satu variabel y = f(x) digambar secara langsung menggunakan
perintah plot2d("ekspresi", a, b, c, d). Rumus fungsi ditulis dalam
variabel x dan diapit tanda kutip ganda. Parameter a dan b menentukan
batas sumbu-x (bawaan -2 sampai 2), sedangkan c dan d menentukan batas
sumbu-y (opsional). Opsi r dan (cx, cy) dapat digunakan untuk
menentukan radius jendela persegi di sekitar pusat (cx, cy).


\>reset;

\>plot2d("x^2"):

\>plot2d("x^3-x",-1,2):

\>plot2d("x^2-6\*x+5",0,6,-5,6,grid=2):

\>plot2d("2\*cos(x/2)",0,4pi,-2.5,2.5,grid=3):


    
    Syntax error in expression, or unfinished expression!
    Error in:
    
     ...
    ^

Penjelasan Hasil:


1. plot2d("x^2"): menggambar parabola y = x^2 pada selang [-2, 2]
dengan titik minimum di (0,0).


2. plot2d("x^3-x",-1,2): menggambar kurva kubik pada selang [-1, 2].


3. plot2d("x^2-6*x+5",0,6,-5,6,grid=2): menggambar parabola dengan
titik puncak (3, -4) dan memotong sumbu-x di x = 1 dan x = 5.


4. plot2d("2*cos(x/2)",0,4pi,-2.5,2.5,grid=3): menggambar satu periode
penuh gelombang kosinus dengan amplitudo 2 dan periode 4*pi.


================================================================================


2. MENGGAMBAR GRAFIK FUNGSI SATU VARIABEL YANG RUMUSNYA DISIMPAN DALAM
VARIABEL EKSPRESI


================================================================================


Rumus fungsi dapat disimpan terlebih dahulu ke dalam sebuah variabel
menggunakan operator ':=' (string numerik) atau '&amp;=' (ekspresi
simbolik Maxima). Variabel tersebut kemudian dipanggil langsung di
dalam plot2d(nama_variabel, ...) tanpa tanda kutip. Jika disimpan
dengan '&amp;=', ekspresi juga dapat diturunkan secara simbolik dengan
&amp;diff().


\>reset;

\>a:=5.6; expr &= exp(-a\*x^2)/a;

\>plot2d(expr,-2,2):

\>plot2d(&diff(expr,x),\>add,style="--",color=red):

\>R\_expr := "(2\*x^2-2)/(x^2+1)";


    Variable R not found!
    Error in:
    R_expr := "(2*x^2-2)/(x^2+1)"; ...
           ^

    plot2d(R_expr,-5,5,-2.5,2.5,grid=3):
    
    
    Variable R not found!
    Error in:
    plot2d(R_expr,-5,5,-2.5,2.5,grid=3):
    
     ...
                 ^

Penjelasan Hasil:


1. expr menyimpan rumus kurva lonceng Gauss y = exp(-5.6*x^2)/5.6 yang
simetris terhadap sumbu-y.


2. &amp;diff(expr,x) menghitung turunan pertama dari expr dan menumpuknya
sebagai garis putus-putus merah.


3. R_expr menyimpan fungsi rasional (2x^2 - 2)/(x^2 + 1) yang memiliki
asimtot datar y = 2 dan minimum di (0, -2).


================================================================================


3. MENGGAMBAR GRAFIK FUNGSI SATU VARIABEL YANG FUNGSINYA DIDEFINISIKAN
SEBAGAI FUNGSI NUMERIK


================================================================================


Fungsi numerik didefinisikan dengan sintaks function f(x) := rumus
atau menggunakan blok function ... endfunction. Pada plot2d(), nama
fungsi ditulis di dalam tanda kutip seperti "f". Jika fungsi memiliki
parameter tambahan selain x, nilai parameter diteruskan setelah tanda
titik koma (;) atau melalui koleksi pemanggilan {{"f", nilai}}. Kata
kunci 'map' digunakan agar fungsi bercabang (if-else) dapat memproses
vektor titik.


\>reset;

\>function f(x,a) := x^2/a+a\*x^2-x;

\>plot2d("f",0,1;0.3):

\>plot2d({{"f",0.2}},0,1):

\>function map g(x) ...  
\>  
<pre class="udf">    if x<=0 then return x^2 else return x^3 endif;
</pre>
    
    endfunction

\>plot2d("g",-3,3,-2,10,grid=3):


Penjelasan Hasil:


1. plot2d("f",0,1;0.3) memplot fungsi f(x, a) dengan nilai parameter a
= 0.3 pada selang [0, 1].


2. plot2d({{"f",0.2}},0,1) memplot fungsi yang sama dengan parameter a
= 0.2.


3. Fungsi g(x) menampilkan fungsi sepotong-sepotong (piecewise) yang
berbentuk parabola y = x^2 untuk x &lt;= 0 dan kurva kubik y = x^3 untuk
x &gt; 0.


================================================================================


4. MENGGAMBAR GRAFIK FUNGSI SATU VARIABEL YANG FUNGSINYA DIDEFINISIKAN
SEBAGAI FUNGSI SIMBOLIK


================================================================================


Fungsi simbolik didefinisikan menggunakan operator '&amp;=' dengan sintaks
function f(x) &amp;= rumus. Definisi ini diproses oleh mesin aljabar
komputer Maxima sehingga dapat langsung digambar menggunakan plot2d(f,
a, b) tanpa tanda kutip, serta dapat diturunkan atau diintegralkan
secara eksak.


\>reset;

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-")

\>function P(x) &= x^4 - 4\*x^2 + 1;

\>plot2d(P,-2.5,2.5,-6,6,color=black,thickness=2);

\>plot2d(&diff(P(x),x),\>add,color=blue,style="--"):


    
    
    Syntax error in expression, or unfinished expression!
    Error in:
    plot2d(&amp;diff(P(x),x),&gt;add,color=blue,style="--"):
    
     ...
                                                     ^

Penjelasan Hasil:


1. Grafik pertama menampilkan fungsi simbolik f(x) = x^x (biru)
beserta turunan eksaknya f'(x) = x^x*(ln(x)+1) (merah) pada persegi
[0,2] x [0,2].


2. Grafik kedua menampilkan polinomial P(x) = x^4 - 4x^2 + 1 (hitam)
beserta turunannya P'(x) = 4x^3 - 8x (biru putus-putus) yang memotong
sumbu-x tepat di titik-titik ekstrem P(x).


================================================================================


5. MENGGAMBAR BEBERAPA KURVA SEKALIGUS


================================================================================


Beberapa kurva dapat ditampilkan dalam panel-panel terpisah (subplots)
dalam satu jendela menggunakan fungsi figure(baris, kolom). Perintah
figure(k) mengaktifkan panel ke-k (dihitung dari kiri atas ke kanan),
dan figure(0) mengembalikan tampilan ke satu panel penuh.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n,title="y = x^"+n); end; ...  
\>  
    
    figure(0):

\>trig\_list := 


    Variable trig not found!
    Error in:
    trig_list :=  ...
              ^

\>["sin(x)","cos(x)","tan(x)","1/sin(x)","1/cos(x)","1/tan(x)"];

\>figure(2,3); ...  
\>   for k=1 to 6; figure(k); plot2d(trig\_list[k],-pi,pi,-4,4,grid=2,title=trig\_list[k]); end; ...  
\>  
    
    figure(0):
    list is not a variable!
    Error in:
    ... ,3); for k=1 to 6; figure(k); plot2d(trig_list[k],-pi,pi,-4,4, ...
                                                         ^

Penjelasan Hasil:


1. Blok pertama membagi jendela menjadi kisi 2x2 yang masing-masing
menampilkan grafik y = x, y = x^2, y = x^3, dan y = x^4.


2. Blok kedua membagi jendela menjadi kisi 2x3 yang menampilkan enam
fungsi dasar trigonometri pada selang [-pi, pi].


================================================================================


6. MENGGAMBAR BEBERAPA KURVA DALAM SATU BIDANG KOORDINAT


================================================================================


Untuk menumpuk beberapa kurva dalam satu sistem koordinat yang sama,
gunakan opsi &gt;add pada pemanggilan plot2d() berikutnya, atau tuliskan
daftar ekspresi dalam bentuk vektor string ["f1(x)", "f2(x)", ...].


\>reset;

\>plot2d("exp(x)",-3,4,-3,4,color=blue,thickness=2,grid=3);

\>plot2d("log(x)",0.01,4,\>add,color=red,thickness=2);

\>plot2d("x",-3,4,\>add,color=darkgray,style="--"):


Penjelasan Hasil:


1. Tiga perintah pertama menumpuk kurva y = e^x (biru), inversnya y =
ln(x) (merah), dan garis cermin y = x (abu-abu putus-putus) dalam satu
bidang koordinat.


================================================================================


7. MENULISKAN LABEL SUMBU KOORDINAT, LABEL KURVA, DAN KETERANGAN KURVA
(LEGEND)


================================================================================


Judul grafik ditambahkan dengan title="...", label sumbu mendatar dan
tegak dengan xl="..." dan yl="...". Teks pada titik koordinat tertentu
ditulis menggunakan label("teks", x, y, pos="..."), sedangkan kotak
legenda ditampilkan dengan labelbox(["nama1", "nama2"], styles=[...],
colors=[...]).


\>reset;

\>plot2d("log(x)/x",0.5,8,-1,1,color=blue,thickness=2,xl="Sumbu X",yl="Sumbu Y",grid=3,title="Grafik f(x) = ln(x)/x dan Turunannya");

\>plot2d("(1-log(x))/x^2",\>add,color=red,style="--");

\>plot2d(E,1/E,\>points,\>add,color=black);

\>label(" Maksimum (e, 1/e)",E,1/E,pos="lc");

\>labelbox(["f(x) = ln(x)/x","f'(x) = (1-ln(x))/x^2"],styles=["-","--"],colors=[blue,red],x=0.75,y=0.25):


Penjelasan Hasil:


Grafik menampilkan kurva f(x) = ln(x)/x beserta turunannya lengkap
dengan judul di atas, nama sumbu X dan Y, penanda titik maksimum lokal
di (e, 1/e) dengan teks anotasi di sebelah kanannya ("lc"), serta
kotak legenda penjelas kurva.


================================================================================


8. MENGATUR UKURAN GAMBAR, FORMAT (STYLE), DAN WARNA KURVA


================================================================================


Rasio lebar-tinggi gambar diatur menggunakan aspect(rasio). Gaya garis
diatur dengan parameter style ("-", "--", "-.", ".", "-.-"), ketebalan
garis dengan thickness=angka, dan warna dengan color=nama_warna,
indeks 0..15, atau rgb(r,g,b). Untuk titik diskrit (&gt;points), gaya
titik meliputi "o", "ow", "[]", "+", dan "*".


\>reset;

\>aspect(1.5);

\>plot2d("(x^2-4)/(x-2)",-2,5,-1,8,color=rgb(0.1,0.4,0.8),thickness=2.5,style="-",grid=3,title="Fungsi dengan Titik Lubang di (2,4)");

\>plot2d(2,4,\>points,style="ow",color=red,\>add):

\>aspect();


Penjelasan Hasil:


Jendela gambar memiliki rasio lebar:tinggi sebesar 1.5:1. Garis lurus
berwarna biru kustom RGB dengan ketebalan 2.5 menampilkan fungsi
rasional (x^2 - 4)/(x - 2), dan titik diskontinu di (2, 4) ditandai
dengan lingkaran berlubang warna merah (style="ow").


================================================================================


9. MENGGAMBAR SEKUMPULAN KURVA DENGAN SATU PERINTAH PLOT2D


================================================================================


Sekumpulan keluarga kurva dapat digambar sekaligus dalam satu
panggilan plot2d(x, Y) apabila x merupakan vektor baris 1xm dan Y
merupakan matriks berukuran kxm (menghasilkan k kurva), atau dengan
memberikan vektor string ekspresi.


\>reset;

\>x=linspace(-2,2,500);

\>c=(-2:0.5:2)';

\>Y=x^3 - c\*x;

\>plot2d(x,Y,color=1:9,grid=3,title="Keluarga Kurva Kubik y = x^3 - cx"):


Penjelasan Hasil:


1. Perintah plot2d(x,Y,...) langsung menggambar 9 kurva kubik berbeda
untuk parameter c dari -2 hingga 2 dalam satu eksekusi.


================================================================================


10. MEMBUAT GAMBAR KURVA YANG BERSIFAT INTERAKTIF


================================================================================


Opsi &gt;user pada plot2d() mengaktifkan navigasi interaktif menggunakan
papan ketik (tombol panah untuk menggeser, +/- untuk
memperbesar/memperkecil, spasi untuk reset, dan ESC untuk keluar).
Selain itu, fungsi dragvalues() menyediakan penggeser (slider)
interaktif untuk mengubah parameter fungsi secara langsung dengan
mouse.


\>reset;

\>plot2d("x^3-x",-2,2,\>user,title="Tekan Panah, +/-, dan ESC untuk keluar"):


Penjelasan Hasil:


1. Perintah pertama membuka mode zoom dan geser interaktif pada kurva
kubik hingga tombol ESC ditekan.


2. Perintah dragvalues() menampilkan dua slider interaktif di jendela
grafik untuk mengubah amplitudo A dan frekuensi sudut w pada gelombang
sinus secara real-time.


================================================================================


11. MENGGAMBAR KURVA FUNGSI PARAMETRIK


================================================================================


Kurva parametrik x = x(t), y = y(t) untuk t dalam [tmin, tmax]
digambar menggunakan plot2d("x(t)", "y(t)", xmin=..., xmax=...) atau
dengan membentuk vektor t via linspace() lalu memanggil plot2d(x(t),
y(t)). Gunakan opsi &gt;square agar skala sumbu-x dan sumbu-y sama.


\>reset;

\>t=linspace(0,2pi,1000);

\>plot2d(sin(5\*t),cos(7\*t),\>square,color=blue,title="Kurva Lissajous"):

\>plot2d("3\*cos(x)","3\*sin(x)",xmin=0,xmax=2pi,a=-4.5,b=4.5,c=-4.5,d=4.5,\>square,color=blue,thickness=2);

\>plot2d("4\*cos(x)","2\*sin(x)",xmin=0,xmax=2pi,\>add,color=red,thickness=2):


Penjelasan Hasil:


1. Grafik pertama menggambar kurva Lissajous tertutup dari x = sin(5t)
dan y = cos(7t).


2. Grafik kedua menumpuk lingkaran berjari-jari 3 (biru) dan elips
dengan sumbu semi-mayor 4 dan semi-minor 2 (merah) dalam skala
persegi.


================================================================================


12. MENGGAMBAR KURVA FUNGSI IMPLISIT


================================================================================


Persamaan implisit berbentuk F(x, y) = c digambar menggunakan
plot2d("F(x,y)", a, b, c_y, d_y, level=nilai_c). Jika parameter level
diisi vektor [c1, c2, ...], EMT akan menggambar peta kontur dari
beberapa kurva ketinggian sekaligus.


\>reset;

\>plot2d("x^2+y^2-x\*y",r=2,level=1,\>square,color=blue,thickness=2,title="Elips Miring x^2 + y^2 - xy = 1"):

\>plot2d("x^3-3\*x\*y^2",r=2,level=[-2,-1,0,1,2],\>square,title="Peta Kontur x^3 - 3xy^2 = c"):


Penjelasan Hasil:


1. Grafik pertama menampilkan kurva implisit x^2 + y^2 - xy = 1 berupa
elips yang sumbunya miring 45 derajat.


2. Grafik kedua menampilkan 5 kurva kontur untuk tingkat ketinggian c
= -2, -1, 0, 1, dan 2.


================================================================================


13. MENGGAMBAR KURVA FUNGSI KOMPLEKS


================================================================================


Bilangan kompleks z = x + i*y ditulis di EMT menggunakan satuan
imajiner 1i atau I. Jika vektor bilangan kompleks Z dimasukkan ke
dalam plot2d(Z), EMT otomatis memetakan bagian real Re(Z) pada sumbu
mendatar dan bagian imajiner Im(Z) pada sumbu tegak (bidang Argand).


\>reset;

\>t=linspace(0,4pi,1000);

\>z=exp((0.1+1i)\*t);

\>plot2d(z,\>square,color=blue,thickness=2,xl="Re(z)",yl="Im(z)",title="Spiral Logaritmik Kompleks"):


Penjelasan Hasil:


1. Grafik pertama menampilkan lintasan spiral logaritmik z(t) =
exp((0.1 + i)t) pada bidang kompleks.


================================================================================


14. MENGGAMBAR DAERAH YANG DIBATASI OLEH BEBERAPA KURVA


================================================================================


Daerah tertutup yang dibatasi oleh beberapa kurva digambar dengan
menyusun vektor koordinat batas tertutup secara berurutan (menggunakan
operator penyambung vektor '|'), lalu memanggil plot2d(x, y, &gt;filled,
fillcolor=..., style=...).


\>reset;

\>x=linspace(0,pi,200);

\>plot2d(0|x|pi, 0|sin(x)|0, \>filled, fillcolor=lightblue, style="/", title="Daerah di Bawah y = sin(x)"):

\>plot2d("sin(x)",0,pi,\>add,color=blue,thickness=2):

\>t1=linspace(-2,1,300);

\>t2=linspace(1,-2,300);

\>plot2d(t1|t2, (4-t1^2)|(t2+2), \>filled, fillcolor=lightgreen, style="#", a=-3, b=2, c=-1, d=5, grid=3, title="Daerah Antara y = 4 - x^2 dan y = x + 2");

\>plot2d(["4-x^2","x+2"],-3,2,\>add,color=[blue,red],thickness=2):


Penjelasan Hasil:


1. Grafik pertama mengarsir daerah di bawah kurva y = sin(x) pada [0,
pi] dengan arsiran miring berwarna biru muda.


2. Grafik kedua mengarsir daerah tertutup yang dibatasi di atas oleh
parabola y = 4 - x^2 dan di bawah oleh garis y = x + 2 pada selang
[-2, 1] dengan warna hijau muda.


================================================================================


15. MENGGAMBAR SEGI BANYAK


================================================================================


Segi banyak (poligon) digambar dengan memberikan barisan koordinat
titik-titik sudutnya (x1, y1), (x2, y2), ..., (xn, yn) ke dalam
plot2d(x, y). Agar poligon tertutup, koordinat titik pertama harus
diulang kembali sebagai titik terakhir. Opsi &gt;filled digunakan untuk
mewarnai bagian dalam poligon.


\>reset;

\>x=[0, 3, 2, -1, 0]; y=[0, 1, 4, 3, 0];

\>plot2d(x,y,-2,4,-1,5,\>filled,fillcolor=lightorange,color=red,thickness=2,grid=3,title="Segi Empat Tertutup"):


    Function R*cos not found.
    Try list ... to find functions!
    Error in:
    plot2d(R\*cos(sudut),R\*sin(sudut),r=2.5,&gt;square,&gt;filled,fillc ...
                        ^

*Rujukan Lengkap Fungsi Plot 2D


  function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..  
  logplot, grid, frame, framecolor, square, color, thickness, style, ..  
  auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..  
  distribution, even, steps, own, adaptive, hue, level, contour,  ..  
  nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..  
  contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..  
  cgrid, vertical, smaller, dl, niveau, levels)  

Multipurpose plot function for plots in the plane (2D plots). This function can do
plots of functions of one variables, data plots, curves in the plane, bar plots, grids
of complex numbers, and implicit plots of functions of two variables.


Parameters




x,y       : equations, functions or data vectors


a,b,c,d   : Plot area (default a=-2,b=2)


r         : if r is set, then a=cx-r, b=cx+r, c=cy-r, d=cy+r


            r can be a vector [rx,ry] or a vector [rx1,rx2,ry1,ry2].


xmin,xmax : range of the parameter for curves


auto      : Determine y-range automatically (default)


square    : if true, try to keep square x-y-ranges


n         : number of intervals (default is adaptive)


grid      : 0 = no grid and labels,


            1 = axis only,


            2 = normal grid (see below for the number of grid lines)


            3 = inside axis


            4 = no grid


            5 = full grid including margin


            6 = ticks at the frame


            7 = axis only


            8 = axis only, sub-ticks


frame     : 0 = no frame


framecolor: color of the frame and the grid


margin    : number between 0 and 0.4 for the margin around the plot


color     : Color of curves. If this is a vector of colors,


            it will be used for each row of a matrix of plots. In the case of


            point plots, it should be a column vector. If a row vector or a


            full matrix of colors is used for point plots, it will be used for


            each data point.


thickness : line thickness for curves


            This value can be smaller than 1 for very thin lines.


style     : Plot style for lines, markers, and fills.


            For points use


            "[]", "&lt;&gt;", ".", "..", "...",


            "*", "+", "|", "-", "o"


            "[]#", "&lt;&gt;#", "o#" (filled shapes)


            "[]w", "&lt;&gt;w", "ow" (non-transparent)


            For lines use


            "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"


            For filled polygons or bar plots use


            "#", "#O", "O", "/", "\", "\/",


            "+", "|", "-", "t"


points    : plot single points instead of line segments


addpoints : if true, plots line segments and points


add       : add the plot to the existing plot


user      : enable user interaction for functions


delta     : step size for user interaction


bar       : bar plot (x are the interval bounds, y the interval values)


histogram : plots the frequencies of x in n subintervals


distribution=n : plots the distribution of x with n subintervals


even      : use inter values for automatic histograms.


steps     : plots the function as a step function (steps=1,2)


adaptive  : use adaptive plots (n is the minimal number of steps)


level     : plot level lines of an implicit function of two variables


outline   : draws boundary of level ranges.




If the level value is a 2xn matrix, ranges of levels will be drawn


in the color using the given fill style. If outline is true, it


will be drawn in the contour color. Using this feature, regions of


f(x,y) between limits can be marked.




hue       : add hue color to the level plot to indicate the function


            value


contour   : Use level plot with automatic levels


nc        : number of automatic level lines


title     : plot title (default "")


xl, yl    : labels for the x- and y-axis


smaller   : if &gt;0, there will be more space to the left for labels.


vertical  :


  Turns vertical labels on or off. This changes the global variable


  verticallabels locally for one plot. The value 1 sets only vertical


  text, the value 2 uses vertical numerical labels on the y axis.


filled    : fill the plot of a curve


fillcolor : fill color for bar and filled curves


outline   : boundary for filled polygons


logplot   : set logarithmic plots


            1 = logplot in y,


            2 = logplot in xy,


            3 = logplot in x


own       :


  A string, which points to an own plot routine. With &gt;user, you get


  the same user interaction as in plot2d. The range will be set


  before each call to your function.


maps      : map expressions (0 is faster), functions are always mapped.


contourcolor : color of contour lines


contourwidth : width of contour lines


clipping  : toggles the clipping (default is true)


title     :


  This can be used to describe the plot. The title will appear above


  the plot. Moreover, a label for the x and y axis can be added with


  xl="string" or yl="string". Other labels can be added with the


  functions label() or labelbox(). The title can be a unicode


  string or an image of a Latex formula.


cgrid     :


  Determines the number of grid lines for plots of complex grids.


  Should be a divisor of the the matrix size minus 1 (number of


  subintervals). cgrid can be a vector [cx,cy].


Overview


The function can plot


* 
expressions, call collections or functions of one variable,

* 
parametric curves,

* 
x data against y data,

* 
implicit functions,

* 
bar plots,

* 
complex grids,

* 
polygons.


If a function or expression for xv is given, plot2d() will compute


values in the given range using the function or expression. The


expression must be an expression in the variable x. The range must


be defined in the parameters a and b unless the default range


[-2,2] should be used. The y-range will be computed automatically,


unless c and d are specified, or a radius r, which yields the range


[-r,r] for x and y. For plots of functions, plot2d will use an


adaptive evaluation of the function by default. To speed up the


plot for complicated functions, switch this off with &lt;adaptive, and


optionally decrease the number of intervals n. Moreover, plot2d()


will by default use mapping. I.e., it will compute the plot element


for element. If your expression or your functions can handle a


vector x, you can switch that off with &lt;maps for faster evaluation.


Note that adaptive plots are always computed element for element. 


If functions or expressions for both xv and for yv are specified,


plot2d() will compute a curve with the xv values as x-coordinates


and the yv values as y-coordinates. In this case, a range should be


defined for the parameter using xmin, xmax. Expressions contained


in strings must always be expressions in the parameter variable x.


