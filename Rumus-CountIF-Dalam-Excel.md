Rumus CountIF adalah fungsi yang ada pada Microsoft Excel yang digunakan untuk menghitung berapa banyak data menggunakan kriteria/syarat/kondisi yang dapat ditentukan sendiri.

                                                   =COUNTIF(RANGE;CRITERIA)
 
* **RANGE** merupakan sekelompok cell yang akan dihitung jumlah data nya.
* **CRITERIA** merupakan kriteria/syarat/kondisi yang ditentukan, atau bisa juga disebut sebagai syarat data yang akan dihitung jumlah nya.

### Contoh : 

![](https://1.bp.blogspot.com/-cbHxP9KgsVs/YDnUqo9-vDI/AAAAAAAAuVE/xna8KN0M_Kk--PqIpH-orrHwx7puLSFAACLcBGAsYHQ/s510/Screenshot_8.png)

> **=COUNTIF(C2:C8;80)**
> Rumus tersebut digunakan untuk menghitung jumlah cell pada range C2:C8 yang isinya bernilai 80.

> **=COUNTIF(C2:C8;">80")**                                                                                                                          >Rumus tersebut digunakan untuk menghitung jumlah cell pada range C2:C8 yang isinya bernilai lebih dari 80.

> **=COUNTIF(C2:C8;"<80")**
> Rumus tersebut digunakan untuk menghitung jumlah cell pada range C2:C8 yang isinya bernilai kurang dari 80.

> Catatan : 
> Saat menggunakan rumus COUNTIF , kriteria teks atau kriteria apapun yang mencakup simbol ekspresi logika atau matematika harus disertakan dalam **tanda kutip ganda** ("..."). Jika kriteria adalah numerik, maka tanda kutip ganda tidak diperlukan.