# Phase 12 — CI / CD

Goal: every push runs tests; tagged commits ship builds to testers.

## Roadmap topics

- Fastlane — https://fastlane.tools
- Codemagic — https://codemagic.io
- Bitrise — https://bitrise.io
- GitHub Actions — https://docs.github.com/en/actions
- Firebase App Distribution — https://firebase.google.com/docs/app-distribution

## Free resources

- "GitHub Actions for Flutter" samples — https://github.com/subosito/flutter-action
- Codemagic docs (free tier) — https://docs.codemagic.io

## Exercises

1. Add `.github/workflows/ci.yml`: runs `flutter analyze`, `flutter test`, `flutter build apk --debug` on every PR.
2. Cache `~/.pub-cache` and `.dart_tool/` in the workflow.
3. Add a second workflow `release.yml` triggered by tag `v*`, which builds a signed APK and uploads it as an artifact.
4. Set up Firebase App Distribution manually once — upload an APK, invite yourself as a tester, confirm it arrives.
5. (Stretch) Port the release workflow to Codemagic and compare configuration ergonomics.

## App milestone

- Green CI badge in README.md.
- Tag `v0.1.0` on the FlutterRoadmap repo → CI builds an APK → goes to Firebase App Distribution → you install it via the tester link.

## Self-assessment

- [ ] I can write a GH Actions job from a blank file.
- [ ] I know where to inject secrets (keystore password, Firebase service account).
- [ ] I can distinguish between CI (build+test) and CD (ship).
- [ ] I know why Fastlane is still relevant for iOS signing.

Next → [Phase 13 — Analytics](../13-analytics/README.md)
