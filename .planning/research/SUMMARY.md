# Project Research Summary

**Project:** carrier-go  
**Domain:** Public Go SDK for Carrier REST, MCP Streamable HTTP, and CLI integrations  
**Researched:** 2026-12-04  
**Confidence:** MEDIUM

## Executive Summary

`carrier-go` is an existing public Go module, currently at v0.1.46, that gives Go services and agents access to Carrier's mobile-connectivity API through REST, MCP, and CLI surfaces. This is a reliability and contract-alignment milestone, not a new SDK build. Preserve the current standard-library-first design and public API while establishing a pinned OpenAPI baseline, shared semantic operation metadata, and measurable parity among the three surfaces.

Start by identifying the authoritative API contract and recording the existing exported API, operation inventory, and behavior. Then make parity and safety checks dependable before tying tagged releases to tested commits and a specific API revision. The core invariant is that catalogue prices are data and intent/product creation never implicitly debits a wallet. The authoritative OpenAPI source, mutation idempotency guarantees, supported hosted MCP versions, and parity boundary still need validation.

## Key Findings

### Recommended Stack

Keep the existing Go 1.22 floor and standard-library-first approach (`net/http`, `encoding/json`, and `context`). Test the declared minimum and a current stable Go version. Use pinned OpenAPI validation and compatibility-diff tooling once the canonical spec is known. Generate only deterministic mechanical artifacts where useful; do not let broad code generation dictate public API or safety semantics. Keep the existing MCP transport unless a dependency evaluation confirms the official Go SDK fits the current Go floor and Carrier authentication needs.

**Core technologies:**

- Go modules and Go 1.22+: public SDK and compatibility floor, matching the existing `go.mod`.
- Standard-library HTTP, JSON, and context: existing transport, encoding, and cancellation foundations.
- Pinned Carrier OpenAPI plus reviewed semantic metadata: separate HTTP wire facts from tool and financial meaning.
- `oasdiff`, Go CI checks, and pinned GitHub Actions: reviewable contract drift and repeatable release evidence.

See [STACK.md](STACK.md).

### Expected Features

The milestone should make the existing SDK trustworthy and predictable. Measure OpenAPI coverage, cross-surface semantics, explicit no-debit behavior, and tagged-release integrity. Avoid turning complete API coverage into an obligation to expose unstable upstream operations.

**Must have (table stakes):**

- A pinned, validated API contract and CI coverage report for supported operations and models.
- REST, MCP, and CLI definitions and dispatch that agree on operation, inputs, defaults, safety meaning, and outcomes.
- Regression checks that catalogue prices remain data and intent/product creation never implies a wallet debit.
- Context-aware requests, configurable HTTP behavior where supported, and inspectable errors.
- A documented retry policy that forbids blind mutation retries without verified Carrier idempotency.
- Safe CLI argument-vector invocation and protocol-appropriate MCP negotiation, tool results, and errors.
- Tagged releases from reviewed, checked commits with compatibility and migration notes.

**Should have (competitive):**

- A canonical operation contract from which surface definitions are generated or validated.
- Structured safety metadata and explicit no-debit language in docs and tool definitions.
- Release-to-spec traceability and compatibility evidence.
- Short, API-grounded REST, MCP, and CLI integration examples after core gates exist.

**Defer:**

- A stable v1 compatibility promise until the exported API is reviewed and settled.
- Broad endpoint expansion without confirmed contract and consumer need.
- Mutation idempotency helpers until Carrier's key and duplicate-response semantics are verified.
- Additional public error or provenance APIs until consumer needs establish their value.

See [FEATURES.md](FEATURES.md).

### Architecture Approach

Use OpenAPI for HTTP paths, methods, payloads, and responses, with a small internal semantic catalog keyed by operation ID for tool names, descriptions, argument mappings, effects, and retry policy. Keep REST, MCP, and CLI as thin adapters over shared metadata and execution behavior. Preserve exported signatures while migrating incrementally. CI should compare normalized definitions and representative behavior; schema equality alone cannot prove matching execution or financial effect.

**Major components:**

1. Pinned OpenAPI input — versioned HTTP contract and change baseline.
2. Internal semantic operation catalog — stable IDs and explicit invocation and safety metadata.
3. Shared REST transport and typed public methods — common auth, context, serialization, and error behavior.
4. MCP and CLI adapters — project and invoke catalog operations using their native formats.
5. Parity and release gates — validate coverage, behavior, safety, compatibility, and tag provenance.

See [ARCHITECTURE.md](ARCHITECTURE.md).

### Critical Pitfalls

1. **OpenAPI drift** — pin the authoritative source and detect operation/schema changes in CI.
2. **False parity** — compare inputs, defaults, effects, errors, and results, not only tool counts.
3. **Misclassified financial effects** — classify by business behavior, not HTTP verbs or names; assert no implicit debit.
4. **Ambiguous mutation retries** — do not retry state changes without documented server idempotency and stable-key reuse.
5. **Public API or release breaks** — preserve exported Go compatibility and test the exact tagged module.
6. **MCP protocol mismatch** — test supported negotiation, session, content-type, and schema behavior.

See [PITFALLS.md](PITFALLS.md).

## Implications for Roadmap

### Phase 1: Contract and Compatibility Baseline

**Rationale:** Later alignment work needs a stable API and SDK baseline; the authoritative OpenAPI revision is currently unknown.  
**Delivers:** Exported API and operation inventory, current REST/MCP/CLI definitions, spec provenance and pinned revision or a documented blocker, and explicit effect/retry classifications.  
**Addresses:** OpenAPI alignment, operation coverage, compatibility, and mutation safety.  
**Avoids:** Comparing against a moving spec or silently expanding public compatibility obligations.

### Phase 2: Shared Contract and Surface Parity

**Rationale:** A narrow shared catalog can unify adapters after current behavior is recorded, without a disruptive rewrite.  
**Delivers:** Operation-ID-backed semantic metadata, normalized schema comparisons, and representative behavior checks for method, path, arguments, errors, and dispatch.  
**Addresses:** REST/MCP/CLI parity and machine-readable tool definitions.  
**Avoids:** Three independent inventories, broad generation churn, shell-string CLI calls, and protocol mismatches.

### Phase 3: Financial Safety and Failure Semantics

**Rationale:** Safety and ambiguous outcomes must be executable and cross-surface before release checks certify them.  
**Delivers:** Structured effect classifications, no-debit regression checks, documented bounded read retries, no mutation retries without verified Carrier idempotency, and cancellation/error checks.  
**Addresses:** Explicit wallet safety and reliable timeout behavior.  
**Avoids:** Treating price as consent, MCP annotations as authorization, and replaying consequential mutations.

### Phase 4: Predictable Tagged Releases

**Rationale:** Release automation can certify the contract and safety evidence from earlier phases.  
**Delivers:** Tag-triggered checks, minimum and current Go-version validation, module resolution at the exact tag, and release notes tied to compatibility changes and the API revision.  
**Addresses:** Predictable releases consumers can pin.  
**Avoids:** Releasing unchecked commits or tags consumers cannot resolve.

### Phase Ordering Rationale

- Establish spec provenance and a compatibility snapshot before generation or parity automation.
- Define a canonical operation contract before comparing adapters against it.
- Verify financial and retry invariants before release gates certify changes.
- Improve the implementation incrementally while preserving the current public API.

### Research Flags

Phases likely needing deeper research during planning:

- **Phase 1:** Locate the canonical Carrier OpenAPI source and relate it to `data/operations.json`.
- **Phase 2:** Confirm the hosted MCP protocol versions and whether parity includes separately deployed Carrier surfaces.
- **Phase 3:** Verify Carrier wallet, intent/product, and idempotency behavior from authoritative platform sources.
- **Phase 4:** Confirm consumer Go-version requirements and current tag/release workflow before changing policy.

Phases with standard patterns:

- **Phase 2 implementation mechanics:** Go internal packages, HTTP test servers, normalized contract tests, and argv-safe command invocation are established patterns after Carrier-specific questions are answered.
- **Phase 4 module mechanics:** Go documents tagged module releases and semantic import versioning; repository-specific workflow still needs inspection.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM | Go and repository evidence support the baseline; canonical OpenAPI source and exact compatible tool versions remain unverified. |
| Features | MEDIUM | Closely follows project goals; additional quality bars are research recommendations, not confirmed consumer requests. |
| Architecture | MEDIUM | Shared catalog and thin adapters fit the surfaces; deployed MCP and server idempotency details remain unknown. |
| Pitfalls | MEDIUM | Domain-specific failure modes are documented; Carrier's actual financial and idempotency behavior still needs authoritative confirmation. |

**Overall confidence:** MEDIUM

### Gaps to Address

- **Canonical OpenAPI source/revision:** Identify and pin it; record provenance with each release.
- **Carrier financial and idempotency guarantees:** Verify intent/product behavior, explicit charging, and duplicate-request responses before adding mutation retries.
- **MCP compatibility:** Confirm protocol versions against the hosted endpoint; SDK behavior alone does not prove server support.
- **Consumer and release policy:** Validate Go-version requirements and current tag workflow before changing the floor or declaring stable v1 compatibility.
- **Parity boundary:** Confirm whether parity means this SDK's own surfaces or also separately deployed Carrier MCP/CLI tools.

## Sources

### Primary (HIGH confidence)

- [Go module release workflow](https://go.dev/doc/modules/release-workflow), [module version numbers](https://go.dev/doc/modules/version-numbers), and [Go release policy](https://go.dev/doc/devel/release) — module tags, compatibility, and toolchain support.
- Repository evidence in `go.mod`, `.github/workflows/ci.yml`, `mcp.go`, and `data/operations.json`, as cited in STACK.md.
- `.planning/PROJECT.md` — current capabilities, goals, safety semantics, and public SDK constraints.

### Secondary (MEDIUM confidence)

- [MCP Go SDK protocol documentation](https://go.sdk.modelcontextprotocol.io/protocol/) and [MCP tools specification](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) — Streamable HTTP and tool contracts; Carrier compatibility remains to be checked.
- [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen), [oasdiff](https://github.com/oasdiff/oasdiff), [kin-openapi](https://pkg.go.dev/github.com/getkin/kin-openapi/openapi3), and [Spectral](https://stoplight.io/open-source/spectral) — generation, contract diff, and validation options.
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html), [Go context cancellation](https://go.dev/doc/database/cancel-operations), and [Go error handling](https://go.dev/doc/tutorial/handle-errors).

### Tertiary (LOW confidence)

- [Adyen idempotency](https://docs.adyen.com/development-resources/api-idempotency), [PayPal request IDs](https://developer.paypal.com/api/rest/requests/), and [Google AIP-194](https://google.aip.dev/194) / [AIP-155](https://google.aip.dev/155) — adjacent-provider patterns only; these do not prove Carrier support.
- Competitor and eSIM integration examples in FEATURES.md are illustrative, not a validated market ranking or Carrier contract source.

---
*Research completed: 2026-12-04*  
*Ready for roadmap: yes, with validation gaps carried forward.*
