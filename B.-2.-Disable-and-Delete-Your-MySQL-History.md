# Langkah-langkah untuk Menonaktifkan dan Menghapus Riwayat MySQL

### 1. Buka Visual Studio Code (VSCode)
Buka **Visual Studio Code (VSCode)** di komputer.

### 2. Buka File `my.ini` di VSCode
Di VSCode, pilih **File > Open File**.  
Arahkan ke file konfigurasi MySQL yang terletak di:
```plaintext
C:\ProgramData\MySQL\MySQL Server 8.0\my.ini
```
Buka file tersebut di VSCode.

### 3. Ubah Pengaturan di File `my.ini`
Setelah file `my.ini` terbuka, tambahkan atau ubah pengaturan berikut untuk menonaktifkan atau menghapus riwayat MySQL.

#### Menonaktifkan Riwayat:
Untuk menonaktifkan riwayat perintah MySQL, tambahkan atau ubah pengaturan `histories-size` menjadi `0`. Ini akan mencegah MySQL menyimpan riwayat perintah.

```ini
[mysql]
histories-size=0
```

#### Mengabaikan Perintah Tertentu dalam Riwayat:
Untuk mencegah perintah tertentu seperti `clear` disimpan dalam riwayat, tambahkan pengaturan `histignore` dan tentukan perintah yang ingin diabaikan.

```ini
[mysql]
histignore=clear
```
Dengan pengaturan ini, perintah `clear` tidak akan disimpan dalam riwayat.

### 4. Simpan File `my.ini`
Setelah melakukan perubahan, simpan file `my.ini` dengan menekan **Ctrl + S** (Windows) atau **Cmd + S** (macOS).

### 5. Restart Layanan MySQL
Untuk agar perubahan diterapkan, me-restart layanan MySQL:
- Tekan **Win + R**, ketik `services.msc`, lalu tekan **Enter**.
- Cari layanan **MySQL** atau **MySQL80** dalam daftar layanan.
- Klik kanan pada layanan tersebut, lalu pilih **Restart**.

### 6. Verifikasi Perubahan
Sekarang, dapat memverifikasi apakah perubahan tersebut berhasil dengan memeriksa riwayat perintah MySQL (riwayat perintah seharusnya tidak lagi disimpan) atau dengan menguji perintah yang diabaikan (misalnya, `clear`).

## Catatan Tambahan
- Pengaturan `histories-size` mengontrol berapa banyak perintah yang diingat oleh MySQL dalam riwayat. Menetapkannya ke `0` akan menonaktifkan penyimpanan riwayat sepenuhnya.
- Opsi `histignore` memungkinkan untuk menentukan pola perintah yang tidak akan disimpan dalam riwayat. Ini sangat berguna untuk keamanan atau privasi.
```