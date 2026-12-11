---
name: pseudocode
description: >-
  Two-stage comment-first coding workflow: Stage 1 writes ~10% minimal
  scaffolding and ~90% concrete, indented single-line pseudocode directly in
  source files and stops for review; Stage 2 implements reviewed edits with
  local Git or .pseudocode/ checkpoints. Use for /pseudocode, "pseudocode
  mode", or staged comment-first coding and refactoring.
---

# Pseudocode (Two-Stage Comment-First Coding)

## Workflow Contract
- **Stage 1 is a complete deliverable**: the user explicitly invoked this workflow. Writing comment-only drafts directly into the target source files (rather than only in chat or a separate plan doc) and pausing for review **is** the expected Stage 1 output—leaving comment-heavy, uncompiled stubs is intentional.
- **Stage 2 starts only on explicit user approval**: pause after Stage 1 and wait for the user's explicit go-ahead before implementing comment bodies or running verification.

Scope is language-agnostic and matches the request: an inline change inside one function, a new UI view or module, or a multi-file subsystem.

## Local Checkpoint Rules
- **Distinct rewindable milestones**: create a new local commit at each phase (`pseudocode(stage1):`, `pseudocode(stage1-review):`, `pseudocode(stage2):`, or `pseudocode(stage2-wip):`). Never `--amend` an earlier checkpoint so every stage stays visible and rewindable in `git log`.
- **Strictly local & scoped**: always use a local Git commit when `.git` exists (even on a personal `main` branch), staging and committing only files touched by the workflow (`git add <files...> && git commit --no-verify -m "<subject>" [-m "<body>"] -- <files...>`), and capture the `<short-sha>` printed by `git commit`. Never push checkpoint commits automatically.
- **Git errors vs. non-Git fallback**: use `.pseudocode/` only when no `.git` directory exists for the workspace (`cp --parents <files...> .pseudocode/<NNN>_<slug>_<stage>/`, incrementing `<NNN>` from `000`, plus `HANDOFF.md` on `stage1` / `stage1-review`). If `.git` exists but `git` fails due to a shell or sandbox error, retry `git` unsandboxed or surface the exact error—never silently fall back to `.pseudocode/`.
- **Opt-out**: skip all checkpoint commits and `.pseudocode/` snapshots if the user opted out of backups.

---

## Stage 1: Premise Check + Scaffold + Pseudocode

### 1. Bounded discovery & premise check
- **Check for an active Stage 1 checkpoint first**: before exploring the repo, check for the most recent uncompleted `pseudocode(stage1):` or `pseudocode(stage1-review):` commit (`git log --grep='^pseudocode(stage' -n 10 --oneline`, or the latest `.pseudocode/<NNN>_*/HANDOFF.md` when no `.git` exists). An uncompleted checkpoint has no later `pseudocode(stage2):` commit for that task. If one matches the current task, read its commit body (`git show -s --format='%B' <sha>`, falling back to its preceding `pseudocode(stage1):` commit if a review commit has no primer) to load its Stage 1 primer and open only its listed `Files:` directly. If an unrelated uncompleted checkpoint exists, note it in one line and proceed on the new task.
- **Read before scaffolding**: inspect only the target files, their immediate type/caller boundaries, and relevant host/framework constraints (such as how a UI framework handles resizing/fit-to-width or what runtime APIs exist) so signatures, imports, and behaviors match real code; stop exploring once those boundaries are known.
- **Challenge flawed premises (anti-sycophancy)**: evaluate the request objectively rather than rubber-stamping it.
  - If a concrete flaw would invalidate the whole scaffold (contradictory invariant, destructive side effect, or an existing repo primitive that already solves the problem), pause before editing files and flag it in 2–4 lines with a concrete alternative.
  - For localized trade-offs or reversible assumptions, proceed with Stage 1 and highlight them in the Stage 1 summary.

### 2. Existing files vs. new files
The ~10% code / ~90% comment split applies **only to newly written or changed logic**. Existing working code remains untouched real code.
- **New files and new functions**: write the structural skeleton (~10% real code) and express the behavior and logic as indented single-line comments (~90%).
- **Existing files with working code**: make surgical in-place edits.
  - Keep every unchanged function, type, constant, import, and working line 100% intact as real code.
  - For additive changes inside an existing function, insert indented Stage 1 comments inline at the exact insertion point between existing working lines.
  - For replacements, replace only the retired lines or function body, leaving sibling code intact. Preserve non-derivable literals (CLI flags, paths, regexes, env keys) inline in the replacement comments—or keep the original call intact with the wrapper change annotated above it—so Stage 2 never inspects git diffs to recover deleted details.

### 3. Real code (~10% of new work)
- Folders, files, package/module declarations, and imports.
- Type, struct, enum, class, and interface declarations with fields.
- Function, method, and procedure signatures, data structures.
- Outer loop headers (`for`, `while`, `foreach`, range loops) in new functions or nested inside other real loops.

### 4. Writing clear, concrete pseudocode (~90% of new work)
- **Single-line comment token on every line**: use the language's single-line marker (`//`, `#`, `--`, `;`), defaulting to `//`; repeat the marker on each line instead of block comments. In block-comment-only languages such as HTML (`<!-- ... -->`) and CSS (`/* ... */`), wrap fenced `<~>` orientation blocks in those native delimiters (`<!-- <~> ... <~> -->`, `/* <~> ... <~> */`).
- **Indent before the comment token**: indent with tab stops (or the project's indent unit) before the comment token so block nesting reads like braces at a glance.
- **Orientation blocks (`<~>` fences)**: add temporary plain-English context blocks wrapped in `<~>` fences (`# <~>` ... `# <~>`, `// <~>` ... `// <~>`, or single-line `# <~> ... <~>` for short notes) so reviewers see the plain-language purpose before reading technical steps:
  - **Localized placement (3 tiers)**: place a 2–4 line block at the top of each new or heavily edited file (the whole-file plain-English picture), a 2–3 line block above every major added or changed block or function (including surgical edits inside existing files), and a 1–2 line block before major phase shifts inside long functions (~25+ pseudocode lines or a clear shift in strategy). Skip trivial helpers and 2–5 line steps.
  - **Plain, label-free prose**: write 1–4 natural sentences with zero formal prefixes (`Intent:`, `What:`, `Why:`). Lead with the concrete plain-English outcome (what this builds or does), state what it connects to (caller, consumer, or sibling feature), and optionally note where it lives when that helps orient the reader (on-screen location for UI work, or pipeline/flow position for non-UI code—never force a location where none exists). Cite prior design decisions only when explicitly stated in the current conversation or loaded `.design-index/` cards; never invent backstory for untouched code.
  - **Read-only placeholder boundary**: `<~>` blocks exist strictly for Stage 1 human orientation and are stripped completely in Stage 2; never put executable requirements solely inside a `<~>` block without expressing them in the step comments underneath.
- **Let local steps speak for themselves; anchor distant setup to its feature**: omit formal tag prefixes (`intent:`, `constraint:`, `trade-off:`) on step lines and never explain generic code mechanics on self-evident local steps (`// reset score to 0`, not `// initialize score to 0 so it can be read later`). Keep high-level orientation in `<~>` blocks, and attach a short `for <feature>` or `so <effect>` tail on a step line only when it configures shared/global state consumed elsewhere (`// enable alpha blending for translucent screen-glow overlays`) or enforces a non-obvious constraint (timing safety, memory bounds, render-pass order, framework resize quirks) that Stage 2 should retain as a normal comment.
- **Subgoal chunks**: group multi-step functions into `2–4` logical phases separated by a blank line, opening each phase with a concise phase line when helpful (`// gate on header before allocating body buffer`).
- **One concrete step or decision per line**: give every check, mutation, call, error path, and return its own line—including explicit fallback or no-op branches.
- **Concrete observable behavior & dimensions (apply whichever fit)**: spell out every user- or caller-visible detail instead of vague summaries (`// render grid`, `// handle resize`, `// validate input`, `// format output`):
  - **Spatial location, layout & motion (UI/web/canvas/3D)**: state where elements sit (`located in middle far-right side of window`, `pinned to bottom-left`), layering, depth & dominance (`slide-out sidebar overlays main content instead of slipping under it`, `above sidebar, below modal`, `dominant effect renders on top of all scene geometry and other VFX, ignoring depth`), motion path and timing (`slides from left to right across screen over 200ms`), structure and sizing (`3 rows x 5 columns of 200x200px cards`), resize behavior (`fixed` vs `fit-to-width` reflow vs scroll), exact control copy (`"Apply Preset"`, `"Reset"`), and empty/disabled/error states.
  - **Temporal order & lifecycle**: state firing order (`before paint` vs `after commit`), debounce/throttle windows, cancellation when overlapping events arrive, and teardown/cleanup.
  - **Data flow & ownership**: state source of truth, flow direction, mutation (`copy` vs `in-place`), and memory or lifetime ownership (`caller owns and frees returned buffer`).
  - **States & boundaries**: write explicit states (state enums, mutex/lock or queue struct states) across multiple indented lines using `->` for transitions (`// idle state`, `// if command received -> loading`, `// if loading failed -> error`) instead of cramming transitions onto one line; state implicit ("pseudo") states plainly without arrows. Spell out inclusive/exclusive bounds with units (`5 second timeout`, `1 MiB cap`, `0..=max`), sort order, and tie-breaking.
  - **Concurrency & backpressure**: describe execution context, blocking, overflow, and locking in plain language unless technical detail is unavoidable (`run in background so UI stays responsive`, `if queue holds 1024 items, drop oldest`).
  - **Failure & blast radius**: state containment (`skip malformed row` vs `abort batch`), retry/backoff rules, output/wire shapes or exit codes, and partial-write safety (`write temp file then atomic rename`).
  - **Non-trivial techniques & algorithms (name the method + bounds, skip formula internals)**: when a step relies on a specific algorithm, data structure, heuristic, filter, or mathematical method across any domain (e.g., LCG PRNG, A* with Manhattan heuristic, token-bucket rate limit, exponential moving average, FNV-1a hash), name the technique and its tuning bounds in one line (`// step 64-bit LCG from seed to jitter radius within 0.72x..1.14x`, `// smooth camera target with exponential moving average (alpha 0.15)`). Avoid both extremes: never hide the method behind a black-box outcome (`// generate deterministically`, `// smooth camera`), and never dump raw equations, magic constants, or bit-level arithmetic into comments. When a loop drives the calculation, scaffold the outer loop in Stage 1 with the named technique inside it.
  - When a detail is unspecified in the prompt, pick a concrete framework-appropriate default directly in the pseudocode and surface it in the Stage 1 summary for quick editing (or note the open question briefly inline if genuinely undecided).
- **Short lines leading with condition or action**: keep each line concise (~100 characters or fewer) starting with the condition or verb (`// if queue is full`, `// render 3x5 preset grid`) so individual lines are effortless to scan, edit, or reorder.
- **Direct plain-language prose, zero raw syntax**: active voice, present tense, omitting filler adverbs, marketing adjectives, and raw language syntax or borrow sigils behind a comment marker (`// compare HMAC digest in constant time to avoid timing leaks`, not `// Ok(Some(t)) -> verify(&ctx, &mut buf)`).
- **One name per concept**: reuse the codebase's existing identifiers and domain terms consistently across all files rather than drifting between synonyms (e.g., `event`, `payload`, `message`, `job`).
- **Branches and nested loops stay comments**: keep all new `if`/`else`, `switch`/`match`, guard clauses, early returns, error propagation, and loops inside commented branches as indented comments.
- **Cross-file landmarks**: reference sibling functions or types by name (`// call auth.VerifyWebhook with request and signing key`) without locking in call syntax during Stage 1, and record each external symbol's `path:line`, signature, and import in the Stage 1 primer `Refs:` list.

### 5. Examples

#### Modifying an existing function inline (preserving working code)
```text
function handle_completion(doc, cursor, session) {
	let cfg = config.load();
	if !cfg.enabled {
		return null;
	}

	// <~>
	// Stops completion requests early for disabled languages and refreshes expiring
	// tokens off the typing path before prompt building runs. Connects to the status
	// bar when sign-in is required so typing never stalls on network I/O.
	// <~>
	// gate on per-language config before touching session state or building prompts
	// if completions are disabled for doc.language in cfg
		// return null immediately

	// refresh expiring session off the hot path so typing never blocks on network I/O
	// if session token is within 2 minutes of expiry
		// schedule non-blocking token refresh in background panel state
		// if current token is already expired and no cached token remains
			// update status bar text to "AI: Sign in required" and return null

	let prompt_ctx = prompt.build_context(doc, cursor, cfg.prefix_chars, cfg.suffix_chars);
	return backend.request_fim(prompt_ctx, cfg, session);
}
```

#### Declarative layout / UI behavior (spatial placement, motion, states, resizing, exact copy)
```text
// <~>
// Builds the slide-out Presets drawer on the far-right side of the window over the
// main canvas, handling loading, error, empty, and active-card states. Calls
// select_preset when a card button is clicked.
// <~>
function render_preset_panel(presets, selected_id, viewport, panel_state) {
	// build drawer located in middle far-right side of window, above main canvas, with 12px outer padding
	// slide drawer from right edge to left over 200ms on open; vertical scroll when content overflows
	// render header bar pinned to top with title "Presets" on left and "Reset Defaults" secondary button on right

	// loading state
	// if panel_state is loading
		// show centered spinner and label "Loading presets..."
		// if load fails -> error
			// show inline error banner "Failed to load presets" with "Retry" button
		// return early

	// if presets is empty
		// show centered muted text "No presets configured yet" and primary button "Create Preset"
		// return early

	// <~> Renders the responsive preset card grid once data is ready, reflowing columns to fit narrow panels. <~>
	// render 3-row x 5-column grid of 200x200px preset cards with 8px gap
	// reflow columns automatically to fit viewport.width instead of horizontal scrolling on narrow panels
	for preset in presets {
		// render 200x200px card showing preset.name (bold, 1 line truncated) and preset.summary (2 lines max)
		// if preset.id equals selected_id
			// highlight card border with accent color and label bottom button "Active" (disabled)
		// else
			// render bottom button labeled "Apply Preset" firing select_preset(preset.id)
	}
}
```

#### Greenfield backend function (subgoal chunks, outer loop, concrete bounds)
```text
// worker/forwarder.go
// <~>
// Drains queued webhook events and delivers signed HTTP POSTs to upstreamURL.
// Sits between the intake queue and the dead-letter log, retrying transient 5xx
// errors up to 3 times while dropping permanent 4xx rejections immediately.
// <~>
func ProcessQueue(queue <-chan WebhookEvent, upstreamURL string) {
	for event := range queue {
		// dispatch signed POST with per-attempt timeout
		// call auth.SignPayload with event.Payload and signing key
		// send HTTP POST to upstreamURL with a 5 second timeout and close response body

		// <~> Splits responses into success, retryable 5xx backoff, and permanent 4xx rejection. <~>
		// classify delivery outcome (upstream deduplicates retries by event.ID)
		// if upstream returns 2xx
			// log delivery success for event.ID
		// if request fails or upstream returns 5xx
			// if event.Retries is less than 3
				// increment event.Retries by 1
				// re-enqueue event on the same channel after exponential backoff (1s, 2s, 4s)
			// else
				// write event to dead-letter log and emit failure alert
		// if upstream returns 4xx
			// do not retry; log permanent rejection for event.ID
	}
}
```

### 6. Stage 1 completion & review gate
Stage 1 is done once every new or modified file carries concrete indented pseudocode while unrelated working code stays intact. Stage 1 drafts need not compile or pass lint/type checks—**skip build, typecheck, and linter runs during Stage 1**. Then:

1. **Checkpoint Stage 1 (local, with self-contained Stage 2 primer)**: following the Local Checkpoint Rules, commit only the touched files with a compact primer so a cold Stage 2 session can implement without searching the repository:
   ```text
   pseudocode(stage1): <short-summary>

   Goal: <1-2 lines: outcome and explicit scope boundary>
   Invariants: <key invariants, framework/runtime constraints discovered in Stage 1, and chosen defaults>
   Files:
   - [NEW] path/to/new_file — <one-line role>
   - [MODIFIED] path/to/existing_file — <one-line role>
   Refs: <omit if none>
   - path/to/dep:line — SymbolName(args) ReturnType (import "path/to/pkg")
   Verify: <exact targeted build, typecheck, lint, or test command, or "none">
   ```
   Capture `<short-sha>` from `git commit`.
2. **Surface key assumptions, trade-offs & open questions (2–4 bullets)**: lead with any premise concerns, chosen defaults (layout sizing/resizing, labels, bounds), non-obvious trade-offs, or unresolved choices most likely to differ from the user's mental model.
3. **Clickable file summary (no full-file echo)**: end with a nested Markdown list grouped by folder (outside any code fence) linking every touched file (`[path/to/file](file:///absolute/path/to/file)` or `#Lstart-Lend`), marked `[NEW]` or `[MODIFIED]` with a one-line summary. Omit full file dumps from chat.
4. **Pause for review & give zero-discovery follow-up prompt**: invite the user to edit comments, values, labels, or code directly in the files (or reply with changes). Include a one-line note that they can safely switch to a lighter model, run `/compact`, or start a fresh chat (`/clear`) before Stage 2, and provide the exact copy-paste prompt embedding `<short-sha>` and every touched file path:
   > `/pseudocode` Stage 2 from `<short-sha>`: `path/to/file1`, `path/to/file2`
   (Include `(repo: <subdir>)` right after `<short-sha>` when `.git` lives in a workspace subdirectory, with workspace-relative file paths; for non-Git backups, substitute `.pseudocode/<NNN>_<slug>_stage1/HANDOFF.md` for `<short-sha>`; if backups were skipped, keep the file list and omit `<short-sha>`.) Then stop.

### Review iterations
When the user replies or reports edits, re-read all affected files from disk first—the on-disk files (including user comments, `<~>` orientation edits, indentation, and direct code) are the sole source of truth. If the user edits a `<~>` orientation block during review, update the pseudocode underneath to match. If resumed after `/compact` or `/clear`, read the latest Stage 1 / Stage 1-review primer (`git show -s --format='%B' <sha>`) to get `Files:` and `Refs:` directly. Update only the requested parts, create a **new** local `pseudocode(stage1-review): <short-summary>` commit carrying the refreshed primer body (never `--amend`), capture the new `<short-sha>`, and pause at the review gate again with the updated follow-up prompt until approved.

---

## Stage 2: Implementation (post-approval)

1. **Zero-discovery hydration, closed-world reads & critical error check**:
   - **Turn 1 parallel hydration**: when the user supplies `<short-sha>` and file paths, batch in parallel on Turn 1: `read_file` on every listed file, `git show -s --format='%B' <short-sha>` to load the Stage 1 primer, and `git status --porcelain -- <files...>` to detect any manual review edits silently (passing `-C <subdir>` when `(repo: <subdir>)` is given). Only run `git log --grep='^pseudocode(stage' -n 10 --oneline` (or read the latest `.pseudocode/<NNN>_*/HANDOFF.md`) if `<short-sha>` was omitted; if the latest matching commit is a `pseudocode(stage1-review):` without a primer body, read the primer from its preceding `pseudocode(stage1):` commit.
   - **Closed-world read contract**: read **only** the primer's `Files:` (plus only the specific `path:line` ranges in `Refs:` when a signature or import needs confirmation). Open an unlisted file **only** when a critical-error check or a failing `Verify:` command cites it directly.
   - **Critical errors only**: treat on-disk file contents as the sole source of truth, overriding earlier chat turns. Before editing, scan the reviewed pseudocode for **critical errors only**—contradictory branches or impossible states, a `<~>` orientation block contradicting the step comments underneath it, broken invariants or safety/concurrency bugs (deadlocks, data races, destructive side effects, missing bounds checks), incompatible cross-file signatures or missing host APIs, or unresolved open questions from Stage 1. If a critical error is found, pause before editing, cite the exact `file:line` conflict in 2–4 lines with a concrete fix, and wait for confirmation (never silently guess or implement prose directly from a `<~>` block); ignore minor phrasing/style nits and proceed when clear.
2. **Checkpoint manual review edits (conditional, before editing)**: never ask whether the user edited files on disk; rely on Turn 1's `git status --porcelain -- <touched-files...>` output. If output is empty, skip this step and implement immediately. If non-empty, commit the user's on-disk edits locally as `pseudocode(stage1-review): <short-summary>` following the Local Checkpoint Rules before replacing any comments with code (so the reviewed pseudocode stays rewindable).
3. **Implement comments in place**:
   - Translate reviewed steps and observable specs (dimensions, resizing rules, labels, bounds, branching) into idiomatic code matching the exact logic, ordering, and indentation scope.
   - **Strip `<~>` orientation blocks**: read `<~>` blocks strictly as read-only review context to understand intent; never translate `<~>` text into extra code or keep it as doc comments, and delete every `<~>` block completely during implementation.
   - Implement strictly what the reviewed pseudocode specifies; keep pre-existing working code, pre-existing comments, and real code added by the user intact, and avoid drive-by refactors, speculative abstractions, or unrelated formatting churn.
   - Resolve cross-file landmarks to concrete signatures and imports.
   - **Comment retention**: delete all `<~>` orientation blocks, implemented step comments, and literal layout/copy comments once expressed directly in code; keep concise *why* or technique comments from step lines only where removing them would hide cross-function feature setup, a non-obvious algorithm or magic constant (e.g., Knuth 64-bit LCG multiplier), or a non-obvious constraint (timing safety, memory bounds, lock ordering, or a framework resize quirk).
4. **Targeted, evidence-backed verification**: before committing, search all touched files for any surviving literal `<~>` marker (`rg -F '<~>' <touched-files...>`) and remove any leftover orientation block. Then run the primer's `Verify:` command directly once all files are implemented (only derive a scoped build, typecheck, lint, or test command if `Verify:` is missing). Avoid re-running passing checks without new edits, and only report checks as passing after observing a zero exit code following the final edit (if no verification command exists or can run, state that explicitly).
5. **Checkpoint Stage 2 implementation (local, post-verification)**: once all Stage 2 files are implemented and verification passes (or no verification command exists), commit every file created or modified during Stage 2 locally following the Local Checkpoint Rules:
   ```text
   pseudocode(stage2): <short-summary>

   Files:
   - [NEW|MODIFIED] path/to/file
   Verify: <exact command> — passed (or "none")
   ```
   Report `<short-sha>` in the final summary alongside clickable file links and observed verification output so the user can inspect or rewind directly to the completed implementation.
6. **Circuit breaker & WIP checkpoint**: if fixing a build or test failure requires altering an agreed Stage 1 behavior or invariant—or remains unresolved after 2 focused fix passes—stop instead of weakening tests or silently drifting from approved behavior. Commit the current Stage 2 edits locally following the Local Checkpoint Rules:
   ```text
   pseudocode(stage2-wip): <short-summary>

   Files:
   - [NEW|MODIFIED] path/to/file
   Verify: <exact command> — failed
   Conflict: <1-2 lines: blocking error or invariant conflict>
   ```
   Report `<short-sha>`, the exact conflict, and proposed options so the user can inspect or rewind cleanly to either the WIP attempt or the prior `stage1` / `stage1-review` checkpoint.

For later features or refactors on already-implemented files, run Stage 1 **incrementally** on top of the working code and repeat the review gate.
