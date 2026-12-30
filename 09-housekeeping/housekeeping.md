# Housekeeping — finder

## Scope

Dependency cleanup, secret handling (SECv1), session hygiene, log
retention, branch pruning, and spec review for finder.

## Secret Handling (SECv1 adoption)

Current posture: the tool is anonymous — no credentials exist in code, CI,
or config. That posture MUST be preserved until MF2 (optional hub token):

- Classification when a token arrives: third-party origin; env dev by
  default; a `_PROD`-suffixed name MUST exist before any production-grade
  use, with fail-fast on absence (no silent fallback to anonymous if the
  operator configured a token).
- Storage: local `.credentials/finder/` (`600`/`700`, git- and
  Docker-ignored) or CI secret store; extraction via
  `export NAME=$(sed -n ...)` / `$(cat ...)` with trap-armed `unset`;
  delivery to the hub ONLY as an Authorization header built in memory —
  never as a CLI flag, never logged, never echoed.
- Sync to CI stores MUST be stdin-only with a `--dry-run` default.
- Rotation: third-party tokens rotate semi-annually and immediately on
  exposure; an exposure incident stops secret work, records what/where/
  when without the value, and blocks release until rotated.

## Session Hygiene

- Session exports MUST stay gitignored and MUST NOT be committed or copied
  into specs; intent distillation with `file:line` evidence is the only
  permitted transfer (ADR-F005 pattern, shared with gguf-run-specs).

## Dependency Cleanup

- `go.mod` is dependency-free; quarterly review MUST confirm it stays so
  (any `require` addition needs an ADR).
- GitHub Actions majors MUST be reviewed quarterly and on deprecation
  notices.
- The hub API shape (SCHEMA-F-HUBRESP-1) MUST be re-verified at each
  release; consumed-field drift enters the plan as backlog.

## Logs and Branches

- Diagnostics to stderr only; hub error bodies echoed in errors MUST be
  checked secret-free (today anonymous, so bodies are public text).
- Merged topic branches MUST be deleted (remote on merge, local after pull).
- Quarterly SPECv1 AUDIT SHOULD run; drift MUST enter
  `11-implementation-plan/` with severities.

## Normative Statements (RFC 2119)

- A credential value MUST NOT appear in this repository or its CI logs.
- `.credentials/` MUST be gitignored before any token support ships (MF2 gate).
- Dependency additions MUST follow ADR-F002's zero-dependency decision or supersede it.

## Open Questions

- Rate-limit behavior worth a token at all? (MF2 decision point.)

## Change Log

| Date | Author | RFC 2119 level changed | Rationale |
|---|---|---|---|
| 2026-12-30 | SPECv1 engine | Initial statements | SECv1 posture recorded for a credential-free tool |
