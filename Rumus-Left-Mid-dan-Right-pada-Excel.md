

![](https://www.spreadsheetsmadeeasy.com/static/77c01990c2de6f5cbf03a09933d199e1/a8378/Left-Right-and-Mid-Text-Functions.png)


   Rumus Excel Left, Mid dan Right adalah fungsi teks yang paling sering digunakan untuk melakukan manipulasi data string (teks). Ketiga rumus tersebut termasuk kedalam fungsi teks (_teks function_) pada Microsoft Excel. Berikut penjalasan, cara menggunakan dan contoh nya.

> **LEFT**
> Mengambil karakter atau beberapa karakter paling kiri dalam suatu sel yang memuat string (teks).

> **MID**
> Mengambil karakter atau beberapa karakter tengan dari suatu sel yang memuat stringc (teks).

> **RIGHT**
> Mengambil karakter atau beberapa karakter paling kanan dari suatu sel yang memuat string (teks).


### Rumus LEFT
Rumus Excel Left merupakan fungsi teks yang digunakan untuk mengambil karater atau beberapa karakter yang berada paling kiri dalam suatu sel yang memuat string (teks). Berikut sistematika penulisan nya : 

                                                =LEFT(text;[num_chars])

* Syntax **LEFT** digunakan untuk mendeklarasikan fungsi teks untuk mengambil karakter paling kiri.
* **text** adalah teks yang diketik langsung, referensi sel, maupun teks hasil sebuah rumus Excel yang ingin diambil sebagian karakternya yang dimulai dari yang paling kiri.
* **[num_chars]** adalah banyak nya karakter yang diambil berupa nilai bilangan bulat.

_**Contoh Rumus Excel LEFT Menggunakan Teks dari Sel Lain**_

![](https://1.bp.blogspot.com/-yvfldWvLjVo/YDi4nC_M3lI/AAAAAAAAuRg/-dTcZbcf3Z898LgDzK_99qpr9uaxsK6vgCLcBGAsYHQ/s557/Screenshot_6.png)

Hal yang perlu diperhatikan : 
- Ketika menggunakan fungsi left untuk mengambil sejumlah karakter string pastikan **jumlah karakter** bernilai lebih besar dari nol (tidak brnilai negatif), karena jika bernilai negatif maka keluaran akan menghasilkan pesan kesalahan berupa #VALUE! (Perhatikan no2).
- Jika jumlah karakter dikosongkan, maka dapat diasumsikan sebagai 1 (Perhatikan no4).
- Jika jumlah karakter lebih besar dari panjang teks, maka fungsi left akan mengambil keluruh string yang ada (Perhatikan no6).

### Rumus MID
Rumus Excel MID adalah fungsi teks yang digunakan untuk mengambil karakter atau beberapa karakter tengah dari suatu sel  yang memuat string (teks). Berikut sistematika penulisannya : 

                                               =MID(text;start_num;num_chars)

* Syntax **MID** digunakan untuk mendeklarasikan fungsi teks untuk mengambil karakter tengah.
* **teks** adalah teks yang diketik langsung, referensi sel, maupun teks hasil buatan rumus excel yang ingin diambil sebagian karakternya.
* **start_num** adalah nilai index karakter awal, index karakter dimulai dari angka 1. misalnya : "EXCEL" dengan index1=E, 2=X, 3=C, 4=E dan 5=L.
* **num_chars** merupakan banyaknya karakter yang diambil berupa nilai bilangan bulat.

_**Contoh Rumus Excel MID Menggunakan Teks dari Sel Lain**_

![](https://1.bp.blogspot.com/-aJ9vLqfACns/YDjIZB_1q-I/AAAAAAAAuSY/R4sAuHuI9UA0JqMfk0R4-fPbQP5uCTX1gCLcBGAsYHQ/s446/Screenshot_14.png)

Hal yang perlu diperhatikan : 
- Jika awal karakter lebih besar dari pada panjang teks, maka fungsi MID akan mengeluarkan teks kosong (perhatikan no6).
- Jika awal karakter lebih kecil dari pada panjang teks, namun jumlah karakter melebihi panjang teks, maka fungsi MID akan mengeluarkan karakter dari karakter awal hingga ujung teks (Perhatikan no2).
- Jika awal karakter atau jumlah karakter lebih kecil dari 1, maka fungsi MID akan memberikan keluaran nilai kesalahan #VALUE! (Perhatikan no3).

### Rumus RIGHT
Rumus RIGHT adalah dungsi teks yang digunakan untuk mengambil karakter atau beberapa karakter yang berada di paling kanan dari suatu sel yang memuat string (teks). Berikut sistematika penulisannya : 

                                                    =RIGHT(text;[num_chars])

* Syntax **RIGHT** digunakan untuk mendeklarasikan fungsi teks untuk mengambil karakter paling kanan.
* **text** adalah teks yang diketik langsung, referensi sel, maupun teks hasil sebuah rumus Excel yang ingin diambil sebagian karakternya yang dimulai dari yang paling kanan.
* **[num_chars]** adalah banyak nya karakter yang diambil berupa nilai bilangan bulat.

_**Contoh Rumus Excel RIGHT Menggunkan Teks dari Sel Lain**_

![](https://1.bp.blogspot.com/-WoYIvAe0PR8/YDi4hluKYWI/AAAAAAAAuRQ/wJAZAdJqt50bIX2KqUyRmKAq0k8XWmixgCLcBGAsYHQ/s558/Screenshot_4.png)

Hal yang perlu diperhatikan : 
- Jumlah karakter fungsi right harus lebih besar dari pada nol.
- Jika jumlah karakter kosong, maka dapat diasumsikan sebagai 1 atau hanya akan diambil 1 karakter dari paling kanan (Perhatikan no4).
- Jika jumlah karakter bernilai 0, maka akan diberikan keluaran teks kosong (perhatikan no3).
- Jika jumlah karakter lebih besar dari panjang teks, maka fungsi RIGHT akan memberikan keluaran seluruh string (Perhatikan no6).

### Contoh Perhitungan/Pembacaan

![](https://1.bp.blogspot.com/-vKC8eJQ5gOA/YDjGEWyNhyI/AAAAAAAAuSQ/8gDUnrfJ3roxVCNrehm5KaxO_pDXfNIfACLcBGAsYHQ/s990/Screenshot_13.png)

