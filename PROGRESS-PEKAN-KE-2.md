# WEEK 2

## Membuat Aplikasi Angular

* Sebelum memulai pastikan komputer sudah terinstall NodeJs dan Angular
* Membuat project baru Angular, buka CMD lalu ketik **ng new shoes-app**. Pada saat proses pembuatan project akan muncul beberapa pertanyaan, ketik **Y** lalu **enter**
* Kemudian akan muncul pertanyaaan Which stylesheet format would you like to use? lalu pilihlah **SCSS** untuk membuat pengaturan style desain menggunakan CSS.
* Setelah menginstall Angular, buka folder shoes-app dengan mengetikkan **cd shoes-app**, setelah itu ketik **ng s --o** lalu ketik **Y**
* Maka akan terlihat tampilan pertama Angular di browser
* Sebelum memulai untuk membuat aplikasi atau project, tambahkan material design kedalam project Angular dengan mengetikkan perintah **ng add @angular/material**, untuk material desain dapat diakses melalui http://material.angular.io
* Lalu membuat modul, sesuai dengan desain aplikasi yang akan dibuat makan akan terdapat dua modul yaitu: AppModule (sudah dibuat secara default) dan AplikasiProdukModule
* Untuk membuat module tersebut ketikkan perintah **ng g module aplikasi-produk**
* Setelah membuat modul, buatlah halaman baru dengan cara mengetikkan **ng g c cover** (halaman untuk halaman website pertama)
* **ng g c cover** perintah tersebut akan membuat komponen baru yang secara otomatis akan masuk kedalam modul AplikasiProdukModule
* Buatlah folder dalam **app** dengan nama **material**, buat file didalam folder material dengan nama **material.ts** dan isi file tersebut dengan kode berikut
<img width="960" alt="material" src="https://user-images.githubusercontent.com/84333983/121797663-ec0fbd00-cc4b-11eb-886e-5489e026d98c.PNG">
<img width="960" alt="material 2" src="https://user-images.githubusercontent.com/84333983/121797665-edd98080-cc4b-11eb-99cc-507d0518666e.PNG">

* Berikutnya buka file **app.module.ts** dan import modul-modul material design
* Setelah itu mengatur router
<img width="960" alt="routing" src="https://user-images.githubusercontent.com/84333983/121797666-ee721700-cc4b-11eb-8104-0db1538b9de2.PNG">

## Mendesain Tampilan Cover

* Sebelum kehalaman login, register, dan forgot saya membuat halaman cover sebagai berikut
<img width="960" alt="cover jadi" src="https://user-images.githubusercontent.com/84333983/121797668-efa34400-cc4b-11eb-9998-ae1b18f88a1f.PNG">

* Saya memakai dua button satu untuk login dan satu lagi untuk create account atau register
* berikut codenya
<img width="960" alt="cover kode" src="https://user-images.githubusercontent.com/84333983/121797687-ff228d00-cc4b-11eb-9586-14c5a50b32f2.PNG">