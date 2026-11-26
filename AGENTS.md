# pi-screenplay

Ticket-driven subagent orchestration for pi. A **play** declares the tickets, gates and reviewer roles; a **run** executes it and writes a **ledger**; every ticket ends with a **verdict** written to a fixed file.

Vocabulary lives in `GLOSSARY.md`, decisions in `docs/adr/` — read both before changing behaviour. Both are created lazily, when a term or a decision is actually settled.

## Agent skills

### Issue tracker

GitHub issues for this repo, driven by the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
