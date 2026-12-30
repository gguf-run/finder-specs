# Requirements — finder

## Scope

Functional (FR) and non-functional (NFR) requirements. Every item carries
an RFC 2119 level and a Verification line. Gaps link milestones in
`11-implementation-plan/`.

## Functional Requirements

- **FR-F001**: The CLI MUST require `-q`; an empty query MUST exit non-zero
  with a usage line on stderr. Verification: `finder` with no flags exits 1;
  evidence `main.go:49`.
- **FR-F002**: `-limit` MUST bound returned models, defaulting to 20.
  Verification: `-limit 5` yields at most 5 model entries in JSON mode.
- **FR-F003**: Default output MUST print one GGUF download URL per line to
  stdout. Verification: every stdout line matches `*.gguf`.
- **FR-F004**: With `-json`, output MUST conform to SCHEMA-F-OUT-1
  (`query`, `limit`, `results[]` with `modelId`, `modelName`, `files[]`).
  Verification: parse output with a JSON tool and check fields;
  evidence `main.go:37`.
- **FR-F005**: `finder.Search(ctx, query, limit)` MUST return results or a
  wrapped error, honoring context cancellation. Verification: cancelled
  context returns an error promptly; evidence `finder/finder.go:35`.
- **FR-F006**: Results MUST arrive sorted by download count, descending.
  Verification: compare against the hub API order for a fixed query;
  evidence `finder/finder.go:37` sort/direction params.
- **FR-F007**: Only `.gguf` siblings (case-insensitive suffix) MUST become
  URLs, and models with zero GGUF files MUST be omitted. Verification:
  fixture response with mixed siblings yields only `.gguf` URLs;
  evidence `finder/finder.go:73`, `:78`.
- **FR-F008**: A non-200 hub response MUST produce an error naming the
  status. Verification: mock 429/500 response yields a wrapped error;
  evidence `finder/finder.go:53`.

## Non-Functional Requirements

- **NFR-F01 (dependency)**: The module MUST depend only on the Go standard
  library. Verification: `go.mod` carries no `require` entries.
- **NFR-F02 (portability)**: The binary MUST build for the platforms Go
  targets with `CGO_ENABLED=0`. Verification: CI build matrix entry points.
- **NFR-F03 (stability)**: `Result` JSON field names and `Search` signature
  MUST stay compatible within a major version (gguf-run pins this module).
  Verification: downstream gguf-run CI builds against the pinned version.
- **NFR-F04 (security, SECv1)**: No credential SHALL be embedded, logged, or
  accepted as a flag. A future token MUST follow `09-housekeeping/`.
  Verification: `git grep` sweep for token-shaped strings stays empty.
- **NFR-F05 (performance)**: One search MUST cost one hub request (until
  MF1 pagination). Verification: request-counting test double in MF4 tests.

## Normative Statements (RFC 2119)

- Every FR/NFR MUST carry a unique ID and a Verification line.
- JSON field renames MUST go through a major-version release with an ADR.

## Open Questions

- Timeout policy: caller context only, or a library-side default deadline?

## Change Log

| Date | Author | RFC 2119 level changed | Rationale |
|---|---|---|---|
| 2026-12-30 | SPECv1 engine | Initial FR-F001..FR-F008, NFR-F01..NFR-F05 | Initial authoring from code |
