# Design

## Context

The skill's park flow (`references/park-flow.md`) is built around one idea: `<branch>` and `<worktree>` derive from the idea's `<slug>`, and the pull request reuses the commit title. The archived `add-openspec-parkidea-skill` design rejected one branch per explore session because rejecting one idea would mean editing a shared pull request. See proposal.md for why that is now revisited.

## Goals / Non-Goals

**Goals:**
- One park flow for both modes, where a single idea is the batch case with one member.
- Every collision is detected before a branch, worktree or file is created.

**Non-Goals:**
- Adding ideas to an existing batch branch or pull request.
- Selective merging of ideas within a batch beyond normal git commit handling.

## Decisions

### Mode follows the number of ideas

The skill counts the ideas in its input. One idea keeps `<branch>` = `idea/<slug>` and the pull request title `idea: <summary>`. Several ideas switch both to the batch names below; nothing else in the flow differs between modes.

Alternative considered: a flag or explicit batch request. Rejected: the input already tells the two apart.

### Batch naming

A batch gets `<batchSummary>`, a one-sentence summary covering all its ideas, and `<batchSlug>`, its kebab-cased form. Then `<branch>` = `idea/<batchSlug>`, `<worktree>` = `<repoRoot>/worktrees/idea/<batchSlug>` and the pull request title is `idea: <batchSummary>` with an empty body. Each idea keeps its own `<slug>`, `<summary>`, file and commit `idea: <summary>`.

Keeping the `idea/` prefix leaves pending ideas discoverable with one glob (`refs/heads/idea/*`) and keeps the existing branch existence check unchanged.

Alternatives considered: `idea/<origin>` (fails for `origin: none` and collides on a second batch from the same change); an `ideas/` prefix (a second naming scheme and a second discovery glob); `ideas:` or a count in the pull request title (not a conventional commit type; the count goes stale when a commit is dropped in review).

### Collision checks before creating anything

After fetching the default branch and before creating the worktree, the skill stops and reports when any of these hold:
- `<branch>` exists locally or on `origin` (unchanged check).
- Two ideas in the input share a `<slug>`.
- `openspec/ideas/<slug>.md` exists on `origin/<defaultBranch>` for any idea: `git -C <repoRoot> cat-file -e origin/<defaultBranch>:openspec/ideas/<slug>.md` exits 0 when it exists.

The file check runs in single-idea mode too, since the same collision can happen there. Checks against open pull requests or other unmerged `idea/*` branches remain out of scope.

### Per-idea write and commit

Inside the worktree the skill writes and commits one idea at a time, in input order, so each commit holds exactly one idea file. Push, pull request creation, worktree removal and local branch deletion run once, after the last commit.

### Partial failure

Because push follows the last commit, a failure while writing or committing an idea leaves nothing on `origin`. The skill stops at that idea and reports the failing idea and its error, the ideas already committed, and the existing worktree and local branch. It does not retry, skip the idea or clean up without asking, as in the existing "On failure" rule.

## Risks / Trade-offs

- [Ideas in a batch can no longer be merged or rejected one by one with a single click] → Each idea is its own commit, so a rejected idea is dropped or reverted on the branch before merge.
- [Squash merges collapse the per-idea commits into one] → Accepted; the merge strategy is a provider setting, and the idea files themselves stay separate.
- [A batch summary can be vague when ideas are unrelated] → Accepted; the per-idea commit titles carry the detail.
