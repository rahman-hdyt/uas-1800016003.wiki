# Membuat FrontEnd
### A. Membuat Halaman Form Login dan CRUD
1. Buat project angular di cmd "ng new admin-apl"
2. Masuk ke folder project yang telah dibuat.

![image](https://user-images.githubusercontent.com/62318109/88614523-1f8c3c00-d0ba-11ea-9bf8-427256656204.png)

3. Buat halaman untuk crud nya yaitu buku-alamat. Masukkan perintah "ng g c buku-alamat". Kemudian buat juga modulenya, masukkan perintah "ng g module buku-alamat".

![image](https://user-images.githubusercontent.com/62318109/88624086-93394380-d0d0-11ea-8f43-33505b4fceaf.png)

4. Buat halaman untuk form login, masukkan perintah "ng g c login".

![image](https://user-images.githubusercontent.com/62318109/88614972-21a2ca80-d0bb-11ea-9902-50c70addba16.png)

5. Pasang material design sebagai UI. Masukkan perintah "ng add @angular/material".

6. Buat folder baru yaitu app/material/material.ts. Fungsi file material.ts adalah menampung semua import material design agar tidak melakukan pengimportan berulang. Isi file tersebut adalah sebagai berikut : 

![image](https://user-images.githubusercontent.com/62318109/88615969-2b2d3200-d0bd-11ea-9346-08e4cf0da52e.png)
![image](https://user-images.githubusercontent.com/62318109/88616020-4304b600-d0bd-11ea-849b-ea50497652b1.png)

7. Buka app.module.ts dan importkan material.ts sebagai penampung semua import material design.

![image](https://user-images.githubusercontent.com/62318109/88624413-1fe40180-d0d1-11ea-80bc-9a2e8b49c168.png)

![image](https://user-images.githubusercontent.com/62318109/88624447-2d998700-d0d1-11ea-9cde-76d0d8227821.png)

8. Buka appp.component.html lalu tambahkan code

 ![image](https://user-images.githubusercontent.com/62318109/88624583-705b5f00-d0d1-11ea-8756-95c0fdf56112.png). 

Fungsi nya adalah sarana untuk menampilkan halaman-halaman lain.

9. Buka app.routing-module.ts lalu sesuaikan dengan code seperti berikut :
 
![image](https://user-images.githubusercontent.com/62318109/88642265-76116e80-d0ea-11ea-939a-73a2e8d1c997.png)
 
ketika project dijalankan, akan diarahkan ke halaman login (*lihat path). router ini ditambahkankan dalam module AppModule,  maka halaman login.component.html akan ditampilkan didalam <router-outlet> yang berada didalam app.component.ts.

10. Buka login.component.html, lalu masukkan code : 

![image](https://user-images.githubusercontent.com/62318109/88643057-6cd4d180-d0eb-11ea-9f5a-2d7024bbcd7b.png)

11. Buka login.component.css lalu berikan pengaturan : 

![image](https://user-images.githubusercontent.com/62318109/88644535-4879f480-d0ed-11ea-84ce-2ac8cec37bdc.png)

### Ingat jangan lupa berikan import FormsModule pada app.module.ts agar [(ngModel)] dapat berjalan.

12. Buka login.component.ts lalu sesuaikan code nya seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/88645699-9fcc9480-d0ee-11ea-99af-0afbaab793f9.png)

Pada login.component.ts terdapat validasi sederhana yang mana usernam dan juga password sudah ditentukan sebelum masuk ke halaman utama. Selain itu juga ditambahkan alert ketika ada ketidakcocokan.

13. Buka buku-alamat.module.ts lalu sesuaikan codenya menjadi seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/88643676-35b2f000-d0ec-11ea-90ba-dfceffc7a746.png)

Secara default ketika login halaman akan diarahkan ke path app/buku-alamat (*lihat component dan declaration).

14. Jalankan program pada browser dengan alamat : localhost:4200

![image](https://user-images.githubusercontent.com/62318109/88644177-ddc8b900-d0ec-11ea-8024-6d5858b05d00.png)

![image](https://user-images.githubusercontent.com/62318109/88644340-09e43a00-d0ed-11ea-830b-530f9133dec7.png)

Untuk Username yang telah diatur adalah rhidayat@gmail.com dengan password '12345' : 

![image](https://user-images.githubusercontent.com/62318109/88645939-e0c4a900-d0ee-11ea-8dcd-9412d5bdff57.png)

Tampilan ketika login berhasil : 

![image](https://user-images.githubusercontent.com/62318109/88646062-fdf97780-d0ee-11ea-88b8-be1cc20c5f05.png)

15. Selanjutnya membuat dialog penambahan alamat. Buka cmd, masuk ke dalam folder project lalu buat component tambah-alamat dengan perintah " ng generate c buku-alamat/tambah-alamat"
Component akan dibuat didalam folder buku-alamat, karena tambah-alamat adalah bagian dari buku-alamat.

![image](https://user-images.githubusercontent.com/62318109/88647900-b07e0a00-d0f0-11ea-9d41-3c3c775148e5.png)

16. Berikan entryComponent pada app.module.ts, kemudian tambahkan compoonent tambah alamat.

![image](https://user-images.githubusercontent.com/62318109/88648122-e0c5a880-d0f0-11ea-8204-9a03e469c6a7.png)

17. Buka tambah-alamat.componetn.html lalu berikan view seperti berikut : 
![image](https://user-images.githubusercontent.com/62318109/88648607-5c275a00-d0f1-11ea-88df-5a0528f67826.png)

18. Tambahkan perintah untuk menampilkan dialog tambah-alamat. Buka buku-alamat.component.ts lalu tambahkan code : 

![image](https://user-images.githubusercontent.com/62318109/88648919-a4467c80-d0f1-11ea-896e-98b7ced17d70.png)

19. Tambahkan trigger tambah alamat pada button Tambah Alamat di buku-alamat.component.html : 

![image](https://user-images.githubusercontent.com/62318109/88649181-db1c9280-d0f1-11ea-9244-7a28adca6795.png)

Hasilnya : 

![image](https://user-images.githubusercontent.com/62318109/88649280-eec7f900-d0f1-11ea-9bd8-ef8dcbc57ef5.png)


20. Selanjutnya membuat dialog detail alamat. Buka cmd, masuk ke dalam folder project lalu buat component detail-alamat dengan perintah " ng generate c buku-alamat/detail-alamat".

![image](https://user-images.githubusercontent.com/62318109/88649501-1d45d400-d0f2-11ea-9088-7e3ff366202a.png)

21. Buka detail-alamat.component.html lalu buat view seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/88649697-4d8d7280-d0f2-11ea-9e8d-219c1a09519b.png)

22. Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada buku-alamat.component.ts dan buat juga fungsi untuk membuka dialog seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/88650008-8decf080-d0f2-11ea-857c-ec00c6d0a740.png)

23. Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada buku-alamat.component.html.

![image](https://user-images.githubusercontent.com/62318109/88650233-bd9bf880-d0f2-11ea-81db-657f4f7a4634.png)

Tambahkan dulu data sebagai contoh pada buku-alamat.component html. Lalu hasilnya sebagai berikut : 

![image](https://user-images.githubusercontent.com/62318109/88650659-1ff4f900-d0f3-11ea-982f-fcd033bb4d6b.png)

24. Selanjutnya membuat dialog konfirmasi hapus. Buka cmd, masuk ke dalam folder project lalu buat component detail-alamat dengan perintah " ng generate c buku-alamat/dialog-konfirmasi".

![image](https://user-images.githubusercontent.com/62318109/88650928-621e3a80-d0f3-11ea-8ee1-ef923b223601.png)

25.  Tambahkan komponen DialogKomfirmasiComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Import komponen DialogKonfirmasiComponent pada Buku-alamat.component.ts dan tambahkan fungsi untuk menampilkan dialog.

![image](https://user-images.githubusercontent.com/62318109/88651193-9c87d780-d0f3-11ea-9326-3e5e47a706bb.png)

26. Buka dialog-konfirmasi/dialog-konfirmasi.html, lalu buat view seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/88651325-bfb28700-d0f3-11ea-95c6-540440469cb7.png)

27. Tambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![image](https://user-images.githubusercontent.com/62318109/88651472-e244a000-d0f3-11ea-97b9-6bd812a49385.png)

Kondisional if(result == 'true') pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. 

Hasilnya : 

![image](https://user-images.githubusercontent.com/62318109/88651602-07391300-d0f4-11ea-8363-cf30580880c7.png)


# Membuat BackEnd
Kita akan membuat rest-api menggunakan CI3 karena ini juga diperbolehkan oleh yang terhormat bapak Arif Rahman

![image](https://user-images.githubusercontent.com/62318109/88658832-466c6180-d0fe-11ea-8f43-4ee86f101e5d.png)

REST, singkatan bahasa Inggris dari Representational State Transfer, adalah suatu gaya arsitektur perangkat lunak untuk untuk pendistibusian sistem hipermedia seperti www. Pada arsitektur REST, REST server menyediakan resources (sumber daya/data) dan REST client mengakses dan menampilkan resource tersebut untuk penggunaan selanjutnya.

### Persiapan
Dalam pembuatan Rest API server ini diperlukan :

1. Webserver seperti Xampp, Wampp, atau lainnya.
2. Codeigniter dan library REST server. Untuk CI dan library Rest server dapat diunduh di  https://github.com/ardisaurus/ci-restserver.


Langkah : 
1. Konfigurasi database
Buat database baru dengan nama "buku-alamat".

![image](https://user-images.githubusercontent.com/62318109/88659385-2c7f4e80-d0ff-11ea-96e2-0b29a93a5e6a.png)

Buat tabel dengan nama alamat, lalu berikan 1 data contoh. Strukturnya sebagai berikut : 

![image](https://user-images.githubusercontent.com/62318109/88659475-4de03a80-d0ff-11ea-9a67-fbc677a5796f.png)

2. Buka database.php pada rest-api/application/config, lalu sesuaikan nama database yang telah dibuat.

![image](https://user-images.githubusercontent.com/62318109/88659589-7ff19c80-d0ff-11ea-8cc5-b998aa8e8f2c.png)

3. Ada beberapa metode yang akan diterapkan ke dalam controller. Metode GET menyediakan akses baca pada sumber daya yang disediakan oleh REST API. Sebelum membaca data dari database, fungsi GET yang akan dibuat terlebih dahulu memeriksa apakah terdapat property id pada address bar sehingga data yang ditampilkan dapat di seleksi berdasarkan id atau ditampilkan semua. Buat file php baru di di rest-api/application/controller dengan nama Api.php. Metode POST digunakan untuk mengirimkan data baru dari client ke server REST API. Metode PUT digunakan untuk memperbarui data yang telah ada di server REST API. Metode DELETE digunakan untuk menghapus data yang telah ada di server REST API.  

![image](https://user-images.githubusercontent.com/62318109/88660071-41a8ad00-d100-11ea-9ff0-aad91b26db71.png)

### Mengkonfogurasi Project Angular dengan Rest-Api
1. Import modul HTTP pada app.module.ts 

![image](https://user-images.githubusercontent.com/62318109/88662552-4e2f0480-d104-11ea-832e-4ecfc61340bc.png)

2. Buat api.service.ts sebagai media penghubung frontend dan backend. Buka cmd lalu masukkan perintah "ng g service api". Lalu sesuaikan codenya seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/88662895-d9a89580-d104-11ea-958e-c386ac742b9c.png)

import HTTP sebagai jalur penghubung, kemudian apiUrl:any='http://localhost/rest-api/index.php/api/'; sebagai penunjuk letak rest-api yang telah dibuat.

3. Buka buku-alamat.component.ts lalu import ApiService, lalu tambahkan fungsi getdata() agar data pada database dapat terekam.

![image](https://user-images.githubusercontent.com/62318109/88663251-79feba00-d105-11ea-9f79-ea1549290dd9.png)

4. Lakukan pengujian pada browser dengan mengklik kanan, inspect, lalu masuk ke network. refresh kembali project dan lihat apakah data berhasil ditampilkan. 

![image](https://user-images.githubusercontent.com/62318109/88663405-bf22ec00-d105-11ea-9943-e3f6dee04ad9.png)

5. Data sudah terekam namun belum tampil di halaman frontend. Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Update api.service.ts menjadi seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/88663581-0b6e2c00-d106-11ea-8bdd-88b48db129df.png)

Lalu kode tambahan yang penting, buka buku-alamat.component.ts lalu berikan code : 

![image](https://user-images.githubusercontent.com/62318109/88663732-3ce6f780-d106-11ea-82dd-97ef0fb0ee55.png)

6. Update buku-alamat.component.html menjadi seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/88663839-63a52e00-d106-11ea-9ece-230ebbcf81eb.png)

{{item.nama}}, {{item.kota}}, {{item.email}} berfungsi memanggil data yang dimaksud dari database untuk ditampilkan.

Data pada database : 

![image](https://user-images.githubusercontent.com/62318109/88663999-97805380-d106-11ea-9e3b-2664fe287085.png)

Data yang tampil : 

![image](https://user-images.githubusercontent.com/62318109/88664026-a2d37f00-d106-11ea-8ac4-6d858b6b3f34.png)

7. Mengkonfigurasi tambah data baru. Buka kembali file api.service.ts, lalu tambahkan fungsi berikut : 

![image](https://user-images.githubusercontent.com/62318109/88664233-f776fa00-d106-11ea-8603-cef65a386aff.png)

Buka tambah-alamat.component.ts lalu update menjadi seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/88664339-242b1180-d107-11ea-8561-9fc46aec1501.png)

Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi.

8. Buka file tambah-alamat.component.html lalu update menjadi seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/88664523-62c0cc00-d107-11ea-8be1-38f459bde729.png)

code <input matInput  [(ngModel)]="data.nama"> terhubung dengan database yang dimaksud.

9. Tambahkan modul Form pada app.module.ts, ini penting!

![image](https://user-images.githubusercontent.com/62318109/88664673-9e5b9600-d107-11ea-9ece-96b6788df8b2.png)

Tambahkan juga pada bagian imports:[...]

10. Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data. Buka buku-alamat.component.ts lalu tambahkan fungsi berikut : 

![image](https://user-images.githubusercontent.com/62318109/88666461-4a05e580-d10a-11ea-91e2-218a9c50ed4e.png)

7. Selanjutnya kita akan menampilkan detail data yang tersimpan.Pertama sesuaiakan trigger pada tombol yang membuka dialog detail data pada file buku-alamat.component.html

![image](https://user-images.githubusercontent.com/62318109/88666627-8a656380-d10a-11ea-8059-a041db9d50de.png)

8. Buka file buku-alamat.component.ts, lalu masukkan fungsi berikut : 

![image](https://user-images.githubusercontent.com/62318109/88666873-d87a6700-d10a-11ea-9c20-4b962b172980.png)

9. Buka file detail-alamat.component.ts, lalu update menjadi seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/88666989-0069ca80-d10b-11ea-91c4-a201a9d491cd.png)

Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.

10. Buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut : 

![image](https://user-images.githubusercontent.com/62318109/88667086-1bd4d580-d10b-11ea-9d5e-97021c0a4966.png)

{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.

11. Memperbarui data menggunakan desain UI yang sama dengan fungsi penambahan data. Buka buku-alamat.component.ts lalu tambahkan fungsi berikut : 

![image](https://user-images.githubusercontent.com/62318109/88667472-9dc4fe80-d10b-11ea-8b01-f246af108084.png)

12. Update file tambah-alamat.component.ts menjadi : 

![image](https://user-images.githubusercontent.com/62318109/88667573-c1884480-d10b-11ea-9a90-ae40cef3c79b.png)

Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file buku-alamat.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada.

13. Menghapus Data. Buka buku-alamat.comonent.ts lalu tambahkan fungsi berikut : 

![image](https://user-images.githubusercontent.com/62318109/88667782-044a1c80-d10c-11ea-98ea-ce265a11d582.png)

14. Pengujian.
![image](https://user-images.githubusercontent.com/62318109/88667933-2ba0e980-d10c-11ea-9b7c-56d779250a8b.png)

![image](https://user-images.githubusercontent.com/62318109/88667956-33608e00-d10c-11ea-837d-aa1dfb5b1cab.png)

![image](https://user-images.githubusercontent.com/62318109/88667980-3bb8c900-d10c-11ea-9bed-4398946566ee.png)

![image](https://user-images.githubusercontent.com/62318109/88668024-4a9f7b80-d10c-11ea-84b0-c199f18d93a6.png)

![image](https://user-images.githubusercontent.com/62318109/88668043-512df300-d10c-11ea-9243-4f2665bb0b96.png)

![image](https://user-images.githubusercontent.com/62318109/88668087-5d19b500-d10c-11ea-8b2f-db5206b16dae.png)

![image](https://user-images.githubusercontent.com/62318109/88668119-67d44a00-d10c-11ea-9561-8b0a1e6d9d12.png)

![image](https://user-images.githubusercontent.com/62318109/88668143-6f93ee80-d10c-11ea-9a77-7d6fff244f24.png)

![image](https://user-images.githubusercontent.com/62318109/88668171-77ec2980-d10c-11ea-96fa-afd4d86e4dd3.png)

15. Untuk validasi login tidak bisa saya buat dikarenakan keterbatasan pengetahuan ilmu dan waktu.


# JAZAKUMULLAHU KHAIRAN












 


