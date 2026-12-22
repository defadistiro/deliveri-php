# Deliveri PHP

Aplikasi pengelolaan pengiriman berbasis **PHP**.

## Isi

```
beranda.php    # halaman utama
head.php       # <head> bersama
header.php     # navigasi atas
footer.php     # footer bersama
_loader.php    # loader konfigurasi
env.php        # konfigurasi environment
error.php      # halaman error
composer.json  # dependency PHP
```

## Menjalankan

1. Install dependency:

```bash
composer install
```

2. Salin `env.php` menjadi konfigurasi lokal Anda dan isi kredensial (jangan commit kredensial asli).
3. Jalankan dengan server lokal:

```bash
php -S localhost:8000
```

<!-- TODO: tambahkan kebutuhan database dan skema -->

## Catatan keamanan

`env.php` berisi konfigurasi/kredensial. Jika nilainya pernah ter-commit, rotate kredensialnya dan tambahkan ke `.gitignore`.
