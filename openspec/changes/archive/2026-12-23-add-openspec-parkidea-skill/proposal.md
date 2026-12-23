# Proposal

## Why

Explore sessions regularly surface ideas that either fall outside the change being explored or would make that change too large and fragmented. Today those ideas are lost or bloat the change; they need a place to be stored with enough information to explore them later or submit them directly as a proposal.

## What Changes

- Add a manually invoked skill `openspec-parkidea` at `skills/openspec-parkidea/`, installable with `npx skills add <repo>`.
- The skill turns an idea given as input into an idea file `openspec/ideas/<slug>.md`, where `<slug>` is a kebab-cased summary name.
- The idea file follows the proposal format of the project's schema (`schema:` in `openspec/config.yaml`, defaulting to `spec-driven`), read at park time from the installed OpenSpec CLI, followed by `## Open questions` and `## Context`. An empty Open questions section marks a finished idea; otherwise the idea is raw.
- Each idea is parked on its own short-lived branch `idea/<slug>`, created from the default branch in a temporary worktree, committed and pushed, and opened as a pull request to the default branch titled `idea: <one-sentence summary>` without a body.
- Ignore the `worktrees/` directory in the repository's `.gitignore`.
- No duplicate checking, no promotion step and no changes to the generated `openspec-*` skills: a parked idea is picked up later by passing its file to explore or propose manually.

## Capabilities

### New Capabilities

None. The change adds agent tooling, not system behavior; the change sets `skip_specs: true`.

### Modified Capabilities

None.

## Impact

- New files under `skills/openspec-parkidea/` (`SKILL.md` and `references/`).
- New `.gitignore` ignoring `worktrees/`.
- Projects using the skill gain an `openspec/ideas/` directory and `idea/*` branches with their pull requests.
- Relies on the OpenSpec CLI commands `openspec templates` and `openspec schema which` (the latter marked experimental), on git worktrees, and on `gh` for pull request creation.
- Branch deletion after merge is configured on the git provider, outside the skill.
