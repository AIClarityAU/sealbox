---
id: DR-049
status: accepted
date: 2026-12-11
tier: T2
relates_to: []
tags: [minspec, hooks, switch-off, safety-guards]
title: Switch MinSpec's commit-time gates off here, keeping the safety guards, AI review and the root-cause line
triggered_by: "Founder decision on queue item minoff1211, 2026-12-11: 'first option, but keep the safety guardrails, ai review and root cause'"
---

# DR-049: Switch MinSpec's commit-time gates off here, keeping the safety guards, AI review and the root-cause line

> Accepted: the acceptance takes effect when this pull request is merged.

## Context

Queue item minoff1211 asked whether to switch most of MinSpec off in the founder's own
setup and trim the instruction files every session loads. Its recommended option, `a`,
was to keep only the free safety guards and switch everything else off.

Option `a`, verbatim:

> keep only the free safety guards (secret scan, no commits on main, the guard that stops agents writing as you, bot identity, one worktree per session), swapping MinSpec's home-made versions for maintained free tools where one exists, and switch everything else off

The founder's reply, verbatim: "first option, but keep the safety guardrails, ai review
and root cause".

## Decision

Take option `a`, with the founder's additions: AI review and the root-cause line stay.

**Kept.**

- AI review: `.github/workflows/ai-review.yml` and its retry and ready-to-merge workflows.
- The `Root cause:` line check on `fix:` commits (`.minspec/hooks/commit-msg`, which also
  keeps its deferred-work trailer check).
- Secret scanning, to be done by the official gitleaks hook in `.pre-commit-config.yaml` (to be added by AIClarityAU/sealbox #57).
- The check that stops commits on `main`, to be done by the pre-commit-hooks
  `no-commit-to-branch` hook in the same file.
- The opt-in author-email gate, and the `minspec-validate` CI workflow with
  `.minspec/hooks/validate.py`.

**Dropped** (decided here; carried out by AIClarityAU/sealbox #57, not yet landed).

- MinSpec's home-made pre-commit secret scan and protected-branch guard, to be replaced by
  the two maintained tools above. `.minspec/hooks/pre-commit` is to run the pre-commit
  framework when installed and the same two checks directly when not.
- The spec-frontmatter commit gate (Stage 3 of the old `pre-commit`). CI still checks
  spec and decision frontmatter on every pull request.
- *MinSpec: Refresh Harness Files* must no longer be run here: it would restore the
  removed gates.
- Note: this repo had no protected-branch guard before; the no-commit-to-branch hook is new here, not a replacement.

## Consequences

- The founder's editor extension for MinSpec is uninstalled as part of the same
  decision, so *Accept Decision* is unavailable once it is gone.
- Fewer commit-time gates to maintain; spec-frontmatter mistakes are caught at
  pull-request time instead of commit time.

## Alternatives considered

- **Switch everything off, safety guards too** (minoff1211 option `b`). Not recommended:
  a real key leaked on 2026-08-07, and the main-branch block stopped 22 wrong-branch
  commits in the month before.
- **Keep everything as it is** (option `k`). Keeps the per-session token cost.

## Follow-ups (tracked)

- Land the switch itself (every "to be" above is unbuilt until it merges): AIClarityAU/sealbox #57.
