---
layout: default
title: Gap Analysis
nav_order: 18
---

# Tesserae Migration — Gap Analysis & Execution Tracker

Last updated: 2026-02-24 (UTC)
Owner: Sextant + Ben

## Purpose
Single source of truth for what is production-ready vs caveated, and what must be closed before broader GTM + ecosystem outreach.

---

## 1) Current Capability Snapshot

### Ingestion
- Solidity: ✅ Strong
- Vyper: ✅ Strong
- ink!/CosmWasm: ⚠️ Semantic scaffold level
- Tact source parse: ⚠️ Partial
- Move source parse: ⚠️ Planned/limited
- GitHub protocol ingestion (`--repo --ref --subdir`): ✅ Landed

### Generation
- Move/Sui: ✅ Strongest path
- Tact/TON: ⚠️ Regressed on specific fixtures (invariant injection + nested mapping)
- Anchor/Solana: ⚠️ Good progress, still maturing
- Cairo/Aptos: ⚠️ Early/mid maturity

### Runtime Proof (deploy/replay)
- Sui: ✅ Implemented (deploy + replay harness + proof artifacts)
- Aptos/Anchor/Cairo/Tact: ⚠️ Adapter scaffolds only (fail-closed)

### Proof Orchestration
- `migrate prove`: ✅ Landed
- Relation graph + relation invariants: ✅ Landed

---

## 2) Blocking Gaps (Priority Order)

## P0 — Tact Recovery (must fix now)
### Gap P0.1 — Invalid invariant injection in Tact output
- Symptom: generated code references `self.state` where no field exists
- Impact: compile gate fails, CLI/integration tests fail
- Status: OPEN
- Owner: Sprint A
- Exit criteria:
  - No generic `self.state` emission
  - Invariants bind only to known fields or emit explicit manual-review markers
  - `tests/cli/security-gates.test.ts` passes
  - `tests/cli/compiled-cli.test.ts` passes

### Gap P0.2 — Nested mapping lowering for Tact
- Symptom: `Unsupported Tact generation: nested mappings`
- Impact: ERC20-style allowance patterns blocked in integration tests
- Status: OPEN
- Owner: Sprint A
- Exit criteria:
  - Deterministic lowering strategy implemented for nested mappings (allowance pattern)
  - `tests/integration/full-pipeline.test.ts` passes

## P1 — Capability Truth Sync (GTM integrity)
### Gap P1.1 — Registry/docs mismatch vs actual implementation
- Symptom: capability matrix understates or mislabels current adapters/generators
- Impact: GTM/reputation risk from inconsistent claims
- Status: OPEN
- Owner: Sprint B
- Tracking links:
  - Matrix: `docs/COMPATIBILITY_MATRIX.md`
  - Registry source: `src/adapters/registry.ts`
  - CLI command: `migrate capabilities --json`
  - Public summary: `README.md` (“Supported Chains”)
- Exit criteria:
  - Single generated matrix reflects true state per chain and stage
  - README + docs + CLI capability output aligned

## P1 — Replay Quality Refinement
### Gap P1.2 — Replay blocked/fail quality for heterogeneous package surfaces
- Symptom: many steps become blocked/failed depending on function surface shape
- Impact: lower confidence in behavioral proof for arbitrary protocols
- Status: OPEN
- Owner: Sprint C
- Exit criteria:
  - Package-aware function/object binding improves meaningful pass coverage
  - Replay report includes deterministic blocked taxonomy + resolution guidance

## P2 — Non-Sui Runtime Adapter Implementations
### Gap P2.1 — Deploy/replay adapters are scaffolds for non-Sui chains
- Impact: any-chain claim remains architectural, not operational
- Status: OPEN
- Owner: Sprint D
- Exit criteria:
  - At least one additional chain has implemented deploy/replay proof path (TON or Solana)

---

## 3) GTM Case Study Gaps

### Existing public case study repos
- `tesserae-case-study-uniswapv2-to-sui-move`
- `tesserae-case-study-erc20-to-solana-anchor`
- `tesserae-case-study-erc20-to-ton-tact`
- `tesserae-case-study-bridge-vault-multichain`

### Next required BD-target case studies
1. Sui lead target: **Lido-class synthetic protocol → Move** (prove bundle + relation artifacts)
2. TON target: **Vault/Lending pattern → Tact** (post-recovery, clean compile + tests)
3. Solana target: **Lending/AMM style → Anchor** (compile + generated tests + proof bundle)

Status: OPEN

---

## 4) Definition of “Production-Ready” (Chain-Specific)
A chain path is production-ready only if all are true:
- [ ] Zero compile warnings on golden targets
- [ ] No source-language leakage tokens in output
- [ ] Compile gate pass on representative simple + complex fixtures
- [ ] Relation-level invariants pass
- [ ] Replay proof available (or explicit chain-specific equivalent)
- [ ] `migrate prove` emits complete proof bundle
- [ ] Public case study repo exists with reproducible command(s)

---

## 5) Active Sprint Plan

### Sprint A — Tact Recovery (P0)
- Fix invariant injection field binding
- Implement nested mapping lowering
- Turn red tests green (3 known suites)

### Sprint B — Capability Truth Sync (P1)
- Regenerate/align capability registry + docs + README + CLI output

### Sprint C — Replay Quality (P1)
- Improve package-aware replay binding and blocked reasoning UX

### Sprint D — Next runtime adapter implementation (P2)
- Implement one non-Sui runtime proof path (TON or Solana)

---

## 6) Progress Log
- 2026-02-24: Sui deploy proof landed, replay harness landed, relation graph landed, `migrate prove` landed, GitHub repo ingestion landed.
- 2026-02-24: Any-chain adapter architecture landed (implemented: Sui; scaffold: Aptos/Anchor/Cairo/Tact).
- 2026-02-24: Identified Tact regressions as immediate blocker for broad any-chain GTM claims.
