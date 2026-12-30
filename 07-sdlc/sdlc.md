# SDLC — finder

## Scope

Lifecycle, gates, branching (GHW), and releases for finder, including the
downstream gguf-run pin step.

## Phases

| # | Phase | Entry criteria | Exit criteria |
|---|---|---|---|
| 1 | Mission | Intent stated, constraints first | Mission Script issued with acceptance + verification |
| 2 | Topic branch | `development` fetched; `feature/<topic>` / `fix/<topic>` / `bugfix/<topic>` created | Commits on topic branch only |
| 3 | Pull request | Branch pushed | PR into `development` with findings + verification |
| 4 | CI + review | Required checks configured | Green checks, CLEAN merge state; Pilot approval for MUST-level normative edits |
| 5 | Merge | Phase 4 met | Merge commit on `development`; topic branch deleted |
| 6 | Release promotion | `development` green | Release PR `development` → `main` merged |
| 7 | Tag + downstream pin | `main` at release commit | Annotated SemVer tag pushed; gguf-run pin-bump PR opened against the new finder version |

## Branching Model (GHW)

- Direct commits to `main`/`development` MUST NOT occur (explicit maintainer
  instruction MAY bypass, acknowledged in the PR/commit text).
- Topics MUST branch from `development`; promotion MUST use a release PR.
- Rebase MUST NOT be used. Topic branches MUST be deleted after merge.

## Approval Gates

| Folder | Drafter | Approver |
|---|---|---|
| `01-product-vision/`, `02-prd/`, `05-requirements/` | Logic Navigator / agent | Pilot |
| `03-architecture/`, `04-adrs/`, `06-schemas/` | Ops Mechanic / agent | Pilot for new ADRs/schema versions |
| `07-sdlc/`, `08-code-conventions/`, `10-script-helpers/` | Ops Mechanic / agent | Pilot |
| `09-housekeeping/` | Risk Spotter / agent | Pilot |
| `11-implementation-plan/` | Logic Navigator / agent | Pilot for commitments |

Autonomous merge: compliant PRs (required checks green, CLEAN, no
MUST-level normative edits) MAY merge without awaiting a human, per standing
Pilot authorization.

## Release Process (SemVer)

- PATCH: fixes, docs, CI. MINOR: features, additive API. MAJOR: breaking
  `Search`/`Result` changes (downstream pin MUST move in lockstep).
- Integration tags `vX.Y.Z-dev.N` on `development` MAY mark checkpoints.

## Normative Statements (RFC 2119)

- A finder release MUST be followed by a gguf-run pin-bump PR before the
  release is described as consumed downstream.
- A release MUST NOT be tagged before CI on `main` is green.

## Open Questions

- Approval-count policy after the first protected release cycle.

## Change Log

| Date | Author | RFC 2119 level changed | Rationale |
|---|---|---|---|
| 2026-12-30 | SPECv1 engine | Initial statements | GHW recorded with downstream pin gate |
