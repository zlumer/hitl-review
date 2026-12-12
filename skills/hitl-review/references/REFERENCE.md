# HITL Review Reference

## Scratchpad and Decisions Templates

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

#### Shadow mode (explicit opt-in)

- Agree on a sample size and accuracy target per rule (e.g. ≥95% on ~20 decided cases). Before the user answers, log `item@version | prediction (or abstain) | conditions | rule/version | confidence | recommendation` in `shadow-log.md`. Show each option's score alongside the prediction and the coordinator's recommendation.
- Append the actual choice, conditions, reason and match/miss. Report unweighted accuracy (matches / answered predictions) against the frozen rule version that made each prediction. Count abstentions separately. Never auto-promote a trial, even at 100%.
- Weight evidence only when revising hypotheses. Agreement with the recommendation is low-signal baseline confirmation. Prioritize overrides, rejections and added conditions in an **Overrides** table in `shadow-log.md`. A correct prediction can still be an override: you recommended A, predicted B and the user chose B.

| ID | recommendation | actual/condition | reason | rule affected |
| --- | --- | --- | --- | --- |

#### Auto-Decide (separate explicit opt-in)

- Record the user's run-local grant in `decision-policy.md`: permitted actions (research, skips, execution), bounds, exclusions, stop conditions and veto process. Precedent predicts; only the explicit grant authorizes delegated execution.
- Before acting, cite the matching human precedent by ID and reason, check near-misses and verify the grant covers the choice. Always ask the user first for conflicting precedents, close calls, external or irreversible actions, or new user-visible, financial or policy outcomes.
- Prefer reversible choices with bounded downside. For example, a grant could cover repairing a regression introduced by this run or finishing an agreed outcome when there is **one verified approach**, checks show no new failures and alternatives differ only in implementation.
- Log each delegated decision, rationale, checks and isolated commit SHA. Suspend affected grants on a material miss.

#### Veto cards

At run end, present every delegated decision inline in its own card, never a one-line summary. Separate zero-behavior refactors (explain how you verified equivalence) from behavior, contract or risk calls. For each real call, show:

- **Impact:** who encounters it and when; Before → After with `path:line` and commit SHA.
- **Basis:** the grant, human precedent ID and reason, remaining edge case, checks run and results.
- **Options:** explain what keep, change and revert would each do. Use Step B's measured `+/-` lines by source / tests / generated and one-line shape verdict (**clean fix**, **moving parts** or **workaround**). Label unpatched forecasts as estimates; replace them with measurements when available.

Silence is not approval. On veto, hold dependent work, assess intervening edits and assign an authorized worker a targeted correction or revert.

## High-Signal Pattern Matching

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
  2. Queue all approved `tasks/MMM.md` files. Dispatch immediately if idle; use ephemeral worktrees only for 100% disjoint tasks under the concurrency rules.
  3. Present the next non-matching **ready** card without waiting for implementation.

---

## Implementation Backends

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
   - Within approved scope, handle mechanical follow-ups without asking again: align tests with the agreed outcome and remove helpers/fixtures this task makes unused. Report them in one line for veto. Return out-of-scope proposals for batching and product, behavior, risk or scope choices for human decision. Respect all review severity gates.
6. **Checks, Commit & Completion File:**
   - Run fast, scoped sanity checks on touched files (syntax / targeted typecheck or lint on modified files — save full-repo suites for Phase 3 unless `scratchpad.md` says otherwise).
   - Stage **only** the files touched for this item (`git add -- <paths...>`, never blind `git add -A` if untracked scratch files could exist) and commit with:
     `hitl(#k): <concise imperative summary>`
   - On success, write `<run-dir>/done/<NNN>.md` containing:
     - `commit: <full-or-short-sha>`
     - `files: <comma-separated touched paths>`
     - `summary: <2–4 concrete lines describing the exact change/pattern applied>`
     - `size:` Report `+/-` lines by source / tests / generated from `git show --numstat <sha>`, `git diff --numstat <base> <head>` or `git apply --numstat`. Replace estimates with measurements; flag binary or unavailable counts rather than guessing.
     - `shape:` One line: **clean fix** (direct, local), **moving parts** (name interacting mechanisms or migrations), or **workaround** (name the underlying defect for the coordinator to track separately).
   - On failure or blocker, undo only changes you can verify are yours. Preserve unrelated or uncertain changes. Don't commit a broken result. Write the error, blocker and any remaining changes to `<run-dir>/failed/<NNN>.md`.

---

## Concurrency, Queueing & Reset Rules

### 1. Default: One Active Implementation Worker; FIFO Among Eligible Tasks
- Check whether any worker is currently running (`dispatched/MMM` without `done/MMM.md` or `failed/MMM.md`; in Herdr mode also check `herdr agent get <worker_name>`).
- **Native background workers:** Follow the OpenCode and Claude Code instructions in [Implementation Backends](#implementation-backends). In other harnesses, use an authorized, trackable, non-blocking subagent with fresh context for each task. Never resume a prior session.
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
- **Research notifications use Step B too.** Record ready versions first. When the delivery mode and display limit allow, render each eligible card in full inline in chat; otherwise leave it ready but unshown. Don't turn a lane finishing into an unsolicited digest.

### 4. 100%-Unconflicted Parallel Tasks via Ephemeral Worktrees (`opencode` & `claude`)
Only run a second **implementation worker** concurrently when **all** of the following hold with **100% certainty**:
- Native background subagents (`opencode`, `claude` or another authorized harness with fresh, independently trackable workers) are in use. Pane workers run serially.
- Every file the new task will read/modify/create is explicitly known upfront and has **zero overlap** with all currently `running` and earlier `queued` implementation tasks.
- Neither task touches shared barrel files (`index.*`), lockfiles, shared config/schema files, or repo-wide codegen, and the new task does not depend on an uncommitted change from an active/queued item.

**Ephemeral worktree flow:**
1. Create an isolated worktree for item `NNN`:
   `git worktree add -b "hitl-tmp-<slug>-<NNN>" "<run-dir>/wt-<NNN>" "<review-branch>"`
   *(If local typecheck needs `node_modules`, symlink `$REPO_ROOT/node_modules` into `<run-dir>/wt-<NNN>/node_modules` and `unlink` it before commit/removal.)*
2. Spawn a fresh background subagent rooted in `<run-dir>/wt-<NNN>` to apply the single task, commit on `hitl-tmp-<slug>-<NNN>`, and record `worktree_branch: hitl-tmp-<slug>-<NNN>` + `commit: <sha>` in `done/<NNN>.md`.
3. Once no primary worker is running in `$REPO_ROOT`, cherry-pick completed `hitl-tmp-*` commits onto `<review-branch>` in item order (`git cherry-pick <sha>`), update `plan.md` with the final `<review-branch>` SHA, verify the worktree is clean, remove the worktree (`git worktree remove "<run-dir>/wt-<NNN>"`), and delete `hitl-tmp-<slug>-<NNN>` (`git branch -d "hitl-tmp-<slug>-<NNN>"`).
- **When in even 1% doubt, do not parallelize — queue it.**

---

## Optional In-Progress Display Limit

**Optional in-progress display limit.** The user can set, change or remove a limit at any time (e.g. “feed me cards, at most two unanswered”; `0` pauses new cards). No numeric cap is imposed unless requested. Mark `#ID@version` as awaiting the user in `plan.md` only when it is actually shown. Before every offer, including a notification or digest, count the distinct choices still awaiting an answer across turns. A clarification or a revised card replacing an open one occupies the same slot. A single mechanical batch proposal is one choice; a digest of independent cards counts each separately. A decision, explicit deferral or withdrawal frees a slot immediately, even if implementation is still running. Show at most the free slots in the selected mode. If the limit is lowered below the current count, leave those choices intact and show no new ones until there is room.

Keep overflow ready but unshown; resume delivery from it without repeating outstanding questions. The limit is **not** a limit on research, approved workers or the ready buffer. With two choices open under a cap of two, a third card becoming ready causes no interruption; answering one in feed mode brings the third into that reply. A blocker, invalidated decision or time-sensitive choice that unblocks other work can warrant a brief alert even at the cap, not an extra unsolicited card. If the user wants a different card now, they can park one or change the limit.

## Independent Review (when requested or authorized)

1. **Brief reviewers independently.** Within approved tools and data boundaries, prefer reviewers from different model families than the coordinator, implementer and each other. Give each the same pinned base and head SHAs, read-only boundaries, broad objective and report format. For launch readiness, cover the whole proposed release, including reachable pre-existing problems. Withhold expected findings, other reviewers' conclusions, owner verdicts and “don't report” lists. Ask for confidence and areas checked and skipped. Disclose unavailable diversity and missing coverage; request focused follow-up on material gaps.
2. **Verify every claim.** Votes never substitute for evidence. Inspect each report and every cited `path:line` at the pinned SHA. For behavioral claims, run focused tests or isolated reproductions where possible. Missing proof stays **unverified**; report blockers. Merge duplicates only after discovery, retaining links to every original claim. Record each claim as:

   `ID | path:line | scenario | evidence | confirmed/rejected/unverified | reviewer severity -> coordinator severity | reason | disposition`

3. **Re-grade and triage.** The coordinator re-grades every finding by reachability and actual impact under the agreed rubric. Only verified Critical/High findings and verified regressions of **any severity** introduced by this run's own commits qualify for the repair queue. Confirm regression attribution against the pinned base diff and blame. Repairs still require user approval or a scoped grant. Give each confirmed pre-existing Medium/Low finding and non-regression cosmetic nit one backlog line; a cheap fix alone never qualifies.

   After each repair batch, pin the new head and review the unreviewed delta. Stop when no new verified finding meets the gate. Report coverage gaps, any unreviewed changes and unresolved or accepted risks.

4. **Simplify only by separate opt-in.** After a batch, review changed production source only, excluding tests, end-to-end suites and generated files. Seek simpler code that preserves behavior, backed by existing tests. Unless expressly delegated, present each proposal as a card showing the measured net `+/-` diff and behavior impact. Never relabel low-priority defects as simplifications. Include landed edits in subsequent checks and delta reviews.
