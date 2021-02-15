
![](https://1.bp.blogspot.com/-YOwHv2uAE-c/YCoPie_aF3I/AAAAAAAAt3o/X7F4QAXMxJkb5Trcm5f4pJgyzWvPMQWTACLcBGAsYHQ/s300/images.png)

### VLOOKUP 
VLOOKUP merupakan rumus excel yang berfungsi untuk mencari data pada kolom pertama sebuah tabel data, kemudian mengambil nilai dari sel manapun dibaris yang sama pada tabel data tersebut. Dengan rumus VLOOKUP ini, dapat mengisi data pada sebuah tabel berdasarkan data pada tabel referensi lain dengan menggunakan sebuah nilai kunci yang spesifik. VLOOKUP digunakan untuk menampilkan dta dari sebuah tabel yang disusun dalam format vertikal. 

Bentuk penulisan fungsi nya yaitu :

> =VLOOKUP(lookup_value,table_array,co_index_num) atau bisa juga dibaca =VLOOKUP(nilai kunci,letak table,nomor kolom)

### HLOOKUP
HLOOKUP adalah fungsi yang digunakan untuk mengambil suatu nilai dari tabel lain yang akan dijadikan referensi dengan membaca data secara horisontal.

Bentuk penulisan fungsi nya yaitu : 

> =HLOOKUP(lookup_value,table_array,row_index_num) atau bisa juga dibaca =HLOOKUP(nilai kunci,letak tabel,nomor baris)

### Contoh Soal V/HLOOKUP

![](https://1.bp.blogspot.com/-cYrCHFvl5_U/YCoPx98OSaI/AAAAAAAAt34/kbi_ENQ0fRAnDHHQJ4tHDdivJS82Xur2QCLcBGAsYHQ/s654/Screenshot_1.png)

**Menghitung Gaji Pokok**

Untuk menghitung gaji pokok, gunakan fungs vlookup pada sel D5. Setelah mengisinya, silahkan copy formula atau drag hingga sel D9. Bentuk penulisan fungsi nya sama dengan yang dijelaskan sebelumnya, yaitu =VLOOKUP(lookup_value,table_array,col_index_num).

- **lookup_value**, diisi dengan nilai sebagai dasar (nilai kunci) pembacaan tabel data.
- **table_array**, merupakan range data yang disusun tegak atau vertikal yang berfungsi sebagai tabel bantu yang akan dibaca.
- **col_index_num**, nomor urut kolom untuk pembacaan tabel yang dimulai dari kolom paling kiri.

> Rumus penulisan untuk sel D5 : **=VLOOKUP(B5;B15:E17;2)** kemudian copy hingga sel D9

Perhitungan nya dapat dilihat pada tabel dibawah ini : 

![](https://1.bp.blogspot.com/-nVHMvObaB-M/YCoPzmyDLeI/AAAAAAAAt4I/nJF3sTLEx3QIZqtmb0Ge9wPh3LP2ZN99wCLcBGAsYHQ/s654/Screenshot_2.png)

**Menghitung Tunjangan**

Untuk menghitung tunjangan, gunakan fungsi VLOOKUP di sel E5, kemudian copy formula atau drag hingga sel E9, sebagai contoh perhatikan gambar dibawah.

> Rumus penulisan untuk sel E5 : **=VLOOKUP(B5;B15:E17;3)** kemudian copy hingga sel E9

![](https://1.bp.blogspot.com/-v6fagYcMY4o/YCoPz47r6dI/AAAAAAAAt4M/Zatps2ZNrE0eIX2zd3Hpt3UwliPXJ1wBACLcBGAsYHQ/s655/Screenshot_3.png)

**Menghitung Transportasi**

Gunakan fungsi VLOOKUP di sel F5, kemudian copy formula atau drag hingga sel F9. Perhatikan gambar dibawah.

> Rumus penulisan untuk sel F5 : **=VLOOKUP(B5;B15:E17;4)** kemudian copy hingga sel F9

![](https://1.bp.blogspot.com/-A1ldJH-NspA/YCoP0KK_x1I/AAAAAAAAt4Q/so29f7Fdw-YlqBVwrO8gxktVfcuo9ufHQCLcBGAsYHQ/s657/Screenshot_4.png)

**Menghitung Total Gaji**

Untuk menghitung total gaji gunakan fungsi SUM di sel G5. Setelah mengisi formula di sel G5, copy formula atau drag hingga sel G9.

> Rumus penulisan untuk sel G5 : **=SUM(D5:F5)** atau **=D5+E5+F5** kemudian copy hingga sel G9

![](https://1.bp.blogspot.com/-rbXw7bwj4jk/YCoP0ar-veI/AAAAAAAAt4U/jTM4CN4WEyYpYE6H_PHQVBaLccWaBLy1QCLcBGAsYHQ/s655/Screenshot_5.png)

**Menghitung Pajak**

Untuk menghitung pajak, gunakan fungsi HLOOKUP di sel H5, kemudian copy formula atau drag hingga sel H9, seperti gambar dibawah.

> Rumus penulisan untuk sel H5 : =HLOOKUP(B5;G14:I15;2)*D5 kemudian copy hingga sel H9

![](https://1.bp.blogspot.com/-5McwM_5MpFM/YCoP0h5QohI/AAAAAAAAt4Y/lKPw88HJuzkcJoDkya8tbs90XhqJ2zVoACLcBGAsYHQ/s658/Screenshot_6.png)

**Menghitung Gaji Bersih**

Untuk menghitung gaji bersih, gunakan fungsi SUM di sel i5, kemudian copy formula atau drag hingga sel i9, perhatikan gambar dibawah.

Rumus Penulisan untuk sel I5 : **=SUM(G5-H5)** atau dengan **=G5-H5** kemudian copy hingga sel I9

![](https://1.bp.blogspot.com/-v23hXcHG3FQ/YCoP013SNBI/AAAAAAAAt4c/sEDCJfB6Ba0y-_v0A_rc43RhasuxFJa9QCLcBGAsYHQ/s658/Screenshot_7.png)

**Menghitung Total**

Langkah perhitungan terakhir adalah menghitung total masing masing bagian yang telah dikerjakan sebelumnya, dengan menggunakan fungsi SUM pada sel D10.

> Rumus penulisan untuk : [sel D10] **=SUM(D5:D9)**, [sel E10] **=SUM(E5:E9)**, [sel F10] **=SUM(F5:F9)**, [sel G10] **=SUM(G5-G9)**, [sel H10] **=SUM(H5:H9)**, [sel i10] **=SUM(I5:I9)**

![](https://1.bp.blogspot.com/-SJHQM_wrsuI/YCoP06XZtqI/AAAAAAAAt4g/_dffW-5Strw_D5IRswGzuT87_gyfHGwIwCLcBGAsYHQ/s655/Screenshot_8.png)

Hasil nya!!!

![](https://1.bp.blogspot.com/-eoqMSU9LbME/YCoP1GPkcGI/AAAAAAAAt4k/mbUK8nYe1X4AVgDLqKxF0ftFB6-jjwh1wCLcBGAsYHQ/s654/Screenshot_9.png)

### Create Chart

1. Select dari sel **B3** hingga **I10**.
2. Buka tools **insert**.
3. Pilih icon **Recommended Charts**.

![](https://1.bp.blogspot.com/-Wr_v3zkMpbQ/YCoPx278r0I/AAAAAAAAt30/Drg0r76dG0k87-MJdDJIiHMbZ5qmr8tHwCLcBGAsYHQ/s764/Screenshot_10.png)

4. Pilihlah charts yang kalian inginkan, jika sudah klik **"OK"**

![](https://1.bp.blogspot.com/-NhGrYJCB4_Q/YCoPyMYvt0I/AAAAAAAAt3w/ot6qRhFRaNEXm-SGdK1Er6SjINXvj4VVACLcBGAsYHQ/s625/Screenshot_11.png)

5. Kalian bisa memilih design untuk chart kalian sesuai dengan yang kalian inginkan pada tools design.

![](https://1.bp.blogspot.com/-c3gOv-6zwNs/YCoPywbsNiI/AAAAAAAAt38/xo2StOzXa4YqqYfA4Ryk3GxHrQ5gWQccwCLcBGAsYHQ/s914/Screenshot_12.png)

6. Inilah Hasil nya!!!

![](https://1.bp.blogspot.com/-4zAfFY8OpEw/YCoPzQOdXJI/AAAAAAAAt4A/wiv4iEX5K6kMhEPO8CntGw1qlxvw_kiQgCLcBGAsYHQ/s1108/Screenshot_13.png)

![](https://1.bp.blogspot.com/-E_xhq7nOP5U/YCoPzR9CP9I/AAAAAAAAt4E/_MRINxnNX4wG1xm3mLb7wG6cRwlzQEPjQCLcBGAsYHQ/s1077/Screenshot_14.png)

7. Selamat Mencoba