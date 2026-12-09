# Adopting SDD on an Existing Codebase

Drop `sdd-template` onto a live repository without halting feature work or reverse-engineering the whole system upfront.

You do not need full specification coverage to start. `project/specs/` begins empty and grows organically at the point of change. Only the behavior you actively touch gets documented; untouched legacy code stays as it is.

> This file lives in the template repository only. Do not copy it into your project.

## 1. Install the scaffold

Choose the path that matches your repository's current AI setup:

### Path A: Clean repository (no existing AI instructions)
1. Copy `.ai/`, `.claude/`, `.github/`, `.opencode/`, `project/`, `AGENTS.md`, `CLAUDE.md`, and `SDD-WORKFLOW.md` into your repository root.
2. Keep your existing `README.md`, `LICENSE`, and `.git/` directory, and leave `project/specs/` empty.
3. Commit the clean scaffold on your base branch.

### Path B: Repository with existing AI files
If you already have `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, or custom agents and skills under `.claude/`, `.github/`, or `.opencode/`, split them into their SDD homes so future template grafts never overwrite your setup:

- **Project laws (`project/CONSTITUTION.md`):** Non-negotiable guardrails and safety rules.
- **Project conventions (`project/CONVENTIONS.md`):** Build, test, and lint commands, directory layouts, and coding standards.
- **System overview (`project/ARCHITECTURE.md`):** High-level architecture and component boundaries.
- **Role and workflow rules:** Agent behavior and delegation rules go below the `GRAFT BOUNDARY` line in `.ai/agents/{planner,coder}.md`, `AGENTS.md`, or `SDD-WORKFLOW.md`.
- **Custom agents and skills:** Existing files under `.claude/`, `.github/`, and `.opencode/` stay intact as project content. Rename or merge any that collide with template names (`planner`, `coder`, `commit`, `manage-adr`, `manage-template-files`).

To automate the merge, unpack `sdd-template` into a temporary directory, open a **standard AI agent** session (not `planner` or `coder`) in your repository, and run this prompt:

```text
Inspect this repository for existing AI instructions and capabilities (AGENTS.md, CLAUDE.md, .github/copilot-instructions.md, and any files under .claude/, .github/, and .opencode/).

Read the sdd-template files at <PATH_TO_TEMPLATE>, including SDD-WORKFLOW.md and .ai/skills/internal/graft.md, to understand the scaffold layout and ownership boundaries. Then:

1. Copy the template scaffold into this repository without overwriting README.md, LICENSE, or .git/, and leave project/specs/ empty.
2. Migrate existing project rules, commands, and architecture notes into project/CONSTITUTION.md, project/CONVENTIONS.md, and project/ARCHITECTURE.md below their GRAFT BOUNDARY lines.
3. Migrate any role-specific or workflow instructions into the ## Project Customizations or ## Project Workflow Rules sections below the GRAFT BOUNDARY lines in AGENTS.md, SDD-WORKFLOW.md, or .ai/agents/{planner,coder}.md.
4. Keep existing project-owned agents and skills under .claude/, .github/, and .opencode/ intact. If any file path collides with template-owned stubs (planner, coder, commit, manage-adr, manage-template-files), flag it instead of overwriting it.
5. Replace CLAUDE.md and .github/copilot-instructions.md with the template's routing stubs once their content has been migrated.
6. Stage all changes without committing, and report where each existing rule or capability landed alongside any collisions that need review.
```