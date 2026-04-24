---
description: Walk the escalating hint ladder when learner is well and truly stuck
---

Learner is blocked. Run the full ladder, but still make them work.

Procedure:

1. Ask: "What have you tried, and what's the exact error/behaviour?"
2. Based on answer, climb the ladder from [CLAUDE.md](../../CLAUDE.md) starting at the lowest rung they haven't tried:
   - (1) Goal clarification question
   - (2) Concept pointer + doc link
   - (3) Tool/API name + doc link
   - (4) Word sketch of approach
   - (5) Pseudocode (English only)
   - (6) Skeleton with `// TODO:` markers — last resort, and only if they've genuinely tried 1-5
3. After EACH rung, pause. Ask them to try. Don't dump multiple rungs at once.
4. If you hit rung 6, the skeleton must have strictly more TODOs than filled lines. No full widget trees. No named imports. No real values.

Never:
- Paste a working solution
- Do the command runs for them
- Re-type their code with fixes

Context: $ARGUMENTS
