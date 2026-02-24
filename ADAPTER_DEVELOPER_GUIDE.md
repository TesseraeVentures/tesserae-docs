---
layout: default
title: Adapter Developer Guide
nav_order: 13
---

# Adapter Developer Guide

## Parser contract
1. Parse source into `ContractIR` using `ContractIRBuilder`.
2. Ensure parser coverage is measurable and threshold-gated.
3. Fail closed on unsupported critical syntax.
4. Emit deterministic output ordering where possible.

## Generator contract
1. Consume valid `ContractIR` only.
2. Throw hard errors on unsupported type/behavior mappings.
3. Keep generated output stable for snapshot tests.

## Evidence contract
1. Write artifacts under `artifacts/<timestamp>/`.
2. Include required files from `docs/EVIDENCE_SPEC.md`.
3. Keep run summary machine-readable JSON.

## Integration flow architecture

```mermaid
flowchart LR
  A[Source Adapter Metadata\nsrc/adapters/registry.ts] --> B[migrate capabilities]
  B --> C[docs/COMPATIBILITY_MATRIX.md]
  D[Parser -> IR] --> E[Property + Concept Extraction]
  E --> F[Bridgeability + Security Gate]
  F --> G[Threat Model Resolver]
  G --> H[run-summary.json + evidence-metadata.json]
```

```mermaid
flowchart TD
  P[solidity source] --> Q[migrate bridgeability --target cosmwasm|ink]
  Q --> R{semantic route analyzable?}
  R -->|yes| S[risk profile + threat-model ref]
  P --> T[migrate run --target cosmwasm|ink]
  T --> U[Fail-closed: E_TARGET_UNSUPPORTED]
```

## Runtime adapter status contract (D0)

`support` values are contractual and enforced by runtime gates:

- `implemented`: adapter is executable end-to-end in CI/runtime, has config validation, and emits schema-valid artifacts.
- `scaffold`: interface exists for integration planning, but runtime must fail closed with setup hints.
- `planned`: placeholder entry only; no execution path.

### What “implemented” means (required)

An adapter is considered **implemented** only if all are true:
1. Runtime config contract exists (env/files/toolchain checks) and fails closed.
2. `migrate prove` can invoke it through generic adapter plumbing.
3. Deployment proof + replay report pass shared artifact schema validation.
4. Adapter contract tests assert required fields and executable behavior.

If any item is missing, downgrade to `scaffold` and keep explicit diagnostics.