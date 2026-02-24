---
layout: default
title: Move Quality Roadmap
nav_order: 17
---

# Move/Sui Output Quality Roadmap

## Current Sprint (S1) — In Progress

### S1.1: Prettier Move Integration
- **Status:** 🔄 In progress
- **Impact:** Idiomatic formatting, eliminates cosmetic warnings
- **Source:** `@mysten/prettier-plugin-move` (npm)

### S1.2: Tree Sitter Move Purity Gate
- **Status:** 🔄 In progress
- **Impact:** Pre-compile syntax validation catches Solidity leakage before compiler
- **Source:** MystenLabs/sui tree-sitter grammar

### S1.3: Official Sui Golden Pattern Extraction
- **Status:** 🔄 In progress
- **Impact:** Generator output matches official Mysten Labs style/patterns
- **Source:** MystenLabs/sui examples/move + Sui Tears

---

## Next Sprint (S2) — Roadmap

### S2.1: Sui Client Gen Post-Migration Step
- Generate TypeScript SDK alongside migrated Move contract
- Source: kunalabs-io/sui-client-gen
- Deliverable: `migrate run --target move --gen-sdk` produces .move + .ts client

### S2.2: Sui Tears Library Integration
- Import production-ready math/collection modules in generated DeFi code
- Source: Interest Protocol Sui Tears
- Deliverable: generated AMM/lending code uses battle-tested libs, not hand-rolled math

### S2.3: Revela Pattern Extraction
- Decompile top deployed Sui contracts to extract real-world patterns
- Source: revela.verichains.io
- Deliverable: pattern catalog of how production Sui DeFi actually structures code

### S2.4: Sentio Debugger Integration
- Post-deploy validation step using transaction trace debugging
- Source: Sentio Explorer
- Deliverable: `migrate validate --testnet` runs migrated contract and traces execution

---

## Acceptance Criteria for Sui Ecosystem Lead Outreach

All must pass:
- [ ] Zero compiler warnings on all golden targets
- [ ] Zero Solidity leakage tokens in generated Move (purity gate)
- [ ] Prettier-formatted output matching official Mysten style
- [ ] Lido-class complex fixture produces compilable Move
- [ ] Behavioral equivalence evidence for ERC20 + AMM scenarios
- [ ] Generated tests pass under `sui move test`
- [ ] Readiness report document with honest capability matrix
