
![](https://cdn0-production-images-kly.akamaized.net/RXFkskkKXunxj60nm9FO5IsJWZ8=/640x360/smart/filters:quality(75):strip_icc():format(webp)/kly-media-production/medias/2780367/original/000238400_1555408173-sumifff.JPG)

   Rumus fungsi SUMIF merupakan gabungan dari 2 fungsi Excel yaitu SUM dan IF. SUM berguna untuk melakukan penjumlahan dan IF berguna untuk menentukan kondisi  TRUE dan FALSE. Rumus SUMIF diunakan untuk melakukan penjumlahan dengan kriteria tertentu. Kalian dapat menggunakan rumus SUMIF untuk menentukan nilai rentang yang memenuhi kriteria yang telah ditentukan.

                                                                  =SUMIF(RANGE,CRITERIA,[SUM_RANGE])

- **RANGE** merupakan rentang sel yang akan kamu evaluasi menurut kriteria. Sel disetiap rentang harus merupakan angka, atau nama, array, atau referensi yang berisi angka. Rentang yang dipilih dapat berisi tanggal dalam format Excel standar.
- **CRITERIA** dalam bentuk angka, ekspresi, referensi sel, teks atau fungsi yang menentukan sel mana yang akan ditambahkan. Kriteria tes atau kriteria apapun yang mencakup simbol logika atau matematika harus disertakan dalam tanda kutip ganda("..."). Jika kriteria adalah numerik, maka tanda kutip ganda tidak dibutuhkan.
- **SUM_RANGE** (OPTIONAL) merupakan sel aktual yang ditambahkan, jika kamu ingin menambahkan sel yang lain dari yang sudah ditentukan dalam argumen rentang. Jika argumen SUM_RANGE dihilangkan, Excel menambahkan sel yang ditentukan dalam argumen range (sel yang sama dimana kriteria ditetapkan).

### Contoh 

![](https://1.bp.blogspot.com/-T9PhF7_q4GE/YDnTzg5wqCI/AAAAAAAAuU8/tuKUIZtyf7En8od3FgLTpuuvOXIwt1unACLcBGAsYHQ/s680/Screenshot_9.png)

- **=SUMIF(K2:K8;100)** Rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai 100 pada range K2:K8. 
- **=SUMIF(K2:K8;">"&100)** Rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai lebih dari 100 pada range K2:K8.

  _**Angka yang lebih dari 100 pada range K2:K8 adalah 200+300+200 = 700**_

- **=SUMIF(K2:K8;"<"&100)** Rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai kurang dari 100 pada range K2:K8.

  **Angka yang kurang dari 100 pada range K2:K8 adalah 50+50 = 100**