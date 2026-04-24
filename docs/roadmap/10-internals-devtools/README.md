# Phase 10 — Flutter Internals & Dev Tools

Goal: peek under the hood. You'll debug real performance problems, not just UI bugs.

## Roadmap topics — internals

- Three Trees (Widget, Element, RenderObject) — https://docs.flutter.dev/resources/inside-flutter
- Render Objects — https://api.flutter.dev/flutter/rendering/RenderObject-class.html
- Immutability — why `const` constructors matter

## Roadmap topics — dev tools

- Flutter Inspector — https://docs.flutter.dev/tools/devtools/inspector
- Flutter Outline (IDE panel)
- Memory Allocation / Memory view in DevTools — https://docs.flutter.dev/tools/devtools/memory
- Performance view — https://docs.flutter.dev/tools/devtools/performance

## Free resources

- Talk: "Flutter's Rendering Pipeline" by Adam Barth (YouTube)
- Article: "How Flutter renders widgets" — flutter.dev Medium

## Exercises

1. In DevTools Inspector, enable "Show repaint rainbow" and find one widget that repaints more than it should.
2. Use "Track widget build counts" to find the worst offender in your app. Fix it (usually: `const` constructor, or push `Consumer`/`Selector` deeper).
3. Take a memory snapshot, navigate between screens 10 times, take another. Diff it. Any leaked listeners?
4. Read `docs/resources/inside-flutter` — summarise the Widget/Element/RenderObject dance in `notes.md` in your own words.
5. Build a minimal custom `RenderBox` that draws a coloured circle. (Optional, but eye-opening.)

## App milestone

- Audit `FlutterRoadmap` with DevTools. Add `const` constructors everywhere possible.
- Profile the home screen scroll with "Performance → Timeline". No dropped frames on a mid-range device.
- Add a `// PERF:` comment where you made a non-obvious optimisation, with a one-sentence reason.

## Self-assessment

- [ ] I can explain the three trees and why they exist.
- [ ] I know when `const` matters for performance.
- [ ] I've hunted at least one real performance problem with DevTools.
- [ ] I understand the purpose of keys (`ValueKey`, `GlobalKey`).

Next → [Phase 11 — Testing](../11-testing/README.md)
