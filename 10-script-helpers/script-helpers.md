# Script Helpers — finder

## Scope

Normative command surface. finder intentionally has no Makefile today; the
Go toolchain commands below are the helper contract, mirrored by CI steps
of the same names.

## Commands

| Command | Purpose | Preconditions | Postconditions |
|---|---|---|---|
| `go build ./...` | Compile CLI and library | Go toolchain per `go.mod` | Binaries/packages build with `CGO_ENABLED=0` |
| `go vet ./...` | Static analysis gate | Go toolchain | Clean vet output |
| `go test ./...` | Test gate (suite lands in MF4) | Go toolchain | All tests pass |
| `go install github.com/gguf-run/finder@latest` | Install CLI for operators | Network to Go proxy | `finder` binary on PATH |
| `finder -q <query> [-limit n] [-json]` | The product entry point itself | Network to hub | URLs or JSON on stdout |

## Rules

- CI MUST run vet, build, and test with `CGO_ENABLED=0` (parity with the
  commands above).
- No shell wrapper scripts are REQUIRED; if one is added, it MUST declare
  preconditions/postconditions here and MUST NOT embed credentials.
- Future credential sync (MF2) MUST follow the SECv1 helper pattern:
  `--dry-run` default, `--apply` explicit, stdin-only writes, trap-armed
  unset (see gguf-run-specs `09-housekeeping/` for the shared pattern).

## Normative Statements (RFC 2119)

- Helper commands MUST behave identically locally and in CI (same flags, same env).
- A helper that touches credentials MUST default to dry-run mode.

## Open Questions

- A `Makefile` arrives only if a second build axis appears (for example
  release packaging); until then this table is the contract.

## Change Log

| Date | Author | RFC 2119 level changed | Rationale |
|---|---|---|---|
| 2026-12-30 | SPECv1 engine | Initial statements | Documents the Makefile-free status quo normatively |
