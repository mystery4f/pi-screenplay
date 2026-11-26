# ADR-0004: Verdict lands in verdict.json; gates report env-missing; v1 defaults and non-goals

Date: 2026-11-26
Status: accepted

## Context

Three more predecessor failures shape the defaults here: a Reviewer's structured verdict was unrecoverable from its chat output after context compression (the real verdict survived only in a `structured-output/<dir>/output.json` artifact a human had to know about); a typed gate with no `node_modules` in the worktree reported a schema error instead of "dependencies missing", so the operator hand-ran `npm ci` three times; and dual-axis review subagents collided with pi-subagents' depth limit until the reviewer ran the axes itself.

## Decision

- **Verdict capture.** Every Review writes its structured Verdict to a fixed path in the Run directory: `<run-dir>/<ticket>/verdict.json`. Merge logic reads that file and nothing else; subagent chat output is never treated as the Verdict.
- **Gate preflight.** Before any Gate runs, the orchestrator verifies the worktree's declared dependencies. Anything missing aborts the Gate with a machine-tagged `env-missing` error naming what to install — the Ticket is not marked failed.
- **Axes are in-process.** Dual-axis analysis is a library function executed inside the Reviewer's process, never a nested subagent dispatch.
- **v1 defaults.** `merge: manual` unless a Play explicitly opts into `auto`. Worktree isolation is off by default with a Play-level switch to enable it. Resume is a declared non-goal: a stopped Run stays stopped, its Ledger stays auditable, and the error text for continuing work prints the exact command that starts a fresh Run.
- **Reviewer identity comes from the Play** (agent md + model, with one built-in default reviewer); the implementer and the Reviewer of a Ticket must be different identities.
- **npm packaging is prepared but publication is not a v1 goal.** `package.json` and entry points follow npm conventions from the start; the registry publish happens after the replacement acceptance run passes.

## Consequences

- Merge is never ambiguous about what it read: `verdict.json` either exists with an approved Verdict, or the merge errors.
- An `env-missing` failure is distinguishable from a red gate by tag, so an operator (or the model) never re-runs a broken environment as if it were a code failure.
- No resume means shorter code paths and an honest audit trail; the cost — re-running finished tickets of a dead Run — is accepted for v1.
