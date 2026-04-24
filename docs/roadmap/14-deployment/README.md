# Phase 14 — Deployment

Goal: ship to the stores. Even if you never publish — do the end-to-end once.

## Roadmap topics

- Guidelines & Protocols
  - Apple App Store Review Guidelines — https://developer.apple.com/app-store/review/guidelines
  - Google Play Developer Policies — https://play.google.com/about/developer-content-policy
- App Store (iOS) — https://developer.apple.com/app-store/submitting
- Play Store (Android) — https://support.google.com/googleplay/android-developer/answer/9859152

## Official Flutter docs

- Release an Android app — https://docs.flutter.dev/deployment/android
- Release an iOS app — https://docs.flutter.dev/deployment/ios
- Flavors — https://docs.flutter.dev/deployment/flavors

## Free resources

- App icon generator — `flutter_launcher_icons` https://pub.dev/packages/flutter_launcher_icons
- Splash screen — `flutter_native_splash` https://pub.dev/packages/flutter_native_splash

## Exercises

1. Produce a signed release APK and an AAB. Install the APK on a real device.
2. Set up Android keystore properly — store the keystore OUT of the repo, reference it via `key.properties` (gitignored).
3. Generate production launcher icons and splash screen from source assets.
4. Fill out the Play Console listing with real (even fake) copy, screenshots, privacy policy URL. Reach the "Ready to publish" state without publishing.
5. On iOS, build a release IPA, upload via Xcode → TestFlight, install it on your device.

## App milestone

- `flutter build appbundle --release` runs clean.
- App icon + splash are your own, not the Flutter default.
- A privacy-policy markdown page is linked from the app's About screen.
- Store listing drafted in both consoles. (Publish only if you want to.)

## Self-assessment

- [ ] I understand what `build-name` vs `build-number` mean and why both matter.
- [ ] I can describe the iOS signing process (bundle id, provisioning profile, cert).
- [ ] I can list three Play Store policies that could get an app rejected.
- [ ] I know when to use flavors (dev/staging/prod).

You're done with the roadmap. Go build something real.
