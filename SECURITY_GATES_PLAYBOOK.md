---
layout: default
title: Security Playbook
nav_order: 16
---

# SECURITY_GATES_PLAYBOOK

## Phase A (Items 3-5)

This playbook defines the fail-closed gate orchestration introduced for migration MVP hardening.

## CLI Entry Point

```bash
migrate security-gates --route <source->target> --artifactDir <artifacts/run-id> --json
```

Example:

```bash
migrate security-gates --route solidity->tact --artifactDir artifacts/2026-02-23T22-00-00Z --json
```

## Gate Orchestration

`security-gates` validates and emits `security-gates.json` in the artifact directory.

Required checks:
- `routeRegistered` — route must exist in threat-model references
- `chainPacksPresent` — source and target chain security packs must resolve
- `chainPacksComplete` — both chain packs must contain complete 6-dimension gate coverage
- `evidenceValidatorPresent` — `evidence-validator.json` must exist (required, fail-closed)
- `runSummaryPresent` — `run-summary.json` must exist
- `runGatesAllPassing` — all `run-summary.gates[*]` must be true

If any check fails, command exits non-zero with a fail-closed error.

## Artifacts

Generated during `migrate run` and `migrate security-gates`:
- `chain-security-pack.json`
- `route-security-evaluation.json`
- `security-gates.json`
- `evidence-validator.json`

`chain-security-pack.json`, `route-security-evaluation.json`, `security-gates.json`, and the evidence validator are mandatory evidence pack entries.

See also: `docs/CHAIN_SECURITY_PACK_MATRIX.md` for per-chain principle and gate mapping.

## Operational Assumptions

Use route-specific assumptions from `PRIVILEGE_DRIFT_MODEL.md` and registered threat models before allowing promotion.
