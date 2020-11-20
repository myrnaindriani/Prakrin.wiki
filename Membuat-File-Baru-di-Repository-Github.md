Apa itu Github? **Github** adalah sebuah situs yang menyediakan layanan hosting _remote repository_ ( dengan menggunakan git ) sehingga anggota tim bisa saling bekerja sama dalam membangun sebuah program dengan mudah. Cukup _**push**_ untuk men-submit dan _**fecth**_ untuk mengunduh pemutakhiran. Github menawarkan paket gratis untuk Project Open Source dan juga komersial.

Mari membuat file!!!

1. Ketikkan perintah **mkdir** untuk membuat folder baru.

    Contoh : _mkdir PrakrinMyr_

    ![](https://1.bp.blogspot.com/-NUHL38Uc2rY/X7eEkPB9s1I/AAAAAAAArI8/uynXr341zkcMpSFd0mj6BDtEytIxegXIQCLcBGAsYHQ/s288/Screenshot_5.png)

2. Masuklah kedalam folder yang telah kalian buat dengan perintah **cd namafolder/**.

    Contoh : _cd PrakrinMyr/_

    ![](https://1.bp.blogspot.com/-4C5cIbqjU6U/X7eFMMg6YeI/AAAAAAAArJE/j7Yf-Pufv7sO15CoWGkrj3QB3tEp6jRaQCLcBGAsYHQ/s268/Screenshot_6.png)

3. Buatlah file dengan menggunakan perintah **touch**.

    Contoh : _touch laporan_PKL.txt_

   ![](https://1.bp.blogspot.com/-f3YDf7u7ApQ/X7eGHnDwTtI/AAAAAAAArJQ/fhx3S18Xt-4RIcK9TAIBYM_D5OfUV5xjwCLcBGAsYHQ/s414/Screenshot_7.png)

4. Untuk menampilkan satu atau lebih data string kedalam internet, gunakan perintah **echo.**

    Contoh : _echo "laporanTKJ" < laporan_PKL.txt_

   ![](https://1.bp.blogspot.com/-5PHrs183d4I/X7eIAvuyOVI/AAAAAAAArJc/gKRYoVJAMoEd29geLLhxRYANLIZkzAbmQCLcBGAsYHQ/s518/Screenshot_8.png)

5. Membuat repository baru dengan perintah **git init .**

    Contoh : _git init ._

   ![](https://1.bp.blogspot.com/-ardlKkge3TI/X7eIn2GsjdI/AAAAAAAArJk/3TdpQj9-OlMLjURKTBpPU1SA0Gg3GvdZQCLcBGAsYHQ/s524/Screenshot_9.png)

6. Tambahkan file kedalam index dengan menggunakan perintah **git add .**

    Contoh : _git add ._

   ![](https://1.bp.blogspot.com/-wrfgZXBYftc/X7eJOn2ALtI/AAAAAAAArJw/gbW-qngx-X8esfjx7e6Wv4Y9MzhhH8YsgCLcBGAsYHQ/s311/Screenshot_10.png)

7. Mari mengatur konfigurasi sesuai dengan keinginan pengguna, seperti menggunakan email, username, algoritma untuk diff, format file, dll dengan menggunakan perintah **git config --global user.email/username/format file dll**.

   Contoh : _git config --global user.email "indrianimyrna@gmail.com"_

   ![](https://1.bp.blogspot.com/-XzZH2bjX6RY/X7eK1hzL1UI/AAAAAAAArKE/8WHSyjnT9rQCHT0eTTnBrLpt6eLrs-pVQCLcBGAsYHQ/s691/Screenshot_12.png)
   
   Contoh : _git config --global user.username "myrnaindriani"_

   ![](https://1.bp.blogspot.com/-hUHDWV636z4/X7eLG9xebBI/AAAAAAAArKM/V7nJrpakaboQay5PI8kR_qjJvZ4fm3P6gCLcBGAsYHQ/s600/Screenshot_13.png)

8. Agar user bisa menhungkan repository local ke remote server gunakan perintah **git remote add origin**.

   Contoh :  _git remote add origin_ 

   ![](https://1.bp.blogspot.com/-CZkRJEBS3TY/X7eMWWGVAkI/AAAAAAAArKY/AwvwNy_fTHUCGRyVjOHIqU2mySDtPJ5uACLcBGAsYHQ/s771/Screenshot_14.png)

9. Masukkan perintah **git remote -v** untuk menampilkan repository yang sedang dikonfigurasi.

   Contoh : _git remote -v_

   ![](https://1.bp.blogspot.com/-5gCA3h3npHo/X7eMupbPkfI/AAAAAAAArKg/FalGLDZT33ki0TrCe1nVA7mQRS3PWZN8gCLcBGAsYHQ/s492/Screenshot_15.png)

10. Gunakan perintah **git commit** untuk melakukan commit pada perubahan ke head. Ingat, bahwa perubahan apapun yang di commit tidak akan langsung ke remote repository.

    Contoh : _git commit -m "isi dengan keterangan untuk commit"_

    ![](https://1.bp.blogspot.com/-Ek9h8rDYNek/X7eVKroQAAI/AAAAAAAArKw/YiVwQXTxY0wJ7W6hKDqTzDDEkNeSot2lgCLcBGAsYHQ/s495/Screenshot_16.png)

11. Agar push mengirimkan perubahan kemaster branch dari remote repository yang berhubungan dengan direktori kerja kalian, gunakan lah perintah **git push**.

    Contoh : _git push origin master_
    - lalu masukkan username github,
    - dan password github kalian.

    ![](https://1.bp.blogspot.com/-g_oCdjcVxt4/X7eWIwjlrlI/AAAAAAAArK4/J0gAycQ1LZA9_QB766bfwQKBsC_YH_BBgCLcBGAsYHQ/s576/Screenshot_17.png)

12. Untuk menampilkan daftar commits yang ada dibranch beserta detail nya, silahkan masukkan perintah **git log**.

       Contoh : _git log_

    ![](https://1.bp.blogspot.com/--wwta8PyTLA/X7eXR1gIMVI/AAAAAAAArLE/2wWpaEtiZxIyLF_Un-WystWdO7xWlw5uACLcBGAsYHQ/s414/Screenshot_18.png)

13. Kemudian buka lah github pada desktop kalian, jika pada branch telah terdapat file yang telah kalian buat, maka Membuat File Baru di Repository Github kalian telah berhasil.

      Contoh : _Github Account > Code > Branches_

    ![](https://1.bp.blogspot.com/-gXDOC_DWnl8/X7eYXw57LyI/AAAAAAAArLY/vXW_ghIF_RUPzxJf-mjMW3sd3-VjKkDAQCLcBGAsYHQ/s1312/Screenshot_19.png)
