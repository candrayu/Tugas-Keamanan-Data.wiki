# Pembuktian bahwa MySQL Sudah Terinstal

## 1. Buka Command Prompt

- Tekan `Win + R`, ketik `cmd`, dan tekan Enter untuk membuka Command Prompt.

## 2. Cek Versi MySQL

- Ketik perintah berikut untuk memeriksa apakah MySQL terinstal dan untuk melihat versinya:

```bash
mysql --version
```
### Hasil Capture

Berikut adalah hasil capture yang saya ambil:

![Screenshot](https://github.com/candrayu/Tugas-Keamanan-Data/blob/main/mysql__version.jpg)

- Jika MySQL terinstal dengan benar, Anda akan melihat output yang menunjukkan versi MySQL yang terinstal, seperti:
  ```
  mysql Ver 8.0.XX for Win64 on x86_64 (MySQL Community Server - GPL)
  ```
## 3. Masuk ke MySQL

- Karena telah mengubah port MySQL menjadi 2807, perlu menyertakan opsi --port saat mencoba masuk ke MySQL. Gunakan perintah berikut:

```bash
mysql -u root -p --port 2807 
```
namun jika belum pernah mengubah port maka tidak perlu menggunakan `--port` cukup dengan comand `mysql -u root -p`

- Masukkan password yang telah Anda atur selama instalasi. Jika berhasil, Anda akan melihat prompt MySQL, yang menandakan bahwa instalasi berhasil.

### Hasil Capture

Berikut adalah hasil capture yang saya ambil:

![Screenshot](https://github.com/candrayu/Tugas-Keamanan-Data/blob/main/masuk%20ke%20mysql%20dengan%20mysql%20u%20root%20p%20.jpg)

## 4. Tampilkan Database

- Setelah masuk ke MySQL, ketik perintah berikut untuk menampilkan daftar database:

```sql
SHOW DATABASES;
```
### Hasil Capture

Berikut adalah hasil capture yang saya ambil:

![Screenshot](https://github.com/candrayu/Tugas-Keamanan-Data/blob/main/databases%20mysql.jpg)

- Jika daftar database muncul, ini menunjukkan bahwa MySQL berfungsi dengan baik.
