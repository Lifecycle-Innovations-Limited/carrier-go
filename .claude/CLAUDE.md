<!-- GSD:project-start source:PROJECT.md -->

## Project

**carrier-go**

`carrier-go` is the Go client for Carrier, a programmable eSIM and mobile-connectivity platform. It gives Go services and agents consistent access to Carrier through REST, MCP, and the `carrier` CLI.

**Core Value:** Go services and agents can integrate with Carrier through API, MCP, and CLI surfaces that stay in parity and never implicitly debit a wallet.

### Constraints

- **Compatibility**: Breaking changes require a version bump and migration notes because this is a public SDK.
- **Parity**: REST, MCP, and CLI must remain semantically identical so integrations behave consistently across surfaces.
- **Financial safety**: Product prices are catalogue data; intents and products must not debit a wallet implicitly.

<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->

## Technology Stack

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Go modules and toolchain | Keep the current `go 1.22` floor; CI on 1.22 and latest stable | Public SDK runtime and compatibility contract | Direct repo evidence: `go.mod` declares 1.22 and has no external dependencies. Keep the standard-library-first design. Go's toolchain support window ends after two newer major releases, so use a maintained toolchain for release work while testing the declared floor. Raise the floor only as a deliberate consumer compatibility decision. |
| `net/http`, `encoding/json`, `context` | Go standard library | REST and MCP transport, JSON, cancellation | Already used in the SDK. Retain the injectable HTTP client and avoid dependencies that add little to this small client. |
| Carrier OpenAPI document | Pin upstream version/commit; canonical URL not established | REST contract source and drift checks | The repo contains `data/operations.json`, but no OpenAPI source was present in inspected files. First establish the authoritative spec and pin its revision. Do not generate over the curated SDK without parity and safety checks. |
| Go module tags | Continue `v0.x.y`; v2+ requires `/v2` | Consumer-pinned releases | Official Go guidance publishes modules through SemVer git tags. v0 permits breaking API changes; v1 implies a stability promise. |

### Supporting Libraries and Tools

| Library / Tool | Version | Purpose | Recommendation |
|----------------|---------|---------|----------------|
| `github.com/modelcontextprotocol/go-sdk` | Pin stable version after checking its `go` directive | MCP client and Streamable HTTP transport | Official MCP Go SDK documents Streamable HTTP and protocol negotiation. Evaluate before expanding custom transport code; adoption depends on Go-floor and Carrier-auth compatibility. Exact compatible release not established. |
| `github.com/oapi-codegen/oapi-codegen/v2` | Pin reviewed release; project docs support OpenAPI 3.0/3.1 | Generate selected Go models or operation metadata | Use when a stable upstream spec exists and output is deterministic. Treat it as a generator, not a complete idiomatic SDK. Exact current release and generated-code Go floor need verification. |
| `oasdiff` | Pin CLI release or immutable Action SHA | Detect breaking OpenAPI changes | Run against a pinned base spec in PR CI; review differences before updating SDK behavior or release notes. |
| `kin-openapi` or Spectral CLI | Pin version if adopted | Validate/lint OpenAPI | Choose `kin-openapi` when validation belongs in Go tooling; Spectral when CI needs style/ruleset linting. Structural lint does not establish backward compatibility. |
| `go test`, `go vet`, race detector, `govulncheck` | Go toolchain / pinned govulncheck | Correctness, static checks, race and vulnerability checks | CI already runs `go vet ./...` and `go test ./...`. Add race and vulnerability checks; run the minimum Go version and latest stable. The race detector covers only exercised paths. |
| GitHub Actions | Pin action SHAs | PR checks and tagged releases | Current CI pins Actions by SHA but has no release workflow. Add a separate `v*` tag job that runs checks and publishes module release notes. |

## API Contract and Generation Workflow

## Compatibility and Releases

- Keep `github.com/Lifecycle-Innovations-Limited/carrier-go` for v0 and v1; do not append `/v1`.
- Continue `v0.x.y` tags while iterating. Include migration notes for breaking changes even though Go permits them in v0.
- At v1, use patch releases for fixes and minor releases for backward-compatible additions. A breaking v2 requires `/v2` in the module path and updated imports.
- Release from a reviewed commit through an immutable `v*` tag. Run the tagged source from a clean checkout and publish concise notes describing API changes.
- GoReleaser is unnecessary for a source module: Go consumers install from tags. Adopt it only if platform-specific CLI binaries become a supported deliverable.
- Keep Go 1.22 as the observed compilation floor until consumer needs justify a bump. Test both that floor and latest stable. Use a supported toolchain for release/security work.

## Installation

## Alternatives Considered

| Recommended | Alternative | When the Alternative Fits |
|-------------|-------------|---------------------------|
| Standard-library HTTP and JSON | General REST client framework | Only if shared transport needs grow enough to justify a dependency and the framework preserves Carrier errors, auth, retries, and safety semantics. |
| Generate selected OpenAPI artifacts | Hand-maintain all operation metadata | Manual maintenance is acceptable while small, but add generation/diff checks when drift recurs or the API surface grows. |
| Current compact MCP client | Official MCP Go SDK | Prefer the SDK if protocol maintenance expands and it fits the module's Go floor and authentication needs. |
| Direct module tags | GoReleaser | Use GoReleaser when distributing CLI binaries, archives, checksums, or package-manager artifacts. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Moving spec URLs or unpinned generators in release CI | They make tagged output non-reproducible | Pin spec revision and tool versions; review generated diffs. |
| Blind full-SDK code generation | It can lose idiomatic methods, REST/MCP/CLI parity, and financial safeguards | Generate limited artifacts and retain cross-surface contract tests. |
| Automatic retries for intent/product mutations without documented idempotency guarantees | A repeated request may repeat provisioning or a consequential operation | Retry reads; retry mutations only with documented idempotency behavior. Carrier's exact server guarantees remain unverified. |
| GoReleaser for module tags alone | It adds configuration without changing Go module consumption | Publish reviewed SemVer git tags. |

## Version Compatibility

| Component | Evidence and compatibility note |
|-----------|--------------------------------|
| `carrier-go@v0.1.46` | Project context says this is the latest known release; module path has no major suffix. |
| Go | `go.mod` declares 1.22. Test it as the current floor plus latest stable; verify downstream consumer support before changing the floor. Go's official policy retires a release after two newer major releases. |
| oapi-codegen | Maintainer docs describe OpenAPI 3.0/3.1. Verify the selected release and generated output compile at Go 1.22 before adoption. |
| MCP Go SDK | Official docs show Streamable HTTP and version negotiation. Exact compatible release and minimum Go version were not established; verify before adding. |
| Semantic import versioning | v0/v1 retain current module path; v2+ uses `/v2`. |

## Open Questions

- What URL/revision is the canonical Carrier OpenAPI contract, and can releases pin it?
- Which Go versions do current Carrier consumers require?
- Which protocol versions does the hosted MCP server negotiate today? The SDK currently advertises `2025-11-25` and accepts `2025-03-26`, `2025-06-18`, and `2025-11-25`; do not add newer versions without server evidence.
- What exact idempotency guarantees apply to intent/product creation? Until documented, do not retry those mutations automatically.

## Sources

- [Go module release workflow](https://go.dev/doc/modules/release-workflow) and [module version numbers](https://go.dev/doc/modules/version-numbers) — tags, SemVer, v0/v1, and `/v2`. **HIGH; official Go docs.**
- [Go release policy](https://go.dev/doc/devel/release) — toolchain support window. **HIGH; official Go docs.**
- [Go security best practices](https://go.dev/doc/security/best-practices), [govulncheck tutorial](https://go.dev/doc/tutorial/govulncheck), and [race detector](https://go.dev/doc/articles/race_detector) — CI checks. **HIGH; official Go docs.**
- [MCP Go SDK protocol documentation](https://go.sdk.modelcontextprotocol.io/protocol/) and [API reference](https://pkg.go.dev/github.com/modelcontextprotocol/go-sdk/mcp) — protocol/client and Streamable HTTP support. **MEDIUM; official SDK docs, specific module compatibility still needs verification.**
- [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen) — generation and OpenAPI support. **MEDIUM; project docs, exact compatible release unverified.**
- [kin-openapi](https://pkg.go.dev/github.com/getkin/kin-openapi/openapi3), [oasdiff breaking changes](https://github.com/oasdiff/oasdiff/blob/main/docs/BREAKING-CHANGES.md), [oasdiff Action](https://github.com/oasdiff/oasdiff-action), and [Spectral](https://github.com/stoplightio/spectral) — validation, compatibility diffs, and linting. **MEDIUM; project documentation.**
- Direct repository inspection: `go.mod` (Go 1.22), `.github/workflows/ci.yml` (`go vet` and `go test`), `mcp.go` (custom Streamable HTTP client and protocol list), and `data/operations.json` (REST operation metadata). **HIGH.**

<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-fast` for a trivial task inline, with no subagents and no PLAN.md
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
