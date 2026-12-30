# Implementation Plan — finder

## Scope

Milestones closing spec-versus-code gaps, with dependencies, rough sizing
(S/M/L), traceability, and rollback.

## Milestones

| ID | Milestone | Size | Depends on | Closes |
|---|---|---|---|---|
| MF1 | Pagination: honor limits beyond one hub page via cursor parameters, preserving single-request-per-page accounting | M | — | FR-F002 completeness |
| MF2 | Optional hub token under SECv1 (env-loaded, header-only, `.credentials/` + templates + sync script dry-run-first) | M | — | NFR-F04 future posture |
| MF3 | Default-branch-correct URLs: derive the resolve branch from hub metadata instead of hardcoding `main` | S | MF1 (response shape) | ADR-F003 consequence |
| MF4 | Test suite: `httptest` hub doubles covering filtering, sort passthrough, error mapping, JSON shape | M | — | NFR-F05 probe, FR-F007/F008 verification |
| MF5 | Quantization filter option (`-quant` style) evaluated against the zero-policy decision in `02-prd/` non-goals | S | MF4 | backlog decision |

## Rollback Strategy

- Development-line rollback: revert the merge commit on `development` via a
  `fix/` topic branch (never rebase).
- Released versions are immutable: supersede with a new PATCH; the
  downstream gguf-run pin MUST move in the same motion (see `07-sdlc/`).

## Traceability Matrix

| Req | Status / milestone |
|---|---|
| FR-F001, FR-F003, FR-F004, FR-F006, FR-F007 | Delivered (probed against live hub) |
| FR-F002 | Delivered for single-page limits; MF1 for deep pagination |
| FR-F005 | Delivered (gguf-run consumes it) |
| FR-F008 | Delivered; MF4 adds automated proof |
| NFR-F01, NFR-F02, NFR-F03 | Delivered (stdlib-only `go.mod`; gguf-run pin green in its CI) |
| NFR-F04 | Delivered as credential-free posture; MF2 governs any future token |
| NFR-F05 | MF4 (counting double) |

## Normative Statements (RFC 2119)

- A milestone MUST NOT be reported complete without its probe recorded.
- Newly found drift MUST enter this plan as backlog with severity (Breach /
  Warning / Advisory) before the introducing PR merges.

## Open Questions

- Release cadence alignment with gguf-run releases.

## Change Log

| Date | Author | RFC 2119 level changed | Rationale |
|---|---|---|---|
| 2026-12-30 | SPECv1 engine | Initial MF1..MF5 | Backlog from code-vs-spec gaps |
