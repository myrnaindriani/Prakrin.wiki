Microsoft Excel merupakan salah satu program spreadsheet yang digunakan untuk perhitungan, didalam Microsoft Excel terdapat banyak  rumus dan fungsi yang dapat memudahkan pekerjaan manusia, contoh nya menghitung discount yang biasa dipakai saat berbelanja. Berikut contoh soal menghitung discount menggunakan Microsoft Excel.

Contoh Soal : 

1. Terdapat 4 laptop yang masing - masing laptop memiliki harga Rp 5.750.000, toko yang menjual laptop tersebut baru buka sehingga laptop tersebut memiliki potongan harga sebesar 20%, 35%, 65% dan 80%. Lalu, berapa harga yang harus dibayar untuk membeli laptop tersebut?

gambar

Jawab : 
- Untuk menentukan besar diskon, dapat dihitung dengan menggunakan rumus **harga asli dikali diskon** atau **A2*B2**, jika sudah mendapatkan hasilnya lakukan drag dari C2 hingga C5.
- Untuk menentukan harga setelah diskon atau harga akhir yang harus dibayar, gunakan rumus **harga asli dikurang besar diskon** atau **=A2-C2**, jika sudah lakukan drag dari D2 hingga D5.

2. Pembeli akan mendapatkan diskon sebesar 10% jika harga total yang dibelanjakan sebesar Rp 1.000.000. Jika pembeli memiliki harga total belanjaan antara Rp 1.000.000 hingga Rp 10.000.000 maka akan mendapatkan diskon sebesar 15%. Dan jika total harga belanja lebih dari Rp 10.000.000 maka akan mendapatkan diskon sebesar 25%. Hitunglah total produk, sub total, diskon, dan total keseluruhan pada tabel dibawah.

gambar

Jawab : 
- Untuk menghitung total produk, gunakan rumus **jumlah dikali harga** atau **I5*J5**.
- Untuk menghitung Sub total, menggunakan rumus **=SUM(K5:K8) **[=SUM(drag dari K5 hingga K8)].
- Untuk menghitung diskon, menggunakan rumus **=K9*K2**, mengapa dikali K2? karna sub total nya berada diantara Rp 1.000.000 hingga Rp 10.000.000, yang berarti belanjaan tersebut mendapatkan diskon sebesar **15%**.
- Untuk menghitung total keseluruhan, menggunakan rumus **sub total dikurang diskon** atau **=K9-K10**