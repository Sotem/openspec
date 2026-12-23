# Idea format

The idea format is never stored in this skill. It is read from the installed OpenSpec CLI each time an idea is parked, so new ideas always match the project's current proposal format.

## Resolve the schema

Read `schema:` from `openspec/config.yaml` (or `openspec/config.yml`) at the project root. If neither file exists or the key is missing, use `spec-driven`.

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
