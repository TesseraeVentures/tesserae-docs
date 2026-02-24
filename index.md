---
layout: default
title: Home
nav_order: 1
permalink: /
---

# Tesserae Migration Engine
{: .fs-9 }

Migrate smart contracts across chains — with proof it worked.
{: .fs-6 .fw-300 }

[![npm version](https://img.shields.io/npm/v/@tesserae/migration-engine)](https://www.npmjs.com/package/@tesserae/migration-engine)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/TesseraeVentures/tesserae-migration/blob/main/LICENSE)
[![Node.js](https://img.shields.io/badge/node-%3E%3D18-brightgreen)](https://nodejs.org)

[Get Started](#quick-start){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[npm](https://www.npmjs.com/package/@tesserae/migration-engine){: .btn .fs-5 .mb-4 .mb-md-0 }

---

Tesserae parses your source contracts, extracts behavioral intent (invariants, access control, economics), generates idiomatic target-chain code, and produces a cryptographic evidence pack proving the migration preserves every property.

The pipeline is **fail-closed** — if any check can't confirm correctness, it halts rather than producing potentially dangerous output.

## Quick Start

```bash
# One-off via npx (recommended)
npx -y @tesserae/migration-engine@beta run \
  --source token.sol --target tact --outdir ./artifacts

# Full protocol migration directly from GitHub
npx -y @tesserae/migration-engine@beta run \
  --repo https://github.com/<org>/<protocol> \
  --entry contracts/Core.sol --target move --outdir ./artifacts

# Doctor check for your environment
npx -y @tesserae/migration-engine@beta doctor --target move --json
```

## How It Works

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Source Code  │───▶│   Parse &    │───▶│   Generate   │───▶│   Verify &   │
│  (any chain)  │    │ Extract IR   │    │ Target Code  │    │   Evidence   │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
                     Solidity, Vyper     Sui Move, Tact      Compile gate,
                     CosmWasm, ink!      Anchor, Cairo        behavioral
                     Tact, NEAR          Aptos                equivalence,
                                                              security pack
```

1. **Parse** — Extracts a chain-agnostic Intermediate Representation (IR) from your source contracts
2. **Analyze** — Maps invariants, access control, state transitions, and economic rules
3. **Generate** — Produces idiomatic target-chain code following platform conventions
4. **Verify** — Compiles, runs behavioral equivalence scenarios, and assembles a cryptographic evidence pack

## Supported Chains

| Chain | Ingestion | Generation | Compile | Deploy | Replay | Status |
|---|---|---|---|---|---|---|
| **Sui (Move)** | ✅ | ✅ | ✅ | ✅ | ✅ | **Implemented** |
| **Tact (TON)** | ✅ | ✅ | ✅ | ✅ | ✅ | **Beta** |
| **Anchor (Solana)** | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | **Beta** |
| **Aptos (Move)** | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | **Beta** |
| **Cairo (Starknet)** | ✅ | ✅ | ✅ | ⚙️ | ⚙️ | **Beta** |

⚙️ = Scaffold adapter (fail-closed — cannot execute silently)

## Evidence Pipeline

Every migration produces a complete artifact pack:

| Artifact | What It Proves |
|---|---|
| `intent-map.json` | Every invariant, access rule, and state transition extracted |
| `behavioral-limits.json` | Edge cases (overflow, zero-value, boundaries) verified |
| `privilege-drift-report.json` | Target has no broader permissions than source |
| `chain-security-pack.json` | Target-chain-specific checks (bounce handlers, PDAs, etc.) |
| `round-trip-verification.json` | Generated code parsed back to IR and compared |
| `equivalence-report.json` | Behavioral scenario matrix proving source↔target equivalence |
| `evidence-summary.json` | Complete audit trail for auditors and regulators |

## AI Uncertainty Controls

Tesserae uses AI-assisted analysis but **never trusts model output blindly**:

- **`MANUAL_REVIEW` markers** — Any construct that cannot be verified with certainty is flagged, not silently passed
- **Compile gates** — Generated code must pass target-chain compiler before evidence is assembled
- **Deterministic rechecks** — AI-derived invariants are verified against concrete scenarios
- **No silent fallbacks** — If a check cannot run, the pipeline halts (fail-closed)
- **Round-trip verification** — Generated code is re-parsed to IR and diffed against the source IR
- **Provenance labels** — Every artifact records which analysis steps produced it
