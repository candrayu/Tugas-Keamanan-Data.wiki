# Penggunaan Authentication Plugins di MySQL

MySQL mendukung berbagai **pluggable authentication plugins**, yang memungkinkan konfigurasi otentikasi menggunakan berbagai metode hashing password dan sistem otentikasi lainnya. Dengan menggunakan plugin otentikasi yang tepat, keamanan sistem MySQL dapat ditingkatkan. Dua plugin otentikasi yang sering digunakan adalah **mysql_native_password** dan **caching_sha2_password**.

Pada bagian ini, dijelaskan cara menggunakan plugin otentikasi ini dan bagaimana mengonfigurasi akun pengguna yang sudah ada, seperti `yuchan` dan `orang1`, untuk menggunakan metode otentikasi yang berbeda.

### 1. **Plugin Otentikasi `mysql_native_password`**

Plugin **mysql_native_password** menggunakan algoritma hashing MD5 untuk password. Ini adalah metode otentikasi tradisional yang kompatibel dengan banyak aplikasi dan sistem yang lebih lama. Pengguna dapat membuat akun dengan plugin ini atau mengubah plugin otentikasi pada akun yang sudah ada.

#### Contoh Menggunakan `mysql_native_password` saat Membuat Akun

Untuk membuat akun pengguna baru `yuchan` dengan plugin **mysql_native_password**:

```sql
CREATE USER 'yuchan'@'localhost' IDENTIFIED WITH mysql_native_password BY 'yuchan123';
```

Penjelasan:
- **'yuchan'@'localhost'**: Nama pengguna `yuchan` yang hanya bisa login dari host `localhost`.
- **IDENTIFIED WITH mysql_native_password**: Menggunakan plugin otentikasi `mysql_native_password`.
- **BY 'yuchan123'**: Password yang digunakan adalah `yuchan123`.

#### Mengubah Plugin Otentikasi untuk `yuchan`

Jika akun `yuchan` sudah ada dan ingin mengubah plugin otentikasi yang digunakan menjadi `mysql_native_password`, gunakan perintah berikut:

```sql
ALTER USER 'yuchan'@'localhost' IDENTIFIED WITH mysql_native_password BY 'yuchan456';
```

Ini akan mengganti plugin otentikasi yang digunakan oleh `yuchan` menjadi `mysql_native_password` dengan password `yuchan456`.

### 2. **Plugin Otentikasi `caching_sha2_password`**

Plugin **caching_sha2_password** adalah metode otentikasi yang lebih aman dan lebih baru, yang menggunakan algoritma SHA-256 untuk hashing password. Metode ini lebih kuat dibandingkan dengan `mysql_native_password` dan mendukung caching untuk mempercepat proses autentikasi.

#### Contoh Menggunakan `caching_sha2_password` saat Membuat Akun

Untuk membuat akun pengguna baru `orang1` dengan plugin **caching_sha2_password**:

```sql
CREATE USER 'orang1'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'orang123';
```

Penjelasan:
- **'orang1'@'localhost'**: Nama pengguna `orang1` yang hanya bisa login dari host `localhost`.
- **IDENTIFIED WITH caching_sha2_password**: Menggunakan plugin otentikasi `caching_sha2_password`.
- **BY 'orang123'**: Password yang digunakan adalah `orang123`.

#### Mengubah Plugin Otentikasi untuk `orang1`

Jika ingin mengubah plugin otentikasi untuk akun `orang1` menjadi `caching_sha2_password`, gunakan perintah berikut:

```sql
ALTER USER 'orang1'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'orang456';
```

Ini akan mengganti plugin otentikasi yang digunakan oleh `orang1` menjadi `caching_sha2_password` dengan password `orang123`.

### 3. **Memeriksa Plugin Otentikasi yang Digunakan**

Untuk memeriksa plugin otentikasi yang digunakan oleh akun pengguna tertentu, bisa menggunakan query berikut:

```sql
SELECT user, host, plugin FROM mysql.user WHERE user IN ('yuchan', 'orang1');
```

Perintah ini akan menampilkan plugin otentikasi yang sedang digunakan oleh pengguna `yuchan` dan `orang1`.

### 4. **Verifikasi Pengaturan dengan `SHOW CREATE USER`**

Juga bisa memverifikasi pengaturan akun pengguna, termasuk plugin otentikasi, dengan perintah `SHOW CREATE USER`. Berikut cara melakukannya untuk `yuchan` dan `orang1`:

#### Untuk `yuchan`:

```sql
SHOW CREATE USER 'yuchan'@'localhost';
```

Hasilnya mungkin akan menunjukkan plugin otentikasi yang digunakan:

```sql
CREATE USER 'yuchan'@'localhost' IDENTIFIED WITH mysql_native_password BY 'yuchan';
```

#### Untuk `orang1`:

```sql
SHOW CREATE USER 'orang1'@'localhost';
```

Hasilnya akan menunjukkan plugin otentikasi yang digunakan, seperti:

```sql
CREATE USER 'orang1'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'orang123';
```

### Kesimpulan

MySQL menyediakan berbagai plugin otentikasi yang dapat digunakan untuk meningkatkan keamanan basis data. Dengan menggunakan plugin seperti **mysql_native_password** untuk kompatibilitas dengan sistem lama atau **caching_sha2_password** untuk keamanan yang lebih tinggi, dapat memilih metode otentikasi yang paling sesuai untuk aplikasi atau lingkungan kerja. Perintah seperti `CREATE USER` dan `ALTER USER` memungkinkan menetapkan atau mengubah plugin otentikasi untuk akun pengguna di MySQL dengan mudah.

Dengan memverifikasi plugin yang digunakan dengan `SHOW GRANTS` atau `SHOW CREATE USER`, bisa memastikan akun pengguna dilindungi dengan metode otentikasi yang tepat.