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

8. Buka appp.component.html lalu tambahkan code ![image](https://user-images.githubusercontent.com/62318109/88624583-705b5f00-d0d1-11ea-8756-95c0fdf56112.png). 
Fungsi nya adalah sarana untuk menampilkan halaman-halaman lain.

9. 

 


