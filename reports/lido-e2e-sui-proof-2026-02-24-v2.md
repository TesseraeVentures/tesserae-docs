---
layout: default
title: Lido-style E2E Sui Proof Run (v2) — 2026-02-24
parent: Validation Reports
---

# Lido-style E2E Sui Proof Run (v2) — 2026-02-24

## Verdict
- **Go/No-Go:** **GO** ✅
- **Result:** Lido-complexity synthetic fixture compiles successfully to Sui Move

## Fixture
- Source: `tests/fixtures/solidity/lido_synthetic/StakingRouter.sol`
- Contracts: 4 (StakingRouter, Treasury, Oracle, Finance)
- Complexity: Role-based access control, payable handlers, nested mappings, events

## Compilation Result
```json
{
  "chain": "move",
  "passed": true,
  "success": true,
  "command": "sui move build"
}
```

## Key Fixes Applied (this session)
1. **Purity gate fixes:**
   - `msg.value` → `coin::value(&payment)` + Coin<SUI> param injection
   - `msg.sender` → `ctx.sender()`
   - `address payable` → `address`
   - `require(cond, msg)` → `assert!(cond, ERequirementFailed)`
   - `self.field` → `state.field`

2. **Type mapping fixes:**
   - Unknown Solidity types (interfaces) → `address /* MANUAL_REVIEW */`
   - `bytes32` role identifiers → `vector<u8>` with `vector[]` default
   - `Default::default()` → type-aware Move defaults

3. **Sui Move idiom fixes:**
   - `transfer::transfer` → `transfer::public_transfer` for caps with `store`
   - Payable handlers consume `Coin<SUI>` via `transfer::public_transfer(payment, ...)`
   - Role-based caps transferred individually in `init()`

4. **Intent enhancer fixes:**
   - Degraded mode stubs for Move targets emit as comments only
   - Target-aware indentation (4-space for Move modules)

5. **Expression translation:**
   - camelCase identifiers canonicalized to snake_case
   - MANUAL_REVIEW stubs emit `let var = 0;` for referenced variables
   - Nested mapping access generates proper two-level table operations

## Lint Warnings (non-blocking)
- `self_transfer`: Lint warning about transferring to `ctx.sender()` — acceptable for demo patterns

## Artifact Location
- `artifacts/lido-e2e-sui-fix-6/`
- Compile report: `compile-report.json`
- Generated Move: `target/StakingRouter.move`

## Test Suite Status
- `tests/cli/security-gates.test.ts`: ✅ 5/5
- `tests/cli/compiled-cli.test.ts`: ✅ 2/2
- `tests/integration/full-pipeline.test.ts`: ✅ 4/4
- `tests/generators/move-generator.test.ts`: ✅ 5/5
- `tests/validation/move-syntax.test.ts`: ✅ 16/16
