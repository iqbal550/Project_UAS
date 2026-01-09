# Project_UAS_Pemrograman_Web1

**Nama : M. Iqbal**
**Nim : 312410212**
**Kelas : TI.24.A2**

# 🛍️ Handphone Store - E-commerce Website

![PHP](https://img.shields.io/badge/PHP-7.4%2B-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.1-7952B3?logo=bootstrap&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)
![Status](https://img.shields.io/badge/Status-Complete-success)

> Sistem penjualan handphone online lengkap dengan admin panel, keranjang belanja, dan checkout system


**Demo Credentials:**
- **Admin:** `admin` / `admin123`
- **User:** `user` / `user123`

## 🚀 Fitur Utama

### 🛒 **E-commerce Features**
- ✅ **Keranjang Belanja** - Add, update, remove items
- ✅ **Checkout System** - Proses pembelian lengkap
- ✅ **Stock Management** - Management stok otomatis
- ✅ **Search Function** - Pencarian produk real-time
- ✅ **Product Categories** - Kategori berdasarkan merk

### 👥 **User Management**
- ✅ **Dual Role System** - Admin & User
- ✅ **Registration/Login** - Sistem autentikasi aman
- ✅ **Profile Management** - Data pengguna
- ✅ **Order History** - Riwayat transaksi

### 🎨 **Admin Dashboard**
- ✅ **CRUD Products** - Tambah, edit, hapus produk
- ✅ **Statistics** - Dashboard dengan grafik
- ✅ **User Management** - Kelola pengguna
- ✅ **Transaction Reports** - Laporan penjualan

### 📱 **Modern Design**
- ✅ **Responsive Layout** - Mobile-first design
- ✅ **Modern UI** - Clean & professional interface
- ✅ **Fast Loading** - Optimized performance
- ✅ **Animations** - Smooth transitions

## 🏗️ Teknologi Stack

**Backend:**
- PHP 7.4+
- MySQL 5.7+
- Apache/Nginx

**Frontend:**
- HTML5, CSS3, JavaScript
- Bootstrap 5
- Font Awesome 6
- Custom CSS

**Security:**
- Password Hashing (password_hash)
- SQL Injection Prevention
- XSS Protection
- Session Management

## 💻 Instalasi Cepat

### Prerequisites
- PHP 7.4 or higher
- MySQL 5.7 or higher
- Apache/Nginx web server
- Git

### Step 1: Clone Repository
```bash
git clone https://github.com/yourusername/handphone-store.git
cd handphone-store 
```

### Step 2: Setup Database
Import database.sql ke phpMyAdmin, ATAU

Buka setup.php di browser:
http://localhost/handphone-store/setup.php

### Step 3: Jalankan Aplikasi
http://localhost/handphone-store/

🎮 Penggunaan
# Untuk User:
Register/Login

Browse produk

Tambah ke keranjang

Checkout

Lihat riwayat

# Untuk Admin:
Login sebagai admin

Akses dashboard

Kelola produk (CRUD)

Lihat transaksi

Kelola user

#  Database Schema
```
-- Users table
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE,
    email VARCHAR(100),
    password VARCHAR(255),
    nama_lengkap VARCHAR(100),
    role ENUM('admin', 'user') DEFAULT 'user'
);

-- Products table
CREATE TABLE handphone (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nama_hp VARCHAR(100),
    merk VARCHAR(50),
    harga DECIMAL(12,2),
    stok INT DEFAULT 0,
    gambar VARCHAR(255)
);

-- Cart table
CREATE TABLE cart (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    handphone_id INT,
    quantity INT DEFAULT 1
);
-- Transactions table
CREATE TABLE transaksi (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    total_harga DECIMAL(12,2),
    status ENUM('pending', 'paid', 'completed')
);
```

# Tampilan Login
<img width="1912" height="1046" alt="image" src="https://github.com/user-attachments/assets/1c791c01-bba4-4f1e-b8af-e3128020a5db" />

# Tampilan Sebagai Admin
<img width="1919" height="1059" alt="image" src="https://github.com/user-attachments/assets/24dd6d3a-9cda-4382-9b3e-d88d60acc6e5" />

# Tampilan Sebagai User
<img width="1918" height="1073" alt="image" src="https://github.com/user-attachments/assets/fd8296a4-d984-425b-aa19-35a9b54a8707" />


