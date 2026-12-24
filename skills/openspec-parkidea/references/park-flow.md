# Park flow

One run parks one idea or a batch of several on one short-lived branch, in one temporary worktree, with one pull request. The session's own working directory is never changed: run git with `-C <path>` and run `gh` in a subshell.

## Variables

- `<slug>`, `<summary>`, `<batchSlug>`, `<batchSummary>`: as chosen in [idea-format.md](idea-format.md).
- `<repoRoot>`: the main repository root, also when the session runs inside a worktree: the parent directory of `git rev-parse --path-format=absolute --git-common-dir`.
- `<defaultBranch>`: `git symbolic-ref --short refs/remotes/origin/HEAD` without its `origin/` prefix. If that fails, the `HEAD branch:` value of `git remote show origin`.
- `<branch>`: `idea/<slug>` for a single idea, `idea/<batchSlug>` for several.
- `<worktree>`: `<repoRoot>/worktrees/<branch>`.
- `<title>`: `idea: <summary>` for a single idea, `idea: <batchSummary>` for several.

## Steps

Copy this checklist and tick each step:

```
- [ ] 1. Fetch the default branch
- [ ] 2. Stop on an existing branch, duplicate slug or existing idea file
- [ ] 3. Create the branch in a temporary worktree
- [ ] 4. Write the idea file (per idea)
- [ ] 5. Commit the idea (per idea)
- [ ] 6. Push
- [ ] 7. Open the pull request
- [ ] 8. Remove the temporary worktree
- [ ] 9. Delete the local branch
```

1. Fetch the default branch:
   ```bash
   git -C <repoRoot> fetch origin <defaultBranch>
   ```

2. Stop and report, before creating anything, if `<branch>` exists locally or on `origin`:
   ```bash
   git -C <repoRoot> show-ref --verify --quiet refs/heads/<branch>        # exit 0: exists locally
   git -C <repoRoot> ls-remote --exit-code --heads origin refs/heads/<branch>  # exit 0: exists on origin, exit 2: absent
   ```
   Any other exit code means the check itself failed: handle it as in [On failure](#on-failure).

   Also stop and report, before creating anything, if two ideas in the input share a `<slug>`, or if any idea's file already exists on the default branch:
   ```bash
   git -C <repoRoot> cat-file -e origin/<defaultBranch>:openspec/ideas/<slug>.md 2>/dev/null  # exit 0: exists, non-zero: absent
   ```
   Step 1 fetched `origin/<defaultBranch>`, so a non-zero exit here means the file is absent. Run it once per idea and name every idea that collides.

3. Create the branch from the default branch in the temporary worktree, without an upstream:
   ```bash
   git -C <repoRoot> worktree add --no-track -b <branch> <worktree> origin/<defaultBranch>
   ```
   `--no-track` is required: from a remote-tracking branch, git otherwise sets `origin/<defaultBranch>` as upstream.

Steps 4 and 5 run once per idea, in input order, so each commit holds exactly one idea file. Steps 6 to 9 run once, after the last commit.

4. Write the idea file to `<worktree>/openspec/ideas/<slug>.md` following [idea-format.md](idea-format.md).

5. Commit the idea with its title only, no body and no footer. Commit signing follows the user's git configuration; never bypass it.
   ```bash
   git -C <worktree> add openspec/ideas/<slug>.md
   git -C <worktree> commit -m "idea: <summary>"
   ```

6. Push and set the upstream to the idea branch:
   ```bash
   git -C <worktree> push -u origin <branch>
   ```

7. Open the pull request to the default branch with `<title>` and no body:
   ```bash
   (cd <worktree> && gh pr create --base <defaultBranch> --head <branch> --title "<title>" --body "")
   ```
   This is the only provider-specific step. Do not add labels or enable auto-merge; deleting the branch after merge is a provider setting.

8. Remove the temporary worktree:
   ```bash
   git -C <repoRoot> worktree remove <worktree>
   ```

9. Delete the local branch; the pushed branch carries the pull request, and a leftover local branch would stop a later park with the same branch name at step 2:
   ```bash
   git -C <repoRoot> branch -D <branch>
   ```

Report the pull request URL to the user.

## On failure

Stop at the failing step and report which step failed, its error, and what already exists (branch, worktree, remote branch, pull request). Do not retry with another slug or clean up without asking.

If steps 4 or 5 fail for an idea in a batch, stop at that idea: do not skip it or continue with the next one. Nothing is pushed before the last commit, so report the failing idea and its error, the ideas already committed, and that the worktree and local branch exist with nothing on `origin`.
