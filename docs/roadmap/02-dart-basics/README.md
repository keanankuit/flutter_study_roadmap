# Phase 02 — Dart Basics

Goal: be comfortable writing small Dart programs without opening docs every line.

## Roadmap topics

- Variables — https://dart.dev/language/variables
- Built-in Types — https://dart.dev/language/built-in-types
- Functions — https://dart.dev/language/functions
- Operators — https://dart.dev/language/operators
- Control Flow Statements — https://dart.dev/language/branches

## Official docs

- Dart language tour: https://dart.dev/language
- Effective Dart style: https://dart.dev/effective-dart/style

## Free learning resources

- "Dart in 100 seconds" — https://www.youtube.com/watch?v=SN2CgpP9Fmc
- "Learn Dart — Full Tutorial for Beginners" (Mike Dane / freeCodeCamp, 4 h)
- Dart language cheatsheet on dart.dev

## Exercises (Dart-only, run in DartPad)

1. Write a function `bmi(heightCm, weightKg) → double` with named parameters and a default.
2. Write `fizzBuzz(n)` using a `switch` expression.
3. Implement `reverseWords("hello world")` → `"world hello"`.
4. Write `countVowels` two ways: with `for`, and with a chained iterator.
5. Explain the difference between `var`, `final`, `const`, `late` — in your own words, written into `notes.md` in this folder.

## App milestone

Add a `lib/models/` folder. Create a plain Dart class `Topic` with fields `id`, `title`, `description`, `done`. No Flutter imports yet. Write a small `main()` in DartPad that constructs a list of 3 Topics and prints them. Paste the file into `lib/models/topic.dart` when it works.

## Self-assessment

- [ ] I can name the Dart numeric types and when to use each.
- [ ] I can write a function with positional, named-required, and named-default parameters.
- [ ] I understand null safety: `?`, `!`, `??`, `??=`.
- [ ] I can read and explain a `switch` expression.

Next → [Phase 03 — Dart Advanced](../03-dart-advanced/README.md)
