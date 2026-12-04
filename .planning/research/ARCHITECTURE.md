# Architecture Research

**Domain:** Public Go SDK for a REST API with MCP and CLI surfaces  
**Researched:** 2026-12-04  
**Confidence:** MEDIUM

## Standard Architecture

### System Overview

Keep the existing SDK and make a small shared contract layer the authority for operations exposed through REST helpers, MCP, and CLI. OpenAPI should remain authoritative for HTTP paths, methods, payloads, and responses; add a narrow semantic manifest only for information OpenAPI does not express reliably, especially safety meaning, tool descriptions, and invocation behavior.

```text
                 Carrier OpenAPI + semantic manifest
                              │
             ┌────────────────┴─────────────────┐
             │ contract validation / generation │
             └────────────────┬─────────────────┘
                              │
                     Shared operation catalog
                  name • schema • safety • errors
                    ┌─────────┼──────────┐
                    │         │          │
               REST API    MCP tools   CLI tools
               methods     list/call   args/exec
                    └─────────┼──────────┘
                              │
                      Shared HTTP transport
                              │
                       Carrier API
```

Do not make one interface call another interface. Each surface adapts the same operation contract to its own wire format and delegates HTTP execution to the REST transport. Keep the catalog and generated artifacts small enough that the current SDK remains easy to maintain.

### Component Responsibilities

| Component | Responsibility | Typical implementation |
|-----------|----------------|------------------------|
| OpenAPI contract input | Defines HTTP operation IDs, paths, methods, request and response schemas | Track a pinned API spec revision or checked-in spec snapshot; record the upstream revision used for each SDK release |
| Semantic operation catalog | Adds stable SDK/tool names, user-facing descriptions, safety classification, argument mapping, and retry policy | Typed Go descriptors associated with OpenAPI operation IDs; explicit entries for operations exposed to agents or CLI users |
| REST transport and public methods | Applies auth, context, timeouts, encoding, status handling, and typed Go results | One shared `Client`/`Call` path; convenience methods call it instead of duplicating HTTP logic |
| MCP adapter | Projects catalog entries as MCP tools and maps calls/results/errors to MCP protocol forms | `tools/list` definitions from catalog; `tools/call` dispatches through shared operation execution |
| CLI adapter | Projects operations as CLI definitions and encodes invocations as argument vectors | Preserve argument-list process invocation; map flags/arguments to the catalog schema and use the shared request executor where in-process |
| Parity and compatibility checks | Detects missing, renamed, schema-drifted, and semantically unsafe operations | CI contract diff plus normalized comparisons of REST/MCP/CLI descriptions and representative call behavior |
| Release contract | Associates package version, API contract revision, and migration notes | Tagged Go module release with checked-in compatibility evidence |

### Recommended Project Structure

Adapt this to the package layout already present; do not move public packages solely to match this sketch.

```text
.
├── openapi/                 # pinned upstream contract or provenance metadata
├── internal/
│   ├── contract/            # operation descriptors and semantic overlays
│   ├── transport/            # shared HTTP request/response path
│   ├── mcp/                  # MCP projection and invocation adapter
│   ├── cli/                  # CLI definitions and invocation adapter
│   └── parity/               # normalized contract checks and fixtures
├── client.go                # stable public client and common configuration
├── operations.go            # public convenience methods (existing API shape)
└── go.mod
```

**Structure rationale:** Keep the contract and adapters internal so they can evolve without expanding the public Go API. Keep public methods small and typed. If `RESTTools`, MCP `Tools`, and CLI `Tools` already exist as public functions, preserve those signatures and change their backing definitions incrementally.

## Architectural Patterns

### Pattern 1: Contract-backed operation catalog

**What:** Use OpenAPI `operationId` as the stable join key between API operations and SDK metadata. Add a typed overlay only for concepts missing from the API schema: MCP/CLI names and descriptions, explicit safety classification, or deliberate input aliases. Validate every exposed operation maps to exactly one known operation ID.

**When to use:** When one API operation is surfaced in multiple SDK interfaces and must keep the same required fields, optionality, meaning, and response semantics.

**Trade-offs:** A checked-in catalog duplicates a little metadata but makes gaps and safety policy visible. Full code generation reduces repetitive mappings but can create churn or awkward Go APIs; use generation for mechanical schema artifacts, not as the sole owner of public naming or financial meaning.

**Example:**

```go
type SafetyClass uint8

const (
    ReadOnly SafetyClass = iota
    StateChangeNoImplicitCharge
    ExplicitFinancialAction
)

type Operation struct {
    ID          string // OpenAPI operationId
    RESTName    string
    MCPName     string
    CLIName     string
    Safety      SafetyClass
    InputSchema []byte
}
```

Use an enum or typed policy rather than inferring safety from words such as `create`, `price`, or `intent`.

### Pattern 2: Thin surface adapters over shared execution

**What:** Make REST convenience methods, MCP calls, and CLI invocations normalize inputs into one internal operation request. The shared executor validates required arguments, applies auth and request configuration, dispatches the HTTP operation, and produces a common result/error model. Each adapter then renders that result in its own protocol format.

**When to use:** When equivalent calls must have identical endpoint selection, argument meaning, and business outcome across integrations.

**Trade-offs:** The shared executor becomes a critical boundary and needs a clear extension point for API-specific request/response types. Avoid a generic dynamic dispatcher for the entire public SDK if typed Go methods are useful to callers.

### Pattern 3: Differential parity gates

**What:** Treat parity as a set of explicit assertions, not as three separately maintained tool lists. Normalize each surface's definitions to a canonical tuple: operation ID, public name/alias, description intent, required and optional inputs, types/enums, safety class, and result/error behavior. Compare each surface projection to the catalog. Add behavior checks for requests sent to a mock HTTP server so a matching tool schema cannot hide a different path or method.

**When to use:** At every API contract update, SDK change, and release candidate.

**Trade-offs:** Text descriptions may need deliberate normalization or review because identical wording is not required for semantic equivalence. A mechanical schema diff catches structure; a small reviewed safety table catches intent.

## Data Flow

### Request Flow

```text
Caller (Go / MCP tool call / CLI command)
        ↓
Surface adapter parses and validates its envelope
        ↓
Canonical operation ID + normalized arguments + context
        ↓
Shared executor selects operation and applies safety/retry policy
        ↓
Shared REST transport → Carrier endpoint
        ↓
Common typed response or common SDK error
        ↓
Surface adapter formats Go value / MCP result / CLI output
```

### Key Data Flows

1. **Contract update:** New upstream OpenAPI revision → diff against pinned revision → classify additions, compatible changes, and breaks → update generated types/catalog overlays → run adapter parity and behavior checks → document SDK/API revision in release.
2. **Tool discovery:** MCP and CLI definitions are projected from catalog data; REST tool definitions use the same inputs and safety description. The SDK should not independently reconstruct the endpoint or required fields in each `Tools` method.
3. **Invocation:** MCP `tools/call`, CLI execution, or a public Go method resolves to one operation ID. Inputs converge before HTTP serialization, so each interface calls the same path and method and uses the same error interpretation.
4. **Result and error:** Transport errors and Carrier API errors become a shared SDK error with status/code/context. MCP maps an execution/business failure into a tool result marked `isError`; protocol-shape errors remain MCP protocol errors. CLI and REST expose the same underlying cause through their native return/output forms.
5. **Financial safety:** A catalogue response containing a price remains data. Creating an intent or product remains a state-changing provisioning operation with no implicit wallet debit. A debit, if supported in future, must be a distinct, explicit operation with a separate safety class and confirmation semantics. Never infer permission to charge from a price field or from a generic create verb.

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 0-1k SDK consumers | Keep one module, one shared transport, internal catalog, and CI checks. Optimize for clarity and a stable Go API. |
| 1k-100k consumers | Improve contract-diff review, generated API coverage reports, and release compatibility notes. Keep adapters in-process unless operational evidence says otherwise. |
| 100k+ consumers | User count alone does not justify splitting a client library. Split packages only if independent versioning or dependency isolation materially helps consumers; the module remains a lightweight client. |

### Scaling Priorities

1. **First bottleneck:** Contract changes outpace manual updates to three tool lists. Generate mechanical schema data and gate every exposed operation against the catalog.
2. **Second bottleneck:** Tests assert only names and schemas, allowing path, error, or safety meaning to drift. Add dispatch-level fixtures and safety assertions for state-changing operations.

## Anti-Patterns

### Anti-Pattern 1: Three hand-maintained operation inventories

**What people do:** Define REST tool descriptors, MCP tools, and CLI tools independently.

**Why it's wrong:** Required fields, defaults, names, and descriptions drift silently; clients may make different calls for apparently equivalent tools.

**Do this instead:** Keep one catalog and derive each interface's projection from it. If a surface needs different presentation, store only the surface-specific label or encoding as an explicit overlay.

### Anti-Pattern 2: Generate all public behavior directly from OpenAPI

**What people do:** Treat an HTTP schema generator as the complete SDK and agent contract.

**Why it's wrong:** OpenAPI describes HTTP shapes but does not define all MCP/CLI interaction choices or Carrier's no-implicit-debit guarantee. It also does not prescribe compatibility CI or prove a live implementation matches the description.

**Do this instead:** Use OpenAPI for wire facts and a small reviewed semantic layer for SDK naming, tool text, safety, and retry behavior. Validate generated outputs against the checked-in upstream revision.

### Anti-Pattern 3: Retry every failed request

**What people do:** Apply a general retry policy to all HTTP calls, including state-changing calls after timeouts.

**Why it's wrong:** A timeout does not prove the server did not perform the operation; retries can duplicate provisioning or other side effects. The available project context does not establish Carrier idempotency-key support.

**Do this instead:** Default to no automatic retries for state-changing operations unless Carrier documents an idempotency mechanism and the SDK preserves a caller-supplied key across retries. Keep read-only retry policy bounded and configurable.

### Anti-Pattern 4: Describe safety only in generated tool prose

**What people do:** Rely on descriptions like “creates an intent” to communicate payment behavior.

**Why it's wrong:** Prose can drift and callers may not see it. A price field can be misread as authorization to charge.

**Do this instead:** Make safety classification structured metadata, assert it for all three projections, and keep any future wallet debit as a separate explicit operation. Add regression coverage that intent/product creation never invokes a debit operation.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Carrier REST API | Shared authenticated HTTP transport | Pin API base URL/configuration per client; preserve caller context and timeouts; map API errors once. |
| Carrier OpenAPI publication | Versioned contract input | Record the spec source and revision; a spec diff is a review signal, not proof of behavioral compatibility. |
| MCP clients | Streamable HTTP and MCP tool definitions | MCP `tools/list` includes `inputSchema`; map execution errors into MCP tool results and retain protocol errors for malformed MCP messages. |
| Carrier CLI binary | Process invocation with argument vector | Keep `exec.Command` arguments separate from shell text; catalog metadata should govern exposed commands and their required inputs. |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| OpenAPI ↔ semantic catalog | Stable operation ID and validation | Fail CI when an exposed operation is absent or an ID is duplicated/changed without an explicit migration. |
| Catalog ↔ REST methods | Direct typed dispatch | Public methods retain Go types and converge on shared transport behavior. |
| Catalog ↔ MCP adapter | Schema projection and operation dispatch | Adapt protocol envelopes only; do not add separate business logic. |
| Catalog ↔ CLI adapter | Argument/schema projection and operation dispatch | Preserve explicit command naming and argument validation. |
| Transport ↔ adapters | Common result/error types | Translate errors at the boundary while retaining status, API code, and cause. |

## Build Order for the Existing SDK

1. **Inventory the current public contract.** Snapshot existing operation IDs, Go signatures, REST/MCP/CLI tool names and schemas, request paths, and safety behavior. Treat this as a compatibility baseline; do not redesign working APIs before the baseline is clear.
2. **Pin the upstream contract and define semantic metadata.** Link existing OpenAPI operations to catalog entries. Add only missing semantics such as safety class and adapter labels. Resolve API revision/provenance before automating generation.
3. **Route adapters through shared descriptors and transport.** Migrate existing tool builders and dispatch paths in small slices while preserving exported function signatures. Do not change public package structure unless needed.
4. **Add parity checks in layers.** First compare operation coverage and schemas; next compare path/method and normalized request behavior; then assert error mapping and safety invariants. Fail CI for unreviewed missing or changed operations.
5. **Establish compatibility and release gates.** Compare the pinned OpenAPI revision to its proposed update, classify SDK public API changes, and publish tagged releases with API revision and migration notes. Go module guidance treats v1 minor/patch releases as backward compatible; breaking public API changes require a major release, and v2+ uses a `/v2` module path.

This order puts discovery and contract decisions ahead of code generation, then builds parity evidence before changing release behavior. It lets the project improve alignment without rewriting the existing clients.

## Confidence and Unknowns

- **High confidence in the central pattern:** one HTTP contract plus explicit semantic metadata and shared adapter inputs is the least duplicative way to prevent drift across three views.
- **Medium confidence in the protocol mapping:** official MCP documentation defines `tools/list`, `inputSchema`, tool results, and error categories; exact compatibility depends on the MCP version implemented by this SDK.
- **Medium confidence in Go release guidance:** official Go module documentation supports compatibility-preserving v1 releases and `/vN` paths for v2+. Confirm the repository's actual module path and release policy before changing tags.
- **Unknown:** which OpenAPI document/revision is authoritative and whether the SDK repository can pin it. The current project context establishes the API relationship but does not identify the spec location.
- **Unknown:** whether Carrier supports idempotency keys or guarantees that intent/product creation has no charge side effect at the server boundary. The stated product requirement is explicit; validate it against authoritative Carrier API documentation before implementing retry rules or safety assertions.
- **Unknown:** whether parity should compare the SDK's own REST/MCP/CLI tool definitions or compare to a separately deployed Carrier MCP/CLI surface. Current context describes SDK-provided definitions; roadmap should target those first.

## Sources

- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) — operation IDs, HTTP request/response schemas, and scope of the description standard. Source-derived confidence: LOW from the research provider; verify the relevant section against the pinned OAS edition before implementation.
- [MCP 2025-11-25 tools specification](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) — tool listing, `inputSchema`, tool calls, and execution errors. Source confidence: MEDIUM.
- [Go module compatibility FAQ](https://go.dev/doc/faq) — import compatibility rule and major-version paths. Source confidence: MEDIUM.
- [Go module version numbers](https://go.dev/doc/modules/version-numbers) — compatibility meaning of major, minor, patch, and v0 versions. Source confidence: MEDIUM.
- [Go module release workflow](https://go.dev/doc/modules/release-workflow) — publishing and compatibility expectations. Source confidence: MEDIUM.
- [Adyen API idempotency guidance](https://docs.adyen.com/development-resources/api-idempotency) and [PayPal REST request IDs](https://developer.paypal.com/api/rest/requests/) — adjacent-domain examples supporting safe retry design; not evidence that Carrier implements these mechanisms. Source confidence: LOW from web search.

---
*Architecture research for: Carrier Go SDK*  
*Researched: 2026-12-04*
