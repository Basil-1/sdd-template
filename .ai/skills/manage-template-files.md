---
name: manage-template-files
description: Safely edits split files shipped by this template, preserving ownership boundaries and following its writing style. Use before changing AGENTS.md, SDD-WORKFLOW.md, CONSTITUTION.md, CONVENTIONS.md, ARCHITECTURE.md, ROADMAP.md, CHANGELOG.md, project/adr/README.md, .ai/skills/internal/subagent.md, .ai/agents/coder.md, .ai/agents/planner.md, .ai/agents/reviewer.md, .ai/skills/commit.md, .ai/skills/manage-adr.md, .ai/skills/manage-ai-capabilities.md, or .ai/skills/manage-template-files.md.
---

# manage-template-files

## Scope

Use this skill before editing the contents of any file shipped by this template. It governs authoring and maintenance, not grafting template updates; follow `GRAFT.md` for a graft.

## Editing

1. Check `SDD-WORKFLOW.md` for authority, role constraints, and specific rules.
2. Check `GRAFT.md` to determine if the target file is wholesale, split, or project content.
3. In a split file, the `GRAFT BOUNDARY` line belongs to the template-owned region; text below it belongs to the project. Above that line, as well as in wholesale files, do not edit template-owned text in a project as this will complicate future grafting and risk degrading the SDD workflow.
4. The agent changes only what the request requires and edits another file only when the request names it or leaving it unchanged would make the result incomplete or inconsistent.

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

Report the files and regions changed, and whether the boundary and scope checks passed. Report any unresolved ambiguity instead of claiming the edit is complete.

<!-- GRAFT BOUNDARY: template-owned above, project-owned below. Do not edit or remove this line. -->

## Project Customizations

<!-- Add project-specific customizations below. -->
