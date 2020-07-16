                                           *** Langkah-langkah pembuatan aplikasi CRUD sederhana ***

Pada pertemuan kali ini kita akan membuat aplikasi CRUD sederhana, dengan melanjutkan tugas sebelumnya yaitu form login. 
CRUD sendiri merupakan singkatan dari Create, Read, Update dan Delete. Jadi project yang akan dibuat kali ini mengandung semua komponen CRUD diatas. Pertama yang akan kita buat yaitu Read.
Jangan lupa, sebelum membuat tugas menggunakan codeigniter ini, aktifkan xampp terlebih dahulu

![image](https://user-images.githubusercontent.com/62317429/87643478-cad2e380-c6ff-11ea-94bd-4aaba041015e.png)


pertama, buat database terlebih dahulu pada Mysql, kemudian koneksikan database dengan kode pada framework CI4 dengan memasukkan alamat dari database kedalam salah satu file yaitu file Database.php. kemudian isi seperti gambar dibawah ini

![1](https://user-images.githubusercontent.com/62317429/87631773-ed0f3600-c6ec-11ea-8c17-dbdc43df28a7.jpg)


Isi hostname dengan nama host,isi username dengan nama username, password dikosongkan kemudian isikan nama database sesuai dengan database yang sudah dibuat. Jika sudah maka buat tabel agar dapat dibaca atau dilihat melalui link localhost:8080. Pastikan tabel yang akan dimunculkan sesuai dengan tabel dari database yang sudah di koneksikan. Sehingga akan menjadi seperti gambar dibawah ini. 

![2](https://user-images.githubusercontent.com/62317429/87631776-eed8f980-c6ec-11ea-8a77-e9b35b8a09e1.jpg)


EDIT

Selanjutnya kita akan membuat fungsi Update atau edit data. Caranya pertama kita akan menambahkan link untuk memanggil form edit ke masing-masing baris data yang dilakukan pada user_view di folder app/Views
Tambahkan link <a href untuk memanggil fungsi edit di controller user dengan parameter  user_id
Kita juga akan menambahkan kolom aksi untuk sebagai tempat bagi link Edit dan Delete. Cara menambahkan atau membuatnya seperti gambar dibawah ini

![edit 1](https://user-images.githubusercontent.com/62317429/87631809-f8faf800-c6ec-11ea-94af-ca25fde11fe7.jpg)


Hasilnya ketika dijalankan akan menjadi seperti gambar dibawah ini, akan terdaat link edit pada kolom aksi

![edit 2](https://user-images.githubusercontent.com/62317429/87631811-fa2c2500-c6ec-11ea-9cbf-01fc33bd5bda.jpg)


Selanjutnya kita akan menambahkan form edit yang akan ditampilkan ketika link edit di klik. Caranya adalah tambahkan fungsi edit dan update di controller user untuk mengupdate data dari form kedatabase

![edit 3](https://user-images.githubusercontent.com/62317429/87631813-fa2c2500-c6ec-11ea-8d29-280cca91b8f2.jpg)


Kemudian buatlah file bernama edit_user_view.php  pada folder Views

![edit 4](https://user-images.githubusercontent.com/62317429/87631817-fb5d5200-c6ec-11ea-9e10-b24bd25db163.jpg)


Sehingga ketika link edit di klik akan memunculkan form baru untuk mengedit data user

![edit 5](https://user-images.githubusercontent.com/62317429/87631818-fbf5e880-c6ec-11ea-9cb7-6ac0585699b1.jpg)


Kemudian, coba melakukan update data

![edit 6](https://user-images.githubusercontent.com/62317429/87631819-fc8e7f00-c6ec-11ea-8a99-8bf581098a22.jpg)


Lalu hasilnya

![edit 7](https://user-images.githubusercontent.com/62317429/87631820-fd271580-c6ec-11ea-8f9e-e6c18ee68556.jpg)


DELETE

Selanjutnya, membuat fungsi Delete
Tambahkan link untuk Delete pada kolom aksi yang sudah dibuat. Buat pada file user_view.php

![delete 1](https://user-images.githubusercontent.com/62317429/87631795-f4ceda80-c6ec-11ea-9637-66575f97f17e.jpg)


Hasilnya 

![delete 2](https://user-images.githubusercontent.com/62317429/87631797-f5677100-c6ec-11ea-9188-ce00921b2512.jpg)


Selanjutnya tambahkan fungsi delete pada file user.php

![delete 3](https://user-images.githubusercontent.com/62317429/87631801-f6000780-c6ec-11ea-820a-564369ffdf81.jpg)


Tambahkan fungsi delete user pada file modeluser

![delete 4](https://user-images.githubusercontent.com/62317429/87631802-f6989e00-c6ec-11ea-896b-d713c7da4c85.jpg)


Kemudian jangan lupa untuk menambahkan alert sebagai konfirmasi akan menghapus data. Untuk alert sederhana, cukup tambahkan pada file user_view.php pada bagian link Delete.
Hasil nya, ketika link Delete di klik maka akan muncul konfirmasi alert seperti dibawah ini

![delete 5](https://user-images.githubusercontent.com/62317429/87631804-f7313480-c6ec-11ea-8857-55f33be9c08c.jpg)


Ketika di klik OK maka secara otomatis data akan terhapus, disini kita akan mencoba menghapus user dengan nama Bill Gates
Dan ketika OK pada alert di klik maka, secara otomatis user akan hilang dari table

![delete 6](https://user-images.githubusercontent.com/62317429/87631807-f8626180-c6ec-11ea-9165-6b574f559785.jpg)


ADD_USER

Terakhir, membuat tambahkan atau add user dengan cara pertama buatlah file add_user_view.php pada folder app\views.

![add user 1](https://user-images.githubusercontent.com/62317429/87631778-ef719000-c6ec-11ea-89ff-7304005bd93c.jpg)


Lalu, tambahkan fungsi add_new dan save pada controller user.php

![add user 2](https://user-images.githubusercontent.com/62317429/87631781-f0a2bd00-c6ec-11ea-8fa1-497cff5bd1c2.jpg)


Selanjutnya tambahkan fungsi saveUser pada file usermodel.php

![add user 3](https://user-images.githubusercontent.com/62317429/87631785-f13b5380-c6ec-11ea-9100-601ba4b032fa.jpg)


Kemudian hasilnya ketika di run pada localhost akan memunculkan sebuah link Tambah Data yang nantinya ketika link tersebut di klik maka akan masuk kehalaman untuk menambahkan data atau user

![add user 4](https://user-images.githubusercontent.com/62317429/87631786-f13b5380-c6ec-11ea-833e-81ba44f47a5d.jpg)


Ketika link Tambah data di klik, maka akan berpindah kehalaman untuk menambahkan user atau data baru pada table yang kemudian akan secara otomatis masuk kedalam database yang sebelumnya sudah dibuat

![add user 5](https://user-images.githubusercontent.com/62317429/87631787-f1d3ea00-c6ec-11ea-9c4d-262ae6e96bc3.jpg)


ketika di klik save, maka data akan langsung masuk kedalam tabel dan database

![add user 6](https://user-images.githubusercontent.com/62317429/87631788-f3051700-c6ec-11ea-9a72-d91bca2fdce6.jpg)


Didalam database

![add user 7](https://user-images.githubusercontent.com/62317429/87631791-f39dad80-c6ec-11ea-8dbf-d93068a6de57.jpg)


Untuk tugas terakhir,yaitu mengkoneksikan file CRUD dengan form login yang sebelumnya sudah dibuat.
Dimana ketika email dan password pada form login sesuai dengan data yang ada didatabase atau dengan kata lain email dan password terdaftar pada database maka  ketika button login di klik akan muncul halaman user dan membaca  halaman database. Jangan lupa untuk mengarahkan form login ke halaman CRUD yang sudah dibuat. Edit code pada bagian view, model dan controllers.
Sehingga nanti form login akan mengarah ke halaman CRUD.


                                              ***MAAFKAN JIKA BANYAK TERDAPAT KEKURANGAN DALAM TUGAS SAYA***
                                               ***KARENA SEJATINYA KESEMPURNAAN HANYA MILIK ALLAH SWT :v***
                                                               SEKIAN DAN TERIMAKASIH
