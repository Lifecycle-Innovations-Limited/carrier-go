# Roadmap: carrier-go

## Active Milestone: v1.2 — Growth + Operator Acquisition

**Milestone progress:** 0/4 phases completed = 0%. Phase 1 is executing with 2 drafted plans (`01-01`, `01-02`; 0/2 completed = 0%); Phases 2–4 are not started.

## Overview

Establish a pinned Carrier API contract and compatibility baseline, align REST, MCP, and CLI behavior, make financial and failure semantics verifiable, then certify predictable tagged releases for Go consumers.

## Phases

- [ ] **Phase 1: Contract and Compatibility Baseline** - Pin the authoritative API contract and define the supported SDK operation boundary.
- [ ] **Phase 2: Surface Parity** - Make REST, MCP, and CLI definitions and dispatch behave consistently.
- [ ] **Phase 3: Financial Safety and Failure Semantics** - Make no-debit behavior, retries, cancellation, and errors explicit across surfaces.
- [ ] **Phase 4: Predictable Tagged Releases** - Verify exact-tag module availability, compatibility policy, and release evidence.

## Phase Details

### Phase 1: Contract and Compatibility Baseline
**Goal**: Go consumers can identify the API contract and supported operation set represented by the SDK.
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: SPEC-01, SPEC-02
**Success Criteria** (what must be TRUE):
  1. A consumer can inspect the pinned Carrier OpenAPI revision and its authoritative source alongside the SDK's supported operation IDs, paths, methods, parameters, and schemas.
  2. A contract change produces a reviewable diff that identifies affected SDK operations and models.
  3. A consumer can distinguish supported operations from upstream operations the SDK has not committed to exposing.
**Plans**: TBD
**Research flags**: Identify the authoritative OpenAPI source and revision, and confirm its provenance and relationship to `data/operations.json`.

### Phase 2: Surface Parity
**Goal**: Go consumers and agents receive consistent definitions and outcomes when using REST, MCP, or CLI.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: PAR-01, PAR-02, PAR-03, PAR-04
**Success Criteria** (what must be TRUE):
  1. Shared operations expose the same identity, argument names, requiredness, defaults, and safety meaning on REST, MCP, and CLI.
  2. Calling a shared operation through any surface produces consistent behavior, success results, and reported errors.
  3. CLI calls preserve argument boundaries, cancellation, exit status, and reported errors.
  4. MCP clients can initialize, inspect valid tool schemas, call tools, and receive transport errors under the documented supported protocol version.
**Plans**: TBD
**Research flags**: Confirm the hosted MCP protocol versions and whether the parity boundary covers only this SDK's surfaces or also separately deployed Carrier MCP and CLI surfaces.

### Phase 3: Financial Safety and Failure Semantics
**Goal**: Consumers can rely on explicit no-debit behavior and predictable outcomes when requests fail or time out.
**Mode:** mvp
**Depends on**: Phase 2
**Requirements**: SAFE-01, SAFE-02, SAFE-03
**Success Criteria** (what must be TRUE):
  1. Consumers can retrieve catalogue prices as data without triggering a wallet debit.
  2. Creating an intent or product through every exposed surface never implicitly debits a wallet.
  3. State-changing calls are not automatically retried unless Carrier's idempotency behavior is verified and the required stable key is preserved.
**Plans**: TBD
**Research flags**: Verify Carrier's authoritative financial behavior for catalogue prices, intents, and products, plus idempotency key requirements and duplicate-request outcomes. Do not infer a guarantee from adjacent providers.

### Phase 4: Predictable Tagged Releases
**Goal**: Go consumers can pin a release and understand its compatibility and API-contract basis.
**Mode:** mvp
**Depends on**: Phase 3
**Requirements**: REL-01, REL-02, REL-03
**Success Criteria** (what must be TRUE):
  1. A consumer can retrieve and build the Go module at an exact published tag from the published module path.
  2. A breaking public API change is accompanied by an appropriate version change and migration notes.
  3. Checks run against the tagged commit and identify the Carrier API contract revision represented by that release.
**Plans**: TBD
**Research flags**: Confirm consumer Go-version requirements, exact-tag module resolution, and the current repository tag and release workflow before changing the Go floor or release policy.

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Contract and Compatibility Baseline | 0/TBD | Not started | - |
| 2. Surface Parity | 0/TBD | Not started | - |
| 3. Financial Safety and Failure Semantics | 0/TBD | Not started | - |
| 4. Predictable Tagged Releases | 0/TBD | Not started | - |
