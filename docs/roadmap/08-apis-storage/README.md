# Phase 08 — APIs & Storage

Goal: app now talks to the network and remembers things between launches.

## Roadmap topics — APIs

- JSON serialize / deserialize — `dart:convert`, `json_serializable`
- RESTful APIs — `package:http`, `package:dio`
- GraphQL — https://pub.dev/packages/graphql_flutter
- Web Sockets — https://pub.dev/packages/web_socket_channel

## Roadmap topics — storage / backend

- SQLite — `sqflite` https://pub.dev/packages/sqflite / `drift` https://drift.simonbinder.eu
- Shared Preferences — https://pub.dev/packages/shared_preferences
- Firebase:
  - Authentication — https://firebase.flutter.dev/docs/auth/overview
  - Cloud Firestore — https://firebase.flutter.dev/docs/firestore/overview
  - Firebase Storage
  - Cloud Functions — https://firebase.flutter.dev/docs/functions/overview
  - Remote Config — https://firebase.flutter.dev/docs/remote-config/overview
  - Push Notifications (FCM) — https://firebase.flutter.dev/docs/messaging/overview

## Official docs / free resources

- "Fetch data from the internet" cookbook — https://docs.flutter.dev/cookbook/networking/fetch-data
- "Persist data with SQLite" — https://docs.flutter.dev/cookbook/persistence/sqlite
- FlutterFire docs — https://firebase.flutter.dev
- Public free APIs list — https://github.com/public-apis/public-apis

## Exercises

1. Hit https://jsonplaceholder.typicode.com/todos using `http`, decode to `List<Todo>`, render.
2. Re-do the same call with `dio` + an interceptor that logs every request.
3. Use `json_serializable` with `build_runner` to generate `fromJson`/`toJson` for `Todo`.
4. Persist a `String username` with `shared_preferences`, show it on the next launch.
5. Spin up a local Firebase project (free tier), auth with email+password, read/write one Firestore doc.
6. Connect to `wss://ws.ifelse.io` (echo server), send a message, print responses.

## App milestone

1. Move topic data from hard-coded list → local SQLite via `drift` (or `sqflite`). Seed from JSON at first launch.
2. Add Firebase Auth — sign in anonymously.
3. Mirror each user's topic-completion state to Firestore at `/users/{uid}/progress`.
4. Add an online "roadmap updates" fetch from a static JSON you host in Firebase Storage or a GitHub gist.
5. (Stretch) FCM push: "You haven't checked in for 3 days" — can be simulated by sending via Firebase console.

## Self-assessment

- [ ] I can explain HTTP verbs, status codes, and when to `try/catch` vs let it throw.
- [ ] I can serialize/deserialize a nested model without manual `Map<String,dynamic>` gymnastics.
- [ ] I can describe the CAP trade-offs of Firestore.
- [ ] I know when to use SharedPreferences vs SQLite vs Firestore.

Next → [Phase 09 — Animations](../09-animations/README.md)
