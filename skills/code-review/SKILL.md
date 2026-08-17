---
name: code-review
description: "Review the /base-to-HEAD range along Standards and Spec axes."
---

Review only a Git range. The fixed point comes from `.scratch/base`; do not ask
for a moving `HEAD~N` ref and do not use workspace or single-commit review for
this skill. This is the stable two-axis review; the OCR workflow is available
through `/code-review-ocr`.

## Preconditions

1. Require `.scratch/base` to exist and be non-empty. Do not create it or call
   `/base` automatically. `/base` owns manifest creation; this review owns
   strict format validation.
2. Read the fixed `base_sha`, `source`, and source value needed for this review.
3. Load the task source once at the start of the review. External `source/ref`
   values are read through the host integration; `source: user` uses a
   non-empty `summary`. When `source: user` has an explicitly empty `summary`,
   defer task-source construction until the commit list is captured in step 5,
   then construct it from the commit subjects. Do not use a cache or substitute
   a summary when an external source fails. Keep the effective payload in
   memory only; do not write it to repository state, commits, or extra logs.
4. If the task source cannot be read, is not serialisable, or exceeds the
   available context, stop and return `needs_human` before starting either
   review axis.

## Range review

1. Resolve `from` from `.scratch/base:base_sha` and resolve `to` to the current
   `HEAD` unless the caller explicitly supplies a commit ref for the current
   head. Convert both to full commit SHAs before starting the review.
2. Require `from` to be an ancestor of `to`. A bad range stops the review.
3. Exclude `.scratch/**` from the review input automatically.
4. If the range is empty after that exclusion, stop and return `needs_human`
   without starting either review axis.
5. Capture `git diff from...to` once and `git log from..to --oneline` once.
   Pass the resulting diff command and commit list unchanged to both review
   axes.

## Task source

The task source loaded from `.scratch/base`, or constructed from the captured
commit subjects for the empty-summary case, is the Spec input. Do not search
for another issue, ask for a second fixed point, or replace a complete external
payload with a summary.

For an external source, preserve the complete provider payload in memory:

```text
<task-source>
source: github
ref: https://github.com/org/repo/issues/123

content:
<complete provider payload>
</task-source>
```

For a user-provided source, use the saved summary:

```text
<task-source>
source: user
summary: <one-line summary>
</task-source>
```

For a user-provided source with an explicitly empty summary, keep the manifest
unchanged and construct the task source in memory from the subject portion of
each line in the captured `git log from..to --oneline` output, preserving that
output order:

```text
<task-source>
source: user
summary:
commit_subjects:
<subject line 1>
<subject line 2>
...
</task-source>
```

This fallback reads commit subjects only after the fixed range is resolved. It
does not write them back to `.scratch/base`.

## Standards source

Anything in the repo that documents how code should be written, such as
`CODING_STANDARDS.md` or `CONTRIBUTING.md`, is a standards source.

On top of whatever the repo documents, the Standards axis always carries the
smell baseline below, a fixed set of Fowler code smells from _Refactoring_,
chapter 3. Two rules bind it:

- The repo overrides. A documented repo standard always wins; where it endorses
  something the baseline would flag, suppress the smell.
- Always a judgement call. Each smell is a labelled heuristic, never a hard
  violation. Skip anything tooling already enforces.

Each smell reads what it is, followed by how to fix it:

- **Mysterious Name**: a function, variable, or type whose name does not reveal
  what it does or holds. Rename it; if no honest name comes, the design is
  unclear.
- **Duplicated Code**: the same logic shape appears in more than one hunk or
  file in the change. Extract the shared shape and call it from both.
- **Feature Envy**: a method reaches into another object's data more than its
  own. Move the method onto the data it envies.
- **Data Clumps**: the same few fields or parameters keep travelling together.
  Bundle them into one type and pass that.
- **Primitive Obsession**: a primitive or string stands in for a domain concept
  that deserves its own type. Give the concept its own small type.
- **Repeated Switches**: the same `switch` or `if` cascade on the same type
  recurs across the change. Replace it with polymorphism, or one map both sites
  share.
- **Shotgun Surgery**: one logical change forces scattered edits across many
  files in the diff. Gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated
  reasons. Split it so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks are added for
  needs the spec does not have. Delete them; inline back until a real need
  shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller should not
  depend on. Hide the walk behind one method on the first object.
- **Middle Man**: a class or function mostly delegates onward. Cut it and call
  the real target directly.
- **Refused Bequest**: a subclass or implementer ignores or overrides most of
  what it inherits. Drop the inheritance and use composition.

## Run both axes

Run the Standards and Spec reviews in parallel sub-agents so their contexts stay
independent.

The Standards sub-agent receives:

- the full diff command and commit list;
- every standards-source file found;
- the smell baseline above.

Its brief is: report, per file or hunk where relevant, every place the diff
violates a documented standard, citing the standard file and rule, plus any
baseline smell. Distinguish hard documented-standard breaches from judgement
calls. A documented repo standard overrides the baseline. Skip anything tooling
enforces. Keep the report under 400 words.

The Spec sub-agent receives:

- the full diff command and commit list;
- the effective task source loaded from `.scratch/base`, or constructed from
  the captured commit subjects when the user summary is empty.

Its brief is: report requirements the task source asked for that are missing or
partial, behaviour in the diff that was not asked for, and requirements that
look implemented but where the implementation looks wrong. Quote the relevant
task-source line for each finding. Keep the report under 400 words.

## Aggregate

Present the two reports under `## Standards` and `## Spec` headings, verbatim or
lightly cleaned. Do not merge or rerank findings; the two axes stay separate.

End with one line containing the total findings per axis and the worst issue
within each axis, if any. Do not pick a single winner across axes.
