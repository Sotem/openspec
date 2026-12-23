# Proposal

## Why

`openspec-parkidea` opens one branch and one pull request per idea, so an explore session that surfaces several ideas leaves several pull requests to review and merge. Parking a set of ideas together should cost one branch and one pull request.

## What Changes

- When the input holds a single idea, the skill behaves as today: branch `idea/<slug>`, one commit, one pull request titled after that commit.
- When the input holds multiple ideas, the skill parks them together:
  - one batch summary and its kebab-cased `<batch-slug>`;
  - one branch `idea/<batch-slug>` in one temporary worktree `worktrees/idea/<batch-slug>`;
  - one commit per idea, titled `idea: <summary>` of that idea;
  - one pull request to the default branch titled `idea: <batch summary>` with an empty body.
- Before creating anything, the skill stops and reports when an idea's `openspec/ideas/<slug>.md` already exists on the default branch, or when two ideas in a batch share a slug. The file check applies to single ideas too.
- When committing an idea in a batch fails, the skill stops at that idea and reports the ideas already committed and what exists, without cleaning up.

## Capabilities

### New Capabilities

None. The change adjusts agent tooling, not system behavior; the change sets `skip_specs: true`.

### Modified Capabilities

None.

## Impact

- `skills/openspec-parkidea/SKILL.md`: description and workflow cover multiple ideas.
- `skills/openspec-parkidea/references/park-flow.md`: batch variables, per-idea write and commit loop, batch pull request title, partial-failure reporting.
- `skills/openspec-parkidea/references/idea-format.md`: batch summary and slug, slug uniqueness and the existing-file check.
- Reverses the "one branch per explore session" alternative rejected in the archived `add-openspec-parkidea-skill` design.
