---
layout: default
title: Security Gates
nav_order: 4
---

# Security Gates (Migration Acceptance)

## Global gates (all mandatory)
1. Semantic coverage gate.
2. State equivalence gate.
3. Authorization equivalence gate.
4. Failure semantics gate.
5. Event/observability equivalence gate.
6. Finality policy gate.
7. Bridge resilience (replay/reorder/timeout/idempotency) gate.
8. Upgrade authority and rollback safety gate.

## Chain-specific fail-closed enforcement
- EVM/Solidity: block unresolved storage/proxy/delegatecall semantics.
- Vyper: block unpinned compiler behavior and ABI drift.
- Solana/Anchor: block incomplete account constraints/PDA modeling.
- Move (Sui/Aptos): block capability mapping gaps and model conflation.
- Cairo/Starknet: block incomplete account-abstraction and L1/L2 lifecycle mapping.
- TON/Tact: block missing bounce handling or unstable serialization.
- NEAR scaffold: block unsupported callback-heavy flows.
- ink!/Polkadot scaffold: block unmapped runtime dependency assumptions.
- CosmWasm scaffold: block unsupported reply/IBC semantics.
- Hyperliquid plan: keep disabled pending formal execution/finality specification.
- Hedera plan: keep disabled pending native-service semantic model.

## Evidence requirements
- `concept-map.json`
- differential test artifacts
- `run-summary.json` runtime verification flag
- chain policy assumptions (finality/auth)
- risk signoff referencing `docs/CHAINS/*.md`

## Configurable hard blockers
Profiles can enforce non-overridable blockers:
- `upgradeAdmin` -> block when upgrade admin semantics are not preserved.
- `oracleDependency` -> block when oracle coupling is present for source/target pair.
- `messageOrdering` -> block on sync/async ordering mismatch.

Use `migrate profile-check --securityProfile <file|strict|balanced|permissive>` to validate profile safety before runs.

## Release rule
Any failed gate rejects release. Waivers require explicit human signoff and must not weaken fail-closed runtime defaults.
