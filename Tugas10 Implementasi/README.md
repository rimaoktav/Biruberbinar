Cara menjalankan di Windows
Langkah 1 — Install kebutuhan aplikasi

Pastikan sudah ada:
- JDK 17
- Apache Maven
- Apache Tomcat 10.1
- MySQL (bisa menggunakan MySQL dari XAMPP)
Langkah 2 — Ekstrak ZIP

Ekstrak biruberbinar-project.zip ke folder yang mudah ditemukan, misalnya:

C:\RPL\biruberbinar-project

Langkah 3 — Buat database
1. Jalankan XAMPP, aktifkan MySQL.
2. Buka http://localhost/phpmyadmin
3. Klik menu Import.
4. Pilih file database/biruberbinar_db.sql dari project.
5. Klik Import atau Go.
Database akan otomatis dibuat dengan nama:

biruberbinar_db

Database juga sudah memiliki data awal berupa akun admin dan beberapa produk contoh.

Langkah 4 — Build project

Buka CMD pada folder project.

Cara cepat: buka folder project, klik address bar File Explorer, ketik cmd, lalu Enter.

Jika berhasil, file aplikasi akan terbentuk di:

target/biruberbinar.war

Langkah 5 — Jalankan melalui Tomcat

Salin file:

target/biruberbinar.war

ke folder:

apache-tomcat-10.1.x\webapps\

Jalankan Tomcat, kemudian buka browser:
http://localhost:8080/biruberbinar/
