# Requirements: carrier-go

**Defined:** 2026-12-04  
**Core Value:** Go services and agents can integrate with Carrier through API, MCP, and CLI surfaces that stay in parity and never implicitly debit a wallet.

## v1 Requirements

Requirements for this project milestone. Each maps to one roadmap phase.

### API Contract

- [ ] **SPEC-01**: The SDK's supported operation IDs, paths, methods, parameters, and schemas are checked against a pinned, authoritative Carrier OpenAPI revision.
- [ ] **SPEC-02**: A change to the pinned API contract produces a reviewable diff and identifies any SDK operation or model updates required.

### Surface Parity

- [ ] **PAR-01**: REST, MCP, and CLI definitions for each shared operation use the same operation identity, argument names, requiredness, defaults, and safety meaning.
- [ ] **PAR-02**: REST, MCP, and CLI dispatch preserve the same operation behavior and expose consistent success and error outcomes.
- [ ] **PAR-03**: CLI operations pass the executable and arguments separately and preserve cancellation, exit status, and reported errors.
- [ ] **PAR-04**: MCP behavior follows an explicitly documented supported protocol version and validates initialization, tool schemas, calls, and transport errors.

### Financial Safety

- [ ] **SAFE-01**: Catalogue prices are represented as data and do not themselves trigger a wallet debit.
- [ ] **SAFE-02**: Creating an intent or product never implicitly debits a wallet, and this behavior is checked for every exposed surface.
- [ ] **SAFE-03**: State-changing operations are not automatically retried unless Carrier documents idempotency and the SDK preserves the required stable key.

### Releases and Compatibility

- [ ] **REL-01**: A tagged release is retrievable and buildable by its exact Go module version from the published module path.
- [ ] **REL-02**: Breaking public API changes include an appropriate version change and migration notes.
- [ ] **REL-03**: Release checks run against the tagged commit and report the API contract revision represented by that release.

## v2 Requirements

Deferred until the core contract, parity, safety, and release checks are established.

### Additional Capabilities

- **FUTR-01**: The SDK provides broader eSIM lifecycle examples for REST, MCP, and CLI using confirmed Carrier API behavior.
- **FUTR-02**: The SDK adds automated mutation idempotency helpers after Carrier's key format, retention, and duplicate-response semantics are verified.
- **FUTR-03**: The project makes a stable v1 compatibility promise after the exported API and consumer expectations have been reviewed.

## Out of Scope

| Feature | Reason |
|---------|--------|
| Building or operating Carrier's hosted API, hosted MCP server, or `carrier` CLI | This repository is the Go SDK; those services have separate ownership and release lifecycles. |
| Implicit wallet charging from intent or product creation | Conflicts with the explicit financial-safety invariant; catalogue price is not payment authorization. |
| Exposing every upstream operation regardless of contract stability or side effects | Each public operation creates a compatibility obligation and must have confirmed behavior and safety semantics. |

## Traceability

Which phases cover which requirements. Filled during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| SPEC-01 | Pending | Pending |
| SPEC-02 | Pending | Pending |
| PAR-01 | Pending | Pending |
| PAR-02 | Pending | Pending |
| PAR-03 | Pending | Pending |
| PAR-04 | Pending | Pending |
| SAFE-01 | Pending | Pending |
| SAFE-02 | Pending | Pending |
| SAFE-03 | Pending | Pending |
| REL-01 | Pending | Pending |
| REL-02 | Pending | Pending |
| REL-03 | Pending | Pending |

**Coverage:**
- v1 requirements: 12 total
- Mapped to phases: 0
- Unmapped: 12 ⚠️

---
*Requirements defined: 2026-12-04*  
*Last updated: 2026-12-04 after initial definition*
