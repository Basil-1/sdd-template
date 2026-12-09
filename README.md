# SDD Template

- Keep AI agents on track across greenfield and legacy projects using plain, updatable markdown specs instead of heavy tooling
- Switch freely between AI harnesses without migrating agents and skills
- Incorporate future improvements to the framework cleanly and simply

Starting a project with an AI framework is easy; keeping it coherent six months later is not. Markdown context piles up and drifts out of date, and answering a simple question forces your agent to wade through history. Documentation should be living, describing how a system works right now. Archaeological history belongs in git and the docs on the base branch should always read as if the project were designed that way from day one.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## How you prevent drift

Spec-driven development means behavior is defined in Markdown before code changes land, and verified against those specs before merging. You drive the checkpoints while two agent roles guard the boundary between specs and code:

1. **Plan an increment (Planner).** On the base branch, you and the Planner scope a concrete slice of work into `PLAN.md` and update the target specs.
2. **Let it cook (Coder).** On a feature branch, the Coder builds against `PLAN.md` and the unfulfilled specs, then writes an `INSPECTION.md` report when done.
3. **Verify and revise (Inner loop).** You test the results and have the Planner audit the branch. Need changes? Spec the adjustments and send the Coder back for another pass—messy iteration stays isolated on the branch.
4. **Squash-merge to truth (Outer loop).** Once you are happy with the increment, the Planner squash-merges it into the base branch. Your living specs and architecture docs advance cleanly, reading as if the system were designed that way from day one.

### Strategy artifacts

While `PLAN.md` and `INSPECTION.md` are transient branch handoffs, settled state lives in `project/`:

- `CONSTITUTION.md` and `CONVENTIONS.md` set the laws and tactical standards every agent obeys.
- `ARCHITECTURE.md` and `adr/` capture the current design and the decisions behind it.
- `ROADMAP.md` tracks upcoming direction; `specs/` holds one living specification per domain describing how it behaves right now.
- `CHANGELOG.md` records delivered increments.

Full rework rules and subagent delegation live in [`SDD-WORKFLOW.md`](SDD-WORKFLOW.md).

## Light and self-contained

No CLI to install, no background daemon, and no stack opinions smuggled into your repository. You need `git` and one of the supported harnesses: OpenCode V2, Claude Code, or GitHub Copilot.

## Switch harnesses without migrating

Your instructions, agents, and skills live in one plain-Markdown source of truth. Each supported harness gets thin pointer stubs in the paths it expects so switching tools or running them side-by-side won't duplicate anything.

## Upgrade without merge conflicts

Most repo templates strand you the day you clone them. Here, each release is tagged and tracked via `template_version` in [`SDD-WORKFLOW.md`](SDD-WORKFLOW.md). When a new release drops, run a standalone agent session with [`.ai/skills/internal/graft.md`](.ai/skills/internal/graft.md) to merge framework updates cleanly—without touching your project-owned specs or docs.

## What this includes (and doesn't)

- **Included:** Workflow invariants, role boundaries, living-doc templates, and multi-harness wiring that hold regardless of your language or stack.
- **Not included:** Stack-specific enforcement—your project still supplies its own test suites, linters, CI gates, and release pipelines.

## Quickstart, greenfield or brownfield

Start fresh or drop the scaffold onto an existing codebase. There is no need to reverse-engineer the whole system upfront—specs grow organically around the areas you change.

### On a fresh project

1. Click **Use this template** on GitHub (or clone and re-initialize git), delete `BROWNFIELD.md` and `TEMPLATE-CHANGELOG.md`, and replace `README.md` with your own.
2. Open a session with the `planner` agent to work through your vision and populate the initial artifacts in `project/`.
3. Scope your first increment into `PLAN.md`, then follow [`SDD-WORKFLOW.md`](SDD-WORKFLOW.md) through coding, audit, rework, and squash-merge.

### On an existing codebase

> See [`BROWNFIELD.md`](BROWNFIELD.md) for a guided setup prompt you can run with a standard agent session.

1. Copy `.ai/`, `.claude/`, `.github/`, `.opencode/`, `project/`, `AGENTS.md`, `CLAUDE.md`, and `SDD-WORKFLOW.md` into your repository root, keeping your existing `README.md` and `LICENSE`. Leave `project/specs/` empty—do not reverse-engineer the codebase upfront.
2. Commit the clean scaffold on your base branch.
3. Open a session with the `planner` agent to seed `CONSTITUTION.md`, `CONVENTIONS.md`, and `ARCHITECTURE.md` (with an initial ADR) from your current codebase, and seed `ROADMAP.md` with your planned changes.
4. Pick your next change from `ROADMAP.md` and chamber it on a feature branch. The Planner inspects only the target slice, captures verified existing behavior alongside the desired delta in `project/specs/`, and hands `PLAN.md` to the `coder` agent.

## License

MIT. See [LICENSE](LICENSE). You can copy, modify, and use this scaffold in commercial or private projects as long as you keep the copyright and permission notice with the copied files. Your application code gets whatever license you want.