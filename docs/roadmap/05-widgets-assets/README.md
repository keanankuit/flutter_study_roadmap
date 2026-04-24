# Phase 05 — Widgets & Assets

Goal: build real UI. After this phase, `FlutterRoadmap` has its first screens.

## Roadmap topics

- Stateless Widgets — https://api.flutter.dev/flutter/widgets/StatelessWidget-class.html
- Stateful Widgets — https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html
- Styled Widgets — `Container`, `DecoratedBox`, `Padding`, `Center`
- Material Widgets — https://docs.flutter.dev/ui/widgets/material
- Cupertino Widgets — https://docs.flutter.dev/ui/widgets/cupertino
- Responsive Widgets — `LayoutBuilder`, `MediaQuery`, `Flex`
- Inherited Widgets — https://api.flutter.dev/flutter/widgets/InheritedWidget-class.html
- Fonts — https://docs.flutter.dev/cookbook/design/fonts
- Images — https://docs.flutter.dev/cookbook/images
- Other File Types (JSON, SVG, Lottie) — https://pub.dev/packages/flutter_svg

## Official docs

- Widget catalog: https://docs.flutter.dev/ui/widgets
- Layout cheat sheet: https://docs.flutter.dev/ui/layout
- "Widget of the Week" YouTube playlist

## Exercises

1. Build a profile card screen: avatar, name, bio, three stats. Stateless only.
2. Rebuild it with Cupertino widgets; toggle between Material and Cupertino using a switch (Stateful).
3. Make it responsive: portrait = column, landscape = row. Use `LayoutBuilder`.
4. Create a custom `InheritedWidget` `ThemeMode` that lets any child read `isDark` without a prop drill. (You will later replace it with Provider — but implement it raw first.)
5. Add a custom font and a bundled image asset.

## App milestone

Replace `lib/main.dart` starter. Build:
- `HomeScreen` — list of 14 phases from `topic_repository.dart`.
- `PhaseDetailScreen` — shows the phase's topics, each with a checkbox. Tapping an item opens `TopicDetailScreen` (title + markdown description placeholder).
- App bar, a floating action button (no-op for now).
- Bundle one image asset (use as a hero banner) and one custom font.

Navigation: use `Navigator.push` for now. Routing comes later.

## Self-assessment

- [ ] I can explain when to use Stateful vs Stateless.
- [ ] I know the difference between `Container` and `SizedBox` and `Padding`.
- [ ] I understand the build-constraints-size flow for layout.
- [ ] I can debug an "unbounded height" error.

Next → [Phase 06 — Package Managers & Design Principles](../06-package-design/README.md)
