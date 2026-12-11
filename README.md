# `/pseudocode` — Two-Stage Comment-First Coding Skill

A two phase language-agnostic skill for generating pseudocode to improve commit history context, catch complex bugs early, and review before reviewing again and implementation. It has enriched checkpoint history via local Git commits (or `.pseudocode/` snapshots).

There hasn't been done any conclusive benchmarks to suggest any improvements performance wise, only personal anecdotal usage showed that it managed to see and catch some serious bugs before implementation.


---
## Installation

Install globally with the [Skills CLI](https://skills.sh/):

```bash
npx skills add manhattantea/Pseudocode_Skill -g

used with /pseudocode
```

---

1. Stage 1 (Scaffold & Pseudocode): checks types, callers, and premises, writes ~10% scaffolding and ~90% single-line pseudocode into target files, commits a local `pseudocode(stage1):` checkpoint with a Stage 2 primer, and pauses for review.
2. Stage 2 (Implement & Verify): loads the Stage 1 primer, checkpoints any manual review edits as `pseudocode(stage1-review):`, checks for critical pseudocode defects, implements and verifies the code, and commits a local `pseudocode(stage2):` (or `pseudocode(stage2-wip):` on circuit-breaker stop) checkpoint.

---

## Behavior

- writes comment drafts directly into source files and commits visible, rewindable local Git checkpoints at each milestone (`stage1`, `stage1-review`, `stage2`, `stage2-wip`, or `.pseudocode/` snapshots when no `.git` exists; never pushed)
- checks immediate types, callers, and premises before scaffolding to catch bad assumptions or existing helpers
- keeps ~10% real code (types, signatures, outer loops) and ~90% indented single-line comments for branches, errors, and logic
- uses short, concrete comments with exact bounds, units, state transitions, and UI layout or copy details
- wraps temporary plain-English orientation blocks in `<~>` fences at file tops, major blocks/functions, and long-function phase shifts for human review, then strips and verifies removal in Stage 2
- prints an affected files summary with full paths and line numbers for navigation instead of dumping full files into chat
- saves goal, invariants, file list, symbol refs, and verify command in the Stage 1 primer commit (`<short-sha>`) so Stage 2 resumes with zero discovery after `/compact` or in a new chat
- verifies with real tool output and stops after 2 failed fix attempts instead of looping or weakening tests
