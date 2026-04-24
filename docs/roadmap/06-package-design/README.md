# Phase 06 — Package Managers & Design Principles

Goal: organise the app so growth doesn't turn it into a swamp.

## Roadmap topics

- pub.dev — https://pub.dev
- `flutter pub` / `dart pub` — https://dart.dev/tools/pub/cmd
- Dependency Injection — concept, then `get_it` https://pub.dev/packages/get_it
- Design Patterns — Repository, Facade, Observer, Singleton, Factory
- SOLID Principles
- OOP — inheritance, composition, interfaces, mixins

## Official docs / free resources

- Pub dependencies: https://dart.dev/tools/pub/dependencies
- "Flutter architecture recommendations": https://docs.flutter.dev/app-architecture
- Refactoring.guru design-patterns (Dart examples not official, concepts fine)

## Exercises

1. Split `TopicRepository` into an `abstract class` + `InMemoryTopicRepository` impl.
2. Wire `get_it` so screens fetch repositories from the service locator instead of constructing them.
3. Pick two SOLID letters and explain — in `notes.md` — one place in your current code that violates each, then fix.
4. Write a mixin `Loggable` that logs the class name in an `onInit` method. Apply it.
5. Add and remove a throwaway dependency: `intl`. Observe `pubspec.lock` change.

## App milestone

- Introduce `lib/` subfolders: `core/`, `data/`, `domain/`, `ui/`.
- Route all screen → repository access through `get_it`.
- Add `intl` and format a "last updated" date on `PhaseDetailScreen`.

## Self-assessment

- [ ] I can explain what `^1.2.3` means in `pubspec.yaml`.
- [ ] I know the difference between `dependencies` and `dev_dependencies`.
- [ ] I can argue for/against using `get_it` vs constructor injection.
- [ ] I can name and give a one-line example of 3 design patterns I've used.

Next → [Phase 07 — State Management & Reactive Programming](../07-state-management/README.md)
