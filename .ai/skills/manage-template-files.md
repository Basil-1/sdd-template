---
name: manage-template-files
description: Safely edits template files and manages AI capability stubs, preserving ownership boundaries and vendor alignment. Use before changing AGENTS.md, SDD-WORKFLOW.md, CONSTITUTION.md, CONVENTIONS.md, ARCHITECTURE.md, ROADMAP.md, CHANGELOG.md, project/adr/README.md, .ai/skills/internal/graft.md, .ai/skills/internal/subagent.md, .ai/skills/internal/audit-increment.md, .ai/skills/internal/checkpoint-merge.md, .ai/agents/coder.md, .ai/agents/planner.md, .ai/skills/commit.md, .ai/skills/manage-adr.md, or .ai/skills/manage-template-files.md.
---

# manage-template-files

## Scope

Use this skill before editing the contents of any file shipped by this template. It governs authoring and maintenance, not grafting template updates; follow `.ai/skills/internal/graft.md` for a graft.

Agent and skill behavior lives only in `.ai/`; vendor files route to it without duplicating behavior.

- A global skill lives in `.ai/skills/*.md` and is exposed through matching vendor skill stubs; an internal skill lives in `.ai/skills/internal/*.md` and is read by path only when an agent explicitly routes to it.
- Projects may add project-owned internal skills under `.ai/skills/internal/`.

## Editing

1. Check `SDD-WORKFLOW.md` for authority, role constraints, and specific rules.
2. Check `.ai/skills/internal/graft.md` to determine if the target file is wholesale, split, or project content.
3. In a split file, the `GRAFT BOUNDARY` line belongs to the template-owned region; text below it belongs to the project. Above that line, as well as in wholesale files, do not edit template-owned text in a project as this will complicate future grafting and risk degrading the SDD workflow.
4. The agent changes only what the request requires and edits another file only when the request names it or leaving it unchanged would make the result incomplete or inconsistent.

## Capability Management

- Edit `.ai/` when capability behavior changes, and refresh matching stubs in all three vendor folders whenever an agent or global skill is added, renamed, or removed; do not create stubs for internal skills.
- Verify each stub routes to the correct core file and carries its harness-required frontmatter; skill stubs copy the core `name` and `description`, while agent stub descriptions align with the core Purpose.
- Keep OpenCode stubs in V2 syntax and align the Coder stub's `permissions` with its read-only constraints; other stubs remain prose-only.
- Use one global skill identifier across the `.ai/skills/` filename, core frontmatter `name`, and vendor skill directory and stub `name`: lowercase kebab-case of letters, digits, and single hyphens, beginning and ending with a letter or digit, and no more than 64 characters.
- Keep every template-delivered `.ai/` agent and skill file split at its `GRAFT BOUNDARY` and ending with `## Project Customizations`; `SDD-WORKFLOW.md` carries the boundary and ends with `## Project Workflow Rules`, with project behavior below the boundary preserved by grafts.
- If project customization text contradicts template-owned text in a `.ai/` file or the workflow's project-owned tail, name the conflict and offer wording that serves the intent within the design, then follow the human's decision.
- Keep `.ai/skills/internal/subagent.md` aligned with `CONSTITUTION.md` and `CONVENTIONS.md`, and each role's subagent addendum aligned with that agent's `## Constraints`.

## Writing

- Add prose only when it changes an action, decision, boundary, or check; state each rule once in the owning file and link to that source elsewhere.
- Do not repeat messages, especially as a positive/negative pair or add counterexamples to restate.
- Write each rule as one sentence: who acts, what they do, and the reason or consequence in the same sentence.
- List halt and check conditions as bullets, each testable.
- Define a term where it first appears and reuse it unchanged.
- Give a default, with one escape clause if needed.
- Use "If X, then Y" for conditions.
- Number steps only when order matters, and name the output of each step.
- Include an exception only when it changes the required action; name the condition in the same sentence.

## Verification

1. When adding, renaming, or removing an agent or global skill, update its matching vendor stubs and report the changed files.
2. Verify each stub's path, frontmatter, and identifier against its core file, including the Coder's OpenCode permissions, and report any mismatch.
3. Check that edits preserve split-file boundaries and stay within the requested scope; report unresolved ambiguity instead of claiming completion.

<!-- GRAFT BOUNDARY: template-owned above, project-owned below. Do not edit or remove this line. -->

## Project Customizations

<!-- Add project-specific customizations below. -->
