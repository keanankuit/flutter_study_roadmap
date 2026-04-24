---
description: Quiz the learner on their current phase's self-assessment
---

Run a Socratic quiz on the learner's current phase.

Procedure:

1. Read [STUDY.md](../../STUDY.md) to find their current phase (first unchecked phase, unless `$ARGUMENTS` overrides).
2. Open that phase's README. Find the "Self-assessment" section.
3. Convert each checklist item into **one question** that cannot be answered "yes/no". Ask them open-ended:
   - Checklist: "I can explain the difference between `var`, `final`, `const`."
   - Question: "When would you pick `final` over `const` for a field, and when does it matter?"
4. Ask ONE question at a time. Wait for their answer. Then:
   - If correct & complete → confirm briefly, ask the next.
   - If partial → point at the gap with a nudge question.
   - If wrong → don't correct outright. Ask "what makes you think so?" then point at the relevant doc.
5. At the end: summarise which items they can tick honestly, which they should revisit before moving on.

Never give the model answer up front. The point is they teach themselves out loud.

Scope override: $ARGUMENTS
