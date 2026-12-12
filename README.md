# HITL Review
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Agent Skills spec](https://img.shields.io/badge/Agent_Skills-spec-green)](https://agentskills.io/specification)

Make only the decisions that matter. Review the next step without waiting for the previous fix to finish.

## Quick install

```sh
npx skills add zlumer/hitl-review
```

See [skills.sh](https://skills.sh/zlumer/hitl-review) for agent and installation options.

## When to use it

| Scenario | Normal agent chat | With `hitl-review` |
| --- | --- | --- |
| **30 review findings** | You wait 45 mins for subagents to research each issue before you can make a decision | The fastest subagent unblocks the queue and the rest keep running in the background |
| **40 failing tests** | The agent quietly weakens an assertion and rewrites working code to get the tests green. | Review each test and have the agent fix the bugs. |
| **60 PR comments** | You wait about 90 seconds per fix. | Decide on #8 while the fix for #7 runs in the background. |
| **164-item audit** | Compaction drops your “keep the old API working” rule after #19. | Resume at #20 with the rule saved in `scratchpad.md`. |
| **96 open sessions** | Manually go through each open agent window and prompt individually | Keep, defer or drop each task with pattern matching. |

Not for 1–3 quick edits (ask your agent directly).

## Starter prompts

- `/hitl-review run the failing tests and group them by root cause. For each group, should we fix the code or the tests?`
- `@hitl-review check these audit findings against the code in parallel. Only show me bugs that are still there.`
- `use hitl-review to walk me through this PR, smallest diffs first. Show me up to 5 file cards at a time.`
- `/hitl-review which open sessions can we close? Check what’s already merged. Decision-only, don’t close anything yet.`
- `use hitl-review to go through the README section by section. Show me the exact rewrite before you edit.`

## Example: 24 failing tests

Review all 24 from your phone. Worker logs stay out of chat. Skip, defer or requeue any item anytime.

```text
You: Use hitl-review on these 24 failing tests.

[HITL 1/24 | run: <run-dir> | done: 0 | running: none | queued: 0]
#1@v1 · Empty search · search.test.ts:18
The API docs say “no matches: []”. The test expects null but got [].
a) Change expect(results).toBeNull() to expect(results).toEqual([]).
   Test only, +1/-1. Recommended: matches the documented behavior.
b) Defer until we confirm whether older clients still rely on null.

You: 1: a. For this run, never update snapshots.
Agent: Saved “never update snapshots” in scratchpad.md. Dispatched #1 to a background worker.

[HITL 2/24 | run: <run-dir> | done: 0 | running: #1 | queued: 0]
#2@v1 · Tied scores · sort.test.ts:42
A and B both scored 10. The sort reversed them. The docs say nothing about ties.
a) Preserve input order on ties (+4/-1). Recommended: keeps tied rows stable.
b) Let the test accept either order (+2/-1). Leave tie order unspecified.

You: 2: a

...

Result: 24 decided: 14 fixed in 14 isolated commits, 6 skipped, 4 deferred.
Shared fixes cleared all 24 failures. Full suite green. No snapshots changed.
Decision ledger saved at <run-dir>/decisions.md.
```

## Under the hood

```text
<run-dir>/          # outside the Git working tree
├── plan.md         # item IDs, dependencies, versions, status
├── scratchpad.md   # review preferences and worker instructions
├── decisions.md    # choices, reasons, pattern counts
├── research/NNN/   # versioned cards, evidence, READY marker
├── tasks/NNN.md    # self-contained worker prompt
├── done/NNN.md     # commit SHA, files changed, summary
└── failed/NNN.md   # exact error and reason for stopping
```

- After compaction, the coordinator checks live workers and actual outputs before retrying.
- The main session never edits or commits repository files.
- Each approved edit gets a fresh worker and one commit. No tokens spent replaying the chat.
- Exact-match batches require approval. The agent proposes one after 3 identical decisions (5 if the pattern covers ≥15% of the list), all for the same reason, with zero exceptions.
- Shadow predictions and Auto-Decide require separate opt-ins.

[SKILL.md](skills/hitl-review/SKILL.md) · [REFERENCE.md](skills/hitl-review/references/REFERENCE.md)

---

[Changelog](CHANGELOG.md) · [MIT License](LICENSE)
