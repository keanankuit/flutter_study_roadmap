# Phase 01 — Dev Environment

Goal: install toolchain, run starter app on a real and a virtual device, pick an editor, lock SDK version.

## Roadmap topics

- Flutter CLI — https://roadmap.sh/flutter/flutter-cli
- FVM (Flutter Version Management) — https://fvm.app
- Dart Pad — https://dartpad.dev
- VS Code (with Flutter + Dart extensions)
- Android Studio
- IntelliJ IDEA

## Official docs

- Install Flutter: https://docs.flutter.dev/get-started/install
- Editor setup: https://docs.flutter.dev/get-started/editor
- `flutter` command reference: https://docs.flutter.dev/reference/flutter-cli
- `flutter doctor`: https://docs.flutter.dev/resources/faq#how-do-i-diagnose-problems-with-flutter

## Free learning resources

- Flutter "Get started" video: https://www.youtube.com/watch?v=ZnufaryH43s
- FVM quickstart: https://fvm.app/documentation/getting-started

## Exercises (do yourself, no AI-written code)

1. Run `flutter doctor` until every check is green.
2. Create a throwaway app with `flutter create hello_flutter`, run it on:
   - an Android emulator
   - an iOS simulator (if on macOS)
   - Chrome (web)
3. Play 15 minutes in DartPad — print statements, simple function.
4. Install FVM and pin this project's SDK. Verify `.fvm/` appears and `fvm flutter --version` matches `pubspec.yaml`.
5. Install the Flutter + Dart VS Code extensions. Set a breakpoint in `lib/main.dart` and hit it via F5.

## App milestone — `FlutterRoadmap`

Run the existing starter (`flutter run`). Don't change code yet. Screenshot the running app, drop it in `docs/roadmap/01-dev-environment/screenshot.png`.

## Self-assessment

- [ ] I can explain what the Flutter SDK, the Dart SDK, and a channel (stable/beta) each mean.
- [ ] I know when to use `flutter run`, `flutter build`, `flutter pub get`, `flutter clean`.
- [ ] I've used both hot reload and hot restart and can explain the difference.
- [ ] My editor shows autocomplete, error squiggles, and can launch the debugger.

Next → [Phase 02 — Dart Basics](../02-dart-basics/README.md)
