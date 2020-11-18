1. Buatlah user dengan divisi nya masing - masing dan 5 file laporan disetiap folder nya, dengan permission yang tepat, sesuai user dan group nya masing - masing, dengan chmod, chown dan (user, group, other atau UGO).

Divisi 1
Group : Tech Leader Developer
Folder : System Administration
User : 10

Divisi 2
Group : Tech Lead Developer
Folder : Project Management
Uer : 5

 Mari Kerjakan >>>

**DIVISI 1**

1. Membuat user dengan perintah **useradd**

   ![](https://1.bp.blogspot.com/-zCxKxYbXZos/X7OVWpsXpaI/AAAAAAAArBY/voY7zHCXEs4BijXfgr2yTr7t7j3xoDUNgCLcBGAsYHQ/s381/Screenshot_1.png)

2. Buatlah folder / direktory dengan menggunakan perintah **mkdir**.
3. Lalu membuat group dengan perintah **groupadd**.
4. Setelah itu, daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan perintah **usermod -a nama user -d nama folder -G nama group.**

   ![](https://1.bp.blogspot.com/-AFTmpFoyFfU/X7OVz7l6AXI/AAAAAAAArBg/qctEpJhsFGYHCD5-GtHO5jwVaY7fe9DnACLcBGAsYHQ/s775/Screenshot_4.png)

5. Lihatlah daftar group dan user dengan memasukkan perintah **cat/etc/group.**

   ![](https://1.bp.blogspot.com/-nLlbvNAU6eM/X7OYEmj5MdI/AAAAAAAArBs/nzasp9C0c1Imks1rcqjF6mQ2QmieR7tSACLcBGAsYHQ/s338/Screenshot_5.png)


   ![](https://1.bp.blogspot.com/-eXqBVukRNVI/X7OYNXru94I/AAAAAAAArBw/CsbVBGwlEzEXdp0vtY1m2726o1_IcmOuwCLcBGAsYHQ/s793/Screenshot_6.png)


6. Setelah itu, mari membuat 5 file dalam folder tersebut dengan menggunakan perintah **touch.**
7. Lalu lihat lah hasilnay dengan perintah **ls.**

   ![](https://1.bp.blogspot.com/-CVrC72sR-0Q/X7OYzMMlFHI/AAAAAAAArB4/y741svAXWUQA5mYewt7aAQu4f8RZKCbHQCLcBGAsYHQ/s692/Screenshot_8.png)

8. Kita ubah permission file sebelumnya menggunakan  **chmod u+w namafile.**
9. Kemudian check dengan menggunaka perintah **ls -lah.**

   ![](https://1.bp.blogspot.com/-AvZcBKiWphE/X7Ob5BCsqzI/AAAAAAAArCM/5cfDOUOCVPUoWVPlB7CtxJRNGc7A-dIZQCLcBGAsYHQ/s645/Screenshot_11.png)

10. Lalu kita akan mengubah kepemilikan file / folder ke user lain dengan perintah **chown** dan check dengan perintah **ls -lah.**

      ![](https://1.bp.blogspot.com/-hl5Q4WUfUWk/X7Oc16Y9AmI/AAAAAAAArCU/uqPmz8okSM8ZKI7EqTxj1TfCOYxrtho0ACLcBGAsYHQ/s802/Screenshot_12.png)

11. Lakukan Pengecheckan
      - Masukkan perintah **su nama user.**
      - Lalu masukan **nano namafile** (nano : command line text editor).

      ![](https://1.bp.blogspot.com/-pa9ttAPEq0c/X7OelG6ISuI/AAAAAAAArCg/JiyJ_pEnbFYt4nL6AzwMfNFNQ-zqmGC9ACLcBGAsYHQ/s672/Screenshot_13.png)

12. Jika terdapat tulisan unwritable, berarti user jimin tidak memiliki akses untuk menulis, keculi user root memberi akses kepada user jimin untuk menulis.

      ![](https://1.bp.blogspot.com/--tySlsfy5kI/X7OfcTglTcI/AAAAAAAArCo/QxYmPTSUlyoMlxMX4DdwdHYYyeyHUMdaQCLcBGAsYHQ/s799/Screenshot_15.png)

**DIVISI 2**

1. Membuat user dengan perintah **useradd**

   ![](https://1.bp.blogspot.com/-pDyxen4LqsY/X7Og23qTghI/AAAAAAAArC0/azTnqu7fbBcIed924PaO1hCI0sjbk1hAwCLcBGAsYHQ/s356/Screenshot_2.png)

2. Buatlah folder / direktory dengan menggunakan perintah **mkdir.**
3. Lalu membuat group dengan perintah **groupadd.**
4. Setelah itu, daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan perintah **usermod -a nama user -d nama folder -G nama group.**

   ![](https://1.bp.blogspot.com/-XJdW0ZZMAlg/X7OhblATUgI/AAAAAAAArC8/cqotPoQ_Fu8ZaFiInRYQryuSGVmG_UKxwCLcBGAsYHQ/s735/Screenshot_32.png)

5. Lihatlah daftar group dan user dengan memasukkan perintah **cat/etc/group.**

   ![](https://1.bp.blogspot.com/-cl24JhfjXaY/X7Oh1_6YAEI/AAAAAAAArDE/0KpI6wPyhswnBvgIMjs0QRbKdkFZDhISgCLcBGAsYHQ/s338/Screenshot_33.png)


   ![](https://1.bp.blogspot.com/-ZvbOiC119kU/X7Oh80OLKeI/AAAAAAAArDI/iDmQEWA1lIsAHDCE2BYqpLGwrSXod40_ACLcBGAsYHQ/s797/Screenshot_34.png)

6. Setelah itu, mari membuat 5 file dalam folder tersebut dengan menggunakan perintah **touch**.
7. Lalu lihat lah hasilnay dengan perintah **ls.**

   ![](https://1.bp.blogspot.com/-klnxersibrU/X7OiQiFt01I/AAAAAAAArDU/N6Aq4GvyPt4-Vew_-gV6FcOfb1HrpOBWwCLcBGAsYHQ/s694/Screenshot_35.png)

8. Kita ubah permission file sebelumnya menggunakan  **chmod ugo+rwx namafile.**
9. Kemudian check dengan menggunaka perintah **ls -lah.**

   ![](https://1.bp.blogspot.com/-AkYpp_aimHM/X7OihUortNI/AAAAAAAArDc/24QbAbO8ZzIM2ENNO5Vinjq6NzbvDfkhACLcBGAsYHQ/s663/Screenshot_7.png)

10. Lalu kita akan mengubah kepemilikan file / folder ke user lain dengan perintah **chown** dan check dengan perintah **ls -lah.**

   ![](https://1.bp.blogspot.com/-GIexHqlpwFI/X7Oi1wAQluI/AAAAAAAArDk/5cPbPDl6kcc8VmziG79k0HH9mBp8Sxw6wCLcBGAsYHQ/s802/Screenshot_8.png)

11. Lakukan Pengecheckan
      - Masukkan perintah **su nama user.**
      - Lalu masukan **nano namafile** (nano : command line text editor).

   ![](https://1.bp.blogspot.com/-K7SSQsIv9p4/X7OjEm2WJ1I/AAAAAAAArDo/OqWqoGdRzxYTNqgQBl5EkjwXJqvSMPIKQCLcBGAsYHQ/s641/Screenshot_9.png)

12. Jika terdapat tulisan "directory is not writable", berarti user jake tidak memiliki akses untuk menulis dan hanya user yang telah terdaftar saja yang bisa menulis.

   ![](https://1.bp.blogspot.com/-8NkJ93qFTgs/X7OjOsza6dI/AAAAAAAArDw/1gfr_3M8a1ooW2AZMJGOOuayAwImoDfVACLcBGAsYHQ/s800/Screenshot_10.png)

13. masukkan perintah **chgrp namagroup namafile** untuk merubah kepemilikan group terhadap file atau direktori.


   ![](https://1.bp.blogspot.com/-B0bXH6GPcfU/X7Oj-mb-MUI/AAAAAAAArD8/tf2G5oWRWkYd3fefM39BgOzKq9O4iYFzgCLcBGAsYHQ/s715/Screenshot_14.png)





2.) Tentukan subnet yang diperlukan untuk membangun network untuk 120 orang CIDR / untuk setiap divisi?

    IP Address          : 192.168.28.1/25
    Rumus               : 2^(32-25) : 2^7 : 128
    Broadcast           : 192.168.28.126
    Network             : 192.168.28.0
    Host min            : 192.168.28.1
    Host Max            : 192.168.28.126
    Range Host IP Aktif : 192.168.28.1 - 192.168.28.126
    Subnetmask          : 255.255.255.(256 - 128)
                          255.255.255.128