# carrier-go

## What This Is

`carrier-go` is the Go client for Carrier, a programmable eSIM and mobile-connectivity platform. It gives Go services and agents consistent access to Carrier through REST, MCP, and the `carrier` CLI.

## Core Value

Go services and agents can integrate with Carrier through API, MCP, and CLI surfaces that stay in parity and never implicitly debit a wallet.

## Requirements

### Validated

- ✓ Go client can call Carrier API operations — v0.1.46
- ✓ Go client exposes Carrier through REST, MCP Streamable HTTP, and CLI surfaces — existing SDK
- ✓ Services can retrieve plain tool definitions from the REST, MCP, and CLI surfaces — existing SDK
- ✓ Catalogue prices are data; creating an intent or product does not debit a wallet — existing API semantics

### Active

- [ ] Keep the Go client aligned with the Carrier OpenAPI surface and prevent semantic drift across REST, MCP, and CLI tool definitions.
- [ ] Provide tagged, predictable releases that Go services can pin.
- [ ] Keep safety semantics explicit: catalogue prices are data, and intents or products never debit a wallet implicitly.

### Out of Scope

- Building or operating Carrier's hosted API, MCP server, or CLI — this repository is the Go SDK.
- Implicit wallet charging through SDK calls — this conflicts with the platform's explicit safety semantics.

## Context

Carrier is a programmable eSIM and mobile-connectivity platform, the control plane for mobile connectivity. Carrier and Mango share a joint-venture goal. This repository's role is to let services and agents integrate with Carrier while keeping its REST, MCP, and CLI surfaces in parity.

The latest known release is v0.1.46, published from `sdks/go` after PR #40 merged. Install with `go get github.com/Lifecycle-Innovations-Limited/carrier-go@latest`.

`Intents.Create` posts to `/v1/connectivity/intents`. `Call` uses an OpenAPI operation ID. `NewMCP` speaks Streamable HTTP. `NewCLI` starts the binary with an argument list. `RESTTools`, MCP `Tools`, and CLI `Tools` return plain definitions that a service can hand to an agent.

## Constraints

- **Compatibility**: Breaking changes require a version bump and migration notes because this is a public SDK.
- **Parity**: REST, MCP, and CLI must remain semantically identical so integrations behave consistently across surfaces.
- **Financial safety**: Product prices are catalogue data; intents and products must not debit a wallet implicitly.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Keep REST, MCP, and CLI semantically aligned | Services and agents should get consistent Carrier behavior across integration surfaces | — Pending |
| Require a version bump and migration notes for breaking changes | Consumers need predictable upgrades for a public SDK | — Pending |
| Keep wallet debits explicit and outside intent or product creation | Catalogue prices do not authorize a charge | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? Move to Out of Scope with a reason.
2. Requirements validated? Move to Validated with a phase reference.
3. New requirements emerged? Add to Active.
4. Decisions to log? Add to Key Decisions.
5. Update “What This Is” if the product description has drifted.

**After each milestone** (via `/gsd-complete-milestone`):
1. Review all sections and check whether Core Value is still the right priority.
2. Audit Out of Scope and confirm the reasons remain valid.
3. Update Context with the current project state.

---
*Last updated: 2026-12-04 after initialization*
