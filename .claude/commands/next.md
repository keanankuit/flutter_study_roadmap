---
description: Decide what the learner should work on next
---

Figure out the learner's next concrete action.

Procedure:

1. Read [STUDY.md](../../STUDY.md) progress tracker.
2. Read `git log --oneline -10` to see what they've just done.
3. Decide:
   - **Current phase not done yet?** → suggest the next uncompleted exercise OR the app milestone, whichever they haven't touched. Point at the phase README section.
   - **Self-assessment all honest ticks?** → suggest running `/check` first. If they pass, advance to next phase README and suggest exercise 1.
   - **Git is dirty?** → suggest commit (with a conventional message) before starting new work.
4. Output format:
   - "You're on: **Phase NN — Title**"
   - "Last commit: `<sha> <msg>`"
   - "Next step: <one concrete sentence>"
   - "Link: [phase readme](docs/roadmap/…/README.md)"

Never assign them a new exercise that isn't already in the phase README. The roadmap is the curriculum.

Context: $ARGUMENTS
