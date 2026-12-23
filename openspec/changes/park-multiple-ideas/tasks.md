# Tasks

## 1. Idea format reference

- [ ] 1.1 Document `<batchSummary>` and `<batchSlug>` in `skills/openspec-parkidea/references/idea-format.md` next to `<slug>` and `<summary>`, stating they are chosen only when the input holds several ideas and that each idea keeps its own slug and summary; verify the reference names all four and the idea file layout is unchanged
- [ ] 1.2 Document in `references/idea-format.md` that slugs must be unique within a batch and that an idea whose `openspec/ideas/<slug>.md` exists on the default branch cannot be parked; verify by reading the reference that both rules apply before any branch or file is created and in both modes

## 2. Park flow reference

- [ ] 2.1 Make `<branch>`, `<worktree>` and the pull request title mode dependent in `references/park-flow.md`: `idea/<slug>` and `idea: <summary>` for one idea, `idea/<batchSlug>`, `worktrees/idea/<batchSlug>` and `idea: <batchSummary>` with an empty body for several; verify the flow describes one branch, one worktree and one pull request per run
- [ ] 2.2 Add the collision checks to the stop step of `references/park-flow.md`: duplicate slugs in the input, and `git -C <repoRoot> cat-file -e origin/<defaultBranch>:openspec/ideas/<slug>.md` per idea, alongside the existing branch check; verify the `cat-file` exit codes for an existing and a missing path against `git help cat-file` and a local run
- [ ] 2.3 Turn the write and commit steps of `references/park-flow.md` into a per-idea loop in input order, with push, pull request, worktree removal and local branch deletion once after the last commit, and update the checklist to match; verify each idea yields exactly one commit holding only its idea file
- [ ] 2.4 Extend "On failure" in `references/park-flow.md` for a failing idea in a batch: stop at that idea and report it, its error, the ideas already committed, and the worktree and local branch, without retry, skip or cleanup; verify the section states nothing is pushed before the last commit
- [ ] 2.5 Run the git steps of `references/park-flow.md` against a scratch repository with a local bare remote and verify: a batch of three ideas gives one `idea/<batchSlug>` branch on the remote with three signed `idea: <summary>` commits in input order; a single idea still gives `idea/<slug>` with one commit; a duplicate slug and an existing idea file each stop the flow before anything is created; a commit failure on the second idea stops with the first committed and nothing pushed

## 3. Skill entry point

- [ ] 3.1 Update `skills/openspec-parkidea/SKILL.md` so the description and workflow cover one or several ideas (one branch and pull request per run, one commit per idea), keeping the body minimal with the index to `references/`; verify the frontmatter parses as YAML and every referenced file exists
- [ ] 3.2 Score the updated skill with the `skill-audit` skill and resolve every finding that conflicts with the confirmed design; verify the audit reports no unresolved conflict

## 4. Integration check

- [ ] 4.1 Park two sample ideas in one run with the installed skill in a scratch project and verify one pull request titled `idea: <batchSummary>` with an empty body holds one commit per idea, and each idea file matches `references/idea-format.md`

## Workflow follow-up

- Archive the change after review; the `create-pr` lifecycle action then opens the pull request.
