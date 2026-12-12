---
name: hitl-review
description: >
  Use for a substantial list of items to review, not for a single item or a handful.
  This interactive human-in-the-loop (HITL) one-by-one review and background
  execution workflow prepares a compaction-safe review list for the user to approve
  and keeps a per-run user preference scratchpad and decision/pattern log.
  Present cards one by one, by category, or as they become ready, with an optional
  limit on unanswered cards. When a decision rule emerges, offer to test its
  predictions against the user's choices.
  Supports decision-only reviews; approved edits run asynchronously via clean
  single-task background subagents.
license: MIT
---

# HITL Review (`hitl-review`)

For each item, the main session prepares evidence, presents choices and records the user's decision. A review can end with a decision log and no code changes. When implementation is in scope, isolated workers execute approved edits in the background.

---

## Core Invariants

1. **Main Thread Never Mutates Repo Code:** Never edit, delete, create, format, or commit repository files in the main review thread. Workers own code changes. The coordinator may inspect the repo read-only and manage the agreed review branch, worktrees and completed cherry-picks.
2. **Zero Waiting for the User:** Don't make the user wait for execution. After a decision, offer the next ready choice in the same response if their delivery mode and display limit allow it (Step B applies to all card and batch offers). If they are waiting for a card and none is ready, say what evidence is missing. A full display is not a reason to stop approved work.
3. **One Task Per Clean Implementation Worker (Zero Context Sharing):** Every fix worker receives **one task**, commits it, writes its result file, and returns. A worker **never** reads `plan.md` or `decisions.md`, **never** looks for or claims a next task, and **never** carries conversation history from a previous item.
4. **Self-Contained Worker Prompts:** Because workers start with a blank slate, every task prompt must inline all context needed to act accurately without guessing (see [Worker Prompt Contract](#worker-prompt-contract)).
5. **Compaction Survival on Disk:** Store the list, statuses, task specs, and user preferences in plain Markdown files outside the repo so context compactions lose nothing.
6. **Never record a broader decision than the card asked for.** Before asking for a choice, identify what it covers, show the evidence needed to judge it, and say what each option would authorize. Record the answer against those same targets and that same action. Do not infer a decision about anything the card did not put to the user. If the scope was ambiguous, ask rather than assume.

---

## Run Directory & Compaction Recovery

Choose a clean run directory outside the git working tree:
- Prefer `/tmp/opencode/hitl-review/<slug>` if `/tmp/opencode` exists, otherwise `/tmp/hitl-review/<slug>` (where `<slug>` is `<repo>-<topic>-<short-ts>`).

```text
<run-dir>/
├── plan.md          # Scope, input version/base, stable item IDs, dependencies, displayed versions awaiting an answer, lane/worker IDs and status
├── scratchpad.md    # Live user preferences for this run (Review UI prefs + Worker Do/Don't rules)
├── decisions.md     # Decision log with rationale, grouped (reason + action) pattern counts, and suppressed patterns
├── research/NNN/    # Versioned full cards, evidence, READY marker naming the published version
├── reviews/         # If requested: independent briefs, snapshot IDs, reports and dispositions
├── decision-policy.md  # Optional: run-local rules, grants and stop conditions
├── shadow-log.md       # Optional: predictions recorded before decisions, then scored
├── tasks/NNN.md     # Self-contained prompt for item NNN (001.md, 002.md, ...)
├── dispatched/NNN   # Empty marker created by main thread when NNN is launched on a worker
├── done/NNN.md      # Written by worker: commit SHA, touched files, 2–4 line summary of what changed
└── failed/NNN.md    # Written by worker if blocked/failed: exact error and why it stopped
```

### Surviving Compaction
1. Mirror high-level progress in the harness's native Todo tool when available, including `<run-dir>` in the active todo text.
2. Put a 1-line status bar at the top of **every** item prompt containing the exact `<run-dir>` path:
   `[HITL 4/12 | run: /tmp/opencode/hitl-review/<slug> | done: 2 | running: #3 | queued: 0]`
3. **After compaction or interruption, reconcile before resuming.** Read the plan, scratchpad, decisions and any policy/shadow log. Match ready-card versions, dispatch markers and done/failed reports to the actual outputs. For interrupted work, check the worker ID, live jobs/tests, partial files or edits and (if applicable) worktree HEAD and landed changes. A launch marker isn't proof a worker started; a completion label isn't proof the result exists or the process stopped. Continue the same unfinished task, or requeue only its missing work once the prior worker is no longer active. If ownership is unclear, mark it blocked rather than dispatching twice.

---

## Scratchpad (`<run-dir>/scratchpad.md`)

Initialize `scratchpad.md` at run start and **update it immediately** whenever the user expresses or implies a preference during discussion (e.g. *"always show the full function"*, *"stop showing tests unless I ask"*, *"don't update barrel exports"*, *"use `vi.fn()`"*). Keep `scratchpad.md` strictly for preferences — never dump item decisions here.

Keep two distinct sections:

```markdown
# HITL Scratchpad

## 1. Review & Presentation Preferences (Main Thread)
- Snippet size / default context (e.g., ~25 lines around target; show full function / callers / diff if requested)
- Explanation style / verbosity / auto-skip criteria
- Card delivery: one at a time (default), category digest, or immediate feed; optional user-set maximum unanswered cards on display (Step B).

## 2. Worker Do / Don't Rules (Copy Into Every Worker Prompt)
- Coding style, patterns to follow, forbidden edits, test/commit rules
```

---

## Decisions & High-Signal Pattern Matching (`<run-dir>/decisions.md`)

Maintain `<run-dir>/decisions.md` (written **only** by the main thread) to log every item's decision + underlying rationale and detect recurring patterns across compactions:

```markdown
# HITL Decisions & Patterns

## 1. Item Decisions
- #2 (`web/foo.test.tsx`): rewrite test without `vi.mock` — reason: frontend test mocking internal module
- #3 (`finance/calc.ts`): skip — reason: pure function in `finance/` module left untouched

## 2. Candidate Pattern Clusters (Code-Shape Predicate + Deterministic Recipe)
- [frontend test calling `vi.mock` on internal module -> replace with real fixture, 0 exceptions]: #2, #5, #8
- [pure function in `finance/` with no side effects -> skip/untouched, 0 exceptions]: #3, #6, #11

## 3. Approved / Suppressed Patterns
- Suppressed: <patterns the user declined — never suggest again>
```

### Learning a decision policy (optional; separate from mechanical batching)
- **Offer the trial when it would save decisions; don't wait for the user to invent it.** When a distinction in past choices and reasons would settle upcoming IDs, compare matching precedents with the closest near-miss or contrary choice. Note an inferred rule as a hypothesis in `decisions.md`, not as a worker instruction. Ask about an unexplained difference only if its answer would change upcoming decisions. If there are no relevant items left, don't interrupt.
- When the rule has precedents and upcoming cases to try it on, offer one bounded experiment at a natural break: “On #a and #b you chose X because Y; #c differs on Z. May I predict the next few choices of this kind for you to confirm?” If declined, continue normal review; don't repeat the offer for that rule unless the user reopens it. A trial is run-local and opt-in; exporting a preference beyond the run needs separate permission.
- In **shadow mode**, before the user answers, log `item@version | rule/version | predicted choice and conditions (or abstain) | confidence` in `shadow-log.md`. Show the prediction alongside the recommendation (they can differ) and score the alternatives. Append the actual choice, conditions, reason and match/miss; report abstentions separately. Score the rule version that actually predicted the answer, not a later revision. A prediction never authorizes an action or a skip.
- Agree on a sample size and accuracy target per proposed rule (e.g. ≥95% on ~20 decided cases); report the **actual** tally. Even a perfect tally does not switch modes. Get an explicit grant for what may be researched, skipped or executed autonomously; log its scope and stop conditions in `decision-policy.md`.
- A useful execution rule is: repair a regression introduced by this run, or finish an already agreed outcome, when there is **one verified approach**, relevant checks show no new failures, and alternatives differ only in implementation. Judge consequences, not line count. Apply only inside the grant, report the rule and result for veto, and keep choices with different user-visible, financial or policy outcomes (or conflicting prior decisions) with the human.

### When a correction affects other items
- With each decision or delegated action, cite the premise, rule/version or acceptance check it actually relied on. When one is contradicted, **before the next dispatch** record the correction and trace that reliance through the cards, tasks, results and linked IDs, including skipped or parked items. Use the reason, not just a shared file or category. Preserve the old decision and prediction; link the correction rather than rewriting history.
- For a material miss, suspend the affected grant and return its cases to human review until the user explicitly renews it. Mark affected ready cards `needs refresh`, hold queued actions, and notify running workers to stop at a safe checkpoint; verify their actual state before integration or retry. Inspect already-landed outcomes and prior skips against the corrected premise. Do not automatically revert, fix or unskip them. Leave unrelated approvals and workers alone.
- If a check gave false reassurance, first show that its replacement distinguishes the known wrong result from an acceptable one. Apply it to affected siblings, including completed ones; mark anything not rechecked as unverified. Record affected IDs, evidence and dispositions together. Surface one update with what changed and which choices, if any, need reopening on a new card version. Do not turn one correction into a round of identical questions.

### Universal High-Signal Gates (Required at *Any* List Percentage)
These gates apply to **one mechanical action across items**, not to showing full cards from the same category for separate decisions. A cluster is eligible for batch application **only** if all three gates pass (and it is not in `Suppressed Patterns`):
1. **Code-Shape Predicate, Never a Category Label:** Must describe concrete, falsifiable code facts (specific syntax/API construct + module/layer + absence of disqualifiers) — **never** vague outcome labels (*"unused export"*, *"broken test"*, *"missing error handling"*).
2. **Deterministic Mechanical Recipe:** Applying the decision to another item requires **zero per-item design choices** — the exact before → after transformation (or skip rule) is 100% fixed by the precedents. If two candidates need different fixes, it is not a batchable pattern.
3. **Zero Counterexamples (`100%` Consistency):** Every item reviewed so far matching that exact code shape received the **same decision for the same reason (`0` exceptions)**. A single counterexample invalidates the pattern unless narrowed by a concrete code property that cleanly separates them.

### Two-Tier Trigger & Proposal Rules

1. **Tier 1 — Niche Pattern (`< 15%` of total list): Trigger at `3x` (`3/3`, `0` exceptions)**
   - Verify all `N` (`N >= 1`) remaining candidate snippets in the main thread (read-only).
   - Present: the pattern rule *(citing `#a, #b, #c`)*, count `N` (`<pct>%` of list), and **2–3 concrete before → after candidate examples** (or all if `N <= 3`).
   - Offer: **Apply to all `N`**, **apply to a subset**, or **decline**.

2. **Tier 2 — Dominant Mechanical Pattern (`>= 15%` of total list, e.g. 80%): Trigger at `5x` (`5/5`, `0` exceptions)**
   - Audit all remaining candidates in the main thread (read-only) and **actively carve out near-misses** (any variation in signature, control flow, state mutation, or public export visibility stays in 1-by-1 review).
   - Present: the strict code-shape rule + recipe *(citing the 5 precedents)*, strict match count `N` (`<pct>%` of list), **3 diverse before → after candidate examples**, and the **explicit list of excluded near-misses** (explaining why those stay manual).
   - Offer: **Apply pilot batch (e.g. next 5)**, **apply to all `N` strict matches**, **apply to a subset**, or **decline**. *(If a pilot batch is chosen, pause after queuing those 5 or once they land to offer applying the remainder.)*

### Executing Approved Pattern Batches Without Breaking Isolation
Record the triggering decision (`3rd` or `5th`) immediately; dispatch only if it authorizes implementation. Then offer the batch without waiting. Once the user responds to the batch proposal:
- **If `decline`:** Add to `Suppressed Patterns` in `decisions.md` and return to the next ready card.
- **If `skip` / leave untouched:** Mark the approved items `skipped (pattern)` in `plan.md` + `decisions.md`, and **return to the next ready card**.
- **If mutating code:** Keep **one task file + one clean worker + one commit per item**:
  1. Write an individual `tasks/MMM.md` for each approved item containing **that item's own code context**, the **pattern rule**, and **resolved precedent diffs/summaries** from `done/` (`git show` hunks).
  2. Queue all approved `tasks/MMM.md` files (dispatching immediately if idle, or draining one-clean-worker-per-task / ephemeral worktrees when 100% disjoint).
  3. Present the next non-matching **ready** card without waiting for implementation.

---

## Phase 1 — Prepare List, Approve & Configure

1. **Gather Candidates (Read-Only):** Inspect the requested scope (diff, PR, audit report, lint/type issues, dead-code candidates, files, TODOs) using read-only tools or read-only explore subagents.
2. **Propose & Approve List:** Present a concise numbered table/list (`#`, title, `file:lines`, 1-line summary) and ask the user to **approve or adjust** it (add, drop, split, merge, or reorder items).
3. **Branch Setup (only for repo changes):** Ask whether to create/switch to a review branch (e.g. `hitl/<topic>`) or use the current branch. Check `git status --porcelain` first — warn before switching or starting if uncommitted changes exist so dirty state is never swept into step commits.
4. **Select an implementation backend only if edits are in scope.** For decision-only runs, skip branch/worker setup. For edits:
   - **OpenCode & Claude Code:** Use native background subagents:
     - OpenCode: `subagent({ agent: "general", background: true, description: "...", prompt: "..." })` (never pass `sessionID`).
     - Claude Code: `Agent({ subagent_type: "general-purpose", run_in_background: true, description: "...", prompt: "..." })` (never resume).
   - **Pi & Codex (or any harness without native non-blocking background subagents):** Use a persistent **Herdr worker pane**:
     1. Load the `herdr` skill if available and verify `test "${HERDR_ENV:-}" = 1`. (If not running inside Herdr, tell the user Herdr is required for background worker panes in this harness and stop before mutating.)
     2. Ask the user **which agent kind** (`opencode`, `claude`, `codex`, `pi`, etc.) and **which model / CLI flags** to run in the worker pane.
     3. Inspect `herdr pane layout --pane "$HERDR_PANE_ID"`, split `right` (if wide) or `down` (if narrow/tall) while keeping focus in the review pane:
        ```bash
        herdr pane split --current --direction <right|down> --cwd "$PWD" --no-focus
        ```
     4. Start the worker agent using the returned `pane_id` and record both `worker_name` and `worker_pane_id` in `plan.md`:
        ```bash
        herdr agent start "hitl-w-<shortid>" --kind "<kind>" --pane "<pane_id>" -- <model-args...>
        ```
5. Initialize the run files above and show the first ready card. Keep original IDs even when the list grows or a later item is ready first.

---

## Phase 2 — Review Ready Cards

### Separate research, decisions and execution
- **Research** prepares upcoming cards by topic while the human reviews ready ones. A research lane may try alternatives in its own disposable copy with private test state; it publishes evidence, not changes to the working branch. **Implementation** uses separate workers for approved actions only: parallelize disjoint changes under the concurrency rules below; serialize shared files, generators and dependencies. **Independent reviewers** inspect a frozen input, not a worker's moving workspace. Use background lanes where authorized; otherwise prepare evidence read-only in the main thread.
- **Disputed premise? Research it before asking for a choice.** Give a researcher the question and what would settle it. Prefer primary specs/docs to guesses or fixtures. If real data is needed, obtain explicit, scoped permission for bounded, read-only aggregate checks; return counts, shapes and sampling limits, not raw records, credentials or personal data. Don't infer a feature is unused from low successes in a system known to be broken. Without access, label the claim unverified and ask for the missing evidence.
- **Recurring symptoms aren't a mechanical batch.** Pause the affected cluster, keep its IDs and commission one root-cause investigation. Show which items each option would eliminate: e.g. one shared repair, reverting a bad fix, or retiring a demonstrably unused feature with the owner's agreement. If the queue overwhelms the user, bring the critical choices forward and propose what to consolidate or defer; don't silently discard the rest.

### Step A: Sync Queue Before Speaking
At the start of every turn (including notification turns), process material corrections from the incoming message or sync **before** dispatching the next task:
1. Check `dispatched/` against `done/` and `failed/` (and `herdr agent get <worker_name>` in Herdr mode). Verify the named output exists at the expected version; for edits distinguish a worker's commit from a change landed on the review branch.
2. Update `plan.md` for newly verified or failed items. If any item landed in `failed/NNN.md`, surface a short alert at the top of your reply.
3. If the worker slot is now free (and any finished ephemeral worktree commits have been cherry-picked) while queued `tasks/MMM.md` files exist without `dispatched/MMM`, **dispatch the oldest eligible task whose dependencies have landed** (clearing/restarting the Herdr session first in Herdr mode).
4. **Pipeline preparation, not just execution.** Keep a small bounded buffer (default 5–10) of **ready cards**: items whose read-only research (evidence, snippets, options, recommendation) is finished and written to `<run-dir>/research/`. Top it up with read-only research lanes in the background while the user reviews. Stop preparing when the buffer is full, or when a pending upstream decision could invalidate a card (same file/flow/design question); re-check buffered cards against each new decision and mark stale ones `needs refresh`. Track `ready` / `needs refresh` in `plan.md`. **Ready is not approved**: preparing a card never authorizes implementation.
5. **Freeze on publication.** Write the full card and evidence under `research/NNN/`, then set `READY` to its version (e.g. `v1`) and record its input snapshot. Never edit a published version or reuse a letter for a different option. For a correction publish `v2` with a short change note, preserve surviving letters and use new letters for new choices. Record decisions against `#ID@version` and the chosen action. If new evidence changes the cost, risk or meaning of an answer, hold dependent work and explicitly reopen it; never transfer an old “A” to a new choice.

### Step B: Present the next ready card or category
Use the user's delivery preference from `scratchpad.md` §1; no setup question is required. In **one-at-a-time** mode (default), offer the next eligible card when no shown choice is awaiting an answer. In **category digest** mode, deliver full cards together for the requested category on the user's turn or at an agreed checkpoint. In **immediate feed** mode, offer new eligible cards as soon as they're ready. Keep stable IDs and prefer the lowest eligible ID within the chosen mode; never wait for `k+1` merely to preserve order. **Batch decisions, not context:** show a full standalone card for every individual choice. An index is for navigation, not approval.

**Optional in-progress display limit.** The user can set, change or remove a limit at any time (e.g. “feed me cards, at most two unanswered”; `0` pauses new cards). No numeric cap is imposed unless requested. Mark `#ID@version` as awaiting the user in `plan.md` only when it is actually shown. Before every offer, including a notification or digest, count the distinct choices still awaiting an answer across turns. A clarification or a revised card replacing an open one occupies the same slot. A single mechanical batch proposal is one choice; a digest of independent cards counts each separately. A decision, explicit deferral or withdrawal frees a slot immediately, even if implementation is still running. Show at most the free slots in the selected mode. If the limit is lowered below the current count, leave those choices intact and show no new ones until there is room.

Keep overflow ready but unshown; resume delivery from it without repeating outstanding questions. The limit is **not** a limit on research, approved workers or the ready buffer. With two choices open under a cap of two, a third card becoming ready causes no interruption; answering one in feed mode brings the third into that reply. A blocker, invalidated decision or time-sensitive choice that unblocks other work can warrant a brief alert even at the cap, not an extra unsolicited card. If the user wants a different card now, they can park one or change the limit.
- Use the status header above and identify `#ID@version`, title and source (`path:line` or artifact location).
- Show the evidence or relevant snippet/diff inline; distinguish observations from inferences. Explain why the issue matters, the decision's consequences and why it needs the human rather than more research or an existing rule.
- Give the recommendation and viable labelled alternatives, with trade-offs. In a decision batch, score each option on the user's criteria; in shadow mode also show the expected choice, rule and confidence. Invite answers by ID, custom instructions, or more context. Re-show the full card, diff or rationale on request.

### Step C: Handle User Reply on Item `k`
- **User asks for more or less context** (*"show whole function"*, *"lines 1–90"*, *"callers"*, *"tests"*, *"git blame"*, *"shorter"*):
  - Read and display the requested context in the main thread (read-only).
  - If their request implies an ongoing preference, record it in `scratchpad.md`.
  - Keep Item `k` open; a request for context is not a decision. Process any unambiguous answers on other shown cards in the same reply.
- **User states a run preference** (*"don't touch snapshots"*, *"always remove unused imports too"*):
  - Update `scratchpad.md` immediately (and apply if they also gave a decision).
- **User sends decisions batched or conditional** (*"item 4: a, item 6: skip"*, *"#85: prove B; use it if it works, otherwise A"*):
  - Accept individual or mixed replies for presented cards; resolve IDs, versions and labels, and clarify mismatches rather than guessing. Process unambiguous answers without waiting for the rest; dispatch in dependency order.
  - A conditional outcome is one authorization: write a single task whose prompt states the proof step, the pass criterion, and both outcomes (apply B if the proof passes, otherwise apply A), so no second round trip is needed. Log the condition and the outcome taken in `decisions.md`.
- **Decision-only review:** Record the selected outcome, version and rationale; no implementation task, branch or commit. Continue with the next ready card.
- **User decides `skip` / no change:**
  - Mark `#k` as `skipped` in `plan.md`, record the decision + reason in `decisions.md`, check for a high-signal pattern trigger (`3x` if `<15%`, `5x` if `>=15%`), and otherwise return to Step B.
- **User decides an action (`delete`, `edit`, `fix`, `create`, custom):**
  1. Write `<run-dir>/tasks/<NNN>.md` following the [Worker Prompt Contract](#worker-prompt-contract).
  2. Mark `#k` as `queued` (or `running` if dispatched immediately) in `plan.md` and log the decision + reason in `decisions.md`.
  3. **Dispatch or Queue** (see [Concurrency, Queueing & Reset Rules](#concurrency-queueing--reset-rules)) — **never wait for completion**.
  4. If `decisions.md` just hit a high-signal pattern trigger (`3x` for `<15%` niche or `5x` for `>=15%` dominant mechanical) with verified remaining matches, present the pattern batch proposal; otherwise return to Step B in the same response. Move to Phase 3 when **all in-scope IDs have dispositions**, not when the highest-numbered item is answered.

---

## Worker Prompt Contract

For implementation tasks only. Workers have **zero memory** of your conversation with the user or of prior tasks. Every `<run-dir>/tasks/<NNN>.md` (sent verbatim as the worker prompt) must be 100% self-contained and include all 6 blocks below:

1. **Task Identity & Isolation Rule:**
   - Item `#k` title, repo root / worktree path, and target branch.
   - Explicit rule: *"Execute ONLY this single task, commit it, write the completion file, and finish immediately. Do NOT read `plan.md` or `decisions.md`, do NOT look for other tasks, and do NOT modify unrelated files."*
2. **Initial Item Shown to User:**
   - Include the original item summary, `file:lines`, relevant snippet, and initial proposal sent to the user so references in the discussion make complete sense.
3. **Item Discussion & Final User Decision:**
   - Summarize any extra code/callers/edge cases inspected during discussion of Item `#k` and state the **exact resolved action** requested by the user (rewrite pronouns like *"do option 2"* or *"yes, plus the null check"* into concrete, unambiguous instructions).
4. **Resolved History Cross-References (Mandatory When Mentioned):**
   - Whenever the initial item message, discussion, user decision, or an approved pattern batch mentions an earlier item or file (e.g. *"this is a 404 again, do the same as `abc.ts`"* or *"follow what we did in `#2`"*):
     - Look up that earlier item in `decisions.md` + `done/MMM.md` (and `git show --stat -p <sha>` for the relevant hunk if already committed, or `tasks/MMM.md` if still queued/running).
     - Inline a **Referenced Prior Decisions** section showing the concrete change/pattern applied to `abc.ts` so the worker never has to guess.
     - *(Note: if Item `#k` directly imports or edits code created by a still-running item `#m`, treat `#k` as **conflicted** with `#m`: queue `#k` until `#m` commits, then refresh `tasks/NNN.md` with `#m`'s committed result before dispatching.)*
5. **Worker Do / Don't Rules from `scratchpad.md`:**
   - Copy Section 2 of `<run-dir>/scratchpad.md` verbatim.
6. **Checks, Commit & Completion File:**
   - Run fast, scoped sanity checks on touched files (syntax / targeted typecheck or lint on modified files — save full-repo suites for Phase 3 unless `scratchpad.md` says otherwise).
   - Stage **only** the files touched for this item (`git add -- <paths...>`, never blind `git add -A` if untracked scratch files could exist) and commit with:
     `hitl(#k): <concise imperative summary>`
   - On success, write `<run-dir>/done/<NNN>.md` containing:
     - `commit: <full-or-short-sha>`
     - `files: <comma-separated touched paths>`
     - `summary: <2–4 concrete lines describing the exact change/pattern applied>`
   - On unresolvable failure or blocker, leave the working tree clean (`git checkout -- ...` if needed), do not create a broken commit, and write `<run-dir>/failed/<NNN>.md` explaining why.

---

## Concurrency, Queueing & Reset Rules

### 1. Default: One Active Implementation Worker; FIFO Among Eligible Tasks
- Check whether any worker is currently running (`dispatched/MMM` without `done/MMM.md` or `failed/MMM.md`; in Herdr mode also check `herdr agent get <worker_name>`).
- **If idle:** create `dispatched/<NNN>` and launch `<run-dir>/tasks/<NNN>.md` right away.
- **If busy:** leave `tasks/<NNN>.md` queued (no `dispatched/<NNN>`). Never send a new prompt into a `working` Herdr pane.

### 2. Clearing / Restarting the Herdr Worker Pane Between Tasks (`pi` & `codex`)
Keep the sibling Herdr pane open for the entire run, but **wipe its context before every new task after Task 1**:
1. Confirm `herdr agent get "<worker_name>"` is settled (`idle` or `done`). (If `blocked`, inspect `herdr agent read "<worker_name>" --source visible` and surface it to the user.)
2. Clear/restart a fresh session inside the open pane based on `--kind`:
   - `claude`: `herdr agent prompt "<worker_name>" "/clear" --wait --timeout 15000`
   - `opencode` | `codex` | `pi`: `herdr agent prompt "<worker_name>" "/new" --wait --timeout 15000`
   - Any other kind (or if `/clear` / `/new` fails to reset cleanly): exit the agent (`ctrl+c` / `/exit`) and re-run `herdr agent start "<worker_name>" --kind "<kind>" --pane "<worker_pane_id>" -- <model-args...>`.
3. Immediately submit the single task **without `--wait`** so the user never waits:
   ```bash
   herdr agent prompt "<worker_name>" "Read and execute <run-dir>/tasks/<NNN>.md"
   ```

### 3. Background Notification Turns (`opencode` & `claude`)
When a background subagent finishes and triggers a notification turn while the user is still reviewing Item `k`:
- For a fix worker, verify its completion artifact and actual change (then cherry-pick if it was an ephemeral worktree run and the primary checkout is idle). A progress ping or an exit without the artifact is not completion.
- If another `tasks/PPP.md` is eligible and the implementation slot is free, immediately spawn a fresh background subagent for `PPP` and create `dispatched/PPP`.
- Record routine completions silently. Surface new blockers or material corrections once; don't repeat unchanged questions or re-dump pending cards.
- **Research notifications use Step B too.** Record the ready versions first. Deliver full cards only when the chosen mode calls for it and display slots are free; otherwise leave them ready but unshown. Don't turn a lane finishing into an unsolicited digest.

### 4. 100%-Unconflicted Parallel Tasks via Ephemeral Worktrees (`opencode` & `claude`)
Only run a second **implementation worker** concurrently when **all** of the following hold with **100% certainty**:
- Native background subagents (`opencode` or `claude`) are in use.
- Every file the new task will read/modify/create is explicitly known upfront and has **zero overlap** with all currently `running` and earlier `queued` implementation tasks.
- Neither task touches shared barrel files (`index.*`), lockfiles, shared config/schema files, or repo-wide codegen, and the new task does not depend on an uncommitted change from an active/queued item.

**Ephemeral worktree flow:**
1. Create an isolated worktree for item `NNN`:
   `git worktree add -B "hitl-tmp-<slug>-<NNN>" "<run-dir>/wt-<NNN>" "<review-branch>"`
   *(If local typecheck needs `node_modules`, symlink `$REPO_ROOT/node_modules` into `<run-dir>/wt-<NNN>/node_modules` and `unlink` it before commit/removal.)*
2. Spawn a fresh background subagent rooted in `<run-dir>/wt-<NNN>` to apply the single task, commit on `hitl-tmp-<slug>-<NNN>`, and record `worktree_branch: hitl-tmp-<slug>-<NNN>` + `commit: <sha>` in `done/<NNN>.md`.
3. Once no primary worker is running in `$REPO_ROOT`, cherry-pick completed `hitl-tmp-*` commits onto `<review-branch>` in item order (`git cherry-pick <sha>`), update `plan.md` with the final `<review-branch>` SHA, remove the worktree (`git worktree remove --force "<run-dir>/wt-<NNN>"`), and delete `hitl-tmp-<slug>-<NNN>`.
- **When in even 1% doubt, do not parallelize — queue it.**

---

## Independent Review (when requested or authorized)

1. **Brief reviewers independently.** Give each the same pinned snapshot/artifact, comparison baseline if relevant, broad objective (e.g. “review security and money movement”), read-only boundaries and report format. For launch readiness, ask about the whole proposed release, including reachable pre-existing problems, not just the diff. Do not supply expected findings, other reviewers' conclusions, owner verdicts or a “don't report” list. Apply the owner's severity and reachability criteria **during triage**.
2. **Verify the review, not the vote.** Ask for location, scenario, evidence, confidence, and areas checked **and not checked**. Inspect the actual reports. If a “full review” omitted a material area, request a focused follow-up or label the gap. Merge duplicates *after* discovery; have a separate research lane verify novel or disputed claims against the pinned input, tests or permitted deployment evidence. Record each disposition and reason; a reviewer rating alone never authorizes a fix.
3. **Track what changed after the snapshot.** Check the unreviewed delta, including repairs made in response to review, rather than rerunning the entire review by default. Stop when there is no new actionable in-scope finding; report accepted risks, gaps and any unreviewed tail. If verification is blocked, disclose the limit instead of calling the result clean.

---

## Phase 3 — Drain Queue, Run Checks, Summarize & Next Steps

After all in-scope decisions (including explicit deferrals):

1. **Drain Remaining Tasks:**
   - Drain any `running` or `queued` implementation tasks before declaring the run complete (waiting via `herdr agent wait "<worker_name>"` in Herdr mode or background completion in OpenCode/Claude, clearing/restarting between each queued Herdr task, and cherry-picking any remaining ephemeral worktree commits).
   - If any `failed/NNN.md` exists, show the failure clearly and ask whether to dispatch a fresh worker to resolve/retry it.
2. **Run Full Automated Checks (for changes):**
   - Run the relevant verification suite for all touched packages/files (typecheck, linter, unit/integration tests — delegating any fix to a fresh worker if checks uncover an issue and the user wants it fixed).
3. **Final Summary & Next Steps:**
   - Reconcile every stable ID against the final snapshot and evidence, not just the last worker statuses. Recheck stale open cards read-only: **resolved** (cite the result), **obsolete**, **duplicate** (link its ID), **operational follow-up**, or **still open** (why, impact, next decision). Only the last group goes back to the human as unresolved choices.
   - Summarize IDs, decisions, dispositions and evidence in the ledger. For edits include the active branch, base ref, landed SHAs, touched files and checks; for decision-only runs cite the reviewed artifacts and recorded outcomes instead.
   - For a code-change run, suggest concrete next steps: inspecting `git log --oneline <base>..HEAD` / `git diff <base>...HEAD`, pushing & opening a PR, optional interactive squash, and (in Herdr mode) ask whether to close `<worker_pane_id>` or leave it open.
