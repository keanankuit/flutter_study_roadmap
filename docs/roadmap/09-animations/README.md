# Phase 09 — Animations

Goal: feel of the app, not a framerate lecture.

## Roadmap topics

- `AnimationController` — https://api.flutter.dev/flutter/animation/AnimationController-class.html
- `AnimatedBuilder` — https://api.flutter.dev/flutter/widgets/AnimatedBuilder-class.html
- `AnimatedWidget` — https://api.flutter.dev/flutter/widgets/AnimatedWidget-class.html
- `CurvedAnimation` — https://api.flutter.dev/flutter/animation/CurvedAnimation-class.html
- `Hero` — https://docs.flutter.dev/ui/animations/hero-animations
- Implicit animations (`AnimatedContainer`, `AnimatedOpacity`) — https://docs.flutter.dev/ui/animations/implicit-animations

## Official docs / free resources

- Animations overview — https://docs.flutter.dev/ui/animations
- Animation recipes cookbook — https://docs.flutter.dev/cookbook/animation
- `flutter_animate` package — https://pub.dev/packages/flutter_animate (great for quick wins)

## Exercises

1. Animate a box from 100×100 → 200×200 using `AnimatedContainer`. Then redo with explicit `AnimationController` + `Tween`. Compare the code.
2. Build a "like" heart: scales + fades on tap. Use `AnimatedBuilder`.
3. Apply a `CurvedAnimation` (elasticOut) to the heart. Observe.
4. Chain two tweens with `TweenSequence`.
5. Use `Hero` to transition an avatar from a list row to a detail screen.

## App milestone

- Phase cards on `HomeScreen` fade + slide in on first build.
- Progress ring on each phase card animates when progress changes.
- `Hero` transition for the phase-card → phase-detail header.
- (Stretch) Use `flutter_animate` to add a staggered entrance for topics in the detail screen.

## Self-assessment

- [ ] I know when to pick an implicit vs explicit animation.
- [ ] I dispose `AnimationController`s.
- [ ] I can explain what a `Tween` is.
- [ ] I can use `CurvedAnimation` to make motion feel natural.

Next → [Phase 10 — Internals & Dev Tools](../10-internals-devtools/README.md)
