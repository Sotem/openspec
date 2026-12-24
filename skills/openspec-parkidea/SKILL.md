---
name: openspec-parkidea
description: Parks one or several ideas from the current session as OpenSpec idea files in proposal format, on one short-lived branch with one commit per idea and one pull request to the default branch, without touching the session's working directory. Use when the user calls it to store ideas for a later explore or proposal.
disable-model-invocation: true
---

# Park ideas

Store each idea given as input as `openspec/ideas/<slug>.md` and open one pull request for all of them.

## Rules

- Ideas come from the input and the current session. Ask only when it is unclear what the ideas are or how many there are.
- Never change the session's working directory or its branch. All writes happen in a temporary worktree.
- Never write the proposal format from memory: read it from the CLI each time.
- Only park: duplicate checks against changes, specs or the content of other ideas, promotion and edits to other OpenSpec skills or configuration are out of scope, so the user picks the idea up later with explore or propose.
- `origin` is the change the session is about (often the `<change>` in a current branch `ai/<change>`), or `none`.

## Workflow

1. Read the proposal format; stop if the project has no `openspec/` or the schema has no proposal: [references/idea-format.md](references/idea-format.md).
2. Draft each idea file and choose its `<slug>` and `<summary>`; for several ideas also choose `<batchSlug>` and `<batchSummary>`: [references/idea-format.md](references/idea-format.md).
3. Branch, commit each idea, push and open the pull request: [references/park-flow.md](references/park-flow.md).
4. Report the idea file paths and the pull request URL.

## References

- [references/idea-format.md](references/idea-format.md): schema resolution, template and instruction reads, names, idea file layout.
- [references/park-flow.md](references/park-flow.md): collision checks, branch, temporary worktree, per-idea commits, push and pull request steps.
