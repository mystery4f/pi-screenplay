# ADR-0002: Orchestration rides on pi-subagents; no second process tree

Date: 2026-11-26
Status: accepted

## Context

pi-screenplay must dispatch a subagent per Ticket, with the concurrency, worktree handling and run-artifact structure that `pi-subagents` (npm `pi-subagents`) already owns and the operator already trusts. Spawning our own `pi -p` children would duplicate process management, ignore the operator's whitelist/model configuration, and re-create the audit trail pi-subagents already keeps.

## Decision

pi-screenplay is a pi extension that depends on pi-subagents. Ticket dispatch, child lifecycle, run directories and output artifacts go through pi-subagents' tool surface, called in-process from the extension. pi-screenplay never spawns `pi -p` and never maintains its own process tree. Worktree isolation, when enabled, uses pi-subagents' `worktree: true` semantics — including its clean-tree admission check.

## Consequences

- pi-subagents becomes a hard runtime dependency; its breaking changes are ours. The minimum compatible version must be pinned (the predecessor's issue #18 — dispatch against an incompatible subagent version — is a known trap).
- pi-screenplay's own surface stays small: play parsing, Ledger, Gate execution, Verdict capture.
- Run artifacts follow pi-subagents' layout (structured-output directories), with the Verdict additionally captured per ADR-0004.
