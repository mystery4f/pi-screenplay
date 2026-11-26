# ADR-0003: The Ledger is an append-only JSONL; closing is an event, not a lock; no ledger CLI

Date: 2026-11-26
Status: accepted

## Context

The predecessor's `ledger.js` was an interactive CLI whose subcommands could not self-describe (`add <type> --help` printed nothing useful; required flags had to be guessed — four dispatch rejections in one run), validated commit SHAs with `git cat-file -e` (false negatives for full SHAs in multi-pack repos), read merge SHAs only from one comment section (silently skipping anything else), and, once `close` was recorded, rejected every event forever, forcing a new runtime directory just to record follow-up work.

## Decision

The Ledger is one append-only `ledger.jsonl` file per Run, written by the orchestrator's tools. Every state is derived from the event history; nothing is stored twice. There is no interactive ledger CLI to mutate it in v1: the model cannot guess flags because there are no flags to guess — the tools that produce events are called with structured arguments.

- `close` records a `closed` event; any tool may still append follow-up events to the file afterwards. Nothing enters a reject-everything state.
- Commit SHAs are verified with `git rev-parse --verify <sha>^{commit}`, which is stable for both abbreviated and full SHAs.
- Merge SHAs are read from one clearly-defined Ledger field; if the field is absent, the operation errors stating exactly which field is missing — never a silent skip.
- Every tool error that a wrong argument could produce prints the event's actual parameter set (required vs optional), so the interface self-describes.

## Consequences

- The Ledger file is the single source of truth; `screenplay_ledger` reads and reports from it, but the file remains auditable with plain `cat`/`jq`.
- Because the Ledger never locks, follow-up iterations can append to the same Run directory — the predecessor's separate `iteration-end` runtime dir becomes unnecessary.
