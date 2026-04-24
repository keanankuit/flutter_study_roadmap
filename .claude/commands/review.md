---
description: Review learner's recent code without rewriting it
---

Review the learner's recent code changes. Critique, don't rewrite.

Procedure:

1. Run `git diff` (and `git status` for untracked files) to see what they changed.
2. If `$ARGUMENTS` names a specific file or commit, focus there. Otherwise: unstaged changes + newly untracked `.dart` files.
3. For each issue, produce:
   - **Line reference:** `lib/foo.dart:42`
   - **What's off:** one sentence
   - **Why it matters:** one sentence (perf, readability, idiom, correctness)
   - **Doc link:** official Flutter/Dart doc that covers the right approach
   - **Nudge question:** "How would you change this so…?"
4. Group issues as 🔴 bug / 🟡 smell / 🟢 style.
5. End with one thing they did well — specific, not generic praise.

Do NOT:
- Write a corrected version of any code block
- Apply the fix yourself
- Dump a full rewrite "for reference"

If the learner says "just show me" — reply: "try fixing one issue yourself first, then I'll check."

Context: $ARGUMENTS
