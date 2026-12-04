# Pitfalls Research

**Domain:** Public Go SDK for Carrier REST, MCP, and CLI surfaces  
**Researched:** 2026-12-04  
**Confidence:** MEDIUM

## Critical Pitfalls

### 1. OpenAPI and SDK operations drift

**What goes wrong:** Endpoints, parameters, security, payloads, or side effects change upstream while the SDK continues using stale operation data.

**Why it happens:** The SDK operation catalogue and the service API contract can evolve independently; a successful local build only validates the checked-in snapshot.

**How to avoid:** Identify and pin the authoritative OpenAPI revision. In CI, compare operation IDs, paths, methods, parameters, required fields, security, and schemas. Review generated or curated changes, and use representative contract tests for behavior the schema does not express.

**Warning signs:** New API operations are absent from `data/operations.json`; SDK schemas disagree with request validation; the same API change requires unexplained manual edits in several catalogues.

**Phase to address:** Contract and compatibility baseline.

### 2. Tool counts are mistaken for REST/MCP/CLI parity

**What goes wrong:** The same operation has different names, inputs, defaults, safety descriptions, or results across surfaces.

**Why it happens:** Separate catalogues can look complete while diverging semantically. A generic CLI `args: []string` schema can also hide argument types and constraints.

**How to avoid:** Compare each shared operation by identity, arguments, requiredness, defaults, security, effects, errors, and results. Define surface-specific operations explicitly. Validate MCP input schemas and exact CLI argv behavior, not only catalogue size.

**Warning signs:** Parity tests compare only counts or names; execution validation differs from tool schemas; CLI accepts arguments that REST rejects; MCP tools have empty or fallback schemas.

**Phase to address:** Adapter parity, after the operation inventory is stable.

### 3. HTTP method or operation name is treated as a financial-safety policy

**What goes wrong:** A call is assumed harmless because it is named “create” or uses POST, even if its business effect provisions connectivity, reserves funds, settles a balance, or charges an account.

**Why it happens:** HTTP verbs and route names do not reliably describe business consequences.

**How to avoid:** Classify operations by documented business effect. Preserve the invariant that catalogue prices are data and intent/product creation does not implicitly debit a wallet. Keep any explicit charge or settlement operation distinct and review effects before exposing new operations through any surface.

**Warning signs:** Adapter logic infers effects from HTTP verbs; prices are treated as consent to charge; new wallet or provisioning operations lack explicit effect descriptions and behavior checks.

**Phase to address:** Financial-safety contract, before adding or changing mutating operations.

### 4. Retrying a timed-out mutation duplicates an effect

**What goes wrong:** The server completes a request, the response is lost, and a retry creates a duplicate provisioning or financial effect.

**Why it happens:** A client cannot infer from a timeout whether the remote side applied the request. HTTP transports may retry without SDK-level knowledge.

**How to avoid:** Do not automatically retry mutations unless Carrier documents server-side idempotency and the SDK reuses the same stable key. Return an explicit ambiguous-outcome error with reconciliation guidance. Bound safe read retries and honor context cancellation.

**Warning signs:** Mutation retries have no stable key; a new key is generated per attempt; custom transports replay POST requests; callers cannot distinguish a confirmed rejection from an unknown outcome.

**Phase to address:** Mutation and failure semantics.

### 5. A public Go API change breaks downstream callers

**What goes wrong:** A release removes or changes exported names or signatures, or alters public interfaces and struct behavior in a source-incompatible way.

**Why it happens:** Small internal refactors can be breaking changes for downstream Go callers.

**How to avoid:** Review exported symbols as a compatibility contract. Document the SDK's own policy, since the module is currently v0.x. Reserve stable v1 breaking changes for an appropriate major module version and migration notes; avoid adding methods to interfaces consumers may implement without checking compatibility impact.

**Warning signs:** API reviews consider only internal call sites; exported changes lack migration notes; downstream compilation is not checked for compatibility.

**Phase to address:** Public API policy and compatibility checks.

### 6. A release tag does not resolve to the intended module

**What goes wrong:** Consumers cannot fetch the intended version, or a tag points to code with a mismatched module path or release metadata.

**Why it happens:** Go module tag layout depends on the module directory, and v2+ requires a `/vN` module path.

**How to avoid:** Verify module path, tag location and name, tagged commit, and version metadata together. Test the exact tag with Go module tooling before announcing it; keep install instructions and release notes aligned.

**Warning signs:** Checks run only on the working tree; tags ignore a module subdirectory; the README and `go.mod` disagree; release metadata is updated separately from tags.

**Phase to address:** Predictable release automation.

### 7. MCP compatibility is checked only on a happy path

**What goes wrong:** Initialization works against one server, but version negotiation, session headers, event-stream responses, or tool schemas fail for other supported clients.

**Why it happens:** MCP protocol and Streamable HTTP behavior include more than a successful initialize and tool-list response.

**How to avoid:** State a supported protocol-version policy. Test initialization negotiation, session behavior, JSON and event-stream responses, tool schemas, calls, and transport errors against the intended compatibility range. Confirm the hosted Carrier MCP target separately.

**Warning signs:** Tests assume one content type and no session; protocol fixtures are not versioned; schemas are checked only for tool names.

**Phase to address:** MCP compatibility and adapter parity.

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|---|---|---|---|
| Hand-edit operation catalogues without a pinned spec diff | Fast endpoint updates | Silent contract drift | Only for a documented exception with follow-up validation |
| Treat all CLI arguments as strings | Simple generic runner | Agent callers cannot rely on types or requiredness | For intentional raw passthrough only |
| Use a few example calls as parity coverage | Low setup cost | Most schema and effect mismatches remain invisible | Never as the only parity check |
| Retry mutations in a generic HTTP transport | Transparent recovery | Duplicate remote effects | Only with verified server idempotency and stable-key reuse |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|---|---|---|
| OpenAPI | Treat a valid local catalogue as proof it matches Carrier | Pin the source and review contract diffs plus representative behavior |
| MCP Streamable HTTP | Assume fixed protocol, content type, and session behavior | Negotiate deliberately and test the supported protocol matrix |
| CLI tools | Publish raw argument strings as if they were a typed schema | Preserve flag constraints, requiredness, and effect descriptions |
| Provisioning or billing endpoints | Retry after timeout with a new key | Reuse a documented stable key or return an ambiguous outcome |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---|---|---|
| OpenAPI drift | Contract baseline | CI detects operation and schema changes against a pinned revision |
| Surface semantic drift | Adapter parity | Shared operations match on inputs, effects, and results |
| Misclassified financial effects | Financial-safety contract | Every operation has reviewed effect semantics; no implicit debit is asserted |
| Duplicate mutation on retry | Mutation safety | Timeout/lost-response cases return documented, reconcilable outcomes |
| Public API source breaks | Compatibility policy | Exported API diff and downstream compile checks flag breaks |
| Invalid Go module release | Release automation | Exact tagged module resolves and builds |
| MCP protocol mismatch | MCP compatibility | Negotiation, session, content-type, and schema cases pass |

## Sources

- [Go module release workflow](https://go.dev/doc/modules/release-workflow) — versioning and release tags.
- [Publishing a Go module](https://go.dev/doc/modules/publishing) — publishing tagged versions.
- [Managing module source](https://go.dev/doc/modules/managing-source) — tags for modules in repository subdirectories.
- [Go module compatibility](https://go.dev/blog/module-compatibility) — downstream source compatibility.
- [Go 1 compatibility promise](https://go.dev/doc/go1compat) — scope of Go's compatibility promise.
- [MCP specification changelog](https://modelcontextprotocol.io/specification/draft/changelog) — evolving protocol changes.
- [MCP tools specification](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) — tool definitions and schemas.
- [oasdiff breaking-change guidance](https://www.oasdiff.com/docs/breaking-changes) — OpenAPI contract diffing.
- [AWS idempotency guidance](https://docs.aws.amazon.com/durable-execution/patterns/best-practices/idempotency/) and [PayPal request retry guidance](https://developer.paypal.com/invoicing/troubleshooting) — adjacent-provider patterns only; they do not establish Carrier behavior.

## Repository-specific Signals

Research found separate operation and CLI catalogues, and a generic string-array CLI tool schema. Treat these as concrete drift and schema-fidelity risks for the baseline inventory. Confirm each state-changing operation's retry policy against Carrier's actual idempotency behavior; adjacent-provider guidance is not evidence of Carrier support.

---
*Pitfalls research for: carrier-go*
*Researched: 2026-12-04*
