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

Ask an AI agent to "fix 16 failing tests" and it will happily weaken assertions or delete code you still need.
With /hitl-review, the agent investigates root causes and brings you decision cards, while isolated background workers implement your decisions.


| Scenario | Normal agent chat | With `hitl-review` |
| --- | --- | --- |
| **30 review findings** | You wait 45 mins for subagents to research each issue before you can make a decision | The fastest subagent unblocks the queue and the rest keep running in the background |
| **40 failing tests** | The agent quietly weakens an assertion and rewrites working code to get the tests green. | Review each test and have the agent fix the bugs. |
| **60 PR comments** | You wait about 90 seconds per fix. | Decide on #8 while the fix for #7 runs in the background. |
| **164-item audit** | Compaction drops your “keep the old API working” rule after #19. | Resume at #20 with the rule saved in `scratchpad.md`. |
| **96 open sessions** | Manually go through each open agent window and prompt individually | Keep, defer or drop each task with pattern matching. |

Not for 1–3 quick edits (ask your agent directly).

## Starter prompts

**Fix failing tests**
```text
/hitl-review run all tests and for every failure suggest how it should be fixed and let me decide. Not exhaustive examples of the specificity I want:
1. Faulty test — code is right, test is wrong (show diff + proof of how/when it broke)
2. Clean atomic fix — a few lines (sign swap, null check, missing param)
3. Edge-case workaround — e.g. overflow check,
4. 3rd-party assumption fix — wrong external API assumption; fix across schemas, types, and stubs in one pass
5. Increase coverage first — too little coverage to fix safely; state what cases/data are needed
6. Scoped refactor — only allowed refactorings: "extract pure function" and "introduce variable"
7. Business-logic assumption change — unexpected state transition or limit; note affected code & tests
8. Root-cause fix — multiple implementation bugs where a small patch makes things worse
9. Generalize scattered workarounds — e.g. replace 3 casing checks with .toLowerCase()
```

**Review web server auth**
```text
/hitl-review enumerate every HTTP endpoint in our backend, inspect its middleware, handler, and DB queries for auth/authz issues, and let me decide what to do for each one. Not exhaustive—examples of the specificity I want:
1. Intentionally public — public by design (healthcheck, login, public catalog); cite why and leave untouched
2. Missing authentication — route accepts unauthenticated requests; attach the standard auth guard and return 401 on missing/invalid credentials
3. Missing ownership / tenant scope (IDOR) — authenticated user can read or mutate another user's/org's record by changing `:id`; scope the query by `session.userId` / `orgId`, not an after-the-fact check
4. Missing role or permission check — standard user can invoke an admin, ops, or privileged action; enforce explicit role/scope check at the boundary and return 403
5. Account or resource oracle — status code or body leaks whether an email/user/record exists (e.g. 404 vs 401 on auth flows); normalize status and response shape
6. Webhook / service-to-service auth gap — missing signature check, non-constant-time compare, or no replay/timestamp bound; verify HMAC/token before parsing or mutating state
7. Over-exposed response — auth is right, but the handler returns raw DB rows or internal fields (`passwordHash`, tokens, internal flags); return an explicit allowlisted shape
8. Systemic router-level fix — same auth gap repeats across a route group; enforce fail-closed auth at the router/prefix level instead of patching handlers one by one
9. Prove exploitability first — middleware order or reachability is unclear; write a minimal test showing the unauthorized call succeeds before proposing a fix
```

## Example: fix failing tests

Review from your phone. Worker logs stay out of chat. Skip, defer or requeue any item anytime.

```text
User: /hitl-review run all tests and for every failure suggest how it should be
      fixed and let me decide.

[HITL 1/10 | run: /tmp/hitl-review/api-red | done: 0 | running: none | queued: 0]
#1@v1 · Empty search returns [] instead of null · search/query.test.ts:18
Observed: API docs specify `[]` for no matches; test still asserts `null`.
a) Update test assertion to `[]` (tests +1/-1 — clean fix). Recommended.
b) Keep `null` in code for older clients and update the docs (source +3/-1).

User: 1: a. For this run, never update snapshots.

Agent: Saved "never update snapshots" to scratchpad.md. Dispatched #1.

[HITL 2/10 | run: /tmp/hitl-review/api-red | done: 0 | running: #1 | queued: 0]
#2@v1 · Unescaped HTML in confirmation email · mail/confirm-order.ts:41
Observed: `<script>` in customer display name renders raw in 1 failing email test.
a) Escape `name` in `confirm-order.ts:41` only (source +2/-1 — clean fix).
b) Shared escape helper across all 6 transactional emails (source +18/-6 — clean fix). Recommended.

User: 2: first add escaping tests for all 38 email templates (don't fix yet),
      then apply (b) to the 6 transactional emails, then fix the rest the same way.

Agent: Queued #2a (38 template tests), #2b (6 transactional emails), #2c (remaining templates).

... (context compacts twice; agent resumes from plan.md + scratchpad.md) ...

[HITL 7/10 | run: /tmp/hitl-review/api-red | done: 6 | running: #2c | queued: 1]
#7@v1 · Webhook rejects `PAUSED` status · webhooks/billing.ts:53
Observed: Billing webhook now sends `PAUSED`; parser throws `UnknownStatus`.
a) Ignore `PAUSED` with a 200 no-op in `billing.ts:53` (source +3/-0 — workaround). Recommended.
b) Add `PAUSED` to the shared billing schema, union types, and all 4 handlers (source +22/-6, tests +18/-4 — clean fix).

User: 7: (b) — don't silently drop it. Add `PAUSED` to the shared schema so the
      compiler catches every switch statement.

Agent: Dispatched #7 (b) to a fresh worker.

[HITL Run Summary | done: 14 commits | 2 compactions survived | 0 lost rules]
- 1 broken confirmation email → 38/38 email template tests green with shared escaping (3 commits)
- 1 webhook no-op workaround upgraded to a compiler-checked schema fix across 4 handlers
- Full checks: 381/381 unit tests green · no snapshots touched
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
