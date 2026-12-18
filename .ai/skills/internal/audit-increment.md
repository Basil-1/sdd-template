# Audit Increment

## Task

Audit one feature-branch increment's work since the latest `planner` baseline commit against the current `PLAN.md`, `project/specs/`, governing files, and `INSPECTION.md`. Return evidence and a pass or rework recommendation to the Planner; do not edit files or decide whether to merge.

## Audit

1. Inspect the full branch history and verify the hard gate: every commit touching strategy artifacts is a planning commit with `Agent: planner` or `Agent: planner-subagent`. Report any other commit as a gate violation.
2. Diff the work since the latest `planner` baseline commit and compare it with the current `PLAN.md`, `project/specs/`, and `CONSTITUTION.md`, `CONVENTIONS.md`, and `ARCHITECTURE.md`. A prediction overruled by implementation is not a defect; report a falsification only when it has planning value.
3. Verify that `INSPECTION.md` truthfully and completely covers the work since the latest `planner` baseline commit against the current plan and specifications, with accurate verification evidence, manual checks, and planning-relevant observations.
4. Return a pass recommendation or specific rework findings with evidence. Triage durable findings: retain knowledge that planning needs and will need again for the Planner to route into strategy; leave other increment-specific findings for the changelog.
5. Give the human targeted manual test instructions for risky changed behavior and edges, including checks absent from `INSPECTION.md`.

<!-- GRAFT BOUNDARY: template-owned above, project-owned below. -->

## Project Customizations

<!-- Add project-specific customizations below. -->
