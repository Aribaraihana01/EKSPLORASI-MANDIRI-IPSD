# EKSPLORASI-MANDIRI-IPSD MINGGU PERTAMA

# 1. MENGENALI KARAKTERISTIK DATA

a. Menggunakan NumPy untuk kecepatan operasi numerik untuk menghitung statistik dasar, manipulasi array.

b. Menggunakan Pandas untuk data tabular untuk membaca data, ringkasan, grup, pivot, agregasi.

c. Visualisasi menggunakan konsep histogram, boxplot, scatter plot, plots lain untuk memeriksa distribusi dan hubungan.

d. Teknik sampling atau subset untuk mengecek data besar.

e. Tes distribusi atau plotting QQ-plot mungkin dibahas dalam statistika

f. Penggunaan defensive programming untuk memeriksa tipe data, handling missing, sanitize input.

# 3. MEMBUAT ARRAY DARI BERBAGAI TEKNIK
 
Dapat di hasilkan dari beberapa cara, dan tergantung pada sifat juga aplikasi yang akan di gunakan. beberapa teknik yang bisa di gunakan adalah

Array dari list atau objek sejenis array
fungi : np.array()
untuk mengubah struktur data pada python(list, tuple, atau array lain0 untuk menjadi array NumPy
efisien dalam operasi akses data dan penggunaan memori yang optimal karena elemen disimpan secara bersebelahan dan apat dapat di akses dengan cepat menggunakan indeks
membuat array numpy dengan memberikan list python ke fungsi np.array() dan hasilnya adalah objeck ndarray

1.1 array 1 dimensi
jika fungsi np.array di beri list python biasa, maka NumPy akan membuat array satu dimensi

contoh:
```
import numy as np
In [32]: np.array([1, 2, 3, 4])
Out[32]: array([ 1, 2, 3, 4])
In [33]: data.ndim
Out[33]: 1
In [34]: data.shape
Out[34]: (4,)

#data.ndim adalah 1 (jumlah dimensi = 1)
#data.shape adalah 4 (panjang array = 4 elemen)
```
1.2 array list di dalam list
akan membuat array 2d (matriks)
contoh:
```
import numy as np
In [35]: np.array([[1, 2], [3, 4]])
Out[35]: array([[1, 2],
 [3, 4]])
In [36]: data.ndim
Out[36]: 2
In [37]: data.shape
Out[37]: (2, 2)

# data.ndim (menunjukkan berapa dimensi array) adalah 2 (jumlah dimensi 2)
# data.shape (menunjukkan ukuran dimensi) adalah (2,2) artinya matriks berukuran 2 baris x 2 kolom
```
### Array dengan Nilai Konstan di NumPy
np.zero(shape) > digunakan untuk membuat array yang semua elemennya bernilai 0

contoh: 
```
In [38]: np.zeros((2, 3))
Out[38]: array([[ 0., 0., 0.],
 [ 0., 0., 0.]])
In [39]: np.ones(4)
Out[39]: array([ 1., 1., 1., 1.])
np.zero((2,3))
## hasilnya berukuran 2 baris x 3 kolom, dan semuanya nol
np.ones(shape) = (4)
hasil: array 1 dimensi dengan 4 4l4m4n, semuanya 1
```
```
dtype (tipe data)

In [40]: data = np.ones(4)
In [41]: data.dtype
Out[41]: dtype('float64')
In [42]: data = np.ones(4, dtype=np.int64)
In [43]: data.dtype
Out[43]: dtype('int64')

# hasil dari np.zero dan np.ones dapat juga
menerima argumen kata kunci opsional yang menentukan tipe data untuk elemen-elemen dalam array, dan datanya bertipe float64. dan dapat di ubah ke tipe dengan
menentukan argumen dtype secara eksplisit

contoh
np.ones(4).dtype
# hasil: float64

np.ones(4, dtype=np.int64).dtype
# hasil: int64
```
### Array dengan nilai tetap (konstan)

membuat array berisi ngka yang sama semua, namun ada 2 cara yaitu cara lama dan cepat
cara lama: buat array berisi angka 1, lalu dikali dengan angka yang kita mau
cara cepat: langsung pakai np.full, hasilnya sama, namun lebih efisien
contoh:
```
5.4 * np.ones(10) #lama
 np.full(10, 5.4)  #cepat, langsung ketik 5.4
```
###Array dengan np.fill() dan np.empty()

np.fill(value)

dihunakan untuk mengisi array yang sudah ada dengan satu nilai konstanta. dan harus membuat array dulu, maka bisa di isi semua elemennya dengan angka tertentu
```
In [46]: x1 = np.empty(5)
In [47]: x1.fill(3.0)
In [48]: x1
Out[48]: array([ 3., 3., 3., 3., 3.])
In [49]: x2 = np.full(5, 3.0)
In [50]: x2
Out[50]: array([ 3., 3., 3., 3., 3.]

x1 = np.empty(5) #membuat array kosong ukuran 5
    x1.fill(3.0) #isi elemennya dengan 3.0

hasilnya: [3., 3., 3., 3., 3.]
```
- perbandingan dengan np.full()
  
np.full(5, 3.0) membuat array isi 3.0 sebanyak 5 elemen, jadi hasil dari x1.fill(3.0) sama dengan np.full(5, 3.0)
perbedaanya:
np.full: langsung membuat array isi konstanta
fill: ddipakai kalau array sudah ada, lalu di isi ulang dengan nilai

- np.empty(shape)
  
membuat arraydengan ukuran tertentu tanpa isi awal, isinya isinya bisa acak, dipakai jika yakin semua elemennya akan segera diisi ulang(misal dengan fill atau perulangan)

### Array dengan deret angka (Incremental Sequences)

mempunyai dua fungsi utama untuk membuat deret angka yang teratur dengan jarak yang sama.


np.arange(start, stop, step)

membuat array dengan nilai yang berurutan (start) sampai sebelum stop, step menentukan jarak ntar angka
dan nilai stop tidak termasuk.
contoh:
```
np.arange(0.0, 10, 1)
hasilnya [0., 1., 2., 3., 4., 5., 6., 7., 8., 9., 10.]
```
np.linspace(start, stop, num)

membuat nilai berurutan dari start sampai stop
num menentukan jumlah elemen

contoh:
```
np.linspace(0, 10, 11)
hasilnya [0., 1., 2., 3., 4., 5., 6., 7., 8., 9., 10.]
```

np.arange = untuk stem (jarak antar angka)
np.linspace = fokus jumlah elemen titik dari awal sampai akhir

### np.logspace

np.logspace tidak bertambah secara liner melainkan bertambah dengan cara eksponensial/logaritmik,
contoh= 1, 10. 100

cara kerja np.logspace

(start, stop, num, base=10)
membuat num angka dari base start samapai base stop
secara default basenya adalah 10

contoh:
np.logspace(0, 2, 5)

artinya di mulai dari 10^0 = 1, Sampaio 10^2= 100 dan di bagi jadi 5 angka
start = 0, stop = 2, base= 10, num = 5 (di ambil angka dari 10^0 = 1 sampai 10^10= 100. lalu membagi 1 sampai 2 menjadi 5 titik yang sama jarak di skala pangkat.

hasilnya [1. , 3.16227766, 10. , 31.6227766 , 100. ]

np.logspace > bagi pangkat secara rata, lalu dipangkatkan lagi dengan base(default 10).

###  np.meshgrid dan Koordinat Multidimensi

np.meshgrid

Digunakan untuk membuat grid koordinat multidimensi dari beberapa array 1D.
Input: dua (atau lebih) array 1D → Output: beberapa array 2D/ND yang berisi kombinasi koordinat
contoh 2D:
```
# CONTOH 2D

In [54]: x = np.array([-1, 0, 1])
In [55]: y = np.array([-2, 0, 2])
In [56]: X, Y = np.meshgrid(x, y)
In [57]: X
Out[57]: array([[-1, 0, 1],
 [-1, 0, 1],
 [-1, 0, 1]])
In [58]: Y
Out[58]: array([[-2, -2, -2],
 [ 0, 0, 0],
 [ 2, 2, 2]])

# X → mengulang nilai x pada setiap baris.
# Y → mengulang nilai y pada setiap kolom.
gunanya untuk mengecek fungsi dua variabel pada semua kombinasi koordinat

contoh: In [59]: Z = (X + Y) ** 2

In [60]: Z
Out[60]: array([[9, 4, 1],
 [1, 0, 1],
 [1, 4, 9]])
# menghasilkan array dari hasil fungsi untuk semua titik (x,y)
artinya menambah elemen X dan Y satu persatu, lalu di kuadratkan hasilnya jika lebih dari 2D
```

###  Membuat Array dengan Properti Array Lain

- np.ones_like(x) → bikin array baru seperti x, tapi isinya angka 1.
- np.zeros_like(x) → sama seperti x, tapi isinya angka 0.
- np.full_like(x, value) → sama seperti x, tapi semua elemennya berisi nilai tertentu.
- np.empty_like(x) → sama seperti x, tapi tanpa inisialisasi nilai (isinya acak).

```
contoh:
def f(x):
 y = np.ones_like(x)
 # proses komputasi x dan y
 return y
```

fungsinya untuk membuat array y yang sama dengan x, juga tipenya yang sama dengan x, dan elemennya 1

1.  Matriks Identitas (np.identity)
 
np.identity menghasilkan matriks persegi dengan angka 1 pada diagonal utama sedangkan semua elemen lainnya bernilai 0.

contoh:
```
In [62]: np.identity(4)
Out[62]: array([[ 1., 0., 0., 0.],
[ 0., 1., 0., 0.],
[ 0., 0., 1., 0.],
[ 0., 0., 0., 1.]])
```
2. numpy.eye.

 yaitu matriks yang menghasilkan dengan ngka 1 ppada sebuah diagonal(posisi tersebut bisa di geser atau offset).
contoh matriks dengan diagonalnya non nol yang berada di atas dan di bawaah diagonal utama:
```
np.eye(3, k=1)
array([[ 0., 1., 0.],
[ 0., 0., 1.],
[ 0., 0., 0.]]) 

hasilnya adalah

[[ 0., 0., 0.],
[ 1., 0., 0.],
[ 0., 1., 0.]]
```
3. agar matriks dengan array bisa terbentuk pada dimensi tertentu pada diagonal, kita memakai fungsi (np.diag) (yang mempunyai argumen opsional k untuk menentukan pergeseran dari diagonal utama)
contoh:
```
input
np.diag(np.arange(0.20, 5))

output
array([[0, 0, 0, 0],
[0, 5, 0, 0],
[0, 0, 10, 0],
[0, 0, 0, 15]])
```

setelah itu memberikan argumen ketiga pada fungsi (np.arange, yang akan menentukan besar langkah (step size) dalam menghasilkan ellemen array.

jika np.arange di panggil (0, 20, 5), artinya mulai dari 0, dan berhenti sebelum 20, dengan step atau jarak 5. dan akan menghasilkan array (0, 5, 10, 5) lalu di masukkan ke dalam np.diag, dan akan menghasilkan matriks

### np.fromfunction

digunakan untuk membuat array berdasarkan rumus atau fungsi. menghitung isi array dengan memanggil fungsi unt
```
# fungsi sederhana: f(i, j) = i + j
f = lambda i, j: i + j
A = np.fromfunction(f, (3, 3), dtype=int)
print(A)

output:
[[0 1 2]
 [1 2 3]
 [2 3 4]]
```
# 5. MANIPULASI MATRIKS DAN OPERASI - OPERASI
```
#input
# Membuat dan Merepresentasikan Matriks
import numpy as np

# Membuat matriks 2x2
A = np.array([[1, 2],
              [3, 4]])

B = np.array([[5, 6],
              [7, 8]])

print("Matriks A:\n", A)
print("Matriks B:\n", B)

#output

Matriks A:
 [[1 2]
 [3 4]]
Matriks B:
 [[5 6]
 [7 8]]
```
```
# Operasi Dasar Matriks
## Penjumlahan/Pengurangan
C = A + B
D = A - B
print("A + B =\n", C)
print("A - B =\n", D)

## Perkalian Elemen (Hadamard Product)
E = A * B   # setiap elemen dikalikan
print("Perkalian elemen:\n", E)
```
```
# Perkalian Matriks (Dot Product)
F = np.dot(A, B)   # sama dengan A @ B
print("Perkalian matriks:\n", F)
```
```
# Transpos, Determinan, dan Invers
## Transpos
print("Transpose A:\n", A.T)

## Determinan
detA = np.linalg.det(A)
print("Det(A) =", detA)

## Invers
invA = np.linalg.inv(A)
print("A^-1 =\n", invA)
```
```
# Sistem Persamaan Linear Ax=b
b = np.array([1, 2])   # vektor kolom
x = np.linalg.solve(A, b)
print("Solusi Ax = b:", x)
```
```
# Eigenvalue dan Eigenvector
eigvals, eigvecs = np.linalg.eig(A)
print("Eigenvalues:", eigvals)
print("Eigenvectors:\n", eigvecs)
```
```
# Contoh Operasi Matriks Lanjutan
## Norm dan trace
print("Norm A =", np.linalg.norm(A))
print("Trace A =", np.trace(A))

## Singular Value Decomposition (SVD)
U, S, Vt = np.linalg.svd(A)
print("SVD: U=\n", U, "\nS=", S, "\nVt=\n", Vt)
```
# 7. MENGETAHUI INDEKS ELEMEN PADA ARRAY 

dipakai saat menyisipkan elemen baru ke array yang terururt
```
contoh algoritma:
while i < n and tab[i] < x do
    i <- i + 1
```


- tab [i]
menjelaskan bahwa akses elemen array pada indeks ke-i
i mulai dari 0 dan perulangan berhenti saat elemen pada array sama dengan x atau lebih besar

Setelah posisi i ketemu:

elemen-elemen setelahnya digeser (tab[j]= tab[j-1])
x di sisipkan pada elemen posisi i
ukuran array n diperbarui (n=n+1)

indeks di gunakan saat menentukan posisi tepat di mana data baru harus dimasukkan dalam array
Indeks di python/NumPy
```
a. Indexing dasar

a[i] ambil elemen array ke-i
menggunakan python zeri-based indexing:
> a\\\[0] = elemen pertama
> a\\\[i] elemen kedua
bisa menggunkan indeks negatif:
> a\\\[-1]= elemen terakhir
> a\\\[-2]= elemen kedua dari belakang
```
```
contoh:
np.arange(10)
a[0]   # elemen pertama → 0
a[2]   # elemen ketiga → 2
a[-1]  # elemen terakhir → 9
```
```
b. Slicing(memotong array)
Bentuk umum: a[start:stop]
start = indeks awal (default = 0)
stop = indeks akhir (tidak termasuk stop)
contoh:
a[2:5] > ambil elemen ke-2,3,4.
a[:4] > ambil elemen awal sampai ke-3
a[3:] > ambil mulai indeks ke-3 sampai akhir.
contoh:
a = np.arange(10)
a[2:5]   # elemen ke-2 sampai ke-4 → [2, 3, 4]
a[:4]    # dari awal sampai indeks 3 → [0, 1, 2, 3]
a[3:]    # dari indeks 3 sampai akhir → [3, 4, 5, 6, 7, 8, 9]

```
```
c. slicing dengan step
bentuk umum: a[start:stop:step]
step = jarak loncat ndeks
contoh:
a[::2] > ambil elemen dengan selang 2 indeks (0,2,4,...)
a[1::2]> ambil elemen ganjil (1,3,5,...)
a[::-1]> membalik array(reverse)

```
```
d. Advance Indexing
Indexing dengan daftar indeks
a[[0, 2, 4]] > ambil elemen ke-0, 2, dan 4
namun bisa ambil dari elemen yang tidak berurutan
contoh:
contoh:
a = np.arange(10)
a[::2]    # ambil tiap elemen kedua → [0, 2, 4, 6, 8]
a[1::2]   # ambil elemen ganjil → [1, 3, 5, 7, 9]
a[::-1]   # membalik array → [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
```

# 9. MELAKUKAN OPERASI ARITMATIKA
```
# Operasi Aritmatika Elemen-wise
Jika kita punya dua array dengan ukuran sama, operasi aritmatika bekerja pada setiap pasangan elemen.
import numpy as np

a = np.array([1, 2, 3])
b = np.array([10, 20, 30])

print("a + b =", a + b)   # penjumlahan
print("a - b =", a - b)   # pengurangan
print("a * b =", a * b)   # perkalian elemen
print("a / b =", a / b)   # pembagian elemen
print("a ** 2 =", a ** 2) # pangkat
```
```
# Operasi dengan Skalar
Kita bisa menambahkan, mengalikan, atau mengoperasikan array dengan angka tunggal (scalar). NumPy akan broadcast operasi itu ke seluruh elemen array.
print("a + 5 =", a + 5)
print("a * 2 =", a * 2)
print("a / 2 =", a / 2)
```
```
# Fungsi Aritmatika Lain (Universal Functions / ufuncs)
NumPy menyediakan banyak fungsi matematika siap pakai yang otomatis bekerja pada setiap elemen.
print("sqrt(a) =", np.sqrt(a))       # akar kuadrat
print("exp(a)  =", np.exp(a))        # eksponensial
print("log(a)  =", np.log(a))        # logaritma natural
print("sin(a)  =", np.sin(a))        # sinus
print("cos(a)  =", np.cos(a))        # cosinus
```
```
# Operasi Aritmatika pada Matriks
Jika data berbentuk 2D (matriks), prinsipnya sama: operasi dilakukan per elemen.
A = np.array([[1, 2],
              [3, 4]])

B = np.array([[5, 6],
              [7, 8]])

print("A + B =\n", A + B)
print("A - B =\n", A - B)
print("A * B =\n", A * B)   # elemen × elemen
print("A / B =\n", A / B)
```
```
# Agregasi Aritmatika
print("Sum =", np.sum(A))
print("Mean =", np.mean(A))
print("Max =", np.max(A))
print("Min =", np.min(A))
```

# 11. AGREGASI BEBERAPA ARRAY
Fungsi agregasi adalah untuk operasi yan mengambl sebuah dan menhasilkan nilai dari array/ringkasan (scalar atauarray dengan dimensi yang lebih kecil)

contoh:
- rata-rata
- jumlah
- minimum
- maksimal
- standar devisiasi

### Fungsi agregasi numpy
- np.mean → rata-rata semua elemen.
- np.std → standar deviasi.
- np.var → variansi.
- np.sum → jumlah semua elemen.
- np.prod → hasil kali semua elemen.
- np.cumsum → jumlah kumulatif.
- np.cumprod → hasil kali kumulatif.
- np.min, np.max → nilai terkecil & terbesar.
- np.argmin, np.argmax → indeks nilai terkecil & terbesar.
- np.all → True jika semua elemen ≠ 0.
- np.any → True jika ada minimal satu elemen ≠ 0
```
data = np.random.normal(size=(15,15)) #np.random di gunakan untu data acak
np.mean(data)      # rata-rata
data.mean()        # untuk menghitung rata" data pada array
```
### Agregasi dengan Axix

Axis(arah atau dimensi): fungsinya untuk menghitung dungsi agregasi
tanpa memakai axis fungsi agregasi saat menghitung array jadi satu angka
namun dengan memakai axis fungsi agregasi bisa meringkas baris dan juga kolom, namun bukan seluruh array

fungsi agregasi bekerja pada seluruh array, namun bisa di kontrol dengan parameter axis:
- axis=0 > untuk agregasi/operasi perkolom(menusutkan/melenyapkan baris) array 1D berisi jumlah kolom
- axix=1 > untuk gregasi perbaris (menyusutkan/melenyapkan kolom) hasil array 1D berisi jumlah baris
jika di gabung >axix=(0,2) untu array 3D

contoh jika memakai axix dan tidak memakai
```
import numpy as np

data = np.array([[1, 2, 3],
                 [4, 5, 6],
                 [7, 8, 9]])
```
```
#tanpa axis
data.sum() #hasilnya 45 jumlah dari semua elemen

1. axis perkolom
data.sum(axis=0)   # [12, 15, 18]
# kolom 1: 1+4+7 = 12
# kolom 2: 2+5+8 = 15
# kolom 3: 3+6+9 = 18

2. axis=1 (per baris)
data.sum(axis=1)   # [6, 15, 24]
# baris 1: 1+2+3 = 6
# baris 2: 4+5+6 = 15
# baris 3: 7+8+9 = 24
```

# 13. MANIPULASI ARRAY

```
# Operasi Aritmatika Elemen-wise
# Jika ada dua array dengan ukuran sama, operasi aritmatika bekerja pada setiap pasangan elemen.

import numpy as np

a = np.array([1, 2, 3])
b = np.array([10, 20, 30])

print("a + b =", a + b)   # untuk penjumlahan
print("a - b =", a - b)   # untuk pengurangan
print("a * b =", a * b)   # untuk perkalian elemen
print("a / b =", a / b)   # untuk pembagian elemen
print("a ** 2 =", a ** 2) # untuk pangkat
```
```
# Operasi dengan Skalar bisa menambahkan, mengalikan, atau mengoperasikan array dengan angka tunggal (scalar)

print("a + 5 =", a + 5)
print("a * 2 =", a * 2)
print("a / 2 =", a / 2)
```
```
# Fungsi Aritmatika Lain (Universal Functions / ufuncs)

print("sqrt(a) =", np.sqrt(a))       # akar kuadrat
print("exp(a)  =", np.exp(a))        # eksponensial
print("log(a)  =", np.log(a))        # logaritma natural
print("sin(a)  =", np.sin(a))        # sinus
print("cos(a)  =", np.cos(a))        # cosinus
```





















*kurang np.fromfile, np.genfromtxt,np.
loadtxt, np.random.rand

































