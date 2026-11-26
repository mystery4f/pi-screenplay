# pi-screenplay

Ticket-driven subagent orchestration for pi: a readable **play** (tickets, gates, reviewer roles), a **ledger** per run, hard **gates**, and a review **verdict** that lands in a fixed file.

Status: design in progress — the spec is written before any code. Vocabulary lands in `GLOSSARY.md`, decisions in `docs/adr/`.

## Why

`pi-matt-implement-flow` proved the shape — dispatch a subagent per ticket, gate the result, review it, record the merge — and its script layer cost seven separate failures in one run. `pi-screenplay` rebuilds that shape around three rules:

- the play is data a human can read, not JS control flow
- the ledger is the run's by-product, never the primary interface
- a gate that cannot run says `env-missing`, never "the implementation failed"
