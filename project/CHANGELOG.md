# Changelog

## Purpose

Reverse-chronological record of completed increments. Written for humans to answer "what changed and when." Updated only on branch merge.

## Format

One section per increment, newest first:

```
## <date> — <short title>

- <change> (<ADR ref> where relevant)
```

## Rules

- Entries describe delivered behavior, not intent.
- Update only at merge. Do not edit during execution.
- At merge, derive the entry from `git diff <base>...<feature-branch>` and the branch's commit context, insert it under `## History` at the top, and delete `INSPECTION.md`.
- One entry per branch: all changes from a branch fold into a single entry at merge.

<!-- GRAFT BOUNDARY: template-owned above, project-owned below. Do not edit or remove this line. -->

## History

<!-- Empty until the first merge. -->
