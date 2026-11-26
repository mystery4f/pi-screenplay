# ADR-0001: The Play is YAML data; Phases are fixed, not a workflow engine

Date: 2026-11-26
Status: accepted

## Context

The predecessor plugin (`pi-matt-implement-flow`) drove orchestration from JS scripts. Every misfire in its script layer — seven distinct failures in one real run — traces back to control flow living in code: parameters nobody could self-verify, error paths that mislabelled causes, state machine rules that turned a finished run into a locked box.

## Decision

A Play is a declarative YAML file, one file per feature, containing an ordered Ticket list. For each Ticket it declares parameters for the four fixed Phases (implement → gate → review → merge): gate commands, reviewer identity, merge mode. The Phase order is hardcoded in the orchestrator; a Play may parameterize a Phase but never reorder, skip, or add Phases.

YAML is chosen over a TS module (a Play would become code again — the exact failure mode we are replacing) and over JSON (no comments; a play file is read by humans). A JSON Schema validates every Play before a Run starts; validation failure refuses the Run outright.

## Consequences

- The whole orchestration contract is reviewable as data; diffs to a Play are meaningful without reading source.
- General DAG workflows remain the job of `pi-subagents` workflows, not of pi-screenplay. Anyone needing arbitrary graphs should not use this plugin.
- The fixed Phase skeleton is what makes Ledger events and Gate semantics verifiable; a free-form engine would make neither checkable.
