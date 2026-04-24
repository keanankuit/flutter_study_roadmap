# Phase 13 — Analytics

Goal: know what users actually do, without drowning in events.

## Roadmap topics

- Firebase Analytics — https://firebase.flutter.dev/docs/analytics/overview
- Google Analytics (GA4) — https://analytics.google.com
- Segment — https://segment.com
- Mixpanel — https://mixpanel.com

## Free resources

- "What to track" — https://segment.com/academy
- Firebase Analytics recommended events — https://support.google.com/analytics/answer/9267735

## Exercises

1. Add `firebase_analytics`. Log `app_open`, `screen_view`, `topic_checked`.
2. Define a thin `AnalyticsService` interface in `lib/core/analytics.dart`. Implement `FirebaseAnalyticsService` and `NoOpAnalyticsService` (for tests).
3. Wire the service via `get_it` so test builds don't send events.
4. Write down an event naming convention in `notes.md` (e.g., `snake_case`, past-tense verbs, max 2 levels deep).
5. In Firebase DebugView, watch events arrive live.

## App milestone

- Every screen logs `screen_view` with screen name.
- Every topic-check logs a `topic_checked` event with `phase_id`, `topic_id`.
- A funnel: `home_opened` → `phase_opened` → `topic_checked`.

## Self-assessment

- [ ] I can distinguish events, user properties, and screens.
- [ ] I don't log PII by accident.
- [ ] I know the difference between Firebase Analytics and GA4 (they share a backend).
- [ ] I've decided whether you actually need Segment/Mixpanel for this app, and can defend the choice.

Next → [Phase 14 — Deployment](../14-deployment/README.md)
