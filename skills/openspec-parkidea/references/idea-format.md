# Idea format

The idea format is never stored in this skill. It is read from the installed OpenSpec CLI each time an idea is parked, so new ideas always match the project's current proposal format.

## Resolve the schema

If the working tree the session runs in (`git rev-parse --show-toplevel`) has no `openspec/` directory, stop and report that the project does not use OpenSpec. Never create `openspec/` as a side effect.

Read `schema:` from `openspec/config.yaml` (or `openspec/config.yml`) in the working tree the session runs in (`git rev-parse --show-toplevel`). If neither file exists or the key is missing, use `spec-driven`.

## Read the template

```bash
openspec templates --schema <schema> --json
```

The `proposal.path` field is the absolute path of the proposal template. Read that file: its headings, in order, are the idea's proposal sections, and its comments describe what each section holds.

## Read the instruction

```bash
openspec schema which <schema> --json
```

The `path` field is the schema directory. Read `<path>/schema.yaml` and take the `instruction` of the artifact whose `id` is `proposal`. Follow it when writing the proposal sections of the idea, including its research steps for capabilities.

The command prints an "experimental" note on stderr; stdout stays valid JSON.

Do not use `openspec instructions proposal`: it fails when the project has no change.

## Schema without a proposal

Stop and report, without creating a branch or file, when either read finds no proposal:
- the `openspec templates` output has no `proposal` entry, or
- `<path>/schema.yaml` has no artifact with `id: proposal`.

Name the schema in the report. Ideas follow the proposal format, so they cannot be parked for that schema.

## Idea file

Path: `openspec/ideas/<slug>.md`.

Names:
- `<slug>`: kebab-cased summary name of the idea, for example `offline-sync`.
- `<summary>`: one-sentence summary of the idea, used in its commit title and, for a single idea, the pull request title.

When the input holds several ideas, each idea keeps its own `<slug>`, `<summary>` and file, and the batch gets two more names:
- `<batchSummary>`: one-sentence summary covering all ideas of the batch, used in the pull request title.
- `<batchSlug>`: kebab-cased form of `<batchSummary>`, used in the branch name.

Every `<slug>` must be unique within the input, and no idea may be parked whose `openspec/ideas/<slug>.md` already exists on the default branch. Both rules apply to a single idea and to a batch, and are checked before any branch or file is created: [park-flow.md](park-flow.md), step 2.

Layout:

```markdown
---
origin: <change-name>
openspec: <version>
---
# <Idea title>

<proposal sections>

## Open questions

<unresolved questions, one bullet each>

## Context

<explore reasoning that produced the idea>
```

Frontmatter holds exactly two keys:
- `origin`: the name of the change the idea came from, or `none` when the session was not about a change.
- `openspec`: the output of `openspec --version`.

Proposal sections: every heading of the template below its top-level `#` title, in template order and at the same heading level. Replace the template's title with `# <Idea title>`. Replace each template comment with content written per the instruction; write `None` under a heading that has nothing to list.

Open questions: what must be resolved before the idea can become a proposal. Leave the section empty when nothing is open: an empty section marks a finished idea, otherwise the idea is raw.

Context: the reasoning, findings and rejected alternatives from the session that produced the idea, so a later explore does not start from scratch.
