# BIRUBERBINAR – Sistem Informasi Pemesanan Keychain Handmade

Aplikasi web **BIRUBERBINAR** merupakan Sistem Informasi Pemesanan Produk Handmade Keychain berbahan pipe cleaner (kawat bulu). Aplikasi ini dikembangkan menggunakan Java dan dirancang berdasarkan desain UI/UX Figma serta kebutuhan sistem yang telah ditentukan.

Aplikasi menyediakan layanan katalog produk, pemesanan produk custom, pengelolaan pesanan, pembayaran, serta galeri hasil karya pelanggan.

---
## 5. Cara Menjalankan Aplikasi

### Metode 1 – Menggunakan run.bat (Windows)

1. Pastikan JDK 22 sudah terinstal.
2. Buka folder utama `biruberbinar-app`.
3. Cari file `run.bat`.
4. Klik dua kali file tersebut.
5. Tunggu proses kompilasi dan server berjalan.
6. Apabila berhasil, aplikasi dapat diakses melalui browser.

Alamat aplikasi:

```text
http://localhost:8080
```

**Penting:** File `run.bat` bawaan menggunakan lokasi Java Compiler berikut:

```text
C:\Program Files\Java\jdk-22\bin\javac.exe
```

dan Java Runtime:

```text
C:\Program Files\Java\jdk-22\bin\java.exe
```

Jika lokasi instalasi JDK pada komputer berbeda, sesuaikan kedua lokasi tersebut di dalam file `run.bat`.

### Metode 2 – Menggunakan PowerShell

1. Buka folder utama proyek.
2. Klik kanan pada folder dan pilih Open in Terminal.
3. Jalankan perintah:

```powershell
.\run.ps1
```

File `run.ps1` juga menggunakan lokasi instalasi JDK 22 yang sama dengan `run.bat`. Sesuaikan lokasi Java apabila diperlukan.

### Metode 3 – Menggunakan Terminal VS Code

Jika ingin menjalankan program secara manual, buka terminal VS Code pada folder utama proyek.

**Langkah 1. Buat folder output kompilasi:**

```bash
mkdir out
```

**Langkah 2. Kompilasi seluruh file Java:**

```powershell
Get-ChildItem -Path "src" -Recurse -Filter "*.java" | ForEach-Object { $_.FullName } | Set-Content sources.txt
```

Kemudian jalankan:

```bash
javac -encoding UTF-8 -d out @sources.txt
```

**Langkah 3. Jalankan aplikasi:**

```bash
java -cp out com.biruberbinar.Main 8080
```

**Langkah 4. Buka browser:**

```text
http://localhost:8080
```

Apabila port 8080 sedang digunakan, aplikasi akan mencoba menggunakan port berikutnya secara otomatis.

---

## 6. Akun Demo

Aplikasi menyediakan akun demo untuk mencoba fitur pelanggan dan administrator.

### Akun Pelanggan

| Informasi | Keterangan |
|---|---|
| Username | salsa |
| Password | salsa123 |
| Hak Akses | Pelanggan |

### Akun Administrator

| Informasi | Keterangan |
|---|---|
| Username | admin |
| Password | admin123 |
| Hak Akses | Administrator |

Gunakan akun tersebut untuk mencoba fitur sesuai hak akses masing-masing.

---

## 9. Menghentikan Aplikasi

Untuk menghentikan server:

1. Kembali ke jendela CMD, PowerShell, atau terminal yang menjalankan aplikasi.
2. Tekan kombinasi tombol:

```text
CTRL + C
```

3. Server akan berhenti dan aplikasi tidak dapat diakses melalui localhost sampai dijalankan kembali.

---

**BIRUBERBINAR**  
*Handmade with Love, Made Just for You.*
