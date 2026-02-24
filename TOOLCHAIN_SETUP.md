---
layout: default
title: Toolchain Setup
nav_order: 8
---

# Toolchain Setup

Use `scripts/setup-toolchains.sh` to check/install available compiler toolchains and emit `artifacts/toolchain-status.json`.

## Required compilers by target

- Solidity: `solc`
- Tact: `tact` CLI from `@tact-lang/compiler`
- Vyper: `vyper`
- NEAR: `cargo-near`
- Anchor: `anchor`
- Move (Sui): `sui`
- Aptos Move: `aptos`
- Cairo/Starknet: `scarb` (and optional `snforge`)
- ink!: `cargo-contract`
- CosmWasm: `cargo` with `wasm32-unknown-unknown` target

## Setup

```bash
./scripts/setup-toolchains.sh
```

The script:
- Attempts installation for `tact` and `vyper`
- Checks optional chain CLIs
- Prints an installed/missing matrix
- Writes `artifacts/toolchain-status.json`
- Always exits `0` so CI/local workflows can continue with partial toolchain coverage

## Compile gate behavior when compiler is unavailable

`migrate run` always executes compile verification after generation and writes `compile-report.json`.

- `strict`: compiler unavailable or compile failure blocks the run
- `balanced`: compile failure blocks for all chains; compiler unavailable blocks for Solidity/Tact/Vyper and is warning-only for other targets
- `permissive`: compile failures/unavailability are warning-only

Unavailable compilers are represented as:
- `available=false`
- `passed=false`
- `errors=["compiler unavailable"]`
