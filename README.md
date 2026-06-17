# Flutter App

Flutter app yang bisa berjalan standalone atau di-embed ke launcher_app.

## Standalone
```bash
flutter pub get
flutter run
```

## Sebagai Package di Launcher
Di `launcher_app/pubspec.yaml`:
```yaml
dependencies:
  flutter_app:
    path: ../flutter_app
```

Lalu import widget utama:
```dart
import 'package:flutter_app/flutter_app_widget.dart';
```
