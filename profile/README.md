<p align="center">
  <img src="https://raw.githubusercontent.com/PBP-E2-Gasal-2026/UrbanHarvestCommunity_Mobile/main/docs/logo.png" width="120" alt="Urban Harvest Community">
</p>

<h1 align="center">Urban Harvest Community</h1>

<p align="center">
  Proyek kelompok <b>E2</b> mata kuliah Pemrograman Berbasis Platform (PBP), Semester Gasal 2026
</p>

---

## Tentang Proyek

**Urban Harvest Community** adalah platform komunitas untuk pegiat **urban farming** di wilayah perkotaan. Warga kota bisa menjual dan membeli hasil kebun dari tetangga sekitar, menemukan lokasi kebun komunitas di peta, berbagi pengalaman di forum, dan mencari produk memakai bahasa sehari-hari dengan bantuan AI (LLM).

Tujuannya supaya hasil kebun urban lebih mudah sampai ke pembeli terdekat tanpa perantara, dan supaya sesama pegiat urban farming bisa saling terhubung.

## Repository

| Repository | Deskripsi | Teknologi |
| --- | --- | --- |
| [UrbanHarvestCommunity](https://github.com/PBP-E2-Gasal-2026/UrbanHarvestCommunity) | Situs web (Proyek Tengah Semester) | Django, Tailwind CSS v4 |
| [UrbanHarvestCommunity_Mobile](https://github.com/PBP-E2-Gasal-2026/UrbanHarvestCommunity_Mobile) | Aplikasi mobile (Proyek Akhir Semester) beserta backend API | Flutter, Django REST Framework |

Web dan mobile memakai backend dan database yang sama, jadi data yang dibuat di web langsung muncul di aplikasi dan sebaliknya.

## Anggota Kelompok E2

| Nama | NPM | Modul |
| --- | --- | --- |
| Adrian Nathanael Setiawan | 2506591053 | Searching LLM |
| Khairani Hanifah Putri | 2506587371 | Forum Komunitas |
| Adriana Ainurrahmah Damanik | 2506656375 | Marketplace Discovery |
| Vania Apsari Nailah Putri Difa | 2506615103 | Autentikasi & Pengguna |
| Muhammad Wisnu Jaya Wardana | 2506615236 | Peta Kebun |

## Modul

| Modul | Fitur |
| --- | --- |
| Autentikasi & Pengguna | Login, register, logout, profil pengguna, pengajuan menjadi penjual, profil toko (merchant) |
| Marketplace Discovery | Katalog dengan pencarian dan filter, detail produk, ulasan, halaman toko, keranjang, checkout, pesanan, kelola produk |
| Peta Kebun | Peta lokasi kebun, pencarian kebun terdekat, kelola lokasi kebun milik sendiri |
| Forum Komunitas | Membuat, mengedit, dan menghapus postingan, komentar, like |
| Searching LLM | Pencarian produk dengan bahasa sehari-hari memakai LLM (OpenRouter API) |

## Tampilan Aplikasi

| Modul | Web | Mobile |
| --- | --- | --- |
| **Autentikasi & Pengguna** | <img src="images/web-auth.png" width="560" alt="Autentikasi & Pengguna versi web"> | <i>Segera hadir</i> |
| **Marketplace Discovery** | <img src="images/web-marketplace.png" width="560" alt="Marketplace Discovery versi web"> | <img src="images/mobile-marketplace.png" width="200" alt="Marketplace Discovery versi mobile"> |
| **Peta Kebun** | <img src="images/web-map.png" width="560" alt="Peta Kebun versi web"> | <i>Segera hadir</i> |
| **Forum Komunitas** | <img src="images/web-forum.png" width="560" alt="Forum Komunitas versi web"> | <i>Segera hadir</i> |
| **Searching LLM** | <img src="images/web-llm.png" width="560" alt="Searching LLM versi web"> | <i>Segera hadir</i> |

## Peran Pengguna

| Peran | Yang bisa dilakukan |
| --- | --- |
| **Guest** | Melihat katalog dan detail produk, melihat peta kebun, membaca forum |
| **Farmer** | Fitur guest, ditambah keranjang, checkout, ulasan, menulis postingan dan komentar, menambahkan lokasi kebun, mengajukan diri menjadi penjual |
| **Farmer-Seller** | Fitur farmer, ditambah mengelola produk dan memproses pesanan masuk |
| **Admin** | Meninjau pengajuan penjual dan mengelola data lewat Django admin |

## Tautan

* **Deployment Web:** https://adrian-nathanael-midterm-project.pws.cs.ui.ac.id
* **Desain Figma:** https://www.figma.com/design/uW8pusibGXhxVVTBWcD7JE/Untitled
