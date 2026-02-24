---
layout: default
title: Compatibility Matrix
nav_order: 3
---

# Compatibility Matrix

> This document is generated from `src/adapters/registry.ts` (single source of truth).

## Source Parsers

| Ecosystem | Component | Maturity | Fail-Closed | Notes |
|---|---|---|---|---|
| Solidity | Parser | MVP | Yes | State/events/functions/guards + proxy pattern metadata. |
| Vyper | Parser | MVP | Yes | State/events/functions/guards with coverage threshold gate. |
| NEAR (Rust) | Parser | Scaffold | Yes | Contract-state shell detection only; impl parsing intentionally blocked. |
| CosmWasm (Rust) | Parser | Semantic MVP | Yes | InstantiateMsg + entry points + message enum shells + storage Item/Map + owner/auth heuristics. Feature flag: `--enableCosmWasmScaffold`. |
| Polkadot/ink! (Rust) | Parser | Semantic MVP | Yes | #[ink(storage)], constructors, #[ink(message)], mapping/state patterns, owner/auth heuristics. |
| Hyperliquid HyperEVM | Semantic Adapter | Semantic MVP | Yes | Metadata extraction for precompile/oracle/finality/upgrade signals as `hyperevm:*` annotations. |
| Hyperliquid HyperCore | Semantic Adapter | Semantic MVP | Yes | Concept translation hooks for orderbook/margin/liquidation primitives via `hypercore:*` annotations. |
| Hedera | Semantic Adapter | Semantic MVP | Yes | HTS/HCS parser scaffold + risk mapping hooks (`hedera:*`) for key/treasury/schedule/finality surfaces. |
| Tact | Source Parser | Semantic MVP | Yes | Reverse-direction Tact→IR parsing for contract/state/receive/get shells. |
| Move | Source Parser | Planned | Yes | Not implemented. |

## Target Generators

| Target | Component | Maturity | Fail-Closed | Notes |
|---|---|---|---|---|
| Move (Sui) | Generator | MVP | Yes | Strongest production path with compile + proof coverage. |
| Tact (TON) | Generator | Starter | Yes | Implemented path, currently beta due to known regression fixtures. |
| Anchor (Solana) | Generator | Starter | Yes | Implemented path with maturing fixture coverage. |
| Cairo (Starknet) | Generator | Starter | Yes | Implemented path at early/mid maturity. |
| Aptos (Move) | Generator | Starter | Yes | Implemented path at early/mid maturity. |

## Chain Profiles

| Profile | Component | Maturity | Fail-Closed | Notes |
|---|---|---|---|---|
| EVM family metadata (Ethereum/BSC/Polygon/Arbitrum/Base) | Chain Profile | MVP | Yes | Parser option-level metadata and bridgeability-aware security gate integration. |
| HyperEVM profile | Chain Profile | Starter | Yes | Bridgeability target profile with deterministic finality assumptions. |
| HyperCore profile | Chain Profile | Starter | Yes | Bridgeability target profile with async ordering + oracle-heavy assumptions. |
| Proxy patterns (UUPS/Transparent/Beacon) | Chain Profile | MVP | Yes | IR upgradeability.kind tagging from Solidity heuristics. |

## Stage Support by Chain

> Status levels are explicit and normalized: **Implemented / Beta / Scaffold / Planned**.

| Chain | Ingestion | Generation | Compile | Deploy | Replay | Overall Status | Notes |
|---|---|---|---|---|---|---|---|
| Sui | Implemented | Implemented | Implemented | Implemented | Implemented | **Implemented** | Production path with deploy + replay adapters and proof artifacts. |
| Aptos | Implemented | Beta | Beta | Scaffold | Scaffold | **Beta** | Generation path exists; runtime adapters are scaffold-only and fail-closed. |
| Anchor (Solana) | Implemented | Beta | Beta | Implemented | Implemented | **Beta** | Anchor runtime adapters are implemented (devnet/localnet-oriented) with deployment proof + scenario replay taxonomy. |
| Cairo (Starknet) | Implemented | Beta | Beta | Scaffold | Scaffold | **Beta** | Early/mid maturity generation; runtime adapters are scaffold-only and fail-closed. |
| Tact (TON) | Implemented | Beta | Beta | Implemented | Implemented | **Beta** | Runtime deploy/replay adapters are executable via TON command paths and fail-closed on missing config/tooling. |
