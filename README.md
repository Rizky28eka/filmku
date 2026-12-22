<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Filmku: movie and TV browser with BLoC

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![BLoC](https://img.shields.io/badge/BLoC-1E88E5?style=flat-square)](#tech-stack)

Filmku shows trending, now-playing, top-rated and upcoming films from TMDB, with cast and details for each film, a TV series tab and search. Each list has its own BLoC.

**Product form:** a mobile app for Android and iOS that talks to a public API. It is a learning project.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

Splitting a home page into independent lists is a good way to learn BLoC, because each list loads and fails on its own. Models use built_value for immutable, serialisable data.

## Features

**Movies**
- Trending, now playing, top rated and upcoming carousels.
- Movie detail with cast.

**More**
- TV series tab.
- Search screen.
- Error states with retry messages.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter pages"]
    S --> B["One BLoC per list<br/>trending, top rated, cast, ..."]
    B --> R["Repositories"]
    R --> A["TMDB API<br/>http"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.1.2 <4.0.0`) |
| State management | flutter_bloc (BLoC/Cubit) |
| Network | http |
| Data models | built_value, Equatable |
| Interface | carousel_slider, flutter_svg, Google Fonts |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A learning project. The TMDB API key is written in the source code; move it to build configuration and rotate it before reuse.

## Getting started

### Requirements

- Flutter 3.13 or a later 3.x release (Dart SDK `>=3.1.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/filmku.git
cd filmku
flutter pub get
flutter run
```

After changing a model, regenerate code with `dart run build_runner build --delete-conflicting-outputs`.

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
