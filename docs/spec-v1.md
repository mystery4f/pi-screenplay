# pi-screenplay v1 — spec

One milestone, verbatim: **replace `pi-matt-implement-flow` with pi-screenplay on a real run** — a multi-ticket Play dispatching a subagent per Ticket through gate → review → merge, with a complete Ledger, and none of the seven script-layer failures recurring.

Everything here was decided on 2026-11-26 (grill session; see ADRs). This doc is the working spec; ADRs carry the reasoning.

## Goals (v1)

- A Play (YAML, schema-validated) declaring an ordered Ticket list with per-Ticket gates, reviewer identity and merge mode — one Play = one feature (ADR-0001).
- Four fixed Phases per Ticket: implement → gate → review → merge. Plays parameterize Phases; they never reorder, skip or invent them (ADR-0001).
- Dispatch rides entirely on pi-subagents: no `pi -p` spawns, no second process tree (ADR-0002).
- Append-only `ledger.jsonl` per Run; status derived from events; `close` is an event, not a lock; no interactive ledger CLI (ADR-0003).
- SHA handling with `git rev-parse --verify <sha>^{commit}`; merge SHAs read from defined Ledger fields; missing field = explicit error, never silent skip (ADR-0003).
- Structured Verdict at a fixed path (`<run-dir>/<ticket>/verdict.json`); merge reads only that file (ADR-0004).
- Gate preflight reporting `env-missing` (tagged, naming what to install) instead of mislabelling a broken environment as implementation failure (ADR-0004).
- Dual-axis review analysis runs in-process inside the Reviewer — never a nested subagent (ADR-0004).
- Tool errors print each event's real parameter set (required vs optional), so the interface self-describes (ADR-0003).

## Non-goals (v1)

- Resume of a dead Run. The Ledger stays auditable; the error text prints the command that starts a fresh Run (ADR-0004).
- npm publication. Packaging is prepared (`package.json`, entry points); the publish happens after the acceptance run (ADR-0004).
- Worktree isolation by default. Off in v1, behind a Play-level switch (ADR-0004).
- General workflow orchestration (arbitrary DAGs). That remains pi-subagents' job (ADR-0001).

## Acceptance — the replacement run

v1 is done when, on a real repository:

- One Play with ≥3 ordered Tickets runs end to end: each Ticket dispatches a subagent, passes its gates, is reviewed by an identity different from the implementer, and merges per its Play-declared mode.
- The Run's `ledger.jsonl` contains every event type with correct ordering, and remains appendable after `close`.
- Each of the seven predecessor failures is demonstrably absent in this run:
  - missing worktree deps → tagged `env-missing` error, ticket not failed;
  - ledger/tool help states each event's parameter set;
  - full-SHA verification succeeds (`rev-parse`, no `cat-file -e` flake);
  - a missing merge SHA errors explicitly instead of being skipped;
  - post-`close` events are accepted;
  - dual-axis analysis completes inside the reviewer (no depth-limit collision);
  - the Verdict is `verdict.json`, readable after the run regardless of subagent context compression.
- pi-matt-implement-flow is not used anywhere in the run (no extension, no scripts).

## Milestone order

The acceptance run above is the only milestone of v1. Retirement of `pi-matt-implement-flow` (settings cleanup, `pi-plugin-retire`) is explicitly out of this repo's scope and happens only after the acceptance run passes.

## Constraints carried into implementation

- pi-subagents is a hard runtime dependency; pin the minimum version (predecessor issue #18 is the cautionary tale) (ADR-0002).
- Worktree-enabled dispatch inherits pi-subagents' clean-tree admission check; Play docs must say so (ADR-0002).
- Upstream is effectively unmaintained (last merge 2026-10-30, npm 0.4.0 from 2026-10-08, four open bug reports from 2026-11-25/26 unanswered): no fixes are expected from upstream; feature parity items must not assume upstream movement.
