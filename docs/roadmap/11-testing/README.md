# Phase 11 — Testing

Goal: tests you actually run, at three levels.

## Roadmap topics

- Unit Testing — https://docs.flutter.dev/cookbook/testing/unit/introduction
- Widget Testing — https://docs.flutter.dev/cookbook/testing/widget/introduction
- Integration Testing — https://docs.flutter.dev/cookbook/testing/integration/introduction
- TDD — write test first, red → green → refactor
- BDD — `given/when/then` style, see `bdd_widget_test`

## Official docs / free resources

- Testing overview — https://docs.flutter.dev/testing/overview
- `mocktail` package — https://pub.dev/packages/mocktail
- `flutter_test` API — https://api.flutter.dev/flutter/flutter_test/flutter_test-library.html

## Exercises

1. Unit-test the `TopicRepository` — mock the data source with `mocktail`.
2. Widget-test the `HomeScreen`: given a repository with 3 topics, pumpWidget, expect 3 cards.
3. Widget-test the checkbox: tapping toggles state and calls the notifier.
4. Integration-test: launch app, tap first phase, tap first topic, tap check. Assert persisted state after restart.
5. TDD-rebuild one pure function (e.g., `progressPercent(List<Topic>)`) writing the test first.

## App milestone

- At least 1 unit test per repository, per notifier/bloc, per pure function.
- At least 1 widget test per screen.
- One integration test covering the golden path.
- `flutter test` passes locally. Coverage report saved to `coverage/lcov.info`.

## Self-assessment

- [ ] I can explain the test pyramid.
- [ ] I know when to mock vs use a fake vs use the real thing.
- [ ] My tests don't depend on wall-clock time or network.
- [ ] I've done at least one genuine red-green-refactor cycle.

Next → [Phase 12 — CI / CD](../12-ci-cd/README.md)
