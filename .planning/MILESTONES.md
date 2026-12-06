# Milestones — carrier-go

| Milestone | Scope | Status (2026-12-06) | Evidence |
|---|---|---|---|
| v1.2 Growth + Operator Acquisition | Pinned Carrier API contract baseline, REST/MCP/CLI surface parity, explicit financial safety semantics, and predictable tagged Go module releases (Phases 1–4) | Executing (Phase 1: Contract and Compatibility Baseline; 0/4 phases complete = 0%, 0/2 plans complete = 0%) | `.planning/ROADMAP.md`, `.planning/STATE.md`, PR #42 (`0d59b532`, Phase 1 plans `01-01` & `01-02` merged 2026-12-04), PR #43 (`aa839b4f`, tag `v0.1.47` published 2026-12-05), `carrier.llc` release-freshness run `47570723138` green, Linear `CAR-640` / `CAR-642` |

## Active Milestone: v1.2 — Growth + Operator Acquisition

- **Goal:** Go services and agents can integrate with Carrier through REST, MCP, and CLI surfaces that stay in parity, never implicitly debit a wallet, and ship via predictable tagged Go releases.
- **Current phase:** Phase 1 — Contract and Compatibility Baseline (executing; 2 plans drafted `01-01`, `01-02`, 0/2 completed = 0%; 0/4 phases completed = 0%).
- **Delivery receipts on `main`:**
  - `a21e644` (PR #40, tag `v0.1.46`): prior public Go SDK release baseline.
  - `44b7f3f` (2026-12-04): GSD core CLI `.planning` initialization on `main`.
  - `0d59b532` (PR #42, 2026-12-04): Phase 1 plans `01-01-PLAN.md` and `01-02-PLAN.md` landed on `main`.
  - `aa839b4f` (PR #43, tag `v0.1.47`, 2026-12-05, `CAR-642`): generated SDK mirror release landed with `.planning/` preserved (`carrier.llc` PR #1750); `release-freshness` run `47570723138` confirmed `carrier-go: 0.1.47 is current`.
- **Archive note:** Completed milestone summaries move here when v1.2 closes.
