# Phase 1: Contract and Compatibility Baseline - Context

**Gathered:** 2026-12-04
**Status:** Ready for planning

<domain>
## Phase Boundary

Go consumers can identify which Carrier API contract the SDK represents and which operations it commits to supporting (requirements SPEC-01, SPEC-02).

In scope: a pinned, inspectable record of the authoritative OpenAPI revision; a check that the SDK's operation catalogue (`data/operations.json`) agrees with that record; a reviewable diff when the contract changes; a clear marker for supported versus not-committed operations.

Out of scope for this phase: REST/MCP/CLI parity (Phase 2), no-debit and retry semantics (Phase 3), release and tag mechanics (Phase 4). Any exported-API compatibility baseline belongs to REL-02 in Phase 4.

</domain>

<decisions>
## Implementation Decisions

All decisions below were auto-selected (`--auto`) using the recommended option, grounded in the research files and a scan of the repository. They are open to revision at plan review.

### Contract source and pinning
- **D-01:** The authoritative contract is the Carrier OpenAPI document owned upstream by `carrier.llc`. This repository is published from `carrier.llc sdks/go` (commit `a21e644`, "Publish v0.1.46 from carrier.llc sdks/go"), so `data/operations.json` and `data/cli.json` are treated as generated or synced artefacts, not hand-maintained sources. The canonical upstream location and revision identifier are not discoverable from this repository; planning must record them as an explicit open item and must not invent a URL. — **Reversibility:** costly — the pin format becomes the reference every later phase and release note cites.
- **D-02:** Pin the contract with a small checked-in provenance record that holds the upstream source reference, the upstream revision, and a SHA-256 of the operation catalogue it describes. Do not vendor the full OpenAPI document into this repository unless the upstream owner confirms it may be redistributed there. — **Reversibility:** costly — consumers and CI will read this file; changing its schema later needs a migration.
- **D-03:** If the upstream revision cannot be identified during planning or execution, the phase still delivers the checksum-based record, marks the upstream revision field as unresolved, and surfaces that blocker in the plan summary. A documented blocker is an acceptable outcome; a guessed revision is not.

### Supported operation boundary
- **D-04:** "Supported" means every operation present in the embedded `data/operations.json` (224 operations at v0.1.46: 94 GET, 90 POST, 23 PUT, 10 DELETE, 7 PATCH). Operations that exist upstream but are absent from the catalogue are "not committed", and the phase records that distinction in the provenance record rather than in prose.
- **D-05:** Each catalogue entry keeps its existing `security` class (`bearer` 202, `public` 11, `storefront` 9, `internal` 2). The two `internal` operations (`observe_connectivity_event`, `ingest_connectivity_usage`) are flagged for an explicit keep-or-exclude decision by the owner. Until that decision exists they stay in the catalogue unchanged, because removing a published operation would be a breaking change under the SDK's compatibility rule. — **Reversibility:** one-way — dropping a public operation from the catalogue breaks callers of `Call` and requires a version bump and migration notes.
- **D-06:** The 61 CLI catalogue tools that have no matching operation ID (`data/cli.json` entries with `transport: mcp`) are recorded as a known baseline fact in this phase and are not reconciled here. Reconciliation is Phase 2 (PAR-01).

### Drift detection and review
- **D-07:** The primary gate is a dependency-free Go test (runs under the existing `go vet` and `go test` CI, Go 1.22 floor, no new `go.mod` requirements) that checks the catalogue against the provenance record: operation IDs unique, every operation has method and path, checksum matches the pinned value.
- **D-08:** The contract-change diff is produced by a small script or test helper that compares two operation catalogues by operation ID and reports added, removed, and changed operations (path, method, parameters, required fields, `security`, body flags). It outputs a plain-text or Markdown report suitable for a pull request. `oasdiff` is documented as an optional upstream-side check against the full OpenAPI document, not a requirement of this repository's CI. — **Reversibility:** reversible — tooling can be swapped without affecting consumers.
- **D-09:** A catalogue change without a matching provenance-record update fails CI. Updating both together is the deliberate, reviewable act.

### Consumer inspection
- **D-10:** SPEC-01 requires that a consumer can inspect the pinned revision. Expose it through one small exported read-only accessor over the embedded provenance record, alongside the existing `Operations()`. Keep the surface minimal (revision, source reference, catalogue checksum, operation count). — **Reversibility:** one-way — a new exported symbol becomes a public API obligation, even at v0.x.
- **D-11:** Document the same information in `README.md` so it is discoverable without reading Go docs.

### Claude's Discretion
- File name and exact JSON schema of the provenance record (default suggestion: `data/contract.json`, embedded next to the existing data files).
- Name and exact shape of the exported accessor, subject to D-10's minimal surface.
- Whether the diff helper is a Go test helper, a `go run` tool in an `internal` or `tools` directory, or a script; it must not add runtime dependencies to the published module.
- Test names and fixtures.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Project scope
- `.planning/PROJECT.md` — core value, constraints (public SDK compatibility, parity, financial safety).
- `.planning/REQUIREMENTS.md` — SPEC-01 and SPEC-02 definitions and traceability.
- `.planning/ROADMAP.md` — Phase 1 goal, success criteria, and research flag.

### Research
- `.planning/research/SUMMARY.md` — roadmap implications and gaps to address.
- `.planning/research/ARCHITECTURE.md` — OpenAPI as wire contract plus a small semantic layer; provenance and spec-diff flow.
- `.planning/research/STACK.md` — Go 1.22 floor, standard-library-first design, `oasdiff` as optional tool.
- `.planning/research/PITFALLS.md` — pitfall 1 (OpenAPI drift) and the repository-specific signals.

### Existing code and data
- `data/operations.json` — the operation catalogue to be pinned and checked (224 operations).
- `data/cli.json` — CLI catalogue; only recorded as baseline in this phase.
- `catalog.go` — `Operation` type, embed directive, `Operations()` loader, `headerFields`.
- `operations.go` — `Client.Call` and parameter validation driven by the catalogue.
- `.github/workflows/ci.yml` — current CI (`go vet`, `go test`, pinned action SHAs, Go version from `go.mod`).
- `README.md` — public description of the SDK and the no-debit statement.

No external specs are checked in; the upstream OpenAPI document and its location are an open item (see D-01, D-03).

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `catalog.go` loads `data/operations.json` and `data/cli.json` through `go:embed` with a `sync.Once`; a provenance file can be embedded and loaded the same way.
- `Operation` already carries `ID`, `Method`, `Path`, `Tag`, `Security`, body flags, and path/query/header parameters with `Required`, which is the material a diff needs.
- `surface_test.go` and `client_test.go` show the repository's test style (standard library `testing`, `httptest`, no third-party test packages).

### Established Patterns
- Standard-library only; `go.mod` has no `require` entries and declares `go 1.22`.
- Published module path `github.com/Lifecycle-Innovations-Limited/carrier-go`; `TestPublicModulePath` guards it.
- CI pins GitHub Actions by commit SHA and takes the Go version from `go.mod`.

### Integration Points
- New provenance data sits beside `data/operations.json` and is embedded by `catalog.go`.
- The drift test runs inside the existing `go test ./...` CI job.
- Because the repository is a publish target for `carrier.llc sdks/go`, any new file here must also exist upstream or be preserved by the publish process; otherwise the next publish may overwrite it. Planning must confirm how publishing treats files not present upstream.

</code_context>

<specifics>
## Specific Ideas

No specific requirements from the user beyond the project brief: keep the Go client in lockstep with the Carrier OpenAPI surface, make the pinned contract inspectable, and avoid breaking changes without a version bump and migration notes.

</specifics>

<deferred>
## Deferred Ideas

- Reconciling the 61 CLI-only (MCP) tools with operation IDs — Phase 2.
- A shared semantic operation catalogue and generated tool projections — Phase 2.
- Financial-effect classification per operation and retry policy — Phase 3.
- Exported Go API snapshot and release-to-contract traceability in release notes — Phase 4.
- Adopting `oapi-codegen` for model generation — revisit only after the upstream spec is identified and pinned.

</deferred>

---

*Phase: 1-Contract and Compatibility Baseline*
*Context gathered: 2026-12-04*
