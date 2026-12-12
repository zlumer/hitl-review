# Changelog

This file tracks notable changes to `hitl-review`.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Releases follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2026-12-12

### Changed

- Scoped Phase 1 candidate gathering to local diffs and user-supplied lists,
  and added an explicit untrusted-data boundary for external or user-supplied
  text in [`skills/hitl-review/SKILL.md`](skills/hitl-review/SKILL.md).
- Revised [`README.md`](README.md) for clarity and consistency.

## [1.0.0] - 2026-12-12

### Added

- Public [README.md](README.md) with installation instructions, a Mermaid
  workflow diagram, scenarios, an example transcript, an overview of state
  on disk, and starter prompts.
- [MIT license](LICENSE) and `SKILL.md` frontmatter declaring `license: MIT`
  and `metadata` fields for `author` and `version`.
- [Claude Code marketplace manifest](.claude-plugin/marketplace.json).
- [Companion manual](skills/hitl-review/references/REFERENCE.md) that agents
  can consult as each procedure becomes relevant.
- Strict inline review cards with `#ID@vN` revisions and `#ID.1` sub-IDs.
  Cards show measured additions and deletions (`+/-`) for source, tests, and
  generated files, plus a verdict on patch shape.
- Upfront fact lookup and checks that the host can reach required resources.
- Shadow mode that gives extra weight to user overrides, opt-in Auto-Decide
  with detailed veto cards, draft provenance, and neutral check labels.
- Independent review with per-claim verification, cross-model diversity,
  a regression-aware severity gate, and an optional simplification pass for
  production code.
- Safer worktree cleanup and recovery after failures.

### Changed

- Moved `SKILL.md` from the repository root to
  [`skills/hitl-review/SKILL.md`](skills/hitl-review/SKILL.md) for discovery
  by `vercel-labs/skills` and compliance with the Agent Skills specification.
- Run directories now use `${TMPDIR:-/tmp}/hitl-review/<slug>`. The skill
  checks backend capabilities before setting up a branch.
