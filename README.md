# Flutter Latihan Responsi — TV Show Browser

Aplikasi Flutter latihan (persiapan responsi) untuk menjelajahi daftar acara/game (menggunakan API FreeToGame) dengan fitur login, halaman utama, detail item, dan daftar favorit. Dikerjakan untuk latihan responsi Praktikum Teknologi dan Pemrograman Mobile.

**Mahasiswa:** Muhammad Ruhul Jadid — 123230046

> Catatan: basis kode ini menjadi dasar pengerjaan [`123230046_Responsi_Mobile`](https://github.com/mruhulj/123230046_Responsi_Mobile) (ujian responsi).

## Fitur

- Login page
- Home page — daftar item dari API
- Detail page — detail per item
- Favorite page — daftar item favorit
- Service layer terpisah (`TvService`) untuk komunikasi API — menerapkan pola Repository

## Struktur

```
lib/
├── models/favorite_show.dart
├── pages/login_page.dart
├── pages/home_page.dart
├── pages/main_page.dart
├── pages/detail_page.dart
├── pages/favorite_page.dart
├── services/tv_service.dart   # Service layer untuk fetch data API
└── main.dart
```

## Tech Stack

Flutter · Dart · REST API (FreeToGame)

## Menjalankan Project

```bash
flutter pub get
flutter run
```
