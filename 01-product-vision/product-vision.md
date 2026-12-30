# Product Vision — finder

## Scope

Why finder exists, for whom, and how success is measured. finder is the
`gguf-run` organization's Hugging Face GGUF discovery tool; the sibling
product `gguf-run` consumes finder as a Go library and has its own
specifications repository.

## Problem

Hugging Face hosts thousands of GGUF files across hundreds of repositories.
Finding the right file means manual web browsing or ad-hoc API calls, repeated
inside every downstream tool that wants a model.

## Opportunity

One small, dependency-free tool answers "which URLs hold GGUF files for this
query" in plain text for humans and JSON for scripts, and exposes the same
capability as a Go library so sibling tools never re-implement hub search.

## Target Personas

- **Model Scout** — looks for a downloadable GGUF file for an edge device.
- **Script Automator** — pipes plain-text URLs into downstream steps.
- **Library Consumer** — embeds hub search in a Go program (gguf-run today).

## Value Proposition

Dependency-free search over the Hugging Face Hub API returning download URLs,
sorted by download count, as a CLI and as an importable package.

## Success Metrics

- One command from query to URLs on a clean machine.
- Zero external Go dependencies (standard library only).
- Downstream consumption stays pinned and green in gguf-run CI.

## Normative Statements (RFC 2119)

- The tool MUST return declaration-ready URLs: every emitted URL MUST resolve
  to a GGUF file on the hub.
- The library MUST remain dependency-free (standard library only).
- Results MUST be ordered by download count, descending.
- The tool SHOULD stay a single-purpose search utility; downloading belongs
  to sibling products.

## Open Questions

- Is a hub access token in scope (rate limits, gated repositories), and under
  which SECv1 handling rules? (Milestone MF2 in `11-implementation-plan/`.)

## Change Log

| Date | Author | RFC 2119 level changed | Rationale |
|---|---|---|---|
| 2026-12-30 | SPECv1 engine | Initial statements | Initial authoring from code |
