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

---

## Stage 1: Premise Check + Scaffold + Pseudocode

### 1. Bounded discovery & premise check
- **Check for an active Stage 1 checkpoint first**: before exploring the repo, check for the most recent uncompleted `pseudocode(stage1):` commit (`git log --grep='^pseudocode(stage1):' -n 5 --oneline`, or the latest `.pseudocode/<NNN>_*/HANDOFF.md` when Git is unavailable). An uncompleted checkpoint has no later implementation commit clearing its Stage 1 comments. If one matches the current task, read its commit body (`git show -s --format='%B' <sha>`) for `Context:` and `Files:` and open those listed files directly instead of searching the repository. If an unrelated uncompleted checkpoint exists, note it in one line and proceed on the new task.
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
  - For replacements, replace only the retired lines or function body, leaving sibling code intact.

### 3. Real code (~10% of new work)
- Folders, files, package/module declarations, and imports.
- Type, struct, enum, class, and interface declarations with fields.
- Function, method, and procedure signatures.
- Outer loop headers (`for`, `while`, `foreach`, range loops) in new functions or nested inside other real loops.

### 4. Writing clear, concrete pseudocode (~90% of new work)
- **Single-line comment token on every line**: use the language's single-line marker (`//`, `#`, `--`, `;`), defaulting to `//`; repeat the marker on each line instead of block comments.
- **Indent before the comment token**: indent with tab stops (or the project's indent unit) before the comment token so block nesting reads like braces at a glance.
- **Let local steps speak for themselves; anchor distant setup to its feature**: omit formal tag prefixes (`intent:`, `constraint:`, `trade-off:`) and never explain generic code mechanics on self-evident local steps (`// reset score to 0`, not `// initialize score to 0 so it can be read later`). Attach a short `for <feature>` or `so <effect>` tail only when a step configures shared/global state consumed in another function or file (`// enable alpha blending for translucent screen-glow overlays`) or enforces a non-obvious constraint (timing safety, memory bounds, render-pass order, framework resize quirks).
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
- **Cross-file landmarks**: reference scaffolded sibling functions or types by name (`// call auth.VerifyWebhook with request and signing key`) without locking in call syntax during Stage 1.

### 5. Examples

#### Modifying an existing function inline (preserving working code)
```text
function handle_completion(doc, cursor, session) {
	let cfg = config.load();
	if !cfg.enabled {
		return null;
	}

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
func ProcessQueue(queue <-chan WebhookEvent, upstreamURL string) {
	for event := range queue {
		// dispatch signed POST with per-attempt timeout
		// call auth.SignPayload with event.Payload and signing key
		// send HTTP POST to upstreamURL with a 5 second timeout and close response body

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

1. **Checkpoint Stage 1 (local only, with handoff metadata)**: commit only the touched files using a structured message so a fresh or compacted chat can resume directly without searching the repo:
   ```text
   pseudocode(stage1): <short-summary>

   Context: <2-4 lines: job goal, key invariants/constraints, and chosen defaults>
   Files:
   - [NEW] path/to/new_file
   - [MODIFIED] path/to/existing_file
   Verify: <targeted build, typecheck, lint, or test command for Stage 2, if known>
   ```
   Run `git add <touched-files...> && git commit --no-verify -m "pseudocode(stage1): <short-summary>" -m "<Context/Files/Verify body>" -- <touched-files...>`. Keep Stage 1 commits strictly local—never push them or commit directly onto a shared branch. If Git is unavailable, copy only the touched files via a shell command (`cp --parents <touched-files...> .pseudocode/000_<slug>/`, incrementing `<NNN>` from `000`) and write the same `Context`/`Files`/`Verify` block to `.pseudocode/<NNN>_<slug>/HANDOFF.md`. Skip if the user opted out of backups.
2. **Surface key assumptions, trade-offs & open questions (2–4 bullets)**: lead with any premise concerns, chosen defaults (layout sizing/resizing, labels, bounds), non-obvious trade-offs, or unresolved choices most likely to differ from the user's mental model.
3. **Clickable file summary (no full-file echo)**: end with a nested Markdown list grouped by folder (outside any code fence) linking every touched file (`[path/to/file](file:///absolute/path/to/file)` or `#Lstart-Lend`), marked `[NEW]` or `[MODIFIED]` with a one-line summary. Omit full file dumps from chat.
4. **Pause for review & give safe follow-up command**: invite the user to edit comments, values, labels, or code directly in the files (or reply with changes). Include a one-line note that they can safely switch to a lighter model, run `/compact`, or start a fresh chat (`/clear`) before Stage 2, and provide the exact follow-up prompt to copy-paste:
   > `/pseudocode` Proceed to Stage 2 from the latest uncompleted `pseudocode(stage1)` checkpoint.
   (If backups were skipped, list the touched file paths in that follow-up prompt instead.) Then stop.

### Review iterations
When the user replies or reports edits, re-read all affected files from disk first—the on-disk files (including user comments, indentation, and direct code) are the sole source of truth. If resumed after `/compact` or `/clear`, read the most recent uncompleted `pseudocode(stage1):` commit body (`git show -s --format='%B' <sha>`) to get `Context:` and `Files:` directly. Update only the requested parts, refresh the Stage 1 checkpoint if needed, and pause at the review gate again until approved.

---

## Stage 2: Implementation (post-approval)

1. **Resolve checkpoint, re-read from disk & quick critical error check**: if starting after `/compact`, `/clear`, or in a fresh chat, locate the most recent uncompleted `pseudocode(stage1):` commit (`git log --grep='^pseudocode(stage1):' -n 5 --oneline`) and read its body (`git show -s --format='%B' <sha>`, or the latest `.pseudocode/<NNN>_*/HANDOFF.md`) to load `Context:`, `Files:`, and `Verify:`. Open **only** the listed `[NEW]`/`[MODIFIED]` target files directly from disk—skip broad repository searches. Treat the current on-disk contents as the sole source of truth, overriding earlier chat turns. Before writing any code, scan the reviewed pseudocode for **critical errors only**—contradictory branches or impossible states, broken invariants or safety/concurrency bugs (deadlocks, data races, destructive side effects, missing bounds checks), incompatible cross-file signatures or missing host APIs, or unresolved open questions from Stage 1. If a critical error is found, pause before editing, cite the exact `file:line` conflict in 2–4 lines with a concrete fix, and wait for confirmation; ignore minor phrasing/style nits and proceed when clear.
2. **Checkpoint Stage 2 (local, before editing)**: if any touched file changed since Stage 1, commit those files locally (`git add <touched-files...> && git commit --no-verify -m "pseudocode(stage2): <short-summary>" -- <touched-files...>`), never pushing uncompiled drafts, or use the shell `cp --parents` fallback into `.pseudocode/<NNN>_<slug>/`. Skip if the user opted out of backups.
3. **Implement comments in place**:
   - Translate reviewed steps and observable specs (dimensions, resizing rules, labels, bounds, branching) into idiomatic code matching the exact logic, ordering, and indentation scope.
   - Implement strictly what the reviewed pseudocode specifies; keep pre-existing working code, pre-existing comments, and real code added by the user intact, and avoid drive-by refactors, speculative abstractions, or unrelated formatting churn.
   - Resolve cross-file landmarks to concrete signatures and imports.
   - **Comment retention**: delete implemented step comments and literal layout/copy comments once expressed directly in code; keep concise *why* or technique comments only where removing them would hide cross-function feature setup, a non-obvious algorithm or magic constant (e.g., Knuth 64-bit LCG multiplier), or a non-obvious constraint (timing safety, memory bounds, lock ordering, or a framework resize quirk).
4. **Targeted, evidence-backed verification**: run the project's build, typecheck, linter, or test command scoped to the affected modules/packages once all files are implemented. Avoid re-running passing checks without new edits, and only report checks as passing after observing a zero exit code following the final edit (if no verification command exists or can run, state that explicitly).
5. **Circuit breaker & divergence reporting**: if fixing a build or test failure requires altering an agreed Stage 1 behavior or invariant—or remains unresolved after 2 focused fix passes—stop instead of weakening tests or silently drifting from approved behavior, and report the exact conflict and proposed options.

For later features or refactors on already-implemented files, run Stage 1 **incrementally** on top of the working code and repeat the review gate.
