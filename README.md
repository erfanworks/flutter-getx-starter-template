# Flutter GetX Starter Template

**A Flutter starter template with GetX. It includes project structure, routing, networking (Dio), and base setup for new apps.**

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/GetX-8E24AA?style=for-the-badge&logo=flutter&logoColor=white" alt="GetX" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

## Overview

This is the Flutter starter template I use for new apps. I built it around GetX. It gives me the structure, routing, networking, and realtime plumbing I use as the foundation for client apps. A new project starts with working architecture. I don't have to hunt for boilerplate each time.

## What's Inside

- **Organized project structure** - screens, services, routes, widgets, constants, and utilities in predictable places
- **GetX routing** - named routes with a central route table
- **Networking layer** - Dio configured with logging and a service pattern for REST APIs
- **Realtime ready** - Socket.IO client wired into the service layer
- **Session handling** - SharedPreferences-backed persistence
- **UI helpers** - shared widgets and shimmer loading placeholders
- **App bootstrap** - an initializer that sets up dependencies before `runApp`

## Project Structure

```
lib/
  screens/     Feature screens
  service/     API and socket services
  routes/      GetX route definitions
  widget/      Shared widgets
  constant/    App constants (colors, strings, endpoints)
  utils/       Helpers and shared utilities
  initializer.dart   Dependency and service initialization
  main.dart    Entry point
```

## Getting Started

```bash
git clone https://github.com/erfanworks/flutter-getx-starter-template.git
cd flutter-getx-starter-template
flutter pub get
flutter run
```

To start a new app from this template, rename the package in `pubspec.yaml`, update the app name/bundle IDs, and point the service layer at your API base URL.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Developer

I'm [Md. Erfan Hasnat](https://github.com/erfanworks), a Flutter developer in Dhaka, Bangladesh. I build iOS and Android apps.
Portfolio: https://shawon-flutter.vercel.app
