# Mengubah Port pada MySQL

Untuk mengubah port yang digunakan oleh MySQL, Anda perlu memodifikasi pengaturan port dalam file konfigurasi MySQL. Berikut adalah langkah-langkah untuk mengganti port:

## 1. Buka File Konfigurasi MySQL

- Arahkan ke direktori `C:\ProgramData\MySQL\MySQL Server 8.0`.
- Temukan dan buka file konfigurasi `my.ini` menggunakan editor teks seperti **Visual Studio Code (VSCode)**.

## 2. Ubah Port pada Baris yang Tepat

- Cari dan buka baris 61 dan 91 dalam file `my.ini`.
- Pada kedua baris tersebut, Anda akan melihat pengaturan port yang diset ke `3306` (port default MySQL).
- Gantilah nilai tersebut dari `3306` menjadi port baru yang Anda inginkan, misalnya `2807`.

Contoh:
```ini
[mysqld]
port = 2807
```

## 3. Simpan Perubahan

- Setelah mengubah port, simpan file konfigurasi `my.ini`.

## 4. Restart MySQL

- Agar perubahan port berlaku, restart layanan MySQL. Anda bisa melakukannya melalui **Services** di Windows atau menggunakan command line.

Dengan langkah-langkah ini, Anda berhasil mengubah port MySQL dari `3306` menjadi port yang baru, misalnya `2807`.