       
![](https://lh3.googleusercontent.com/-4J8NoxU2jHg/X7tFzkNQU-I/AAAAAAAArRk/5Yr5r1QbAFMNJfYZE_Ku8kE_kXF8EVvJACLcBGAsYHQ/image.png)


Apache adalah layanan web server yang paling populer, apache merupakan layanan web server yang paling banyak digunakan. Bahkan dari semua web server yang ada, pengguna apache mencapai 41,5%. Hal tersebut dikarenakan apache sangat fleksibel, Apache sendiri bisa digunakan untuk berbagai sistem operasi. Selain fleksibel, konfigurasi dan pengaturan apache sangat mudah dan simple.

Kelebihan apache :
- Konfigurasi yang lebih mudah.
- Bersifat open source.
- Jumlah pengguna banyak sehingga komunitas besar.

Penginstallan Apache :

1. Lakukan ping google untuk memastikan apakah jaringan telah tersambung atau belum.

   Perintah : **ping google.com**

   ![](https://1.bp.blogspot.com/-z8Cvu4kTzy0/X7tIloDf-jI/AAAAAAAArRw/DBQrHsbEnf8EW9U1lV1hTCLuB6xm-PaaQCLcBGAsYHQ/s719/Screenshot_19.png)

2. Kemudian install packet apache web server pada debian server.

   Perintah : **apt install apache2 -y**

   ![](https://1.bp.blogspot.com/-hv8O_YyJ5Dk/X7tJIj--YfI/AAAAAAAArR4/092tKXfhSoAjgEL1hlWpBD0-frX2WFMxgCLcBGAsYHQ/s749/Screenshot_20.png)

- Tunggu hingga proses installasi selesai.

   ![](https://1.bp.blogspot.com/-PA91CEqOoYI/X7tK1LJ6zSI/AAAAAAAArSE/vFYUtDvxuFcRHm96q6x1BxM6qMtfw-2eACLcBGAsYHQ/s794/Screenshot_21.png)

3. Untuk mengizinkan semua koneksi (HTTP) port 80 masuk, jalankan perintah berikut.

   Perintah :

              $ sudo iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

              $ sudo iptables -A OUTPUT -p tcp --sport 80 -m conntrack --ctstate ESTABLISHED -j ACCEPT

   ![](https://1.bp.blogspot.com/-6DhvJtB192A/X7tNJF_saXI/AAAAAAAArSQ/PVLeCW3TO0MQywswNAD2Nijq8yvZaXsrgCLcBGAsYHQ/s659/Screenshot_22.png)

4. Masukkan perintah netstat untuk menampilkan service yang tengah berjalan.

   Perintah : **netstat -tlpn**

   ![](https://1.bp.blogspot.com/-LskaMrLFYz8/X7tNbnYpMvI/AAAAAAAArSY/miAM5t2xIrIZvO_GWefxDSarr5p2ntZsQCLcBGAsYHQ/s802/Screenshot_23.png)

5. Cek status apakah telah siap untuk melakukan koneksi atau belum.

   Perintah : **Systemctl status apache2**

   ![](https://1.bp.blogspot.com/-TsE9ql36f-8/X7ts6yse0iI/AAAAAAAArTw/OSSHoDNCSdg15Q_IRsrFAL04HgwmQCDTwCLcBGAsYHQ/s800/Screenshot_30.png)

6. Untuk memverifikasi bahwa semuanya berfungsi dengan benar, buka browser lalu ketikkan alamat IP server kalian, dan kalian akan melihat halaman awal default apache seperti pada gambar dibawah.

   ![](https://1.bp.blogspot.com/-I0L_gE-IOeA/X7tQv5SP_XI/AAAAAAAArSk/XuG52EIVG1UEE4TCazpDVw_AInG4sZd_ACLcBGAsYHQ/s1364/Screenshot_8.png)

7. Masuklah kedalam folder apache.

   Perintah : **cd /etc/apache2**

   Masukkan perintah ls -lah untuk menampilkan seluruh file.

   Perintah : **ls -lah**

   ![](https://1.bp.blogspot.com/-2nENpvWczZM/X7tVj-lBoqI/AAAAAAAArSw/KGD96ZK1LXw6RrcabKBhYjygqyC1k-fZACLcBGAsYHQ/s483/Screenshot_24.png)

8. Masuklah kedalam folder.

   Perintah : **cd sites-available**

   Masukkan perintah ls -lah untuk menampilkan seluruh file.

   Perintah : **ls -lah**

    ![](https://1.bp.blogspot.com/-8mdoKHDTw0g/X7tWCDcv-PI/AAAAAAAArS4/zfn6CTEk8ok5SyS1sxIGGSiaVXAHz_CUQCLcBGAsYHQ/s482/Screenshot_25.png)

9. Untuk menampilkan konten file atau output dari suatu perintah dalam halaman 000-default.conf, masukkan perintah.

   Perintah : **less 000-default.conf**

   ![](https://1.bp.blogspot.com/-2Te7TeXLfCk/X7tWjnoqnvI/AAAAAAAArTA/GgHl3mgWdCAm5JZ4Ny-v18GYMxevYR0mACLcBGAsYHQ/s781/Screenshot_26.png)

10. Untuk menampilkan konten file atau output dari suatu perintah dalam halaman default-ssl.conf, masukkan perintah.

   Perintah : **less default-ssl.conf**

   ![](https://1.bp.blogspot.com/-iecUMRl3ty8/X7tYcCfFBDI/AAAAAAAArTM/czgQ1zCq0xItWJRYJP30JScbHkqXxBmWwCLcBGAsYHQ/s768/Screenshot_27.png)

11. Keluarlah dari folder sites-available.

    Perintah : **cd ..**

    Masukkan perintah ls -lah untuk menampilkan seluruh file.

    Perintah : **ls -lah**

    ![](https://1.bp.blogspot.com/-Vpd7Bx3WPnI/X7tZCTsUQrI/AAAAAAAArTU/1Kn-fB2TT-cdudEeadsCLHqSxCJ03utsQCLcBGAsYHQ/s502/Screenshot_28.png)

12. Masuklah kedalam folder sites-enabled.

    Perintah : **cd sites-enabled**

    Masukkan perintah ls -lah untuk menampilkan seluruh file.

    Perintah : **ls -lah**

    ![](https://1.bp.blogspot.com/-YSw-flDFnU8/X7tb2qv0W5I/AAAAAAAArTg/hYlHLCs6xCMplDQejHZ3eSBA52qBSWPjwCLcBGAsYHQ/s778/Screenshot_29.png)

13. Lihat lah isi file 000-default.conf.

    Perintah : **cat 000-default.conf**

    ![](https://1.bp.blogspot.com/-13M2c6tyUlo/X7ttqjXpHrI/AAAAAAAArT4/hbs8t-2DVKULAzgEwuDPTEupGsHiBdSrwCLcBGAsYHQ/s782/Screenshot_31.png)

  
                                                                      ~ SEMOGA BERMANFAAT~