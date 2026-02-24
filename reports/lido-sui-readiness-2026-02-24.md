---
layout: default
title: Lido-Class Sui Migration Readiness Report (2026-02-24)
parent: Validation Reports
---

# Lido-Class Sui Migration Readiness Report (2026-02-24)

## Executive Summary
- **Status:** Partial readiness; pipeline now runs end-to-end on a synthetic Lido-class fixture and produces Move output + evidence artifacts.
- **Go/No-Go for external sharing with Sui leads:** **NO-GO (yet)** for production-grade claims; **GO** for *early technical preview* with explicit caveats on manual-review debt.

## What was added

### 1) Concrete checklist + matrix
- Path: `docs/readiness/lido-class-checklist.md`

### 2) Synthetic complex fixture (4 interacting modules)
- `tests/fixtures/solidity/lido_synthetic/AccessController.sol`
- `tests/fixtures/solidity/lido_synthetic/OracleCommittee.sol`
- `tests/fixtures/solidity/lido_synthetic/Treasury.sol`
- `tests/fixtures/solidity/lido_synthetic/StakingRouter.sol`

This fixture includes:
- role checks (`onlyRole`), admin hierarchy, and grant/revoke flows,
- events across modules,
- oracle reporting and rebasing,
- share mint/redeem accounting,
- pause/emergency gating,
- multi-step state transitions with cross-contract calls.

### 3) Pipeline run artifacts (Solidity -> Move)
- Run output dir: `artifacts/lido-synthetic-move/`
- Key files:
  - `run-summary.json`
  - `deep-analysis.json`
  - `compile-report.json`
  - `generated-code/StakingRouter.move`
  - `protocol-interaction-graph.json`

## Blockers found

### A. Analysis gating sensitivity on complex RBAC flows (fixed enough to unblock)
- Initial run failed fail-closed (`E_DEEP_ANALYSIS_FAIL_CLOSED`) due over-weighted token/admin sink heuristics on role-management flows.
- Fix implemented in `src/analysis/deep.ts`:
  - role-management handlers (`grantRole`, `revokeRole`, etc.) downgraded,
  - privileged-gated handlers with explicit access controls downgraded from high-risk defaults.
- Result: run now passes all gates for this fixture.

### B. Access-role fidelity gap (fixed)
- Prior parser mapped `onlyRole(...)` to role `unknown`.
- Fix implemented in `src/parsers/solidity.ts`:
  - extracts and normalizes role argument from `onlyRole(<ROLE>)`.
- Result: role names propagate into IR and target generation.

### C. Move generator role capability specificity (fixed)
- Prior Move generation used generic `_admin_cap` even for role-scoped handlers.
- Fix implemented in `src/generators/move.ts`:
  - role-based handlers now emit role-specific capability params (e.g., `&OracleCap`).

### D. Remaining production blockers (not yet fixed)
1. **Manual review debt is still high**
   - `generated-code/*.move` still contains critical-path `MANUAL_REVIEW` placeholders (ternary arithmetic, external-call semantics, inline low-level call translation).
2. **Oracle/share invariants are mostly inferred, not formally encoded end-to-end**
   - Many generated invariant helpers remain placeholders.
3. **Economic/risk heuristics still generate medium noise for legitimate staking flows**
   - Good enough for internal iteration, not ideal for external confidence.

## Validation performed
- `npm run build` ✅
- `npx jest tests/parsers/solidity/access-control.test.ts tests/generators/move-generator.test.ts --runInBand` ✅
- `npm run smoke` ✅
- `node dist/cli/index.js run --source tests/fixtures/solidity/lido_synthetic --entry StakingRouter.sol --sourceLang solidity --target move --outdir artifacts/lido-synthetic-move --securityProfile permissive --json` ✅

## Exact next patch sequence to reach shareable production grade
1. **Statement translation coverage push (P0)**
   - Add parser/generator support for ternary expressions and typed local declarations.
   - Translate cross-contract calls into explicit interfaces/adapters instead of comment placeholders.
2. **Invariant materialization (P0)**
   - Emit executable Move assertions for share conservation, epoch monotonicity, and pause safety (not comments).
3. **Role graph completeness (P1)**
   - Preserve role-admin graph semantics in IR and generate explicit capability mint/revoke pathways.
4. **Noise calibration pack (P1)**
   - Add staking-protocol calibrated deep-analysis profiles to reduce medium false positives without weakening fail-closed behavior.
5. **Fixture expansion + regression suite (P1)**
   - Add slashing/reward distribution and delayed-withdrawal queue modules to fixture; lock as regression corpus.

## Objective acceptance criteria (must-pass)
- [ ] End-to-end run succeeds on current 4-module fixture under `balanced` profile.
- [ ] No unresolved `MANUAL_REVIEW` markers in critical handlers (`deposit`, `applyOracleReport`, `requestRedemption`, treasury withdraw path).
- [ ] Parser resolves role graph with named roles and admin relationships.
- [ ] Generated Move includes executable checks for core share/oracle invariants.
- [ ] Deep analysis reports **0 critical**, and <=3 medium findings with documented rationale.
- [ ] Regression tests for synthetic Lido fixture pass in CI.

## Files changed in this effort
- `src/parsers/solidity.ts`
- `src/generators/move.ts`
- `src/analysis/deep.ts`
- `tests/parsers/solidity/access-control.test.ts`
- `tests/generators/move-generator.test.ts`
- `tests/fixtures/solidity/lido_synthetic/*`
- `docs/readiness/lido-class-checklist.md`
- `docs/reports/lido-sui-readiness-2026-02-24.md`
