# Layanan Katalog Android

Aplikasi Android Studio Kotlin untuk mengakses layanan katalog buku pada Modul Praktikum 07.

## Fitur

- Login akun `pembaca` atau `admin`.
- Menampilkan daftar buku dari REST API.
- Pencarian judul buku.
- Menambah buku sebagai admin.
- Logout dan penghapusan token lokal.

## Menjalankan

1. Buka folder ini melalui Android Studio.
2. Tunggu Gradle Sync selesai.
3. Jalankan backend praktikum pada komputer host di port 3543.
4. Untuk Android Emulator, alamat host diatur pada `https://10.0.2.2:3543/`.
5. Pastikan emulator mempercayai sertifikat localhost yang digunakan backend. Untuk pengembangan yang lebih mudah, gunakan sertifikat CA yang dipasang pada emulator atau sediakan endpoint HTTP khusus lab.
6. Jalankan aplikasi pada emulator Android.

Base URL dapat diubah pada `app/src/main/java/com/example/layanankatalog/ApiConfig.kt`.

## Endpoint yang dipakai

- `POST /auth/login`
- `POST /auth/logout`
- `GET /api/buku?q=...`
- `POST /api/buku`

Password tidak disimpan oleh aplikasi. Token hanya disimpan selama aplikasi berjalan.
