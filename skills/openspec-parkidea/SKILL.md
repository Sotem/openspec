---
name: openspec-parkidea
description: Parks an idea from the current session as an OpenSpec idea file in proposal format, on its own short-lived branch with a pull request to the default branch, without touching the session's working directory. Use when the user calls it to store an idea for a later explore or proposal.
disable-model-invocation: true
---

# Park an idea

Store the idea given as input as `openspec/ideas/<slug>.md` and open a pull request for it.

## Rules

- The idea comes from the input and the current session. Ask only when it is unclear what the idea is.
- Never change the session's working directory or its branch. All writes happen in a temporary worktree.
- Never write the proposal format from memory: read it from the CLI each time.
- Only park: duplicate checks, promotion and edits to other OpenSpec skills or configuration are out of scope, so the user picks the idea up later with explore or propose.
- `origin` is the change the session is about (often the `<change>` in a current branch `ai/<change>`), or `none`.

## Workflow

1. Read the proposal format; stop if the project has no `openspec/` or the schema has no proposal: [references/idea-format.md](references/idea-format.md).
2. Draft the idea file, choose `<slug>` and `<summary>`: [references/idea-format.md](references/idea-format.md).
3. Branch, commit, push and open the pull request: [references/park-flow.md](references/park-flow.md).
4. Report the idea file path and the pull request URL.

## References

- [references/idea-format.md](references/idea-format.md): schema resolution, template and instruction reads, idea file layout.
- [references/park-flow.md](references/park-flow.md): branch, temporary worktree, commit, push and pull request steps.
