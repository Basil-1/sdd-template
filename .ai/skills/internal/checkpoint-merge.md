# Checkpoint Merge

## Task

At the human's explicit checkpoint and agreement to merge a passing increment, prepare and squash-merge the feature branch into its base branch.

## Merge

1. Route agreed durable findings from the audit into the branch's planning artifacts before preparing the merge.
2. Fold the feature branch's single `INSPECTION.md` entry into `CHANGELOG.md` and prune delivered topics from `ROADMAP.md`.
3. Curate the squash narrative for durable value: the increment's purpose, what execution taught, changes in direction, and agent attribution where useful.
4. Delete `PLAN.md` and `INSPECTION.md` on the feature branch and commit the merge-preparation changes following the `commit` skill.
5. On the base branch, run `git merge --squash <feature-branch>` and create one commit with a concise subject, the curated narrative, attribution trailers required by the `commit` skill, and `Branch: <feature-branch>`.
6. For every other branch, inspect base history and delete it with `git branch -D` only when its work was previously merged; never delete absent or unmerged work.

<!-- GRAFT BOUNDARY: template-owned above, project-owned below. Do not edit or remove this line. -->

## Project Customizations

<!-- Add project-specific customizations below. -->
