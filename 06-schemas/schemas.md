# Schemas — finder

## Scope

Hub request/response shapes consumed by finder and output shapes finder
emits. Serialization: JSON throughout. Versions stated per schema.

## SCHEMA-F-HUBREQ-1: Hub search request

- Format: HTTPS GET `https://huggingface.co/api/models` (evidence
  `finder/finder.go:37`).

| Parameter | Value rule |
|---|---|
| `library` | literal `gguf` |
| `search` | URL-escaped caller query |
| `sort` | literal `downloads` |
| `direction` | literal `-1` (descending) |
| `limit` | caller limit as decimal integer |
| `full` | literal `true` (sibling lists included) |

## SCHEMA-F-HUBRESP-1: Hub search response (consumed subset)

- Format: JSON array of model objects. Only these fields are consumed;
  unknown fields MUST be ignored. Evidence `finder/finder.go:15`.

| Field | Type | Use |
|---|---|---|
| `id` | string | Fallback model identifier |
| `modelId` | string | Preferred model identifier |
| `siblings[].rfilename` | string | File names; `.gguf` suffix selects |

## SCHEMA-F-OUT-1: CLI JSON output

- Format: single JSON object on stdout (evidence `main.go:37`).

| Field | Type | Meaning |
|---|---|---|
| `query` | string | Echoed search query |
| `limit` | int | Echoed limit |
| `results` | array | Model entries, download-sorted |
| `results[].modelId` | string | Hub model identifier |
| `results[].modelName` | string | Equals `modelId` today |
| `results[].files` | string[] | GGUF resolve URLs, at least one per entry |

## SCHEMA-F-LIB-1: Library result type

- Format: Go struct `finder.Result{ModelID, ModelName string; Files []string}`
  with JSON tags `modelId`, `modelName`, `files` (evidence
  `finder/finder.go:27`). This type is the gguf-run consumption contract.

## Plain-text Output Contract

- One URL per line, stdout only; diagnostics and errors go to stderr with
  exit code 1 (`main.go:50`, `:56`).

## Normative Statements (RFC 2119)

- Readers MUST ignore unknown hub response fields.
- Writers MUST guarantee at least one file per emitted result entry.
- SCHEMA-F-OUT-1 field renames MUST constitute a major version change.

## Open Questions

- Does `modelName` diverge from `modelId` in a future version (display name)?

## Change Log

| Date | Author | RFC 2119 level changed | Rationale |
|---|---|---|---|
| 2026-12-30 | SPECv1 engine | Initial SCHEMA-F-HUBREQ-1/HUBRESP-1/OUT-1/LIB-1 | Authored from `finder/finder.go` and `main.go` |
