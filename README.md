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

1. Stage 1 (Scaffold & Pseudocode): checks types, callers, and premises, writes ~10% scaffolding and ~90% single-line pseudocode into target files, checkpoints locally, and pauses for review.
2. Stage 2 (Implement & Verify): rewrites pseudocode comments and ignores your own comments, does a one final semantic check to notice any critical bugs in pseudocode logic then implements.

---

## Behavior

- writes comment drafts directly into source files and checkpoints locally via Git commit or `.pseudocode/` (never pushed).
- checks immediate types, callers, and premises before scaffolding to catch bad assumptions or existing helpers
- keeps ~10% real code (types, signatures, outer loops) and ~90% indented single-line comments for branches, errors, and logic
- uses short, concrete comments with exact bounds, units, state transitions, and UI layout or copy details
- prints an affected files summary with full paths and line numbers for navigation instead of dumping full files into chat
- saves context, file list, and verify command in the local checkpoint so Stage 2 resumes cleanly after `/compact` or in a new chat
- verifies with real tool output and stops after 2 failed fix attempts instead of looping or weakening tests
