# Penjelasan Revoking Account Privileges di MySQL

Di MySQL, **revoking privileges** berarti mencabut hak akses yang diberikan kepada pengguna untuk melakukan operasi tertentu di database. Jika sebelumnya sebuah akun diberi akses untuk menjalankan query atau mengubah data, dan sekarang Anda ingin mencabut akses tersebut, maka Anda dapat menggunakan perintah `REVOKE`.

**Privileges** yang dapat dicabut antara lain adalah hak akses untuk melihat data, mengubah data, membuat database, dan menjalankan perintah administratif lainnya. Misalnya, Anda bisa mencabut hak akses pengguna untuk melihat atau mengubah data di database tertentu atau untuk menjalankan query tertentu.

### Sintaks Dasar REVOKE

Perintah dasar untuk mencabut hak akses pengguna adalah sebagai berikut:

```sql
REVOKE privilege_type ON database_name.table_name FROM 'username'@'host';
```

- **privilege_type**: Jenis hak akses yang akan dicabut, seperti `SELECT`, `INSERT`, `UPDATE`, `ALL PRIVILEGES`, dll.
- **database_name.table_name**: Menentukan database dan tabel tempat hak akses berlaku. Gunakan `*.*` untuk seluruh database dan tabel.
- **username**: Nama pengguna yang akan dicabut hak aksesnya.
- **host**: Alamat host tempat pengguna bisa mengakses MySQL (misalnya, `localhost`).

### Contoh: Mencabut Privilege untuk Pengguna `candraayu` dan `andra`

Mari kita lihat bagaimana cara mencabut hak akses dari dua pengguna yang sudah ada: `candraayu` dan `andra`.

#### 1. **Mencabut Semua Privilege dari `candraayu`**

Jika ingin mencabut **semua hak akses** yang dimiliki oleh `candraayu` pada seluruh database, perintah yang digunakan adalah:

```sql
REVOKE SELECT, INSERT ON *.* FROM 'candraayu'@'localhost';
```

Perintah ini akan mencabut **semua privilege** yang dimiliki oleh pengguna `candraayu` di seluruh database.

#### 2. **Mencabut Hak Akses Tertentu dari `candraayu`**

Misalkan Anda ingin mencabut hak akses `UPDATE` dan `DELETE` pada database tertentu (misalnya `shop_db`):
akses ke shop_db
```sql
GRANT ALL PRIVILEGES ON shop_db.* TO 'candraayu'@'localhost' IDENTIFIED BY 'password_anda'; 
```
menghapus akses
```sql
REVOKE UPDATE, DELETE ON shop_db.* FROM 'candraayu'@'localhost';
```

Ini hanya akan mencabut hak akses `UPDATE` dan `DELETE` untuk `candraayu` pada database `shop_db`.

#### 3. **Mencabut Hak Akses dari `andra`**

Jika ingin mencabut hak akses `SELECT` dan `INSERT` dari pengguna `andra` pada seluruh database:

```sql
REVOKE ALL PRIVILEGES ON *.* 'andra'@'localhost';
```

Perintah ini mencabut hak akses `SELECT` dan `INSERT` yang dimiliki oleh `andra` di seluruh database.

#### 4. **Verifikasi Setelah Mencabut Privileges**

Setelah mencabut hak akses, Anda bisa memverifikasi perubahan yang telah dilakukan dengan menggunakan perintah `SHOW GRANTS`:

```sql
SHOW GRANTS FOR 'candraayu'@'localhost';
SHOW GRANTS FOR 'andra'@'localhost';
```

Ini akan menampilkan hak akses yang masih dimiliki oleh pengguna setelah dilakukan pencabutan.

**Revoking privileges** adalah cara untuk mengendalikan akses pengguna terhadap sumber daya dalam database MySQL. Ini adalah alat penting untuk menjaga keamanan dan memastikan bahwa hanya pengguna yang berwenang yang dapat mengakses atau memodifikasi data. Dengan menggunakan perintah `REVOKE`, Anda bisa mencabut hak akses dari pengguna sesuai dengan kebutuhan.