# Flutter Study Roadmap

Self-guided learning track built around [roadmap.sh/flutter](https://roadmap.sh/flutter).

## How this works

You learn by building **one app** — the `FlutterRoadmap` study tracker. Each phase introduces new topics and a matching milestone you add to the app. The app is meta: it tracks your own progress through the roadmap while you learn the skills to build it.

Rules:

1. You write the code. Every line. No copy-paste from the AI.
2. Read the resources, then try the exercises before peeking at anything.
3. Tick the self-assessment checklist honestly. If you can't explain it, you don't know it.
4. Commit after each exercise. You also practice Git.
5. Ask the AI for *hints* and *review*, not *answers*.

## Using Claude as your tutor

Claude in this repo is configured as a tutor (see [CLAUDE.md](CLAUDE.md)). It refuses to write your Dart code. It hints, reviews, quizzes.

Slash commands (type them in Claude Code):

| Command | What it does |
|---|---|
| `/next` | "What should I work on now?" — reads progress tracker |
| `/hint <what you're stuck on>` | One small nudge up the hint ladder |
| `/stuck <description>` | Full escalating hint ladder — climb until unstuck |
| `/explain <concept>` | Socratic explanation scoped to your current phase |
| `/review` | Critiques your recent code changes without rewriting them |
| `/check` | Quizzes you on the current phase's self-assessment |
| `/resource <topic>` | One curated doc + one supplementary resource |

Agents (Claude will delegate automatically, or call with `Task(tutor, …)`):
- `tutor` — extended teaching sessions
- `exercise-reviewer` — deeper code review pass

## Progress tracker

- [ ] [Phase 01 — Dev Environment](docs/roadmap/01-dev-environment/README.md)
- [ ] [Phase 02 — Dart Basics](docs/roadmap/02-dart-basics/README.md)
- [ ] [Phase 03 — Dart Advanced](docs/roadmap/03-dart-advanced/README.md)
- [ ] [Phase 04 — Version Control](docs/roadmap/04-version-control/README.md)
- [ ] [Phase 05 — Widgets & Assets](docs/roadmap/05-widgets-assets/README.md)
- [ ] [Phase 06 — Package Managers & Design Principles](docs/roadmap/06-package-design/README.md)
- [ ] [Phase 07 — State Management & Reactive Programming](docs/roadmap/07-state-management/README.md)
- [ ] [Phase 08 — APIs & Storage](docs/roadmap/08-apis-storage/README.md)
- [ ] [Phase 09 — Animations](docs/roadmap/09-animations/README.md)
- [ ] [Phase 10 — Internals & Dev Tools](docs/roadmap/10-internals-devtools/README.md)
- [ ] [Phase 11 — Testing](docs/roadmap/11-testing/README.md)
- [ ] [Phase 12 — CI/CD](docs/roadmap/12-ci-cd/README.md)
- [ ] [Phase 13 — Analytics](docs/roadmap/13-analytics/README.md)
- [ ] [Phase 14 — Deployment](docs/roadmap/14-deployment/README.md)

## The App You Build: `FlutterRoadmap`

A mobile app that tracks Flutter learning progress.

Final feature set (built incrementally, one milestone per phase):

- Phases list → topics list → topic detail view
- Check off topics as done, with notes and code-snippet attachments
- Local persistence + cloud sync
- Remote roadmap updates fetched from an API
- Animations for progress, hero transitions between screens
- Dark/light theme, offline mode, push notifications ("you haven't studied in 3 days")
- Unit / widget / integration tests
- CI builds, staged rollout, analytics

You do NOT build everything at once. Each phase README tells you the exact milestone to add.

## Reference hub

- Flutter docs: https://docs.flutter.dev
- Dart docs: https://dart.dev
- Flutter Cookbook: https://docs.flutter.dev/cookbook
- Flutter Codelabs: https://docs.flutter.dev/codelabs
- pub.dev: https://pub.dev
- Roadmap AI tutor: https://roadmap.sh/ai/roadmap-chat/flutter
- YouTube: Flutter channel — "Widget of the Week", "Flutter in Focus"

## Daily rhythm suggestion

- 30 min read docs / watch video
- 45 min exercise on your own
- 30 min extend the FlutterRoadmap app
- 15 min commit + write a note in the phase README

Start with [Phase 01](docs/roadmap/01-dev-environment/README.md).
