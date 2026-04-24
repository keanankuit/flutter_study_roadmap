# Phase 03 — Dart Advanced

Goal: handle async code, streams, and collections fluently. This unlocks everything Flutter.

## Roadmap topics

- Collections — https://dart.dev/language/collections
- Lists / Sets / Maps
- Lambdas (anonymous functions) — https://dart.dev/language/functions#anonymous-functions
- Functional Programming — `map`, `where`, `fold`, `reduce`
- Core Libraries — https://dart.dev/guides/libraries
- Futures — https://dart.dev/codelabs/async-await
- Async / Await — same codelab
- Streams — https://dart.dev/tutorials/language/streams
- Isolates — https://dart.dev/language/concurrency

## Official docs

- Async programming codelab: https://dart.dev/codelabs/async-await
- Concurrency in Dart: https://dart.dev/language/concurrency
- Effective Dart usage: https://dart.dev/effective-dart/usage

## Free learning resources

- "Async in Dart" video series by Dart.dev team
- Iterable API reference — https://api.dart.dev/stable/dart-core/Iterable-class.html

## Exercises

1. Implement `Future<int> slowSum(List<int> xs)` with a 500 ms delay per element using `Future.delayed`.
2. Build a `Stream<int>` that emits every second for 10 seconds, then closes. Subscribe twice and observe.
3. Take a list of 20 random ints — compute `sum`, `avg`, `max`, `count > threshold` — in one chained expression using `.where`/`.fold`.
4. Write a function that uses `Isolate.run` to compute the 40th Fibonacci number. Confirm the UI-ish main would stay responsive.
5. Explain broadcast vs single-subscription streams in `notes.md`.

## App milestone

Extend `Topic` to load from a hard-coded `Future<List<Topic>> fetchTopics()` in `lib/data/topic_repository.dart`. Add a `Stream<Progress>` that emits a fake progress event every time a topic is checked. Still no UI.

## Self-assessment

- [ ] I can explain what `await` does under the hood.
- [ ] I know when to use a Stream vs a Future.
- [ ] I can cancel a subscription.
- [ ] I can explain why isolates exist and when NOT to use one.

Next → [Phase 04 — Version Control](../04-version-control/README.md)
