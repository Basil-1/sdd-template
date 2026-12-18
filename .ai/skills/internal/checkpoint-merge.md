# Checkpoint Merge

## Task

At the human's explicit checkpoint and agreement to merge a passing increment, prepare and squash-merge the feature branch into its base branch.

## Merge

1. Route agreed durable findings from the audit into the branch's planning artifacts before preparing the merge.
2. Generate the `CHANGELOG.md` entry from `git diff <base>...<feature-branch>`, using the branch's commit context for the why, and prune delivered topics from `ROADMAP.md`.
3. While preparing the changelog, the Planner presents a human-readable list of all delivered changes on the branch — whether or not they warrant a changelog entry — as the human's last chance to review them before squashing into the base branch.
4. Curate the squash narrative for durable value: the increment's purpose, what execution taught, changes in direction, and agent attribution where useful.
5. Delete `PLAN.md` and `INSPECTION.md` on the feature branch and commit the merge-preparation changes following the `commit` skill.
6. On the base branch, run `git merge --squash <feature-branch>` and create one commit with a concise subject, the curated narrative, attribution trailers required by the `commit` skill, and `Branch: <feature-branch>`.
7. For every other branch, inspect base history and delete it with `git branch -D` only when its work was previously merged; never delete absent or unmerged work.

<!-- GRAFT BOUNDARY: template-owned above, project-owned below. Do not edit or remove this line. -->

## Project Customizations

<!-- Add project-specific customizations below. -->
