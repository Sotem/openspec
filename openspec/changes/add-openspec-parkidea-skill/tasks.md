# Tasks

## 1. Repository setup

- [x] 1.1 Add `.gitignore` ignoring `worktrees/` and verify `git check-ignore worktrees/ai` reports it as ignored
- [x] 1.2 Create `skills/openspec-parkidea/` with a `references/` subdirectory and verify both directories exist

## 2. Idea format reference

- [x] 2.1 Write `references/idea-format.md` covering schema resolution (`schema:` in `openspec/config.yaml`, default `spec-driven`) and the two reads (`openspec templates --schema <schema> --json` → `.proposal.path`; `openspec schema which <schema> --json` → `.path/schema.yaml`, `proposal` artifact `instruction`), and verify each documented command returns the documented field in this repository
- [x] 2.2 Document the stop-and-report rule for a schema without a `proposal` artifact in `references/idea-format.md`, and verify it by checking that `openspec schema which` resolves a schema whose `schema.yaml` lacks `proposal` to a readable path the rule applies to
- [x] 2.3 Document the idea file layout in `references/idea-format.md`: path `openspec/ideas/<slug>.md`, kebab-cased summary slug, frontmatter limited to `origin:` (change name or `none`) and `openspec:` (output of `openspec --version`), template sections in template order, then `## Open questions` and `## Context`, with empty Open questions meaning a finished idea; verify by writing a sample idea from the live template and checking every template heading appears in order

## 3. Park flow reference

- [x] 3.1 Write `references/park-flow.md` with the steps: determine the default branch, fetch it, stop and report if `idea/<slug>` exists locally or on `origin`, create the branch from `origin/<defaultBranch>` without an upstream to the default branch in `worktrees/idea/<slug>`, write the idea file, commit as `idea: <one-sentence summary>` with no body or footer, push, open a pull request to the default branch with the same title and no body, remove the temporary worktree; verify each git command against `git help` and the pull request command against `gh pr create --help`
- [x] 3.2 Run the git steps of `references/park-flow.md` against a scratch repository with a local bare remote and verify: the branch and commit exist on the remote, the commit is signed and has the expected title, an existing `idea/<slug>` branch stops the flow, and the session's working directory and the temporary worktree are left as documented

## 4. Skill entry point

- [x] 4.1 Write `skills/openspec-parkidea/SKILL.md` with frontmatter `name: openspec-parkidea`, a third-person `description` stating what the skill does and when to use it, and `disable-model-invocation: true`; keep the body to the core rules with an index pointing to `references/idea-format.md` and `references/park-flow.md`, one level deep; verify the frontmatter parses as YAML and every referenced file exists
- [ ] 4.2 Verify the skill against Claude's skill authoring best practices by scoring it with the `skill-audit` skill and resolving every finding that conflicts with the confirmed design

## 5. Integration check

- [ ] 5.1 Verify `npx skills add` discovers `openspec-parkidea` from a local checkout of this branch
- [ ] 5.2 Park a sample idea end to end with the installed skill in a scratch project and verify the resulting idea file matches `references/idea-format.md` and passes as the description input to `openspec-propose` without manual edits

## Workflow follow-up

- Archive the change after review; the `create-pr` lifecycle action then opens the pull request.
