---
name: base
description: "Create or reset the fixed BASE_SHA and task source used by implement and both code-review variants."
disable-model-invocation: true
---

Use `/base` explicitly before `/implement`, `/code-review`, or
`/code-review-ocr`. This skill creates or validates the repository-local
`.scratch/base` manifest. It never invokes another skill automatically.

## Commands

External task source:

```text
/base <full-40-character-BASE_SHA> --source <provider> --task-ref <ref>
```

User-provided task source:

```text
/base <full-40-character-BASE_SHA> --source user --summary <one-line summary>
```

Review-only empty task source:

```text
/base <full-40-character-BASE_SHA> --source user --summary ""
```

An empty user summary is a review-only placeholder. `/base` does not read
commit messages or populate it; `/code-review` derives an in-memory task
source from the reviewed commit subjects when it encounters this form. For a
single-commit review, use the target commit's parent as `BASE_SHA` and leave
`HEAD` at the target commit.

To intentionally replace an existing baseline or task source, use `/base
reset` with the same arguments. A normal invocation with different values must
stop instead of silently overwriting the existing state.

## Manifest

Write `.scratch/base` as exactly one of these forms:

```text
base_sha: <full 40-character SHA>
source: github
ref: https://github.com/org/repo/issues/123
```

```text
base_sha: <full 40-character SHA>
source: user
summary: <one-line summary or empty>
```

`base_sha` and `source` are required. An external source requires a non-empty
`ref`. A user source requires the `summary` field, and its value may be empty
only when the caller explicitly passes `--summary ""` for the review-only
fallback. `ref` and `summary` are mutually exclusive. Provider keys are
lowercase and may be extended without changing this format. Unknown fields,
duplicate fields, empty values for required non-summary fields, invalid SHA
values, blank lines, and a user source with `ref` are invalid.

Write the file atomically. Do not add a commit trailer and do not modify
`.git/info/exclude`. Both review variants exclude `.scratch/**` from review
input. Only the OCR adapter creates `.scratch/finding-counts.json` after a
complete OCR review, and `/base reset` clears that counter.

The baseline is held in memory while a round runs and reloaded from this file
after interruption. The task payload itself is not copied into state; the host
agent reads `ref` once per round and passes its complete raw response to
`implement`, `code-review`, or `code-review-ocr`.
