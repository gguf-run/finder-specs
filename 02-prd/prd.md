# Product Requirement Document — finder

## Scope

Goals, non-goals, user stories, and acceptance criteria for finder.
Identifiers map into `05-requirements/`.

## Goals

- G1: Query → GGUF download URLs in one command.
- G2: Machine-readable JSON for scripts and sibling tools.
- G3: The same search as an importable Go library with zero dependencies.

## Non-Goals

- Downloading model files (gguf-run owns download and cache).
- Uploading, publishing, or mirroring models.
- Account features: likes, follows, gated-repo entitlement beyond public access.
- Quantization selection policy (consumers pick; finder lists every file).

## User Stories

| ID | Story | Maps to |
|---|---|---|
| US-F01 | As a Model Scout, I pass `-q <query>` and receive one download URL per line, so I can pipe results onward. | FR-F003 |
| US-F02 | As a Script Automator, I pass `-json` and receive structured results, so parsing needs no screen-scraping. | FR-F004 |
| US-F03 | As a scout, I set `-limit` to bound result fodder to a manageable set. | FR-F002 |
| US-F04 | As a Library Consumer, I call `finder.Search(ctx, query, limit)`, so embedding needs one import. | FR-F005 |
| US-F05 | As a scout, results arrive sorted by download count, so the first hits are the popular files. | FR-F006 |
| US-F06 | As a consumer, models without GGUF files never appear, so every result carries at least one file. | FR-F007 |

## Acceptance Criteria

- US-F01: `finder -q llama` prints only `https://huggingface.co/.../*.gguf` lines.
- US-F02: `finder -q phi -json` emits JSON conforming to SCHEMA-F-OUT-1.
- US-F04: gguf-run builds against the pinned finder release in CI.

## Stakeholder Register

| Stakeholder | Interest | Accountable owner |
|---|---|---|
| Pilot (maintainer) | Releases, API stability for gguf-run pin | Pilot |
| Model Scout | URL accuracy | Pilot |
| Script Automator | JSON contract stability | Pilot |
| Library Consumer (gguf-run) | `Search` signature and `Result` shape | Pilot |
| Risk Spotter (agent) | No credentials in tool or logs (SECv1) | Pilot |

## Normative Statements (RFC 2119)

- Every user story here MUST map to at least one FR in `05-requirements/`.
- A story without a passing probe MUST NOT be described as delivered.

## Open Questions

- Pagination beyond one hub response (milestone MF1).

## Change Log

| Date | Author | RFC 2119 level changed | Rationale |
|---|---|---|---|
| 2026-12-30 | SPECv1 engine | Initial statements | Initial authoring from code |
