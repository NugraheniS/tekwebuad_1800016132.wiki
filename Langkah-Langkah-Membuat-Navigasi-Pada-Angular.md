### Langkah-Langkah Membuat Navigasi

1. Masuk ke dalam local project yang sebelumnya telah dibuat, kemudian buka Git Bash pada lokasi folder.

   ![](https://github.com/NugraheniS/tekwebuad_1800016132/blob/master/Pictures/2.jpg)

2. Kemudian buat halaman sesuai yang diinginkan misalnya home, maka kita gunakan perintah berikut :
   ```
   ng generate component pages/home --module=app
   ```

   ![](https://github.com/NugraheniS/tekwebuad_1800016132/blob/master/Pictures/3.jpg)

3. Setelah selesai buka kembali local project pada komputer, sehingga akan muncul file yang telah kita buat tadi.
   
   ![](https://github.com/NugraheniS/tekwebuad_1800016132/blob/master/Pictures/4.jpg)

4. Kemudian buka text editor masuk ke folder pages/home, lalu isi sesuai yang diinginkan pada home.component.html.

   ![](https://github.com/NugraheniS/tekwebuad_1800016132/blob/master/Pictures/5.jpg)

5. Selanjutnya buka file app.module.ts, lalu import component halaman yang telah dibuat.
   
   ![](https://github.com/NugraheniS/tekwebuad_1800016132/blob/master/Pictures/6.jpg)

6. Lalu buka file app-routing.module.ts, kemudian import component halamannya. Setelah itu pada
   routes atur routingnya dengan membuat objek baru sesuai dengan halaman navigasi yang telah dibuat, misalnya pada home 
   maka : 
   ```
   {
   path:'home',
   component:HomeComponent
   }
   ```

   ![](https://github.com/NugraheniS/tekwebuad_1800016132/blob/master/Pictures/7.jpg)

7. Kemudian buka file halaman-utama.html, lalu tambahkan menu navigasi dengan menggunakan tag ul li dan juga tambahkan    
   properti routerLink=' '.

   ![](https://github.com/NugraheniS/tekwebuad_1800016132/blob/master/Pictures/8.jpg)

8. Setelah selesai kemudian run untuk melihat hasilnya, sehingga seperti berikut : 

   ![](https://github.com/NugraheniS/tekwebuad_1800016132/blob/master/Pictures/9.jpg)

   Jika masuk kesalah satu menu maka hasilnya seperti berikut : 

   ![](https://github.com/NugraheniS/tekwebuad_1800016132/blob/master/Pictures/10.jpg)



    




