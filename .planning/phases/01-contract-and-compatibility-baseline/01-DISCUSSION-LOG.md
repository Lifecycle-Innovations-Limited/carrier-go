# Phase 1: Contract and Compatibility Baseline - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-12-04
**Phase:** 1-Contract and Compatibility Baseline
**Areas discussed:** Contract source and pinning, Supported operation boundary, Drift detection and review, Consumer inspection

Mode: `--auto`. All gray areas were selected automatically and the recommended option was chosen for each. No questions were put to the user.

---

## Contract source and pinning

| Option | Description | Selected |
|--------|-------------|----------|
| Provenance record (upstream ref, revision, catalogue SHA-256) | Small checked-in file; no redistribution of the full spec | ✓ |
| Vendor the full OpenAPI document | Self-contained, but redistribution rights and upstream location unknown | |
| Fetch the spec at CI time from a URL | Needs a stable public URL that is not established | |

**Choice:** `[auto]` Provenance record, with the upstream revision marked unresolved if it cannot be identified.
**Notes:** Repository history shows it is published from `carrier.llc sdks/go`, so the catalogue is a synced artefact.

---

## Supported operation boundary

| Option | Description | Selected |
|--------|-------------|----------|
| Supported = everything in `data/operations.json` | Matches what `Call` can invoke today; no breaking removals | ✓ |
| Curate a smaller supported subset | Cleaner contract, but removing published operations is breaking | |
| Treat `internal` security class as unsupported now | Reasonable, but removal needs a version bump; deferred to owner decision | |

**Choice:** `[auto]` Everything in the catalogue is supported; the two `internal` operations are flagged for an owner decision.
**Notes:** 224 operations; 61 CLI tools without matching operation IDs recorded as a baseline fact only.

---

## Drift detection and review

| Option | Description | Selected |
|--------|-------------|----------|
| Dependency-free Go test plus a small catalogue-diff helper | Fits Go 1.22 floor and existing CI | ✓ |
| `oasdiff` in this repository's CI | Strong breaking-change detection, but needs the full spec here | |
| Manual review only | No automation; does not satisfy SPEC-02 | |

**Choice:** `[auto]` Go test and diff helper; `oasdiff` stays an optional upstream check.

---

## Consumer inspection

| Option | Description | Selected |
|--------|-------------|----------|
| Minimal exported read-only accessor plus README note | Satisfies "a consumer can inspect" | ✓ |
| README/data file only | No new public symbol, but not inspectable from Go | |
| Rich exported contract model | Larger public API obligation than needed | |

**Choice:** `[auto]` Minimal accessor and README.

---

## Claude's Discretion

- Provenance file name and schema, accessor name and shape, diff helper form, and test fixtures.

## Deferred Ideas

- CLI/operation reconciliation (Phase 2), semantic catalogue (Phase 2), financial-effect classification and retry policy (Phase 3), exported API snapshot and release traceability (Phase 4), `oapi-codegen` adoption.
