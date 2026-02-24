---
layout: default
title: Lido-style E2E Sui Proof Run — 2026-02-24
parent: Validation Reports
---

# Lido-style E2E Sui Proof Run — 2026-02-24

## Verdict
- **Go/No-Go:** **NO-GO** (fail-closed)
- **Reason:** `run`/`prove` blocked by Move syntax purity gate (`E_MOVE_SYNTAX_VALIDATION`) before compile/deploy, so no testnet package publish and no replay against a real package ID.

## Source selection and provenance

### Canonical open-source target attempted
- Repo: `lidofinance/core`
- Entry: `contracts/0.4.24/Lido.sol`
- Command:
```bash
node dist/cli/index.js analyze \
  --repo lidofinance/core \
  --entry contracts/0.4.24/Lido.sol \
  --sourceLang solidity \
  --json
```
- Result: source fetched from cached GitHub snapshot under:
  - `/tmp/tesserae-github-cache/lidofinance__core__ca7ef38a0fbcd565/repo/...`
- Caveat: import graph includes unresolved external package deps (`@aragon/os`, `openzeppelin-solidity`) in this environment.

### Fallback fixture used for executable path (allowed fallback)
- Fixture: `tests/fixtures/solidity/lido_synthetic/StakingRouter.sol`
- This was used for `run`/`prove` attempts.

## Environment precheck
```bash
node dist/cli/index.js doctor --target move --json
```
- `ok: true`
- Sui CLI found: `sui 1.66.1-bac3f508b83b`
- Cargo found: `cargo 1.75.0`

## Full flow execution log

### 1) Run (with deploy testnet)
Command:
```bash
node dist/cli/index.js run \
  --source tests/fixtures/solidity/lido_synthetic \
  --entry StakingRouter.sol \
  --sourceLang solidity \
  --target move \
  --deploy testnet \
  --outdir artifacts/lido-e2e-sui-2026-02-24 \
  --json
```
Result: **failed**
- Error: `E_MOVE_SYNTAX_VALIDATION`
- Top failing patterns in generated Move:
  - Solidity `msg.value` leakage
  - Solidity `address payable` leakage
  - Solidity `require()`/`self.` leakage
- Failure artifact:
  - `artifacts/lido-e2e-sui-2026-02-24/move-syntax-validation.json`

### 2) Replay
Requested task syntax (`--targetChain`) is not valid in current CLI version.
- Attempt with `--targetChain` returns unknown option.
- Current CLI accepts `--packageId/--network/--scenarios`.

Replay test command (with placeholder package to verify path):
```bash
node dist/cli/index.js replay --packageId 0x0 --network testnet --scenarios all --json
```
Result: **blocked**
- Error: package object not found for zero package ID.
- Root blocker remains upstream: no deployed package ID produced by `run`.

### 3) Prove (unified bundle)
Command:
```bash
node dist/cli/index.js prove \
  --source tests/fixtures/solidity/lido_synthetic \
  --entry StakingRouter.sol \
  --sourceLang solidity \
  --target move \
  --outdir artifacts/lido-e2e-sui-2026-02-24-prove \
  --json
```
Result: **failed**
- Error: `E_MOVE_SYNTAX_VALIDATION` (same leakage class as `run`)

## Output verification status

### Compile/lint clean
- `npm run build` ✅
- `npm run lint` ✅

### Deployment proof + explorer link
- **Not produced** (deploy stage not reached)
- Package ID: **N/A**
- Tx digest: **N/A**
- Explorer link: **N/A**

### Replay report taxonomy (pass/failed/blocked)
- **pass:** 0 (no live replay without package)
- **failed:** 0 (no scenario execution against deployed package)
- **blocked:** 1 pipeline block (`run`/`prove` halted by syntax purity gate before deployment)

### Relation-level invariants/equivalence artifacts
Present from pre-deploy analysis stages in:
- `artifacts/lido-e2e-sui-2026-02-24/relation-equivalence.json`
- `artifacts/lido-e2e-sui-2026-02-24/invariant-results.json`
- `artifacts/lido-e2e-sui-2026-02-24/relation-invariant-templates.json`
- `artifacts/lido-e2e-sui-2026-02-24/relation-replay-scenarios.json`

## Proof bundle artifact path
- Partial evidence bundle root:
  - `artifacts/lido-e2e-sui-2026-02-24/`
- Prove attempt outdir (failed at syntax gate):
  - `artifacts/lido-e2e-sui-2026-02-24-prove/`

## Fail-closed unblock steps
1. **Fix Move generator leakage before deploy/prove:**
   - Replace leaked `msg.value` with Move/Sui-native value flow handling.
   - Replace leaked Solidity `address payable` types with valid Move address semantics.
   - Replace leaked `require(...)` and `self.` syntax with Move idioms (`assert!`, explicit state refs).
2. Re-run:
   - `migrate run ... --deploy testnet`
3. Capture deployment outputs:
   - package ID, tx digest, Sui explorer URL.
4. Re-run:
   - `migrate replay --packageId <real_package_id> --network testnet --scenarios all`
5. Re-run:
   - `migrate prove ...` and verify unified proof summary artifacts.

## Notes
- This block is **not** a missing-funds/config block; it is a fail-closed translation/purity gate block.
- If/when deploy is reached and then fails due funds/config, next expected unblock would be:
  - fund active Sui testnet address via faucet,
  - verify `sui client active-env` and active address,
  - retry deploy.
