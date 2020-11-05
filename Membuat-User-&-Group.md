1.	Membuat user baru dengan menggunakan perintah **useradd.**

        Contoh: useradd myrnaaa

       ![](https://1.bp.blogspot.com/-MRLQmfY50Ao/X6OU4ubzA_I/AAAAAAAAqWk/tBxrgA0zP6oHkFZisFMLxbuiJrzLpAt9ACLcBGAsYHQ/s352/Screenshot_22.png)

2.	Lalu membuat group baru dengan perintah **groupadd.**

        Contoh: groupadd direktur_kerjasama


       ![](https://1.bp.blogspot.com/-AVx8ouYFiUo/X6OU-aDNViI/AAAAAAAAqWo/SAeY10Qy5KIcZHlqIFY9m6lGzCuAvF2bQCLcBGAsYHQ/s439/Screenshot_23.png)
        
3.	Untuk membuat folder / directory, masukkan perintah **mkdir.**

        Contoh: mkdir manajer_kerjasama_umum

       ![](https://1.bp.blogspot.com/-2IL_DJBLuHY/X6OVFP6Tf5I/AAAAAAAAqWs/uyb5uzFm4AAdP7QBvqqU8QsFXQoYi_szgCLcBGAsYHQ/s450/Screenshot_24.png)
 
4.	Setelah itu, daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan perintah **usermod -a nama user -d nama folder -G nama group.**

        Contoh: usermod -a myrnaaa -d mkdir manajer_kerjasama_umum -G direktur_kerjasama


       ![](https://1.bp.blogspot.com/-pASdD6E2Eng/X6OVZiQwhFI/AAAAAAAAqW4/rx0kxd7JKH0JNsIr9b02H3IWbIdf-SNogCLcBGAsYHQ/s752/Screenshot_25.png)
 
5.	Terakhir, untuk melihat daftar group dan user nya gunakan perintah **cat /etc/group**

        Contoh: cat /etc/group


       ![](https://1.bp.blogspot.com/-tsPv6fHjFKU/X6OVjyRFrwI/AAAAAAAAqW8/a0R05LpmSygra6iA6lLFxSAW-MAzaenPQCLcBGAsYHQ/s341/Screenshot_26.png)

6.     Inilah hasilnya


      ![](https://1.bp.blogspot.com/-TGRutpky6Mo/X6Oc4dPXgRI/AAAAAAAAqXM/Zn9oqo5l-oMMnSz1_7iw8rFN3mK5uqNmQCLcBGAsYHQ/s795/Screenshot_3.png)

