# Feature Research

**Domain:** Public Go SDK and REST/MCP/CLI adapters for a programmable eSIM and mobile-connectivity API
**Researched:** 2026-12-04
**Confidence:** MEDIUM

## Feature Landscape

This is a follow-on milestone for an already published SDK (`v0.1.46`), not a greenfield SDK. The project brief marks API access, REST/MCP Streamable HTTP/CLI exposure, plain tool definitions, and the no-implicit-wallet-debit behavior as already present. Its active goals are OpenAPI alignment, semantic parity among adapters, predictable tagged releases, and explicit financial safety. Items marked **Existing / stated goal** below come directly from the project brief; recommendations add testable quality bars.

### Table Stakes (Users Expect These)

Features users assume exist. Missing these makes the public SDK or its adapters unreliable.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **Existing:** Client exposes Carrier API operations through Go | The package's basic purpose is to let Go services call Carrier | MEDIUM | Already validated in PROJECT.md. Keep the SDK's public operations traceable to the current API contract. |
| OpenAPI operation and model coverage is checked in CI | A public client that silently lags the API becomes incomplete or returns stale shapes | MEDIUM | **Stated goal:** OpenAPI alignment. Test that each supported operation ID maps to an SDK call and that generated/maintained models match the pinned spec. Fail CI on unreviewed spec or generated-code drift. |
| Context, HTTP client, endpoint, and auth are configurable | Services need cancellation, deadlines, test transports, and non-default environments | MEDIUM | Verify requests use caller context; permit injected `*http.Client` and base URL without global mutation. Follow Go's context guidance. |
| Useful, inspectable errors | Callers need to distinguish transport, HTTP/API, decode, and cancellation failures | MEDIUM | Preserve status and response/request identifiers where available; wrap with `%w` so `errors.Is`/`errors.As` work. Do not make callers parse error strings. |
| Mutation retries are bounded by safety | Provisioning can create duplicate or costly state if replayed after an ambiguous timeout | HIGH | Retry read-only calls only under documented transient conditions. Retry mutations only where the API provides a documented idempotency/request key and the SDK actually sends it. Respect cancellation and retry limits. |
| Pagination is complete and ergonomic where the API paginates | Returning only the first page can silently omit catalogue or resource data | MEDIUM | Expose a page iterator or explicit page methods; test final-page, empty-page, and mid-stream error behavior against API semantics. |
| **Existing:** REST, MCP, and CLI expose equivalent operation semantics | Services and agents should get the same operation behavior whichever surface they use | HIGH | **Stated goal:** parity. For each operation compare names/IDs, required and optional arguments, defaults, descriptions, and side effects. Share one canonical tool-definition source where practical. |
| **Existing:** plain tool definitions are available to consumers | Agent hosts need machine-readable tools that can be registered without bespoke translation | MEDIUM | Already validated. Keep schemas JSON-serializable, deterministic, and validated as object-root schemas; descriptions should state units, defaults, and effect. |
| MCP transport follows the intended protocol version | MCP clients depend on protocol negotiation and exact transport behavior | MEDIUM | **Existing:** Streamable HTTP is stated in the brief. Pin the target MCP version and validate initialize/negotiation, tool listing/calls, HTTP status/content handling, and transport errors. |
| CLI execution passes arguments safely and reports errors consistently | Go services need predictable invocation and must not have command input interpreted by a shell | MEDIUM | **Existing:** CLI starts a binary with an argument list. Test exact argv construction, cancellation, exit status, and stderr/stdout handling; do not build shell command strings. |
| **Existing:** intents/products do not debit a wallet implicitly | Catalogue prices are descriptive data, not authorization to charge | HIGH | **Stated goal and existing API semantic:** tests must assert create-intent/create-product calls cannot trigger wallet debit, including through all three tool surfaces. Document any distinct explicit charge action separately. |
| Tagged release is installable by module path and version | Consumers pin Go modules and need a reliable released artifact | MEDIUM | **Stated goal:** predictable tagged releases. Each tag should point to the tested commit, match module version rules, and be retrievable using the documented `go get ...@version` command. Publish release notes and upgrade notes. |

### Differentiators (Competitive Advantage)

Features that align especially closely with Carrier's cross-surface and agent-facing value.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| One canonical operation contract generates or validates REST/MCP/CLI tools | Prevents semantic drift at its source and gives services one predictable meaning across adapters | HIGH | Prefer a shared normalized definition built from the pinned OpenAPI contract. Add a parity test that compares every exported surface by operation ID and canonical schema. |
| Explicit non-billing guarantees in schema, docs, and executable tests | Agents and integrators can reason about cost before invoking provisioning actions | MEDIUM | Put the no-debit statement on intent/product creation tool descriptions and package docs. Add contract-level tests proving no wallet-charge operation is invoked or implied. Keep “price shown” and “charge requested” distinct. |
| Safe-by-default tool metadata and output shape | Easier agent registration and fewer accidental high-impact calls | MEDIUM | For MCP, expose truthful read-only/idempotent/destructive hints where supported, but treat these annotations only as client guidance. Add examples of valid arguments and predictable structured results. User confirmation remains a host responsibility. |
| Spec-to-release traceability | Consumers can tell which upstream API contract and SDK tag they have | MEDIUM | Record the pinned OpenAPI revision and generation/tool versions; include them in release artifacts or a generated manifest. CI should produce a useful spec diff and fail on unexplained drift. |
| Generated compatibility and release evidence | Makes “predictable releases” measurable rather than a promise | MEDIUM | For every tag, run the same checks as CI, verify module resolution at the tag, publish changelog and migration notes, and retain a release checklist/artifact. Avoid calling v0 stable; Go's stability expectation attaches from v1. |
| Agent-oriented operational examples | Reduces integration time for both services and agents | LOW | Provide one short example each for Go REST use, MCP tool discovery/call, and CLI tool invocation. Include cancellation and safe handling of a provisioning timeout. |
| eSIM lifecycle examples grounded in Carrier's API model | Makes the SDK understandable for connectivity use cases rather than a generic HTTP wrapper | LOW | Illustrate catalogue lookup → intent creation → explicit next step using actual API semantics. Do not invent activation, install, or billing capabilities absent from the Carrier OpenAPI contract. |

### Anti-Features (Commonly Requested, Often Problematic)

Features that look convenient but weaken correctness, safety, or compatibility.

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Implicit wallet debit when creating an intent or product | “One call” onboarding seems convenient | Violates the project's financial-safety invariant; catalogue price is not consent to charge and agents may invoke tools without recognizing a side effect | Keep intent/product creation non-billing. Model any charge as a separate, explicit API operation with its own documented inputs and tests if the API supports it. |
| Automatic retry of every failed request | Hides transient network failures | Replaying a mutation after a lost response can duplicate provisioning or charges; retries can also exceed caller deadlines | Retry only documented safe/idempotent requests; require server-supported idempotency for mutations; cap attempts and honor context. Otherwise return an error that signals an ambiguous outcome. |
| Three independently authored tool catalogs | Lets each surface evolve quickly | Names, required fields, defaults, or descriptions diverge while superficially looking equivalent | Maintain one canonical tool contract and emit/adapt to REST/MCP/CLI shapes; test semantic equality across all surfaces. |
| Shell-string command construction in the CLI adapter | Easy to concatenate command text | Shell parsing changes argument meaning and risks injection or quoting bugs | Continue passing an executable and discrete argv entries; test spaces and metacharacters as ordinary argument data. |
| Unreviewed wholesale code generation on every OpenAPI change | Fast path to apparent coverage | Generated code can create noisy API churn, poor idiomatic Go, or accidental source/API breaks | Pin generator and config, validate and diff the spec, review generated diffs, and isolate customization. Generation is an implementation tactic, not the acceptance criterion. |
| Silent API-version pinning or silent “latest” behavior | Simplifies client setup | Consumers cannot predict which contract or server behavior a release targets | Document the SDK's compatibility policy and default API version; expose override only if the server supports it, and test it. |
| Breaking public Go API changes in a patch/minor release | Easier internal refactoring | Consumers cannot safely upgrade pinned modules; v0 already carries no Go compatibility guarantee, making explicit release policy particularly important | Keep a public API compatibility check; document breaks and migration paths; use the appropriate major module path when a stable v1+ API later makes a break necessary. |
| Exposing every upstream endpoint before it has a stable contract | Maximizes apparent completeness | Unreviewed or unstable operations become public compatibility obligations and may carry unclear side effects | Track operation coverage and consciously mark exclusions/experimental support; add endpoints with stable types, documented errors, and safety classification. |
| Treating MCP annotations as authorization or a confirmation gate | Tool metadata appears to label risky actions | MCP annotations are hints; they do not enforce permission or user approval | Keep enforcement in the actual API/server and host policy. Make annotations accurate and descriptions explicit, then verify adapter calls preserve server-side safeguards. |

## Feature Dependencies

```text
Pinned OpenAPI revision + validation
    └──requires──> operation/model coverage map
                       └──requires──> REST adapter contract tests
                                          └──requires──> shared semantic parity tests
                                                             ├──> MCP tool schema and call tests
                                                             └──> CLI tool schema and invocation tests

Error + context + retry contract
    └──requires──> idempotency support understood per operation
                       └──requires──> safe provisioning retry behavior

No-implicit-debit invariant
    └──requires──> classify side effects for each mutation
                       └──enhances──> explicit MCP/CLI descriptions and safety tests

Release workflow
    └──requires──> deterministic CI checks and a pinned module/spec state
                       └──enhances──> versioned tags, release notes, and consumer pinning
```

### Dependency Notes

- **OpenAPI coverage requires a pinned source revision:** without a known spec input, “aligned” has no stable test baseline.
- **Parity tests require a canonical representation:** compare behavior and argument semantics, not byte-for-byte transport envelopes, because MCP and CLI necessarily encode invocation differently.
- **Safe mutation retries require API-level idempotency:** a client-side retry flag alone cannot guarantee deduplication after an uncertain network result.
- **Financial safety requires operation classification:** identify reads, non-billing mutations, provisioning mutations, and any explicit billing operation before assigning retry policy or tool metadata.
- **Predictable tags require a release gate:** release notes and version tags are only useful if the tag resolves to the commit whose contract checks passed.

## MVP Definition

For this milestone, “MVP” means the smallest set of gates needed to make the existing public SDK trustworthy against the stated goals, not a replacement SDK launch.

### Launch With (v1)

- [ ] Pin and validate the OpenAPI input; report operation/model drift in CI — directly satisfies the alignment goal.
- [ ] Define a coverage/parity test mapping each supported operation across REST, MCP, and CLI — catches semantic drift before release.
- [ ] Add regression tests asserting intent/product creation does not debit a wallet through any surface — protects the named financial invariant.
- [ ] Document retry and timeout behavior, with automatic retries disabled for unsafe mutations unless server idempotency is proven — prevents duplicate provisioning after ambiguous failures.
- [ ] Make tagged release steps reproducible and verify the published tag resolves with Go module tooling — enables consumers to pin versions.
- [ ] Publish release notes and migration notes for any public API change — meets the compatibility constraint.

### Add After Validation (v1.x)

- [ ] Add stronger typed error accessors or typed error categories if current API callers cannot reliably inspect status/code/request ID — trigger: consumer integration feedback shows string parsing or lost context.
- [ ] Add operation-specific idempotency support where Carrier's server contract supports it — trigger: API confirms key semantics, retention, and duplicate response behavior.
- [ ] Add a release provenance/contract manifest — trigger: multiple services need to trace SDK release to exact spec revision.
- [ ] Add examples for each supported adapter — trigger: support questions or adoption friction point to repeated setup mistakes.

### Future Consideration (v2+)

- [ ] Stable v1 Go API and formal compatibility promise — defer until exported surface has settled; the existing v0 version does not itself promise compatibility.
- [ ] Expand support to every newly added OpenAPI operation — defer until each operation's stability, side effects, and public Go shape are reviewed.
- [ ] Streaming/event or webhook helpers — defer unless the SDK scope or Carrier contract explicitly includes them; they are not established by this project brief.

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Wallet no-debit invariant tests across all adapters | HIGH | MEDIUM | P1 |
| OpenAPI pin, validation, and drift report | HIGH | MEDIUM | P1 |
| REST/MCP/CLI operation parity contract tests | HIGH | HIGH | P1 |
| Predictable tagged release gate and notes | HIGH | MEDIUM | P1 |
| Mutation retry and idempotency policy | HIGH | MEDIUM | P1 |
| Context-aware typed errors and configurable HTTP transport | HIGH | MEDIUM | P2 |
| eSIM workflow examples for all surfaces | MEDIUM | LOW | P2 |
| Stable v1 API compatibility promise | HIGH | MEDIUM | P2, after API review |

**Priority key:**
- P1: Must have for this milestone's stated goals
- P2: Should have, add when possible
- P3: Nice to have, future consideration

## Competitor Feature Analysis

This is a qualitative pattern comparison, not a market-share ranking. SDK/project-specific claims are based on public documentation and should be rechecked against the exact release before implementation.

| Feature | Stripe Go pattern | eSIM Go public API docs | Recommended Carrier approach |
|---------|-------------------|-------------------------|------------------------------|
| Typed errors | Exposes structured error types and fields | Documents HTTP error codes and JSON error responses | Preserve status, API code/message, and request ID in inspectable Go errors; keep errors.Is/As useful. |
| Retries/idempotency | SDK documents bounded retries and idempotency keys | Rate-limit docs describe throttling behavior and Retry-After | Retry reads conservatively; require API-level deduplication before mutation retries; honor Retry-After where Carrier defines it. |
| Provisioning / purchase semantics | Payment API separates distinct operations | eSIM docs expose order flows and validation/transaction distinctions | Make Carrier intent/product creation's no-debit meaning explicit; never infer charging from catalogue price. |
| API contract and generated surface | SDKs evolve alongside API versioned operations | Public API references expose versioned operations | Tie Carrier's Go operation coverage and all adapter tool schemas to a pinned OpenAPI revision. |

## Sources

- [Go module release workflow](https://go.dev/doc/modules/release-workflow) — versioned tags and publishing.
- [Go module version numbers](https://go.dev/doc/modules/version-numbers) and [major version updates](https://go.dev/doc/modules/major-version) — compatibility and semantic import versioning.
- [Go context cancellation](https://go.dev/doc/database/cancel-operations) and [Go error handling](https://go.dev/doc/tutorial/handle-errors) — context and error conventions.
- [OpenAPI Specification](https://spec.openapis.org/oas/) — normative API contract.
- [OpenAPI Generator CLI usage](https://openapi-generator.tech/docs/usage/) and [Go client generator](https://openapi-generator.tech/docs/generators/go/) — validation and generation options.
- [oasdiff](https://github.com/oasdiff/oasdiff) — OpenAPI change and breaking-change comparison tooling.
- [MCP tools specification](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/server/tools.mdx) and [Streamable HTTP specification](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/transports/streamable-http.mdx) — tool schemas and transport.
- [MCP tool annotations guidance](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/) — annotations are hints, not authorization.
- [Google AIP-194](https://google.aip.dev/194) and [AIP-155](https://google.aip.dev/155) — safe retries and request identification/idempotency.
- [Stripe Go SDK](https://github.com/stripe/stripe-go) — public Go SDK patterns for errors, retries, idempotency, and pagination.
- [eSIM Go rate limits](https://docs.esim-go.com/guides/rate_limits/) and [API reference](https://docs.esim-go.com/api/v2_4/) — eSIM integration conventions.
- [Carrier Go SDK overview](https://carrier.llc/sdks/) — Carrier SDK context; project-specific current-state claims above are taken from `.planning/PROJECT.md`.

---
*Feature research for: public Go SDK and agent-facing adapters for Carrier*
*Researched: 2026-12-04*
