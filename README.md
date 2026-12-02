# `/pseudocode` — Two-Stage Comment-First Coding Skill

A two phase language-agnostic skill for generating pseudocode to improve commit history context, catch complex bugs early, and review before reviewing again and implementation. It has enriched checkpoint history via local Git commits (or `.pseudocode/` snapshots).

1. **Stage 1 (Premise Check + Scaffold + Pseudocode)**: Reads immediate type/caller boundaries and framework constraints, flags flawed premises upfront instead of rubber-stamping them, writes ~10% structural scaffolding (folders, files, types, function signatures, outer loop headers) and ~90% concrete single-line pseudocode directly into the target source files—grouped into scannable indented phases with exact bounds, layout dimensions/resizing rules, and user-facing copy—then checkpoints the draft via a local-only, path-scoped Git commit (or a shell copy to `.pseudocode/<NNN>_<slug>/`). Execution pauses explicitly so you can edit comments, values, or code directly.
2. **Stage 2 (Pre-Flight Check, Checkpoint & Implementation)**: After you approve, the agent treats the on-disk files as the sole source of truth, runs a quick critical-error check on the reviewed pseudocode before editing (pausing only on real logic, safety, or signature conflicts), checkpoints reviewed edits, implements strictly the agreed steps in place (retaining only genuinely non-obvious *why* comments), runs targeted evidence-backed verification, and halts via a 2-pass circuit breaker rather than silently drifting from your approved design.

---

## Installation

Install globally with the [Skills CLI](https://skills.sh/):

```bash
npx skills add manhattantea/Pseudocode_Skill -g
```

Once installed, invoke it with `/pseudocode` or by asking for `"pseudocode mode"`.

---

## Key Rules

- **Explicit Stage 1 Workflow Contract**: Frames Stage 1 as the complete deliverable—writing comment-only drafts directly into source files and pausing for review—with local-only checkpoints (never pushed or committed to shared branches).
- **Bounded Discovery + Anti-Sycophancy Premise Check**: Inspects only target files, immediate type/caller boundaries, and host/framework constraints before scaffolding, calling out broken premises or existing repo primitives instead of rubber-stamping them.
- **~10% Code / ~90% Comments (New or Changed Work Only)**: Types, signatures, and outer loop headers live as real code; branching (`if`/`else`, `switch`/`match`, error paths, early returns), layout geometry, and logic live as indented single-line comments—without ceremonial header tags.
- **Concrete Observable Dimensions (UI & Non-UI)**: Spells out spatial placement, layering/depth/dominance (`slide-out sidebar overlays main content`, `dominant effect renders on top of all scene geometry and VFX`), motion (`slides left to right over 200ms`), sizing and resizing rules, exact copy, temporal lifecycle, data ownership, multiline explicit state transitions (`->` for real states, plain text for implicit states), plain-language concurrency/backpressure, bounds with units (`5 second timeout`, `1 MiB cap`), failure blast radius, and named techniques + tuning bounds across any domain (`step 64-bit LCG from seed to jitter radius within 0.72x..1.14x`, `token-bucket rate limit (60/min, burst 10)`) without hiding behind black-box verbs or dumping raw math/bit-op internals.
- **Scannable Anti-Slop Prose**: Short active-voice lines (~100 chars or fewer) lead with the condition or verb, anchor distant/global setup to its target feature without explaining obvious local mechanics, and keep one consistent term per concept with zero raw syntax behind comments.
- **Non-Destructive & Scope-Contained**: Inserts Stage 1 comments surgically inline without wiping working code, and restricts Stage 2 to the reviewed pseudocode without drive-by refactors.
- **Clickable Review Summary (No File Echo)**: References scaffolded functions across files by name and ends Stage 1 with key assumptions/open questions plus clickable file/line links without dumping full files back into chat.
- **Cross-Chat / `/compact` & `/clear` Handoff Checkpoints**: Stage 1 checks for any active uncompleted `pseudocode(stage1):` commit first, records job `Context:`, explicit `[NEW]`/`[MODIFIED]` `Files:`, and `Verify:` inside the local checkpoint commit (or `.pseudocode/<NNN>_<slug>/HANDOFF.md`), and prints the exact Stage 2 follow-up prompt so a fresh or compacted chat opens only the target files without searching the repo.
- **Stage 2 Evidence-Backed Checks + Circuit Breaker**: Verifies only with observed passing tool output on targeted checks, and stops after 2 focused fix passes (or any conflict with an approved behavior) instead of weakening tests or drifting silently.

---

## Stage 1 Example: HTTP Webhook Receiver & Retry Worker

Prompt:
> `/pseudocode` Create an HTTP service that accepts incoming webhook payloads, verifies their auth signature, queues valid events, and runs a background worker that forwards queued events to an upstream endpoint with retries.

### Stage 1 Output (Awaiting User Review)

```text
webhook_service/
├── server.go
├── auth/verify.go
└── worker/forwarder.go
```

```go
// auth/verify.go
package auth

import "net/http"

func VerifyWebhook(r *http.Request, secret []byte) ([]byte, bool) {
	// gate on signature header before allocating body buffer
	// read X-Webhook-Signature header from request
	// if signature header is missing or invalid hex
		// return nil and false

	// read bounded body (1 MiB cap on unauthenticated traffic) and compare digest
	// read at most 1 MiB + 1 byte from request body
	// if read fails or payload exceeds 1 MiB
		// return nil and false
	// compute HMAC-SHA256 digest of raw payload using secret
	// compare computed digest against header bytes in constant time to avoid timing leaks
	// if digests match
		// return payload bytes and true
	// else
		// return nil and false
}
```

```go
// server.go
package main

import "net/http"

type WebhookEvent struct {
	ID      string
	Payload []byte
	Retries int
}

func HandleWebhook(w http.ResponseWriter, r *http.Request) {
	// reject wrong HTTP method and unauthenticated callers early
	// if request method is not POST
		// respond with 405 Method Not Allowed and return
	// call auth.VerifyWebhook with request and webhook secret
	// if signature verification failed
		// respond with 401 Unauthorized and return

	// decode verified payload and enqueue non-blocking
	// parse verified payload bytes as JSON into WebhookEvent
	// if JSON is malformed or event ID is empty
		// respond with 400 Bad Request and return
	// try non-blocking send of event onto delivery queue
	// if queue is full
		// respond with 503 Service Unavailable and return
	// else
		// respond with 202 Accepted
}
```

```go
// worker/forwarder.go
package worker

func ProcessQueue(queue <-chan WebhookEvent, upstreamURL string) {
	for event := range queue {
		// dispatch HTTP POST with per-attempt timeout
		// build HTTP POST request to upstreamURL with event.Payload
		// send request with a 5 second timeout and ensure response body closes

		// classify delivery outcome (upstream deduplicates retries by event.ID)
		// if request succeeded with 2xx status code
			// log delivery success for event.ID
		// if request failed or returned 5xx status code
			// if event.Retries is less than 3
				// increment event.Retries by 1
				// re-enqueue event on the same channel after exponential backoff (1s, 2s, 4s)
			// else
				// write event to dead-letter log and emit failure alert
		// if upstream returned 4xx client error
			// do not retry; log permanent rejection for event.ID
	}
}
```

At this point **Stage 1 stops**. You can edit any bound, label, or branch directly in place—for example:

```go
// if upstream returned 4xx client error
	// do not retry; log permanent rejection for event.ID and increment rejected_4xx counter
```

and tell the agent to proceed to **Stage 2** to implement it.
