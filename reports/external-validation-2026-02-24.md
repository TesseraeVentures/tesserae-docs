---
layout: default
title: External Validation Report — 2026-02-24
parent: Validation Reports
---

# External Validation Report — 2026-02-24

## Tool

- **Sui CLI**: `sui 1.66.1-bac3f508b83b`
- **Move edition**: `2024.beta`
- **Validation date**: 2026-02-24T17:48Z

## Targets Validated

| Target | Source Contract | Generator Version |
|--------|---------------|-------------------|
| UniswapV2PairLite (Move/Sui) | `UniswapV2PairLite.sol` | current `main` HEAD |
| Token (Move/Sui) | `Token.sol` (ERC-20) | current `main` HEAD |

---

## 1. Build & Lint Results (`sui move build --lint`)

### UniswapV2PairLite

| Result | Details |
|--------|---------|
| **Build** | ✅ SUCCESS (exit 0) |
| **Errors** | 0 |
| **Warnings** | 0 |

### Token (ERC-20)

| Result | Details |
|--------|---------|
| **Build** | ✅ SUCCESS (exit 0) |
| **Errors** | 0 |
| **Warnings** | 0 |

### Historical Comparison

Earlier generator versions (pre-current HEAD) produced **26 warnings for Uniswap** and **14 warnings for Token**, categorised as:

| Category | Count | Severity | Status |
|----------|-------|----------|--------|
| W02021 duplicate alias (`sui::object`, `sui::tx_context`, `sui::transfer`) | 5 per target | Low (style) | **Fixed in generator** |
| W09001 unused alias (`sui::event`, `sui::table::Table`) | 1–2 per target | Low (style) | **Fixed in generator** |
| W09011 unused constant (`ENotOwner`, `E_NOT_OWNER`, etc.) | 3–4 per target | Low (dead code) | **Fixed in generator** |
| W09009 unused struct field (event fields) | 10 (uniswap only) | Info (intentional — event payloads) | **Acceptable** |
| W09012 unused `mut` modifier | 1–2 per target | Low (style) | **Fixed in generator** |
| W99010 unnecessary `entry` on `public` function | 1–3 per target | Medium (API surface) | **Fixed in generator** |
| W09002 unused variable (`ctx`) | 1–2 per target | Low (style) | **Fixed in generator** |

All actionable findings have already been resolved in the current generator. The freshly-generated output is **warning-free**.

---

## 2. Test Results (`sui move test --verbose`)

### UniswapV2PairLite

```
Total tests: 7; passed: 7; failed: 0
```

| Test | Result |
|------|--------|
| test_constructor_happy_path | ✅ PASS |
| test_invariant_safety_1_preservation | ✅ PASS |
| test_invariant_safety_2_preservation | ✅ PASS |
| test_invariant_safety_3_preservation | ✅ PASS |
| test_invariant_safety_4_preservation | ✅ PASS |
| test_object_ownership_verification | ✅ PASS |
| test_sync_happy_path | ✅ PASS |

### Token (ERC-20)

```
Total tests: 14; passed: 14; failed: 0
```

| Test | Result |
|------|--------|
| test_boundary_boundary_1_overflow | ✅ PASS |
| test_boundary_boundary_2_zero_value | ✅ PASS |
| test_boundary_boundary_3_overflow | ✅ PASS |
| test_boundary_boundary_4_zero_value | ✅ PASS |
| test_constructor_happy_path | ✅ PASS |
| test_invariant_safety_1_preservation | ✅ PASS |
| test_invariant_safety_2_preservation | ✅ PASS |
| test_invariant_safety_3_preservation | ✅ PASS |
| test_mint_guard_violation_0 | ✅ PASS |
| test_mint_happy_path | ✅ PASS |
| test_object_ownership_verification | ✅ PASS |
| test_sequencing_seq_1_frontrun | ✅ PASS |
| test_transfer_guard_violation_0 | ✅ PASS |
| test_transfer_happy_path | ✅ PASS |

---

## 3. Summary

| Metric | Value |
|--------|-------|
| Targets validated | 2 |
| Build errors | 0 |
| Lint warnings (current generator) | **0** |
| Tests run | 21 |
| Tests passed | 21 |
| Tests failed | 0 |
| Generator fixes needed | None (already clean) |

**Conclusion**: The current Move code generator produces Sui Move output that passes `sui move build --lint` with **zero warnings** and **all 21 generated tests pass**. This constitutes independent external validation via the official Sui toolchain.
