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

# Membuat BackEnd







 


