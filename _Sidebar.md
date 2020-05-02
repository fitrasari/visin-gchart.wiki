Manfaat dari visualisasi data diantaranya adalah:
Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus. Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses. Membantu pengguna untuk menentukan keputusan.

Framework yang digunakan pada visualisasi data ini adalah:

* Codeigniter v3.1.11 (PHP Framework)
* Uikit v3.4.0 (UI Framework)
* Google Charts (Visualization Framework)

**Instalasi Codeigniter**

Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP. Codeigniter dapat diperoleh dengan cara mengunduh di website resminya. Instalasi codeigniter dilakukan dengan cara:
1. Unduh file master Codeigniter v3.1.11
2. Extrak file CI dan letakkan folder CI pada folder 
   htdocs Xampp. Nama folder yang kita gunakan adalah 
   visin-gcharts.
3. Pastikan Xampp sudah berjalan dan akses melalui browser 
   ke alamat localhost/visin-gcharts.
![](https://user-images.githubusercontent.com/43957563/80864016-0b4ac580-8caa-11ea-8f1f-9e5afef41779.PNG)

*Instalasi Uikit*

Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter. Berikut ini adalah langkah untuk mengintegrasikan Uikit kedalam Codeigniter:

1. Unduh Uikit dari web resmi. Versi yang kita gunakan 
   adalah Uikit Versi 3.

2. Buat folder pada proyek Codeigniter dengan nama vendor. 
   Simpan folder CSS dan JS dari Uikit kedalam folder 
   vendor/uikit/.

3. Setelah itu menambah helper url di autoload agar 
   fungsi-fungsi berkaitan dengan URL dan URI dapat 
   berfungsi seperti base_url().

![](https://user-images.githubusercontent.com/43957563/80864321-1b63a480-8cac-11ea-8086-6a65b011ce4a.PNG)

4. Membuat file views bernama visin.php

![](https://user-images.githubusercontent.com/43957563/80864538-882b6e80-8cad-11ea-81d3-569222dbdee9.PNG)

5. Setelah itu membuat controller bernama Visin.php (untuk nama file controller awali dengan huruf Kapital)

![](https://user-images.githubusercontent.com/43957563/80864913-199be000-8cb0-11ea-8ceb-956202615a08.PNG)

6. Update file application/config/routes.php dengan mengganti default_controller menjadi seperti gambar dibawah ini:

![](https://user-images.githubusercontent.com/43957563/80865069-0d645280-8cb1-11ea-9062-3e55efd819f0.PNG)

7. Kemudian buka localhost/visin-gcharts hasilnya akan seperti dibawah ini: 

![](https://user-images.githubusercontent.com/43957563/80865164-a8f5c300-8cb1-11ea-8678-ee175d92b685.PNG)

*Instalasi Google Charts*
1. Import librari Javascript google charts pada elemen 
   head di file views visin.php
![](https://user-images.githubusercontent.com/43957563/80865535-54a01280-8cb4-11ea-9e02-66b10f47af78.PNG)

2. Buat sample grafik berikut ini untuk memeriksa apakah 
   librari sudah berhasil diintegrasikan kedalam 
   Codeigniter.

![](https://user-images.githubusercontent.com/43957563/80865435-b318c100-8cb3-11ea-81bb-1cb19b4f0da3.PNG)


3. Buka localhost/visin-gcharts dan hasilnya akan seperti 
   dibawah ini:

![](https://user-images.githubusercontent.com/43957563/80865640-f32c7380-8cb4-11ea-8616-93433eca25b9.PNG)

**Menyiapkan Data dalam File JSON**

1. Mengunduh data json dari repository github

   *Membaca File JSON*
1. Update file application/controllers/Visin.php menjadi 
   seperti berikut ini:
![](https://user-images.githubusercontent.com/43957563/80865896-46eb8c80-8cb6-11ea-8c4d-e4f218f2599a.PNG)

2. Untuk sementara kode $this->load->view('visin'); dinonaktifkan terlebih dahulu untuk memeriksa apakah file json sudah berhasil dibaca. Pembacaan file json tersebut menggunakan fungsi file_get_contens(). Buka browser utuk memastikan file berhasil terbaca.

![](https://user-images.githubusercontent.com/43957563/80866143-6a630700-8cb7-11ea-973f-4f068cef3bc1.PNG)

**Menentukan Layout Visualisasi**
1. Layout visualisasi kita susun berdasarkan problem statemen yang sudah dibuat. Studi kasus ini menggunakan 5 problem statement sehingga akan menghasilkan 5 grafik visualisasi. Kita akan menentukan 5 grafik tersebut dalam layout berikut:

![](https://user-images.githubusercontent.com/43957563/80866305-14429380-8cb8-11ea-9c79-45369ca0f73e.png)

2. Update file visin.php menjadi seperti kode berikut:


**Format Tabulasi**
Central	n
West	n
East	n

**Algoritma Konversi**

Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi yang diharapkan. Ikuti algoritma berikut untuk membuatnya:

1.Buatlah variabel array C.
2.Lakukan perulangan untuk setiap data.
3.Jika belum terdapat region yang sama didalam C simpan 
  variabel region dan unit.
4.Jika terdapat region yang sama dalam C maka jumlahkan 
  unit.
Algoritma diatas dikonversi dalam PHP:
![](https://user-images.githubusercontent.com/43957563/80866756-a9468c00-8cba-11ea-9d52-d062911246e4.PNG)

Hasilnya akan seperti gambar dibawah ini:

![](https://user-images.githubusercontent.com/43957563/80866838-2b36b500-8cbb-11ea-900b-898799ad4e84.PNG)

**Visualisasi**
1. Jika format data sudah sesuai maka selanjutnya adalah 
   memvisualkan data menggunakan Google Charts. Pertama, 
   pastikan kode pada file controllers/Visin.php adalah 
   seperti berikut:
![](https://user-images.githubusercontent.com/43957563/80867020-20305480-8cbc-11ea-84d0-53dfafb5472d.PNG)

2.Selanjutnya update kode Javascript yang ada pada file view/visin.php menjadi seperti berikut ini:

![](https://user-images.githubusercontent.com/43957563/80867656-89fe2d80-8cbf-11ea-94e6-7565b39684de.png)

![](https://user-images.githubusercontent.com/43957563/80867665-93879580-8cbf-11ea-91ce-0b297c3158d8.png)

Maka Tampilannya seperti:

![]((https://user-images.githubusercontent.com/43957563/80867889-f0378000-8cc0-11ea-8b74-a0a6140b345b.png)