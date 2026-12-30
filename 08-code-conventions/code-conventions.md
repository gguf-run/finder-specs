# Code Conventions — finder

## Scope

Standards for the Go codebase and for these specifications. CI-enforced
rules run today in `.github/workflows/ci.yml`; the rest are review-enforced.

## Go Conventions

- Standard library only: new imports outside the standard library MUST NOT
  land without an ADR (NFR-F01).
- Changed files MUST be `gofmt`-clean.
- Exported identifiers MUST carry doc comments beginning with the identifier name.
- Errors MUST be wrapped with `%w` and MUST carry the `finder:` prefix
  (existing style: `finder/finder.go:44`).
- JSON tags on `Result`/`Model` are contract (SCHEMA-F-LIB-1): renames
  MUST NOT occur within a major version.
- No credential value, token-shaped string, or session excerpt SHALL appear
  in code, tests, or fixtures (SECv1).

## CI-Enforced Today

- `go vet ./...`, `go build ./...`, `go test ./...` with `CGO_ENABLED=0`
  MUST pass on push/PR to `main` and `development`.
- Test files do not exist yet; MF4 adds `httptest`-based coverage.
  New behavior SHOULD land with a test in the same PR.

## Commits and PRs

- Subject: imperative with scoped prefix (`fix:`, `feat:`, `chore:`, `docs:`).
- Body: symptom/root cause for fixes, change summary, verification evidence.
- PR base MUST be `development` for topics, `main` for release promotion
  from `development` only.

## Specification Conventions

- Capitalized RFC 2119 keywords only in normative text; lowercase variants
  MUST NOT appear there.
- Requirements MUST carry unique IDs and Verification lines.
- Code evidence MUST cite `file:line`.

## Normative Statements (RFC 2119)

- Non-stdlib dependencies MUST NOT be added without an ADR.
- PR bodies MUST record verification evidence.

## Open Questions

- Table-test style guide once MF4 lands tests.

## Change Log

| Date | Author | RFC 2119 level changed | Rationale |
|---|---|---|---|
| 2026-12-30 | SPECv1 engine | Initial statements | Codifies current CI and style |
