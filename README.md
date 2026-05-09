# 📘 README.md



* **Nama:** Periyanti Rayo
  
* **NIM:** IK2411006

---

# 📖 Deskripsi Tugas

Repository ini berisi kumpulan latihan **Stored Procedure** menggunakan bahasa SQL pada MySQL.
Program dibuat untuk memahami penggunaan:

* 🔹 `DECLARE`
* 🔹 `WHILE`
* 🔹 `SET`
* 🔹 `SELECT`
* 🔹 Stored Procedure pada MySQL

File SQL ini berisi beberapa procedure sederhana seperti:

* Menampilkan angka
* Menghitung total
* Menampilkan bilangan genap
* Simulasi total belanja

Berdasarkan file: 

---

# 📂 Daftar Procedure

## 1️⃣ Procedure `tampil_angka()`

Procedure ini digunakan untuk menampilkan angka dari **1 sampai 10** menggunakan perulangan `WHILE`.

### ▶️ Fungsi:

* Menampilkan angka secara berurutan.

---

## 2️⃣ Procedure `hitung_total()`

Procedure ini digunakan untuk menghitung jumlah angka dari **1 sampai 20**.

### ▶️ Fungsi:

* Menggunakan variabel counter dan total.
* Menampilkan hasil penjumlahan keseluruhan.

---

## 3️⃣ Procedure `bilangan_genap()`

Procedure ini digunakan untuk menampilkan bilangan genap dari **2 sampai 20**.

### ▶️ Fungsi:

* Menampilkan angka genap menggunakan perulangan.

---

## 4️⃣ Procedure `total_belanja()`

Procedure ini digunakan untuk menghitung total belanja dengan penambahan Rp50.000 sampai mencapai Rp500.000.

### ▶️ Fungsi:

* Simulasi penambahan total belanja secara bertahap.

---

# ⚙️ Cara Menjalankan Script SQL

## 🔹 1. Buka MySQL / XAMPP

Pastikan MySQL sudah aktif.

---

## 🔹 2. Buat Database

```sql
CREATE DATABASE db_latihan4;
```

---

## 🔹 3. Gunakan Database

```sql
USE db_latihan4;
```

---

## 🔹 4. Import atau Jalankan File SQL

Salin seluruh isi file SQL lalu jalankan pada MySQL.

---

## 🔹 5. Menjalankan Procedure

### ▶️ Menampilkan angka

```sql
CALL tampil_angka();
```

### ▶️ Menghitung total

```sql
CALL hitung_total();
```

### ▶️ Menampilkan bilangan genap

sql
CALL bilangan_genap();

▶️ Menampilkan total belanja

```sql
CALL total_belanja();


# 🛠️ Teknologi yang Digunakan

* 💻 MySQL
* 🧠 SQL Stored Procedure
* ⚡ XAMPP / phpMyAdmin


# 📁 Daftar File Repository

| 📄 Nama File            | 📌 Keterangan                            |
| ----------------------- | ---------------------------------------- |
| `Latihan4praktikum.sql` | File utama berisi stored procedure MySQL |
| `README.md`             | Dokumentasi tugas praktikum              |
