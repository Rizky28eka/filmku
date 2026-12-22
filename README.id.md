<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Filmku: penjelajah film dan serial TV dengan BLoC

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![BLoC](https://img.shields.io/badge/BLoC-1E88E5?style=flat-square)](#tech-stack)

Filmku menampilkan film trending, sedang tayang, berperingkat tinggi, dan akan tayang dari TMDB, lengkap dengan pemeran dan detail tiap film, tab serial TV, dan pencarian. Setiap daftar punya BLoC sendiri.

**Bentuk produk:** aplikasi seluler Android dan iOS yang memakai API publik. Ini proyek belajar.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Memecah beranda menjadi daftar yang berdiri sendiri adalah cara yang baik untuk belajar BLoC, karena tiap daftar memuat dan gagal secara terpisah. Model memakai built_value untuk data yang immutable dan bisa diserialisasi.

## Fitur

**Film**
- Carousel trending, sedang tayang, berperingkat tinggi, dan akan tayang.
- Detail film dengan pemeran.

**Lainnya**
- Tab serial TV.
- Layar pencarian.
- Status galat dengan pesan.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Halaman Flutter"]
    S --> B["Satu BLoC per daftar<br/>trending, top rated, pemeran, ..."]
    B --> R["Repository"]
    R --> A["API TMDB<br/>http"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.1.2 <4.0.0`) |
| Manajemen state | flutter_bloc (BLoC/Cubit) |
| Jaringan | http |
| Model data | built_value, Equatable |
| Antarmuka | carousel_slider, flutter_svg, Google Fonts |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek belajar. Kunci API TMDB tertulis di kode sumber; pindahkan ke konfigurasi build dan ganti kuncinya sebelum dipakai ulang.

## Memulai

### Prasyarat

- Flutter 3.13 atau rilis 3.x yang lebih baru (Dart SDK `>=3.1.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/filmku.git
cd filmku
flutter pub get
flutter run
```

Setelah mengubah model, buat ulang kode dengan `dart run build_runner build --delete-conflicting-outputs`.

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
