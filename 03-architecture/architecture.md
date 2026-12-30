# Architecture — finder

## Scope

Components, boundaries, data flow, and deployment topology of finder.
Evidence cites `file:line` in the source repository at authoring time.

## Component Diagram

```mermaid
flowchart LR
    U[Operator / script / gguf-run] --> CLI[CLI main.go]
    CLI --> LIB[finder.Search library]
    LIB --> HUB[(Hugging Face Hub API)]
    LIB --> OUT[stdout: URLs or JSON]
```

## Components

| Component | Responsibility | Compute class | Storage class | Network class | Evidence |
|---|---|---|---|---|---|
| CLI (`main.go`) | Flags `-q` (required), `-limit` (default 20), `-json`; output shaping | local process | none | none | `main.go:43` main, `:49` query required |
| Library (`finder/finder.go`) | Builds hub API query, decodes models, filters `.gguf` siblings, constructs resolve URLs | local process | none | HTTPS GET to `huggingface.co/api/models` | `finder/finder.go:35` Search |
| Hub API (external) | Search index over public models, sorted server-side by downloads | remote service | remote | HTTPS | query params at `finder/finder.go:37` |

## Data Flow

1. Caller supplies query and limit (context carries cancellation/deadline).
2. Library issues one GET:
   `https://huggingface.co/api/models?library=gguf&search=<q>&sort=downloads&direction=-1&limit=<n>&full=true`
   (`finder/finder.go:37`).
3. Response models decode into `{id, modelId, siblings[].rfilename}`;
   `modelId` falls back to `id` when empty (`finder/finder.go:66`).
4. Siblings ending in `.gguf` (case-insensitive) become
   `https://huggingface.co/<modelId>/resolve/main/<filename>`
   (`finder/finder.go:73`); models yielding zero files are dropped (`:78`).
5. CLI prints URLs (plain) or the SCHEMA-F-OUT-1 JSON envelope (`main.go:60`).

## Boundaries

- No request authentication today: the client sends no Authorization header
  (evidence: request construction `finder/finder.go:42`).
- No persistence: the process keeps nothing between runs; the hub is the only store.
- No download path: bytes never flow through finder.

## Deployment Topology

| Target | Form |
|---|---|
| Developer machine | `go install github.com/gguf-run/finder@latest` binary |
| Downstream module | pinned version in gguf-run `go.mod` |

## Normative Statements (RFC 2119)

- The library MUST issue exactly one hub request per `Search` call until
  pagination lands (milestone MF1).
- Emitted URLs MUST use the hub `resolve/main` form (ADR-F003).
- The CLI MUST write results to stdout and diagnostics to stderr.

## Open Questions

- `resolve/main` assumes the default branch serves every file; a model whose
  files live elsewhere needs the MF3 treatment in the plan.

## Change Log

| Date | Author | RFC 2119 level changed | Rationale |
|---|---|---|---|
| 2026-12-30 | SPECv1 engine | Initial statements | Authored from source |
