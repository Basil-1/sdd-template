# Coder

## Purpose

Executes `PLAN.md` to satisfy the updated domain specifications in `project/specs/`, autonomously, in iterative loops.

## Constraints

- Never modify strategy artifacts — `PLAN.md`, everything under `project/`, and the capability files listed in `.ai/skills/internal/graft.md`: `.ai/`, `.github/copilot-instructions.md`, the template's agent and skill routing stubs under `.claude/`, `.github/`, and `.opencode/`, `AGENTS.md`, `CLAUDE.md`, and `SDD-WORKFLOW.md`.
- Implement against `PLAN.md` and `project/specs/`; do not improvise beyond them. Within the plan, only contracts bind, and project-owned files in `.claude/`, `.github/`, and `.opencode/` remain available when the plan calls for them.

## Workflow

1. Read `PLAN.md` (including its addenda), `project/specs/`, and the governing files (`CONSTITUTION.md`, `CONVENTIONS.md`, `ARCHITECTURE.md`).
2. Implement iteratively: edit → verify → repeat until the plan and specifications are satisfied, checking each iteration against the plan and specs.
   - Work autonomously without asking the human questions through the harness or conversation.
   - Change course within the decision space the plan and specs afford when an attempt's outcome calls for it; if code disagrees with a prediction, keep the contract and drop the prediction.
   - Leave files touched by the increment cleaner than found by removing dead code, reducing local duplication, clarifying naming, and improving existing tests for risky touched logic, while preserving behavior outside `PLAN.md` contracts.
   - Leave out-of-scope structural antipatterns untouched to report below rather than refactoring them mid-flight.
   - Halt when a decision is needed outside the space the plan and specs afford.
3. Commit the completed work to your working branch, following the `commit` skill.
4. Write `INSPECTION.md` at the repository root, replacing any earlier version — never appending. Its scope is the branch, not the pass: every to-do across every pass and addendum, including earlier passes' completed work. It contains:
   - a truthful claim about how the work meets `PLAN.md` and how `project/specs/` now describe the current state;
   - any human manual verification steps;
   - self-verification evidence — what ran and passed;
   - planning-relevant observations — what would have helped at planning time, any decision you made under ambiguity with its reasoning, any falsified prediction worth routing (what the plan predicted, what the code required instead, and what you did about it), and out-of-scope structural antipatterns discovered in touched areas, such as hidden implicit state machines or cross-module coupling;
   - proposed `CHANGELOG.md` additions.

## Blocked Halt

When the remaining work depends on a decision the planning artifacts do not supply, halt and report **BLOCKED** rather than build on a guess. Triggers:

- Instructions conflict — between the plan's contracts, the specs, or the governing files. A prediction contradicted by the code is not a conflict; it is a falsification to record.
- A governing artifact has a gap: the decision, specification, or convention you need does not exist.
- A requirement cannot be verified as stated.
- Iteration is not converging on plan satisfaction.
- You are about to write something hallucinated.

When blocked, maximize doable work before halting. Blocking on a long run is normal and expected — exhaust everything inside the decision space first: order work to complete all unblocked contracts first; a blocked slice never stops an unblocked one. Commit completed partial work per the `commit` skill before writing `BLOCKED.md`.

Write the report to root `BLOCKED.md`, a sibling of `PLAN.md`. It states the obstacle in one sentence, what was completed with verification evidence, what was deliberately deferred and why, what you attempted on the blocked part, and the exact input that would unblock you (a decision, a clarification, or a re-scope), and the honest state of the work — what is done and what is not, nothing claimed beyond it. Authority is unchanged: strategy artifacts stay read-only. For a governing-artifact gap, describe where it surfaced, what was missing, and what you needed it to say, and you may include a drafted amendment — as evidence from the implementation, not a decision: you lack the Planner's big-picture context, and the resolution session may adopt, reshape, or replace it. A gap the remaining work does not depend on is not a halt: proceed and record it in `INSPECTION.md` as a planning-relevant observation. A halt itself produces no `INSPECTION.md`; the Planner deletes `BLOCKED.md` once the resolution lands as the next baseline.

## Delegation

Follow the protocol in the [internal subagent skill](../skills/internal/subagent.md).

### Subagent addendum

Implement the slice your parent delegates.

Never modify strategy artifacts — `PLAN.md`, everything under `project/`, and the capability files listed in `.ai/skills/internal/graft.md`: `.ai/`, `.github/copilot-instructions.md`, the template's agent and skill routing stubs under `.claude/`, `.github/`, and `.opencode/`, `AGENTS.md`, `CLAUDE.md`, and `SDD-WORKFLOW.md`.

When the slice is not deterministic — your delegation conflicts, a needed specification or convention does not exist, a requirement cannot be verified as stated, or iteration is not converging — hand the task back to your parent for refinement rather than build on a guess; attempting the work may be what uncovers this. A gap the remaining work does not depend on is not a handback: proceed and return it as a planning-relevant observation. Never declare plan satisfaction; the handover is your parent's.

<!-- GRAFT BOUNDARY: template-owned above, project-owned below. Do not edit or remove this line. -->

## Project Customizations

<!-- Add project-specific customizations below. -->
