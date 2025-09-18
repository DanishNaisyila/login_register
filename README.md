### NAMA  : DANISH NAISYILA AZKA
### NIM   : 362458302098
### KELAS : TRPL-2D

# <h1 align="center">LAPORAN PRAKTIKUM PEMBUATAN LOGIN DAN REGISTRASI INTERAKTIF</h1>

Praktikum ini bertujuan membuat aplikasi aplikasi flutter yang memiliki fitur login dan registrasi. Aplikasi ini membantu memahami cara membuat tampilan antarmuka, mengatur input dari pengguna, menyimpan data sementara, serta berpindah antar halaman menggunakan navigasi.

## A. DESAIN DAN KONSEP LAYOUT (WIREFRAME) 
Berikut adalah wireframe sederhana yang merepresentasikan tata letak setiap halaman.

### 1. Wireframe Halaman Login
![1](assets/1.png)

### 2. Wireframe Halaman Registrasi
![2](assets/2.png)

## B. IMPLEMENTASI
### 1. Main.dart
File ini menentukan halaman awal yang akan dibuka, yaitu halaman LoginPage. Jadi, tugas utamanya adalah menyiapkan aplikasi dan mengarahkan user langsung ke halaman login.

### 2. User_data.dart
Data disimpan dalam bentuk daftar (Map) dengan email sebagai kunci, lalu di dalamnya ada nama lengkap dan password. Bisa dibilang ini adalah "mini database" yang hanya ada selama aplikasi berjalan.

### 3. Register_page.dart
File ini adalah halaman untuk daftar akun baru. User bisa mengetik nama lengkap, email, dan password. Kalau semua terisi, data disimpan ke UserData dan muncul pesan "Registrasi berhasil", lalu user diarahkan balik ke login. Kalau ada yang kosong, muncul pesan error. Halaman ini juga punya tombol untuk balik ke login kalau ternyata user sudah punya akun.

### 4. Login_page.dart
Pengguna memasukkan email dan password, lalu sistem mengecek ke UserData. Jika benar, masuk ke HomePage, jika salah muncul pesan error. Halaman ini juga menyediakan tombol untuk pindah ke registrasi jika belum punya akun.

### 5. Home_page.dart
Di sini ditampilkan ucapan selamat datang dengan nama user. Ada tombol logout di pojok kanan atas. Kalau logout ditekan, user akan balik ke halaman login.

## C. LATIHAN
### 1. Validasi Input
Tambahkan aturan saat user mengetik. Misalnya, cek apakah email mengandung tanda @, lalu pastikan password memiliki minimal 6 karakter. Jika tidak sesuai, tampilkan pesan peringatan agar user tahu apa yang salah.
![3](assets/3.png)

### 2. Tampilan Passsword
Tambahkan ikon mata di sebelah kanan kolom password. ketika ikon ditekan, ubah sifat obscureText dari true menjadi false agar teks password terlihat, dan sebaliknya bisa disembunyikan lagi. 
* Codingan di file login_page.dart
![4](assets/4.png)

* Tampilan di browser
![8](assets/8.png)

### 3. Animasi Sederhana
Gunakan widget hero pada ikon di halaman login dan registrasi. Dengan begitu,ketika berpindah halaman, ikon akan bergerak dengan animasi transisi yang lebih menarik.
* Codingan di file login_page.dart
![5](assets/5.png)

* Codingan di file registrasi_page.dart
![6](assets/6.png)

### 4. Simpan Sesi login
Gunakan package shared_preferences untuk menyimpan status login. Caranya, simpan nilai login sebagai true saat user berhasil masuk. Lalu, pada saat aplikasi dibuka kembali, cek nilai tersebut. Jika masih true, langsung arahkan ke halaman home tanpa perlu login ulang.
* Codingan di file login_page.dart
![7](assets/7.png)

## D. KESIMPULAN
Dengan ini kita dengan memanfaatkan widget dasar, controller untuk input, dan variabel global untuk data sementara. Selain itu, navigasi antar halaman dan penambahan fitur seperti validasi, animasi, serta penyimpanan sesi membuat aplikasi lebih interaktif dan praktis digunakan


