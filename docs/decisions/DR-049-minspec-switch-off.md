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

## Amendment (2026-12-15) - the validate workflow is removed

- **Triggered by:** founder decision on queue item in9136 (2026-12-15), option "Remove the rest (Recommended)", verbatim: "(2) remove the minspec-validate CI workflow from voip and the other kept repos (scroogellm, sealbox), and drop it from required checks if it is one". AIClarityAU/minspec is archived and MinSpec is wound down permanently. Carried out by AIClarityAU/sealbox #59.
- **What changes in this record.** The `minspec-validate` CI workflow moves from **Kept** to dropped, so CI no longer checks spec and decision frontmatter on pull requests; the Consequences line "caught at pull-request time" no longer holds, and frontmatter is checked by hand when a spec or decision is edited. Under the same decision AIClarityAU/sealbox #59 also removes the `minspec-validate` CI workflow and the `minspec-ci-parity` drift check, the `.claude/commands/minspec-*.md` slash commands and the matching `AGENTS.md` section.
- **What stays.** The safety guards (gitleaks secret scan, `no-commit-to-branch`, the opt-in author-email gate), AI review and the `Root cause:` check on `fix:` commits stay, per minoff1211 (2026-12-11) and min9123 (2026-12-12). The status of this record is unchanged.
- **Alternative rejected:** keep the validate workflow as this record originally said. Its validator belongs to an archived, unmaintained project, and the founder chose to remove it.
- **Known leftovers, not changed here** (this cleanup is limited to the workflows and commands): `.minspec/hooks/validate.py` now has no caller, and the comment in `.minspec/hooks/pre-commit` saying it stays because CI calls it is stale; `.github/workflows/docs-lane.yml` and `ci.yml` comments still list `MinSpec SDD validation` as a required context; `.cursor/rules/spec-kit-commands.mdc` still documents the removed commands.

### Follow-ups (tracked, amendment)

- Drop `MinSpec SDD validation` from the `main` ruleset's required checks (a repository setting, not a file): founder command in AIClarityAU/sealbox #59. **Merge precondition, not a later follow-up:** the ruleset edit runs first, and AIClarityAU/sealbox #59 merges only after it, so no pull request is left waiting on a check that nothing produces. The same edit keeps `ai-review`, `ready-to-merge`, `lint` and `test` required. The founder's command re-reads the ruleset after the edit and refuses to run the merge if `MinSpec SDD validation` is still listed, so the order is enforced by the command, not by memory.
- The known leftovers above: listed in AIClarityAU/sealbox #59 for the founder; nothing else deferred.
