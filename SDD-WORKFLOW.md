---
template_version: 32.0.0
---

# SDD Workflow

How work moves through a project built from this template: the roles, the artifacts, and two flows. Flow 1 is the standard path; Flow 2 adds in-branch re-planning and rework.

## Roles

- **Human** — drives every phase transition; plans, verifies manually, directs merges.
- **Planner** (`.ai/agents/planner.md`) — evolves strategy on base, plans and chambers increments, audits completed branch work, resolves rework, and runs checkpoint merges.
- **Coder** (`.ai/agents/coder.md`) — implements against `PLAN.md` and the specs on the branch, treating strategy artifacts as read-only, then writes `INSPECTION.md`.

## Artifacts and Lifecycles

**Strategy artifacts** — `PLAN.md`, everything under `project/`, and the template-owned files and regions listed in [`.ai/skills/internal/graft.md`](.ai/skills/internal/graft.md): `.ai/`, `.github/copilot-instructions.md`, the template's agent and skill routing stubs under `.claude/`, `.github/`, and `.opencode/`, `AGENTS.md`, `CLAUDE.md`, and `SDD-WORKFLOW.md`. On feature branches, only commits by `planner` or `planner-subagent` write them; the Coder never does.

Every artifact is template-owned (a graft renews it) or project-owned (a graft never touches it). A split file marks the seam with one boundary line: everything up to and including it is the template's, everything below it the project's. Both halves bind equally.

- **Governing files** (`CONSTITUTION.md`, `CONVENTIONS.md`, `ROADMAP.md`, `ARCHITECTURE.md`, `project/adr/`): evolved continuously with understanding. `ARCHITECTURE.md` is backed by ADRs (`manage-adr`). `ROADMAP.md` is pruned as ambition changes: the Planner prunes delivered topics at checkpoint merge and abandoned topics on sight.
- **Living domain specifications** (`project/specs/<domain>.md`): one file per core domain, describing how the domain behaves now, with no palimpsest. Modified on the feature branch during planning and rework.
- **Planning scope** — base planning has whole-project authority. Branch planning is increment-scoped: leave base consistent without the branch. Anything mergeable without the increment defaults to base; carry it on the branch only on a certain, uncontended merge.
- **Branch-ephemeral files** (`PLAN.md`, root `INSPECTION.md`, root `BLOCKED.md`): created on a feature branch to drive, verify, or halt one increment; `PLAN.md` and `INSPECTION.md` are deleted at merge, and `BLOCKED.md` when a resolution lands as the next baseline.
- **Merge archive** (`CHANGELOG.md` and git history): each merge lands as one squash commit whose message carries the increment's durable narrative, plus one `CHANGELOG.md` entry. The most recent merged branch is retained for troubleshooting; older ones are deleted.

## Flow 1: Standard Increment (Pass on First Audit)

### 1. Unstructured Discovery & Strategy Updates (Base)

The human and **Planner** explore ideas openly. Whole-project changes to governing files (ADRs via `manage-adr`) are committed by the Planner directly on base.

### 2. Chambering the Increment (Feature Branch Created)

To **chamber** an increment is to load it onto a feature branch — scoped and ready to implement. When the human and Planner agree on the next deterministic increment:

1. The Planner creates a feature branch, or adopts one started early for branch planning.
2. On the branch, the Planner edits `project/specs/` to describe the desired behavior, bounded tightly enough to execute cleanly without model confusion or hard-to-isolate bugs.
3. The Planner writes `PLAN.md`: the implementation steps that bring the codebase into alignment with the updated specifications.
4. The Planner refines both over draft commits as needed; chambering is the final planning commit handing the branch to the Coder.

### 3. Autonomous Implementation (Coder)

The human starts a fresh **Coder** session on the feature branch.

1. The Coder reads `PLAN.md`, the updated specs, and the governing files (`CONSTITUTION.md`, `CONVENTIONS.md`, `ARCHITECTURE.md`).
2. Never modifying strategy artifacts, the Coder implements and verifies iteratively until `PLAN.md` and `project/specs/` are satisfied, then commits; project-owned files in `.claude/`, `.github/`, and `.opencode/` remain available for implementation.
3. The Coder writes root `INSPECTION.md` fresh, per `.ai/agents/coder.md`, commits it, and hands control back to the human.

### 4. Audit & Human Verification (Planner + Human)

The Planner delegates the adversarial audit by default to a fresh `planner-subagent` using [`.ai/skills/internal/audit-increment.md`](.ai/skills/internal/audit-increment.md). The human runs the checks in `INSPECTION.md` and the targeted manual tests returned with the audit. The Planner decides the verdict with the human:

1. The audit verifies the hard gate across the full branch: every commit touching strategy artifacts is a planning commit authored by `planner` or `planner-subagent`.
2. It diffs the Coder's work since the latest `planner` baseline commit and audits the implementation and `INSPECTION.md` against the current `PLAN.md`, `project/specs/`, and `CONSTITUTION.md`, `CONVENTIONS.md`, and `ARCHITECTURE.md`.
3. It reports a **Pass** recommendation or evidence-backed rework findings, triages durable knowledge that planning needs and will need again, and supplies targeted manual test instructions for risky edges.
4. On rework, the Planner resolves the findings with the human in-branch per Flow 2. On a pass, the Planner routes agreed durable findings into planning artifacts before merging.
5. At a human-called checkpoint and agreed pass, the Planner follows [`.ai/skills/internal/checkpoint-merge.md`](.ai/skills/internal/checkpoint-merge.md) to prune delivered roadmap topics, generate `CHANGELOG.md` and present all delivered branch changes for final review, delete `PLAN.md` and `INSPECTION.md` on the feature branch, squash-merge to base, and prune previously merged branches.

## Flow 2: Increment with Rework (Including Substantive `project/` Changes)

Steps 1–3 are Flow 1's. The human's manual verification, alongside the audit, shows the increment cannot merge as-is: a spec needs substantive refinement, an architectural constraint or convention needs adjustment, or the remaining delta needs re-scoping.

### 4. In-Branch Rework Planning (Planner + Human)

The Planner resolves the audit or human-verification findings in the existing branch context:

1. **`project/` updates** per Planning scope, with the human's agreement, removing clauses the rework abandons.
2. **Plan rewrite**: following `.ai/agents/planner.md`, the Planner reads the previous `INSPECTION.md`, leads the first response with a summary of all acceptable changes from it, then rewrites `PLAN.md` to contain only the remaining work to be done.
3. The Planner deletes `INSPECTION.md` before committing these strategy artifacts on the feature branch as the next baseline.

### 5. Rework Pass and Re-Audit (Coder, then Planner)

1. Each rework pass runs in a fresh **Coder** session. The Coder runs Flow 1 step 3 unchanged — it need not know this is a rework — and writes `INSPECTION.md` for its work since the latest `planner` baseline commit.
2. The Planner delegates another audit per Flow 1 step 4. Steps 4–5 repeat until a pass and successful manual verification.

## Coder Blocked Halt

Working autonomously, the Coder may report **BLOCKED** rather than guess, per its protocol in `.ai/agents/coder.md`; the report is written to root `BLOCKED.md`, sibling of `PLAN.md`. This file is the only valid early yield for human attention. On a BLOCKED report, the human routes it to the **Planner** for resolution using Flow 2, Step 4.

When the block is a gap in a governing artifact, the report carries the problem's shape and may carry a proposed amendment, drafted by the Coder from the clearest view of its specific shape. The Planner extracts that ground truth, then shapes the ratified amendment with the human against the big picture the Coder does not hold. The resolution lands in the planning artifacts on the branch: a clarified or re-scoped spec, an adjusted governing file, or a rewritten `PLAN.md`; the Planner removes any clauses the resolution abandons from `project/specs/`, commits the resolution as the next baseline, and deletes `BLOCKED.md`. The branch then returns to a fresh Coder session to complete the remaining work and write `INSPECTION.md` for its work since the baseline.

No `INSPECTION.md` is produced for halted work; partial work stands as committed and is inspectable. A halt after exhausting doable work is a successful overnight outcome, not a failure. A gap the remaining work does not depend on is not a halt: the Coder records it in `INSPECTION.md` as a planning-relevant observation for the Planner's triage.

## Delegation

Either role may delegate bounded work by following the protocol in [`.ai/skills/internal/subagent.md`](.ai/skills/internal/subagent.md). Harness front matter such as model, tools, and context control is project-supplied; an agent file a project creates under `.claude/`, `.github/`, or `.opencode/` is project content a graft never touches ([`.ai/skills/internal/graft.md`](.ai/skills/internal/graft.md)).

## Grafting and Versioning

Grafting template updates into a project: [`.ai/skills/internal/graft.md`](.ai/skills/internal/graft.md). The release tiers and history are in `TEMPLATE-CHANGELOG.md`.

<!-- GRAFT BOUNDARY: template-owned above, project-owned below. Do not edit or remove this line. -->

## Project Workflow Rules

<!-- Add project-specific workflow rules below. Keep them to rules that bind the roles; put the mechanics they name in project-owned files. -->
