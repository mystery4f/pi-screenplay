# Glossary

The vocabulary of pi-screenplay. Terms here are load-bearing: tool names, ledger fields and error messages use exactly these words. Keep this file free of implementation detail.

## Play

A readable, versioned declaration of one unit of work: an ordered list of Tickets plus, for each Ticket, its Gates and Reviewer roles. One Play = one feature. The Play is data (YAML), never executable logic. The name of the whole system comes from this word.

## Run

One execution of a Play against a target repository. A Run has an id, a start, and either completion or an end state recorded in the Ledger. Everything a Run produces (per-ticket artifacts, verdicts, the Ledger itself) lives under the Run's directory.

## Ticket

A single unit of implementation inside a Play. A Ticket names what to build, and — by the fixed Phase order — how it is gated, who reviews it, and how it merges. Subagent dispatch happens per Ticket, never per Play.

## Phase

One of the four fixed stages every Ticket passes through, in order: **implement → gate → review → merge**. Plays may parameterize a Phase; they may not reorder, skip or invent Phases.

## Gate

A mechanical, non-model check that must pass before a Ticket can leave the implement Phase (lint, typecheck, tests, custom commands). A Gate that cannot run at all (missing tool, missing dependency) reports `env-missing`; it never reports the Ticket's implementation as failed.

## Reviewer

A declared agent identity (agent md + model) that judges a completed Ticket and produces a Verdict. The implementer and the Reviewer of one Ticket must never be the same identity. Dual-axis analysis, when a Reviewer needs it, runs as an in-process library call inside the Reviewer, not as nested subagents.

## Verdict

The Reviewer's structured decision for one Ticket: approved or rejected, with reasons. The Verdict is written to a fixed file (`verdict.json`) in the Run directory — never trusted from subagent chat output alone.

## Ledger

The append-only record of a Run: every event (ticket started, gate result, verdict, merge, close) appended in order as one line. Ticket status is always derived from the Ledger, never stored separately. Closing a Run is itself just an event; it does not put the Run into a state that rejects follow-up records elsewhere.

## Merge

The act of landing an approved Ticket's branch into the target branch. Controlled per Play: `merge: auto|manual`, with `manual` as the default. A Merge records the landed commit SHA in the Ledger; a missing SHA is an error, never a silent skip.

## Resume

Re-entering a Run that stopped midway. A non-goal for v1: a dead Run stays dead, its Ledger remains auditable, and the error message for continuing work prints the command that starts a fresh Run.
