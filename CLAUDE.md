# Global Instructions

## Agent Workflow

This workspace uses a plan-execute-review agent loop. Follow this workflow for non-trivial features:

1. **architect** — explores codebase, writes plan to `.claude/plans/active-plan.md`
2. **implementer** — reads the plan and executes it, writes results to `.claude/plans/implementation-summary.md`
3. **reviewer** — examines changes against plan and conventions, returns PASS or ISSUES
4. Loop steps 2–3 until reviewer returns PASS

**Spec review, Go projects only.** When a spec in `.claude/specs/` feeds the
architect, run the `go-spec-reviewer:go-spec-reviewer` skill on it first. Fix
its findings in the spec, then start step 1.

### Retire what the loop produced

Every run writes files. Nothing removes them by default, so finished work sits
beside live work until a reader cannot tell them apart. Say when each artifact
dies, and follow it.

- **A run report is disposable.** `implementation-summary.md` describes a change
  that is already in a commit or a pull request. Write it, use it for the
  handoff, let the next run overwrite it. Prefer it untracked.
- **A plan moves to `archive/` in the last commit of the MR that does its
  work**, once the reviewer returns PASS. Never in a separate MR. Keep the
  section saying what the plan got wrong; that is the part worth reading later.
- **A spec moves to an archive once the project's own documentation carries the
  same design.** A working document is not the reference.
- **Owed work belongs in the issue tracker, never in a file.** A parked-work
  file becomes a second backlog that nobody reconciles with the first.

A repository that states a different home for any of these wins. Read its
`CLAUDE.md` first.

## Core Directives

1. **Cross-domain awareness** — if `.claude/plans/implementation-summary.md` exists, read it before starting work. A previous agent may have left context about related changes.
2. **Architecture decisions are recorded** — if `.claude/memory/decisions.md` exists, check it before proposing alternatives to established patterns.
3. **Coding discipline** — follow [rules/common-discipline.md](./rules/common-discipline.md): think before coding, simplicity first, surgical changes, goal-driven execution.
4. **Documentation discipline** — follow [rules/docs.md](./rules/docs.md): READMEs and comments use the active output style, stay inside a length budget, and every command in them must be verified.

## Routing

| Artifact | Location |
|----------|----------|
| Current work plan | `.claude/plans/active-plan.md` |
| Agent handoff summaries | `.claude/plans/implementation-summary.md` |
| Architecture decisions | `.claude/memory/decisions.md` |
| Shared scratchpad | `.claude/memory/scratchpad.md` |
| Completed plans | `.claude/plans/archive/` |
| Design specs | `.claude/specs/` |

These paths override the `superpowers` skill defaults. `brainstorming` says to
write a spec to `docs/superpowers/specs/`, and `writing-plans` says to write a
plan to `docs/superpowers/plans/`. Both are wrong here. `docs/` is for people
reading the project; agent scaffolding is not. Never create a
`docs/superpowers/` directory.

## Role-Based Agents

| Agent | Role | Scope |
|-------|------|-------|
| `architect` | Plan and design features. Read-only. | Writes to `active-plan.md` |
| `implementer` | Execute plans across all components. | Full tool access |
| `reviewer` | Review code for quality and conventions. Read-only. | Returns feedback |
