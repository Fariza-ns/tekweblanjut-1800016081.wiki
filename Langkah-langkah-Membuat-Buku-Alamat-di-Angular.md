
**Langkah 1:**
Untuk membuat direktori buku-alamat, berikan perintah ng new buku-alamat , jika ada pertanyaan Would you like to **add Angular routing (y/n)** jawab Y alias Yes. Kemudian jika ada pertanyaan **Which stylesheet format would you like to use?** Jawab CSS.

![image](https://user-images.githubusercontent.com/62318343/80174184-19e70c00-861c-11ea-87f1-82781bfb5fd7.png)
Tunggu sampai packagenya terunduh semua.

![image](https://user-images.githubusercontent.com/62318343/80174235-3c792500-861c-11ea-93f6-8674defe14ef.png)

Lalu aktifkan  Angular dengan perintah **ng serve. **

![image](https://user-images.githubusercontent.com/62318343/80174279-616d9800-861c-11ea-927d-4b2ee70d6f85.png)

Setelah muncul perintah ini, kemudian buka browser ketikkan **localhot:4200**

![image](https://user-images.githubusercontent.com/62318343/80174304-75b19500-861c-11ea-9ae4-738a16313cf6.png)

**Langkah 2 :**
Project ini menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. Pengembang tidak perlu lagi membuat CSS untuk membuat aspek-aspek dasar UI seperti Button, Card, Navbar, Dialog, dll. ketikkan perintah ng add @angular/material untuk mengunduh MD. Lalu pilih desain yang sesuai keinginan 

![image](https://user-images.githubusercontent.com/62318343/80174329-882bce80-861c-11ea-9b1a-ef4f5a754d1d.png)

Setelah memilih tunggu sampai semua package terunduh.

![image](https://user-images.githubusercontent.com/62318343/80174329-882bce80-861c-11ea-9b1a-ef4f5a754d1d.png)

Aktifkan desain dengan cara menambahkan perintah ke **app.module.ts** seperti pada gambar di bawah ini.

![image](https://user-images.githubusercontent.com/62318343/80174376-b27d8c00-861c-11ea-9d31-8921a35ad78e.png)

Masukkan desain pada **app.component.ts**

![image](https://user-images.githubusercontent.com/62318343/80174400-c0cba800-861c-11ea-8c3e-556b3f0a78fb.png)

**Langkah 3:**
Membuat toolbar. Buka app.component.html  lalu ketikkan perintah di bawah ini.

![image](https://user-images.githubusercontent.com/62318343/80174452-dccf4980-861c-11ea-8ba8-5d8a16277a09.png)

Tambahkan CSS pada file app.component.css dengan kode berikut 

![image](https://user-images.githubusercontent.com/62318343/80174481-eeb0ec80-861c-11ea-98a5-64b012f255c7.png)

Tambahkan modul komponen Button pada app.module.ts

![image](https://user-images.githubusercontent.com/62318343/80174503-fec8cc00-861c-11ea-9406-8076fe55c48e.png)

Tambahkan button pada app.component.html di dalam Toolbar

![image](https://user-images.githubusercontent.com/62318343/80174531-130cc900-861d-11ea-834d-3d5ea1a1aa39.png)

**Langkah 4:**
Membuat  Card Daftar alamat.  Memasukkan komponen Card, List, dan Icon kedalam app.module.ts

![image](https://user-images.githubusercontent.com/62318343/80174557-25870280-861d-11ea-9188-c42bb37c17bf.png)

Membuat desain card pada **app.component.html.** Gambar pada matListAvatar berada pada folder src/assets. 

![image](https://user-images.githubusercontent.com/62318343/80174571-3768a580-861d-11ea-9e00-59603f891cc7.png)

Menambahkan CSS pada **app.component.css**. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

![image](https://user-images.githubusercontent.com/62318343/80174615-5bc48200-861d-11ea-9ac9-c87bf1bcac22.png)

List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. List ini berisi detail, edit dan delete. 
Tahap selanjutnya tambahkan kode  import {MatMenuModule} from '@angular/material/menu';
Pada ****app.module.ts****

![image](https://user-images.githubusercontent.com/62318343/80174640-6ed75200-861d-11ea-9c39-8a687898053e.png)

Pada **app.component.html** tambahkan kode berikut

![image](https://user-images.githubusercontent.com/62318343/80174663-83b3e580-861d-11ea-862f-f2dfa887319c.png)

**Langkah 5:**
Membuat Dialog Penambahan Alamat. Tambahkan modul MatDialog, MatFormField, dan MatInput pada **app.module.ts**

![image](https://user-images.githubusercontent.com/62318343/80174686-95958880-861d-11ea-9f65-836bf0b624e5.png)

Untuk membuat Component baru desain dialog bisa diunduh melalui terminal, tuliskan perintah berikut. Maka secara otomatis membuat direktori baru

![image](https://user-images.githubusercontent.com/62318343/80174703-aa721c00-861d-11ea-9faf-4d7dcbf49ab9.png)

Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada **app.module.ts**
Kemudian kita akan membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:

![image](https://user-images.githubusercontent.com/62318343/80174754-d7263380-861d-11ea-884a-ba4a5f2ed9b0.png)

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file **app.component.ts.**

![image](https://user-images.githubusercontent.com/62318343/80174780-edcc8a80-861d-11ea-8af6-8417df187c51.png)

Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.

![image](https://user-images.githubusercontent.com/62318343/80174826-08066880-861e-11ea-86bb-773536407716.png)

**Langkah 6:**
Membuat Dialog Detail Alamat. Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal, tunggu sampai semua packagenya terunduh. 

![image](https://user-images.githubusercontent.com/62318343/80174855-18b6de80-861e-11ea-9ea8-47a1e3a87ff5.png)

Tambahkan kode HTML berikut ini pada detail-alamat.component.html:

![image](https://user-images.githubusercontent.com/62318343/80174882-2b311800-861e-11ea-87d0-832ccebd21b4.png)

Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file** app.module.ts**

![image](https://user-images.githubusercontent.com/62318343/80174948-6cc1c300-861e-11ea-8bce-28110d39b121.png)

Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.

![image](https://user-images.githubusercontent.com/62318343/80175007-967aea00-861e-11ea-81ef-494373dec50e.png)

Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu dengan menambahkan (click). 

**Langkah 7: **
Membuat Dialog Konfirmasi Hapus Data. Mengetikkan perintah ng g c dialog-konfirmasi di terminal. Tunggu sampai selesai pengunduhan. Tambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.

![image](https://user-images.githubusercontent.com/62318343/80175035-ac88aa80-861e-11ea-833f-ff908aa9df0a.png)

tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.

![image](https://user-images.githubusercontent.com/62318343/80175059-bd392080-861e-11ea-8ba1-4ce9c8504fbf.png)

Tambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![image](https://user-images.githubusercontent.com/62318343/80175085-d0e48700-861e-11ea-8940-0e3d9555992d.png)

**Langkah 8:**
Membuat API menggunakan Codeigniter. API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. 

Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.

![image](https://user-images.githubusercontent.com/62318343/80175115-e5c11a80-861e-11ea-99c5-c15ff72377dd.png)

**Langkah 9 :**
Mengatur Koneksi HTTP Angular. Pasang modul HTTP pada app.module.ts seperti tampak pada kode berikut, jangan lupa menambahkan pada entryComponents.

![image](https://user-images.githubusercontent.com/62318343/80175283-5a945480-861f-11ea-94af-1a562b23737a.png)

Tambahkan Api.service.ts dengan mengetikkan kode berikut pada terminal

![image](https://user-images.githubusercontent.com/62318343/80175295-6849da00-861f-11ea-939b-ab8e60cad391.png)

Tuliskan kode berikut ini pada file **api.service.ts.**

![image](https://user-images.githubusercontent.com/62318343/80175320-7861b980-861f-11ea-8925-1e92ebdd12e6.png)

Setelah itu, panggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.

![image](https://user-images.githubusercontent.com/62318343/80175352-8c0d2000-861f-11ea-8a3f-8391e01001d0.png)

Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:

![image](https://user-images.githubusercontent.com/62318343/80175383-a3e4a400-861f-11ea-98d2-5a0048e6dbee.png)

**Langkah 10: **
Menampilkan Data Server. Buatlah MySQL database, buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat. Ikuti perintah di bawah untuk membuat tabel sesuai dengan data yang ada.

![image](https://user-images.githubusercontent.com/62318343/80175418-b52db080-861f-11ea-9efa-1d1967d4e136.png)

Buat data sample dengan mengeksekusi kode sql berikut ini:

![image](https://user-images.githubusercontent.com/62318343/80175434-c7a7ea00-861f-11ea-9590-822f23814db0.png)

Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah dibuat.

![image](https://user-images.githubusercontent.com/62318343/80175462-d8586000-861f-11ea-9df1-9dd046480e87.png)

**Langkah 11:**
Menampilkan data pada aplikasi angular.  Updatelah file api.service.ts sehingga menjadi seperti kode berikut:

![image](https://user-images.githubusercontent.com/62318343/80175490-e8703f80-861f-11ea-9ed9-28cad2239664.png)
Update file app.component.ts.

![image](https://user-images.githubusercontent.com/62318343/80175520-f920b580-861f-11ea-97ef-a500585650e0.png)

Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.

![image](https://user-images.githubusercontent.com/62318343/80175547-0ccc1c00-8620-11ea-9749-fbb0c685cdb6.png)

update file app.component.html sehingga seperti pada kode berikut:

![image](https://user-images.githubusercontent.com/62318343/80175570-21a8af80-8620-11ea-806b-f503ceeb86e4.png)

**Langkah 12:**
 Menambahkan  Data Baru. Buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:

![image](https://user-images.githubusercontent.com/62318343/80177552-4011a980-8626-11ea-99e9-b49cb3e9ac4a.png)

Buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:

![image](https://user-images.githubusercontent.com/62318343/80177579-51f34c80-8626-11ea-8257-7aff07cfb227.png)

buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:

![image](https://user-images.githubusercontent.com/62318343/80177623-6f281b00-8626-11ea-96a7-da723d4aeec4.png)

Tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut.

![image](https://user-images.githubusercontent.com/62318343/80177665-8961f900-8626-11ea-8135-d3e30a9f53f0.png)

buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:

![image](https://user-images.githubusercontent.com/62318343/80177703-9da5f600-8626-11ea-84ae-f8f58e2ffccd.png)

**Langkah 13:**
Menampilkan Alamat. Sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.

![image](https://user-images.githubusercontent.com/62318343/80177751-c5955980-8626-11ea-96e6-e6c5e0cc41b7.png)

buka file app.component.ts dan sesuaikan kode dengan kode berikut:

![image](https://user-images.githubusercontent.com/62318343/80177771-db0a8380-8626-11ea-9685-32f5f2e264d7.png)

buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:

![image](https://user-images.githubusercontent.com/62318343/80177813-f4133480-8626-11ea-922c-dba1f01d32d2.png)

 buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:

![image](https://user-images.githubusercontent.com/62318343/80177844-0a20f500-8627-11ea-84dd-6e64a92f67a4.png)

**Langkah 14 :**
Memerbarui Data.  buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)). 
sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:

![image](https://user-images.githubusercontent.com/62318343/80177858-1907a780-8627-11ea-9f11-db5de70bec42.png)

sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:

![image](https://user-images.githubusercontent.com/62318343/80177885-2886f080-8627-11ea-8fb2-47d729e465e3.png)

untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:

![image](https://user-images.githubusercontent.com/62318343/80177897-33418580-8627-11ea-9326-13f4b4019752.png)

Tambahkan Perintah di api.servis.ts

![image](https://user-images.githubusercontent.com/62318343/80177922-418fa180-8627-11ea-98f7-bb0797acb38e.png)

**Langkah 15 :**
Menghapus Data. Untuk menambahkan fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:

![image](https://user-images.githubusercontent.com/62318343/80177948-4f452700-8627-11ea-8d7f-66b64fd0689d.png)

Tambahkan Perintah di api.servis.ts

![image](https://user-images.githubusercontent.com/62318343/80177971-5ec47000-8627-11ea-82ba-e72f8a661ad8.png)

Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.

![image](https://user-images.githubusercontent.com/62318343/80177993-6e43b900-8627-11ea-8c32-145f473d842f.png)

**Langkah 16:**
Mengunggah Data ke Browse/Internet. Eksekusi kode berikut

![image](https://user-images.githubusercontent.com/62318343/80178629-e65eae80-8628-11ea-8153-b2d10dc50971.png)

![image](https://user-images.githubusercontent.com/62318343/80178792-49504580-8629-11ea-8f42-d6fc499e55df.png)

Setelah terunduh, Pindahkan isi folder dist ke folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat
Selesai selamat mencoba  </>





































