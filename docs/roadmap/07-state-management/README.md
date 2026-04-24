# Phase 07 — State Management & Reactive Programming

Goal: pick ONE state-management library for the app, but know why the others exist.

## Roadmap topics — state management

- `setState` (baseline)
- `ChangeNotifier` + `ValueNotifier` — built-in
- Provider — https://pub.dev/packages/provider
- Riverpod — https://riverpod.dev
- BLoC — https://bloclibrary.dev
- GetX — https://pub.dev/packages/get
- Redux — https://pub.dev/packages/flutter_redux

## Roadmap topics — reactive programming

- RxDart — https://pub.dev/packages/rxdart
- `ValueNotifier` / `ValueListenableBuilder`

## Official docs / free resources

- Flutter state management intro: https://docs.flutter.dev/data-and-backend/state-mgmt/intro
- "Simple app state management" cookbook: https://docs.flutter.dev/data-and-backend/state-mgmt/simple
- Official comparison: https://docs.flutter.dev/data-and-backend/state-mgmt/options

## Exercises

1. Build the SAME tiny counter app three times: `setState`, `ValueNotifier`, `Provider`. Commit each as a separate branch `counter-setstate`, `counter-valuenotifier`, `counter-provider`.
2. Read the Riverpod and BLoC "getting started" pages. Write two paragraphs in `notes.md`: which feels right for this project, why.
3. Convert one widget in the counter app to listen to a `BehaviorSubject<int>` from RxDart. Notice the subscription lifecycle.
4. Explain the "rebuild granularity" problem in `notes.md` — why `Provider.of` vs `Consumer` vs `Selector`.

## App milestone

Pick ONE solution. **Recommended: Riverpod 2.x** (modern, testable, no context gymnastics). Migrate the FlutterRoadmap app:
- Topic list fetched from repository → exposed as a `FutureProvider`.
- Checkbox state → `StateNotifierProvider<TopicListNotifier, List<Topic>>`.
- No more raw `setState` in data-bearing widgets.

If you choose BLoC or Provider instead — fine. Document the choice and stick with it.

## Self-assessment

- [ ] I can explain why "lift state up" is a pattern.
- [ ] I can explain what triggers a widget rebuild.
- [ ] I can spot and avoid unnecessary rebuilds with the inspector (Phase 10).
- [ ] I can describe at least one scenario where each of {Provider, Riverpod, BLoC} is a clear winner.

Next → [Phase 08 — APIs & Storage](../08-apis-storage/README.md)
