
![](https://1.bp.blogspot.com/-Rs3uHSHmhaE/X73wP9fFclI/AAAAAAAArXg/wzjTk_tT5nkkKiLT7uBQWHE0BPt__u7NwCLcBGAsYHQ/s793/kerja-web-server-1.webp)

_**Web Server**_ adalah sebuah software yang berfungsi untuk menerima dan melayani permintaan yang dikirimkan user melalui browser kemudian ditampilkan kepada user sesuai dengan permintaan yang dikirimkan ke server. 

**Konfigurasi Virtual Hosts**

1. Buka file /etc/hosts, lalu masukan IP address server dan nama domain nya, jika sudah dimasukan silahkan save dengan Ctrl+o, enter lalu Ctrl+x.

   Perintah : **nano /etc/hosts**

   ![](https://1.bp.blogspot.com/-ow48TE_TlHU/X73yhXLUpEI/AAAAAAAArXs/39qIT1KGkyU3k_LDR79YR76xUoM5APvggCLcBGAsYHQ/s799/Screenshot_60.png)

2. Buatlah folder/directory dengan perintah mkdir.

   Perintah: **mkdir -p /var/www/nama folder.com/public_html**

   ![](https://1.bp.blogspot.com/-7zHeHbqOuzA/X730WpDHuaI/AAAAAAAArX8/2rWs7r2SzR8wrrYPH33tVCMkPF40dixEgCLcBGAsYHQ/s570/Screenshot_61.png)

3. Ubah lah hak akses /var/www menjadi 755.
   
   Perintah : **chmod -R 755 /var/www**

   ![](https://1.bp.blogspot.com/--KmdeVVA70o/X730xxRjIRI/AAAAAAAArYI/VwQTTpZfs6Ifz7eJC9xI-_-adaZEgLFYgCLcBGAsYHQ/s404/Screenshot_62.png)

4. Masuklah kedalam folder yang telah dibuat sebelumnya.

   Perintah : **cd /var/www/nama folder.com/public_html**

   ![](https://1.bp.blogspot.com/-bhvNeb3wepw/X731rHO0mZI/AAAAAAAArYU/9BAPedzGmnMuQtKNDpmMj_uzfaHY0KDdQCLcBGAsYHQ/s487/Screenshot_63.png)

5. Buatlah file dengan perintah touch.

   Perintah : **touch nama file.html**
    
   ![](https://1.bp.blogspot.com/-NS8Ls_7WwFw/X733IPvo6mI/AAAAAAAArYg/rixlwx2gf5wIxZR27UIxaXYptRQo5urawCLcBGAsYHQ/s496/Screenshot_65.png)

6. Masuk kedalam file yang telah dibuat.

   Perintah : **nano namafile.html**

   ![](https://1.bp.blogspot.com/-b4YjpMKBi8Q/X7334RmoHzI/AAAAAAAArYo/TPRw67lUt4IYAQuqfw6beLv8zKfhDAuMwCLcBGAsYHQ/s501/Screenshot_66.png)

7. Menggunakan tag html untuk membuat teks.

   Perintah : **less than(<) _h1_ (>) greater than _kata / kalimat yang kalian inginkan_ less than (<) /h1 (>) greater than**

   ![](https://1.bp.blogspot.com/-M3QhrpmiTOc/X738PKKMtoI/AAAAAAAArY0/tDJvz7teMuowBwCgsAQJa-j9B-jENrHfgCLcBGAsYHQ/s800/Screenshot_7.png)

8. Keluar dari folder dengan menggunakan perintah cd.

   Perintah : **cd ..**

   ![](https://1.bp.blogspot.com/-AnIuEy_EfKw/X73-tr-0LrI/AAAAAAAArZA/J04qULel5icVZEEz2B2tKAEHX_2kTJw2ACLcBGAsYHQ/s457/Screenshot_68.png)

9. Masuk kedalam folder dengan perintah cd

   Perintah : **cd nama folder**

   Contoh : cd /var/www/myrna.com/public_html

   ![](https://1.bp.blogspot.com/-qMoL4OYkQUA/X73_ifhxowI/AAAAAAAArZI/p_4olFkQBewqENaNfh23ohXqdJjpRXVOwCLcBGAsYHQ/s455/Screenshot_69.png)

10. Bukalah file yang kalian buat.

    Perintah : **nano nama file**

    ![](https://1.bp.blogspot.com/-Ms6xL89hPj0/X74CtL4JMsI/AAAAAAAArZU/n7BVt5JX0aYjvovzDmlM2CSR5kLTiNVaACLcBGAsYHQ/s515/Screenshot_70.png)

11. Menggunakan tag html untuk membuat teks.

    Perintah : **less than(<) _h1_ (>) greater than _kata / kalimat yang kalian inginkan_ less than (<) /h1 (>) greater than**

    ![](https://1.bp.blogspot.com/-ejzLmXl-kkU/X74UmPuQfuI/AAAAAAAArZ4/p9Q72--n408V8-B4gnSb2ptB2eBWJXiswCLcBGAsYHQ/s796/Screenshot_74.png)


12. Masuk kedalam folder dengan perintah cd.

    Perintah : **cd nama folder**

    Contoh : cd /etc/apache2/sites-available

    ![](https://1.bp.blogspot.com/-8_O66iwCNgE/X74UUyi_ZMI/AAAAAAAArZw/9_h-EwmBH1w2HbDn5xMGpVPmQffsGGBrwCLcBGAsYHQ/s661/Screenshot_73.png)

13. Salin lah file 000-default.conf ke file kalian.

    Perintah : **cp 000-default.conf namafile**

    ![](https://1.bp.blogspot.com/-ye0gZDaM1fI/X74XR0tNoMI/AAAAAAAAraM/J8-nkC0dZoUV2DNSEOKv_ZVOwASRDEPlgCLcBGAsYHQ/s652/Screenshot_76.png)

    ![](https://1.bp.blogspot.com/-zh55beCUnXo/X74XVIEiDII/AAAAAAAAraQ/7DacyZd2mdgEL-0hKQRsGvFLlhBb2MlcwCLcBGAsYHQ/s645/Screenshot_77.png)

14. Masuk kedalam folder sites-available.

    Perintah : **cd /etc/apache2/sites-available**

    Lalu buka file yang telah dibuat.

    Perintah : **nano namafile**

    ![](https://1.bp.blogspot.com/-7m2zYJJEatM/X75KK00elCI/AAAAAAAArcw/XskhmvgILB4QHylXeBkBcJG3y_66MCZbACLcBGAsYHQ/s531/Screenshot_35.png)

15. Isilah file tersebut seperti pada gambar dibawah, kemudian save dengan Ctrl+o, enter lalu Ctrl+x.

    ![](https://1.bp.blogspot.com/-EI86hMKXQo8/X74YjmSVJFI/AAAAAAAArag/HzoAG_LMtys8wq4HnIpL-hGjIq7Q5VLgACLcBGAsYHQ/s797/Screenshot_37.png)

16. Copy file 1 ke file 2.

    Perintah : **cp (file yang ingin dicopy)  (file yang dituju)**

    ![](https://1.bp.blogspot.com/-jOVhhPQl-zE/X74Y1_BkSXI/AAAAAAAArao/2NpkSRzadUIqTC428EXI_P-WwpPW7ORhgCLcBGAsYHQ/s654/Screenshot_45.png)

17. Masuk kedalam file pengcopy-an yang kalian tuju sebelumnya.

    Perintah : **nano nama file**

    ![](https://1.bp.blogspot.com/-lrsXKfg72Ds/X74aJpedcAI/AAAAAAAAra8/o07b2wrlxmkUhgR2cBL_Vb2BrA9_wE70gCLcBGAsYHQ/s535/Screenshot_44.png)

18. Isilah file tersebut seperti pada gambar dibawah, kemudian save dengan Ctrl+o, enter lalu Ctrl+x.

    ![](https://1.bp.blogspot.com/-TE3Rf846XuQ/X74aUB-y9oI/AAAAAAAArbA/x4l_6rVecos1HgLRkvwsBFveZjCl5vMlACLcBGAsYHQ/s798/Screenshot_38.png)

19. Lihatlah apakah service port 80 telah berjalan atau belum.

    Perintah : **netstat -tlpn**

    ![](https://1.bp.blogspot.com/-E0q0Qy-PQzA/X74fjHVp_WI/AAAAAAAArcQ/Kg-7rJa2pmkkzT59EeWd2bacx0ZZenO8gCLcBGAsYHQ/s785/Screenshot_71.png)

20. Lalu aktifkan virtual host dengan perintah a2ensite.

    Perintah : **a2ensite namafile**

    ![](https://1.bp.blogspot.com/-d3kJR9ISSWs/X74a5LdqAUI/AAAAAAAArbQ/I4WEFCaQ4fgdhPbTgkZqSYa-K41rnbiNgCLcBGAsYHQ/s638/Screenshot_78.png)

21. Install lynx pada terminal.

    Perintah : **apt install lynx**

    ![](https://1.bp.blogspot.com/-9sUGCXEWvuQ/X74bbMlvWfI/AAAAAAAArbg/QkznZ83tiB8JdT03kgLXXDWtQ0rtwRyzQCLcBGAsYHQ/s590/Screenshot_79.png)

22. Lalu kita muat ulang apache2 nya terlebih dahulu.

    Perintah : **systemctl reload apache2**

    ![](https://1.bp.blogspot.com/-iT1IgkdYaow/X74cMrA8jcI/AAAAAAAArbo/pOOAVvcoFqwPSPNms93HnaMo8Q8SnD8fQCLcBGAsYHQ/s545/Screenshot_80.png)

**TEST BY LYNX!**

1. Masuklah kedalam lynx kalian.

   Perintah : **lynx servername** 

   ![](https://1.bp.blogspot.com/-AevSXDWBU7w/X74cWCltDNI/AAAAAAAArbs/JOSvxUsI6is4uXi6TOuJxT9y2fXEvaEMwCLcBGAsYHQ/s489/Screenshot_81.png)

2. Inilah tampilan nya! jika ingin keluar, silahkan klik 'Q' lalu 'Y'.

   ![](https://1.bp.blogspot.com/-QRjvwbmTUyA/X74cYjh-4wI/AAAAAAAArbw/smMXtjeTpQYpWPBIppcvVryThLRGgtWuQCLcBGAsYHQ/s798/Screenshot_82.png)

3. Masuklah kedalam lynx kalian dengan menggunakan servername kalian yang lain, jika kalian membuat nya lebih dari satu.

   Perintah : **lynx servername**

   ![](https://1.bp.blogspot.com/-1HqU0mUdXKY/X74ca7vxjzI/AAAAAAAArb0/XG_ByKJ8pJUHA5HOtSpDdR_oWKKaE2vcACLcBGAsYHQ/s489/Screenshot_83.png)

4. Inilah tampilan nya! jika ingin keluar, silahkan klik 'Q' lalu 'Y'.

   ![](https://1.bp.blogspot.com/--rkPiHszTGw/X74cmhz8xQI/AAAAAAAArcA/lpSBlh-A41EMLx7Bw4Fk3KdimlXDXdS2ACLcBGAsYHQ/s798/Screenshot_84.png)






                                                                      ~SEMOGA BERMANFAAT~