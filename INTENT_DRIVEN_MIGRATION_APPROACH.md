---
layout: default
title: Intent-Driven Approach
nav_order: 12
---

# Tesserae Migration — Intent-Driven Migration Approach
**Date:** 2026-02-23  
**Status:** Design Document (Pre-Roadmap)

---

## 1) The Problem with Code Translation Alone
Standard migration tools focus on syntax/pattern conversion: match Solidity patterns, emit Tact equivalents. This fails because:
- Source code doesn't explicitly state *what must always be true* (invariants are implicit).
- Multi-contract systems enforce safety *between* contracts, not just within them.
- Behavioral boundaries (edge cases, degraded modes, ordering assumptions) aren't visible in static code.
- Every blockchain has different execution semantics, so "equivalent code" can have non-equivalent behavior.

**Result:** migrations that look correct but silently violate the protocol's actual intent.

---

## 2) What Intent-Driven Migration Adds
Before generating any target code, Tesserae will extract and verify:

### 2.1 Protocol Intent Map
*What must always be true, regardless of chain.*

- **Safety invariants:** total supply conservation, balance non-negativity, solvency constraints.
- **Authority model:** who can call what, under what conditions, with what limits.
- **Economic invariants:** fee bounds, reserve ratios, collateral requirements.
- **Liveness assumptions:** what happens when oracles go stale, validators delay, bridges pause.
- **Trust boundaries:** which external dependencies are trusted and to what degree.

**Artifact:** `intent-map.json`

### 2.2 Behavioral Limits Profile
*Where does the protocol break or degrade, and how?*

Discovered via penetration-style probing of the source:
- Boundary conditions (rounding, overflow, cap behavior).
- Sequencing hazards (front-run sensitivity, callback ordering).
- Degraded modes (oracle down, delayed finality, role compromise).
- Economic stress points (liquidation cascades, fee extraction, insolvency edges).

**Artifact:** `behavioral-limits.json`

### 2.3 Protocol Interaction Graph
*How do contracts co-enforce safety as a system?*

- Which invariants are local (single contract) vs global (multi-contract).
- Critical interaction paths and failure propagation.
- Dependency ordering for deployment and upgrade.
- Trust delegation chains between contracts.

**Artifact:** `protocol-interaction-graph.json`

### 2.4 Architecture-Aware Secure Pattern Library
*Reusable patterns that compound with every migration.*

Each completed migration contributes verified patterns back:
- "Safe async transfer reconciliation" (TON actor model).
- "Account ownership isolation" (Solana account model).
- "Upgrade authority partitioning" (EVM proxy patterns).
- "Message ordering guarantees" (CosmWasm/IBC model).
- "Weight-based execution budgeting" (Polkadot/Substrate).

**Artifact:** `secure-patterns-registry.json`

---

## 3) How This Compares to Existing Security Tools

### 3.1 What top tools do well (and what we borrow)

| Tool / Approach | What They Do | What We Take |
|---|---|---|
| **Certora Prover** | Formal spec of invariants; proves they hold across all states | Property-first security: require invariant bundles before migration |
| **Echidna / Medusa** | Stateful fuzzing with invariant assertions | Adversarial sequence generation; behavioral limit probing |
| **Slither** | Static analysis with taint tracking, privilege graphing | Dataflow/taint-lite pass; privilege drift detection |
| **Foundry fuzz** | Property-based testing with sequence generation | Dynamic scenario runner; economic stress testing |
| **Halmos** | Symbolic execution for Solidity | Boundary condition exhaustion (planned) |
| **Gauntlet** | Economic simulation / chaos testing | Economic stress module; insolvency/liquidation path detection |
| **Trail of Bits methodology** | Threat modeling + attack surface mapping + tool composition | Threat model docs; chain-pair playbooks; exploit regression corpus |
| **Consensys Diligence** | Manual + automated audit with behavioral specs | Intent mapping; behavioral envelope documentation |
| **Sherlock/Code4rena** | Competitive audit with known-exploit regression | Exploit corpus; regression snapshot enforcement |

### 3.2 What none of them do (our differentiator)
No existing tool combines:
- Intent extraction **across chains** with different execution models.
- Behavioral limit profiling **as a migration input** (not just an audit output).
- Multi-contract interaction graphs **that inform target generation ordering**.
- A **compounding pattern library** that improves with every migration.
- **Evidence-grade artifacts** tying intent → code → tests → deployment.

This is the Tesserae moat: **migration-time security intelligence that gets better with scale.**

---

## 4) Audit of What We've Built vs What We Planned

### From Security Architecture v1 (what we said we'd lift from other tools):

| Capability | Status | Notes |
|---|---|---|
| Property-first / invariant bundles (Certora-inspired) | ✅ Implemented | `invariant-registry.ts`, core/access/economic bundles |
| Stateful adversarial testing (Echidna-inspired) | ✅ Implemented | `dynamic-risk.ts`, scenario runner |
| Dataflow/taint tracking (Slither-inspired) | ✅ Implemented | `deep.ts`, taint-lite pass |
| Privilege graphing + drift (Slither-inspired) | ✅ Implemented | `privilege-drift.ts` |
| Economic stress simulation (Gauntlet-inspired) | ✅ Implemented | `deep.ts` economic stress detector |
| Exploit regression corpus (audit firm practice) | ✅ Implemented | Regression snapshots in `dynamic-risk.ts` |
| Threat models + playbooks (Trail of Bits practice) | ✅ Implemented | `docs/THREAT_MODELS/` + playbooks |
| Chain-specific security packs | ✅ Implemented | `chain-security-packs.ts`, 11 ecosystems |
| Signed artifact attestation | ✅ Implemented | Checksum manifest + verification |
| Security profile presets + linter | ✅ Implemented | `profile.ts`, strict/balanced/permissive |
| Adversarial sequence generation (fuzz skeleton) | ✅ Implemented | In `dynamic-risk.ts` |
| Parser input sanitization | ✅ Implemented | Taint/sanitize checks |
| Equivalence scoring | ✅ Implemented | `equivalence-score.ts` |
| Semantic diff engine | ✅ Implemented | `semantic-diff.ts` |

### Not yet built (Intent-Driven additions):

| Capability | Status | Priority |
|---|---|---|
| Intent map extraction (`intent-map.json`) | ❌ Not started | Phase 6 |
| Behavioral limits profiling (`behavioral-limits.json`) | ❌ Not started | Phase 6 |
| Protocol interaction graph (`protocol-interaction-graph.json`) | ❌ Not started | Phase 6 |
| Secure pattern library (compounding) | ❌ Not started | Phase 6 |
| Symbolic execution / boundary exhaustion (Halmos-like) | ❌ Not started | Phase 7+ |

---

## 5) Proposed Pipeline (Intent-Driven)

```
Source Protocol
    ↓
[Intent Extractor] → intent-map.json
    ↓
[Behavioral Limits Profiler] → behavioral-limits.json
    ↓
[Interaction Graph Builder] → protocol-interaction-graph.json
    ↓
[Parser] → Contract IR
    ↓
[Property Extractor + Invariant Bundles]
    ↓
[Generator] → Target Code
    ↓
[Test Generator + Scenario Runner]
    ↓
[Deep Analysis + Privilege Drift + Security Gates]
    ↓
[Evidence Pack + Attestation]
    ↓
[Pattern Library Update] ← feedback loop
```

Intent extraction happens **before** code generation, not after. This means:
- Generated code is shaped by verified intent, not just syntax mapping.
- Tests are derived from behavioral limits, not just structural coverage.
- Security gates validate against intent, not just code patterns.

---

## 6) Why This Approach Compounds
Every migration produces:
1. A verified intent map for that protocol.
2. Behavioral limits data for that source chain architecture.
3. Interaction patterns for that protocol topology.
4. Secure patterns for that source→target route.

These feed back into the engine, making the **next** migration on the same chain pair faster, safer, and more precise. This is a data moat that grows with usage.

---

## 7) Next Steps (Pending Roadmap Approval)
1. Add Phase 6 to `ECOSYSTEM_ROADMAP.md` with intent-driven milestones.
2. Implement intent extractor MVP.
3. Implement behavioral limits profiler MVP.
4. Implement interaction graph builder.
5. Wire all three as optional-but-recommended pre-migration steps.
6. Make them mandatory for "high-assurance" migration routes.

---

## 8) References
- Certora Prover: https://www.certora.com/
- Trail of Bits (Echidna/Slither/Medusa): https://www.trailofbits.com/
- Foundry: https://book.getfoundry.sh/
- Halmos: https://github.com/a16z/halmos
- Gauntlet: https://www.gauntlet.xyz/
- Sherlock: https://www.sherlock.xyz/
