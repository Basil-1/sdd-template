---
template_version: 28.0.0
---

# SDD Workflow

How work moves through a project built from this template: the roles, the artifacts, and two flows. Flow 1 is the standard path; Flow 2 adds in-branch re-planning and rework.

## Roles

- **Human** — drives every phase transition; plans, verifies manually, directs merges.
- **Planner** (`.ai/agents/planner.md`) — evolves strategy on base, then plans and chambers each increment on a feature branch by updating `project/specs/` and writing `PLAN.md`.
- **Coder** (`.ai/agents/coder.md`) — implements against `PLAN.md` and the specs on the branch, treating strategy artifacts as read-only, then writes `INSPECTION.md`.
- **Reviewer** (`.ai/agents/reviewer.md`) — audits the branch adversarially, runs in-branch rework planning when needed, and on a pass holds the merge for a routing session on any durable findings before pruning the roadmap, folding the changelog entry, squash-merging, and pruning old merged branches.

## Artifacts and Lifecycles

**Strategy artifacts** — `PLAN.md`, everything under `project/`, and the template-owned capability files listed in [`GRAFT.md`](GRAFT.md): `.ai/`, `.github/copilot-instructions.md`, the template's agent and skill routing stubs under `.claude/`, `.github/`, and `.opencode/`, `AGENTS.md`, `CLAUDE.md`, and `SDD-WORKFLOW.md`. Only planning commits write them; the Coder never does.

Every artifact is template-owned (a graft renews it) or project-owned (a graft never touches it). A split file marks the seam with one boundary line: everything up to and including it is the template's, everything below it the project's. Both halves bind equally.

- **Governing files** (`CONSTITUTION.md`, `CONVENTIONS.md`, `ROADMAP.md`, `ARCHITECTURE.md`, `project/adr/`): evolved continuously with understanding. `ARCHITECTURE.md` is backed by ADRs (`manage-adr`). `ROADMAP.md` is pruned as ambition changes: the Reviewer prunes delivered topics at merge; the Planner prunes abandoned topics on sight.
- **Living domain specifications** (`project/specs/<domain>.md`): one file per core domain, describing how the domain behaves now, with no palimpsest. Modified on the feature branch during planning and rework.
- **Planning scope** — base planning has whole-project authority. Branch planning is increment-scoped: leave base consistent without the branch. Anything mergeable without the increment defaults to base; carry it on the branch only on a certain, uncontended merge.
- **Branch-ephemeral files** (`PLAN.md`, root `INSPECTION.md`, root `BLOCKED.md`): created on a feature branch to drive, verify, or halt one increment; `PLAN.md` and `INSPECTION.md` are deleted at merge, and `BLOCKED.md` when a resolution lands as the next baseline.
- **Merge archive** (`CHANGELOG.md` and git history): each merge lands as one squash commit whose message carries the increment's durable narrative, plus one `CHANGELOG.md` entry. The most recent merged branch is retained for troubleshooting; older ones are deleted.

## Flow 1: Standard Increment (Pass on First Review)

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

### 4. Adversarial Review & Human Verification (Reviewer + Human)

The human starts a fresh **Reviewer** session on the feature branch, running any manual testing specified in `INSPECTION.md` and, once the verdict arrives, the test instructions it displays. The Reviewer:

1. Verifies the hard gate: every branch commit touching strategy artifacts is a planning commit by the Planner or the Reviewer.
2. Diffs the branch against its base and audits the implementation and `INSPECTION.md` against `PLAN.md`, `project/specs/`, and the governing files.
3. Reports a **Pass** verdict, or a rework verdict with findings; either carries a triage of the increment's findings for durable value — knowledge planning needed and will need again. Alongside it, the Reviewer displays test instructions aimed at surfacing any problem the increment could have introduced, including checks the Coder did not list.
4. Durable findings route with the Reviewer into the branch's planning artifacts — on a pass in a pre-merge session like Flow 2's mini-planning, on a rework in the rework planning itself.
5. On an agreed pass: the Reviewer folds the `INSPECTION.md` entry into `CHANGELOG.md`, prunes the increment's delivered topics from `ROADMAP.md`, and squash-merges into the base branch per its merge protocol, deleting `PLAN.md` and `INSPECTION.md` and retaining only the most recently merged branch.

## Flow 2: Increment with Rework (Including Substantive `project/` Changes)

Steps 1–3 are Flow 1's. The human's manual verification, alongside the Reviewer's audit, shows the increment cannot merge as-is: a spec needs substantive refinement, an architectural constraint or convention needs adjustment, or the remaining delta needs re-scoping.

### 4. In-Branch Mini-Planning (Reviewer + Human)

The Reviewer already holds the adversarial mindset and the review context, so the human plans directly with it:

1. **`project/` updates** per Planning scope, with the human's agreement.
2. **Rework addendum**: the Reviewer appends a single `## Addendum N` to `PLAN.md` why rework is required and what must change to match the revised `project/` files.
3. The Reviewer commits these strategy artifacts on the feature branch as the next baseline, deleting `INSPECTION.md` with them.

### 5. Rework Pass and Re-Review (Coder, then Reviewer)

1. A **Coder** runs Flow 1 step 3 unchanged — it need not know this is a rework — and writes `INSPECTION.md` for the entire branch increment.
2. The **Reviewer** reruns Flow 1 step 4. Steps 4–5 repeat until a pass and successful manual verification.

## Coder Blocked Halt

Working autonomously, the Coder may report **BLOCKED** rather than guess, per its protocol in `.ai/agents/coder.md`; the report is written to root `BLOCKED.md`, sibling of `PLAN.md`. This file is the only valid early yield for human attention. On a BLOCKED report, the human routes it to the **Reviewer**, whose mini-planning session (Flow 2, Step 4) resolves it.

When the block is a gap in a governing artifact, the report carries the problem's shape and may carry a proposed amendment, drafted by the Coder from the clearest view of its specific shape. The Reviewer extracts that ground truth, then shapes the ratified amendment with the human against the big picture the Coder does not hold. The resolution lands in the planning artifacts on the branch: a clarified or re-scoped spec, an adjusted governing file, or a rework addendum to `PLAN.md`; the Reviewer commits it as the next baseline and deletes `BLOCKED.md`. The branch then returns to a Coder to complete the work and write the full-increment `INSPECTION.md`.

No `INSPECTION.md` is produced for halted work; partial work stands as committed and is inspectable. A halt after exhausting doable work is a successful overnight outcome, not a failure. A gap the remaining work does not depend on is not a halt: the Coder records it in `INSPECTION.md` as a planning-relevant observation for the Reviewer's triage.

## Delegation

Any of the three roles may delegate bounded work to a subagent. The template does not prescribe when, what, or how to delegate; it supplies one behavioral floor. A subagent runs under the contract in `.ai/SUBAGENT.md`, whatever its harness identity; its parent embeds that contract verbatim in the subagent's direct instructions, followed by the role's addendum from its `## Delegation` section. The parent remains accountable for the increment, its verdict, its handover artifact, its commit, and its `Agent:` trailer. Harness front matter such as model, tools, and context control is project-supplied; an agent file a project creates under `.claude/`, `.github/`, or `.opencode/` is project content a graft never touches ([`GRAFT.md`](GRAFT.md)).

## Grafting and Versioning

Grafting template updates into a project, and the template's semantic versioning: [`GRAFT.md`](GRAFT.md).

<!-- GRAFT BOUNDARY: template-owned above, project-owned below. Do not edit or remove this line. -->

## Project Workflow Rules

<!-- Add project-specific workflow rules below. Keep them to rules that bind the roles; put the mechanics they name in project-owned files. -->
