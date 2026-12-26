# Pli, Flutter app

The web, Android and iOS app of [Pli](../README.md): add a letter, check what was read, follow the deadlines.

```bash
flutter pub get
flutter run -d chrome --dart-define=PLI_DEMO=true    # demo: no Firebase, no backend
flutter test
```

To run it against the local backend and the Firebase emulators, see "Run it locally" in the [main README](../README.md).
