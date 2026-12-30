# Org Structure — finder

## Scope

Sponsoring organization, accountable roles, and escalation paths for finder.
finder operates inside the `gguf-run` GitHub organization and serves as the
search dependency of the sibling `gguf-run` product, which pins finder by Go
module version (`go.mod` require). Decisions follow Vibe Leading: one Pilot
for intent, agent specialists for execution, CI/release telemetry as the
scoreboard.

## Roles

| Role | Duty | Accountable for |
|---|---|---|
| Pilot | Intent, releases, normative conflicts, downstream pin bumps | All folders; tags |
| Ops Mechanic (agent-assisted) | CI, dependency and Actions hygiene | `07-sdlc/`, `08-code-conventions/`, `10-script-helpers/` |
| Logic Navigator (agent-assisted) | Requirements, schemas, traceability | `02-prd/`, `05-requirements/`, `06-schemas/`, `11-implementation-plan/` |
| Creative Pilot (agent-assisted) | Mission Scripts, user documentation | `01-product-vision/` |
| Risk Spotter (agent-assisted) | SECv1 hygiene, hallucination debt | `09-housekeeping/`, security NFRs |

## Downstream Coupling

- gguf-run imports `github.com/gguf-run/finder/finder` and pins a finder
  release in its `go.mod`. Breaking finder API changes MUST land as a major
  or minor finder release coordinated with a gguf-run pin bump PR.
- Normative conflict escalation: Pilot decides; the decision MUST be recorded
  as an ADR in `04-adrs/`.
- Exposure incident: stop, record without values, rotate before reuse
  (SECv1, `09-housekeeping/`).

## Normative Statements (RFC 2119)

- The Pilot MUST be the single accountable owner for every folder here.
- Session histories and credential stores MUST NOT enter this repository.
- A breaking library change MUST NOT ship in a PATCH release.

## Open Questions

- Named reviewers beyond the Pilot (see `07-sdlc/`).

## Change Log

| Date | Author | RFC 2119 level changed | Rationale |
|---|---|---|---|
| 2026-12-30 | SPECv1 engine | Initial statements | Initial authoring |
