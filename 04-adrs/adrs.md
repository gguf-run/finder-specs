# Architecture Decision Records — finder

## Scope

Durable decisions binding future finder work. Each ADR: Title, Status,
Context, Decision (RFC 2119), Consequences, Related ADRs.

---

## ADR-F001: One module, CLI plus importable package

- **Status:** Accepted
- **Context:** Downstream gguf-run needs hub search as a library; operators
  need the same capability as a standalone binary.
- **Decision:** The module MUST ship both surfaces: root `main` package (CLI)
  and the `finder` subpackage (`finder.Search`), sharing one implementation.
  The CLI MUST be a thin flag/output shell over the library.
- **Consequences:** One search implementation to test; library API breaks
  are downstream-visible and follow SemVer (see `07-sdlc/`).
- **Related:** ADR-F004

## ADR-F002: Direct anonymous Hub API, no SDK

- **Status:** Accepted
- **Context:** The hub exposes a public models API; adding an SDK or an
  account dependency would burden a 160-line utility.
- **Decision:** Search MUST use the public Hub HTTP API with the standard
  library only, sorted server-side by downloads. No credential SHALL be
  required for public search.
- **Consequences:** Zero dependencies and trivial embedding; rate limits and
  gated repositories stay out of scope until MF2 (token support, SECv1).
- **Related:** ADR-F005

## ADR-F003: Resolve-URL construction from sibling names

- **Status:** Accepted
- **Context:** Download URLs can be synthesized from the model id and file
  name, avoiding one API call per file.
- **Decision:** Emitted URLs MUST have the form
  `https://huggingface.co/<modelId>/resolve/main/<filename>` for every
  sibling whose name ends in `.gguf` (case-insensitive).
- **Consequences:** Single-request searches stay fast; correctness rests on
  the hub serving files from the default branch path — tracked as MF3.
- **Related:** ADR-F002

## ADR-F004: GHW adoption

- **Status:** Accepted
- **Context:** Direct-to-`main` work bypassed review and left no CI evidence.
- **Decision:** Work MUST land on topic branches from `development` via PRs;
  promotion to `main` MUST use a release PR; rebase MUST NOT be used;
  releases MUST use annotated SemVer tags. Compliant PRs (checks green,
  CLEAN) MAY merge autonomously.
- **Consequences:** Branch protection (PR + CI check on `development`;
  PR + CI + source guard on `main`) applies in this repo.
- **Related:** `07-sdlc/`

## ADR-F005: SECv1 zero-exposure, credential-free today

- **Status:** Accepted
- **Context:** The tool holds no credentials today; future hub tokens would
  be third-party credentials subject to SECv1.
- **Decision:** The tool MUST NOT embed, log, or accept credentials as CLI
  arguments. Any future token MUST be classified per `09-housekeeping/`,
  loaded from the environment into memory only, and passed via header
  construction without logging.
- **Consequences:** Current surface needs no secret store; MF2 inherits the
  full SECv1 pattern set.
- **Related:** `09-housekeeping/`

## Normative Statements (RFC 2119)

- Superseding an Accepted ADR MUST happen through a new ADR, never silent edits.
- Consequences naming gaps MUST link milestones in `11-implementation-plan/`.

## Open Questions

- None beyond milestone-linked items.

## Change Log

| Date | Author | RFC 2119 level changed | Rationale |
|---|---|---|---|
| 2026-12-30 | SPECv1 engine | Initial ADR-F001..ADR-F005 | Initial authoring |
