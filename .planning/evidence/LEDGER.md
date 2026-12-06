# Demand Evidence — carrier-go

One section per milestone. Evidence entries are append-only; verdicts update in place with a date. Facts only — every entry names its source. Maintained under `ops-pmf`.

## v1.2 — Growth + Operator Acquisition

- Payer: Go service teams and operator engineering teams integrating Carrier connectivity (billing occurs on the Carrier platform via prepaid wallet / Stripe MoR or Clerk Billing platform tier, not through the public Go module itself)
- First euro: UNVERIFIED in this repo — public SDK mirror repository only; no counted customer payments or Go-module-attributed revenue receipts live in this repository
- Evidence tier: E0
- Verdict: EVIDENCE-PENDING (gate run: 2026-12-06)

### Evidence (counted facts only, each with a source)

| Date | Type | Tier | Fact | Source |
| ---- | ---- | ---- | ---- | ------ |
| 2026-12-04 | planning baseline | E0 | GSD Core `1.24.0` Phase 1 contract-baseline plans (`01-01`, `01-02`) landed on `main`; no counted Go SDK paying-customer adoption recorded in this repo | PR #42 (`0d59b532`), `.planning/PROJECT.md` |
| 2026-12-05 | release freshness | E0 | Public module `github.com/Lifecycle-Innovations-Limited/carrier-go@v0.1.47` published from reviewed `main` (`aa839b4f`), resolved on `proxy.golang.org`, and `.planning/` preserved across mirror release | PR #43 (`aa839b4f`), `carrier.llc` runs `47570536039` & `47570723138`, Linear `CAR-642` / `CAR-640` comment `d617cae6` |

### Evidence plan (while verdict is EVIDENCE-PENDING)

- Test: Execute Phase 1 plans (`01-01`, `01-02`) to pin the authoritative OpenAPI provenance and link Go-SDK-integrated operator onboarding/revenue evidence from the Carrier platform (`carrier.llc` v1.2).
- Owner: Carrier coordinator
- Deadline: 2026-12-20
- Pass threshold: Counted paying Go-SDK operator integration or linked Carrier platform E2/E3 demand proof recorded here with source, or explicit update of this verdict.

### Gate notes

- 2026-12-06 — Seeded from `.planning/PROJECT.md`, `.planning/ROADMAP.md`, Phase 1 plans (`0d59b532`), and verified `v0.1.47` release receipt (`aa839b4f`, `CAR-642`).
