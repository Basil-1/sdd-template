---
name: manage-template-files
description: Safely edits split files shipped by this template, preserving ownership boundaries and following its writing style. Use before changing SDD-WORKFLOW.md, CONSTITUTION.md, CONVENTIONS.md, ARCHITECTURE.md, ROADMAP.md, CHANGELOG.md, project/adr/README.md, .ai/SUBAGENT.md, .ai/agents/coder.md, .ai/agents/planner.md, .ai/agents/reviewer.md, .ai/skills/commit.md, .ai/skills/manage-adr.md, .ai/skills/manage-ai-capabilities.md, or .ai/skills/manage-template-files.md.
---

# manage-template-files

## Scope

Use this skill before editing the contents of any file shipped by this template. It governs authoring and maintenance, not grafting template updates; follow `GRAFT.md` for a graft.

## Editing

1. Check `SDD-WORKFLOW.md` for authority, role constraints, and specific rules.
2. Check `GRAFT.md` to determine if the target file is wholesale, split, or project content.
3. In a split file, the `GRAFT BOUNDARY` line belongs to the template-owned region; text below it belongs to the project. Above that line, as well as in wholesale files, do not edit template-owned text in a project as this will complicate future grafting and risk degrading the SDD workflow.
4. Make the smallest change that satisfies the request. Content outside the requested region stays unchanged.

## Writing

- State each rule once, in the place that owns it, then stop. Do not repeat it as a positive/negative pair or add counterexamples that restate it.
- Link to a source rather than copying it elsewhere.
- Write each rule as one sentence: who acts, what they do, and the reason or consequence in the same sentence.
- List halt and check conditions as bullets, each testable.
- Define a term where it first appears and reuse it unchanged.
- Give a default, with one escape clause if needed.
- Use "If X, then Y" for conditions.
- Number steps only when order matters, and name the output of each step.
- Include an exception only when it changes the required action; name the condition in the same sentence.

## Verification

Report the files and regions changed, and whether the boundary and scope checks passed. Report any unresolved ambiguity instead of claiming the edit is complete.

<!-- GRAFT BOUNDARY: template-owned above, project-owned below. Do not edit or remove this line. -->

## Project Customizations

<!-- Add project-specific customizations below. -->
