### IF Bertingkat
Rumus IF bertingkat yaitu dengan menggunakan IF Excel sebagai argument dari rumus IF lainnya. Fungsi ini sering juga disebut sebagai fungsi pengambilan keputusan, dimana kita menetapkan rule/aturan dalam menentukan nilai yang berbeda, sehingga nilai tersebut akan dikelompokan sesuai dengan batasan yang telah ditentukan.

**Contoh Penggunaan Rumus IF Bertingkat**

Soal logika : 
- Jika rata - rata nilai siswa **lebih dari 89**, maka keterangan predikat **A**.
- Jika rata - rata nilai siswa **lebih dari 79**, maka mendapatkan predikat **B**.
- Jika rata - rata nilai siswa **lebih dari 69**, maka keterangan predikat **C**.
- Jika rata - rata nilai siswa **lebih dari 59**, maka keterangan predikat **D**.
- Jika rata - rata nilai siswa **kurang dari 59**, maka keterangan predikat **E**.

![](https://1.bp.blogspot.com/-zpxA2tTo9Ok/YDNdsSph_qI/AAAAAAAAuH4/EHk0cyChvHI0etKakl8Zh9LY0_L3qepegCLcBGAsYHQ/s1270/Screenshot_15.png)

> Bentuk penulisan rumus **=IF(J4>=0;IF(J4<=59;"E";IF(J4<=69;"D";IF(J4<=79;"C";IF(J4<=89;"B";IF(J4<=100;"A"))))))**, jika sudah mendapatkan hasil lakukan drag dri sel K4 hingga K14.

![](https://1.bp.blogspot.com/-BP5986-8Ac0/YDNdsT95rpI/AAAAAAAAuH0/iMoR41LKEMYL8sNH-xrZ_PBuq4oGDE3RwCLcBGAsYHQ/s1270/Screenshot_16.png)

Hasilnya!!!

![](https://1.bp.blogspot.com/-8MYymKO6238/YDNdsaoIwaI/AAAAAAAAuH8/0-jOoVupIZMqoavt1cfRtbrrDTmJWXjzgCLcBGAsYHQ/s1271/Screenshot_17.png)

### IF Ganda / Multi

Rumus IF merupakan salah satu dari fungsi logika yang berfungsi mencari nilai dengan syarat dan pilihan tertentu. Rumus IF ganda/multi adalah jenis rumus logika IF yang terdiri dari 2 atau lebih IF dalam penulisan rumus.

> Catatan : 
> 1. Penggunaan rumus excel IF ganda harus ditutup dengan tanda kurung.
> 2. Tanda kurung harus disesuaikan dengan jumlah IF yang ditulis dalam rumus.
> 3. Penggunaan rumus IF ganda bisa dioperasikan sampai 8 IF (8 syarat 9 pilihan).
> 4. Jika data yang dimasukan berupa teks maka harus ditulis diantara tanda kutip.

**Contoh Penggunaan Rumus IF Ganda**

Soal logika : 
- Jika rata - rata nilai siswa **lebih dari 79**, maka keterangan predikat **Baik**.
- Jika rata - rata nilai siswa **lebih dari 70**, maka keterangan predikat **cukup**.
- Jika rata - rata nilai siswa **kurang dari 70**, maka keterangan predikat **kurang**.

![](https://1.bp.blogspot.com/-lpBL8a1_V90/YC9J8pNvP7I/AAAAAAAAuAE/6KrRAzGO-5URRekJXP-mmQKBxDziyFDDwCLcBGAsYHQ/s1271/Screenshot_17.png)

> Bentuk Penulisan Rumus : =IF(J4>79;"BAIK";IF(J4>=70;"CUKUP";"KURANG")) Jika sudah, lakukan drag dari L4 hingga L14.

![](https://1.bp.blogspot.com/-Sazvbxd0A_s/YDMh9kt9QcI/AAAAAAAAuFg/ADMM4FUp168F-vTRYUfbp7tcRJJDQesFgCLcBGAsYHQ/s1300/Screenshot_20.png)

**Hasilnya!!!**

![](https://1.bp.blogspot.com/-_cnD-cVSZbY/YDMijCq4T_I/AAAAAAAAuF4/iGc_eUEcjvs1h27JXQ4EMHGEZGj0DbF6gCLcBGAsYHQ/s1245/Screenshot_21.png)