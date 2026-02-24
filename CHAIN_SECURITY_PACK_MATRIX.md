---
layout: default
title: Chain Security Packs
nav_order: 15
---

# Chain Security Principle Matrix

This matrix defines architecture-specific security packs and the concrete fail-closed gate dimensions used by `migrate run` and `migrate security-gates`.

## Gate Dimensions

- **finality**
- **auth model**
- **call/message ordering**
- **upgrade control**
- **oracle assumptions**
- **economic constraints**

## Packs

| Pack | Example route endpoint | Finality gate | Auth gate | Ordering gate | Upgrade gate | Oracle gate | Economic gate |
|---|---|---|---|---|---|---|---|
| EVM/Solidity (`evm-solidity`) | `solidity` | `evm-finality-confirmations` | `evm-role-auth-consistency` | `evm-atomic-call-ordering` | `evm-proxy-admin-hardening` | `evm-oracle-heartbeat-bounds` | `evm-gas-slippage-safety` |
| EVM/Vyper (`evm-vyper`) | `vyper` | `vyper-finality-confirmations` | `vyper-access-control-preservation` | `vyper-call-ordering-no-surprises` | `vyper-upgrade-authority-control` | `vyper-oracle-safety-window` | `vyper-economic-boundaries` |
| TON/Tact (`ton-tact`) | `tact` | `ton-finality-shard-stability` | `ton-message-sender-auth` | `ton-async-message-ordering` | `ton-code-upgrade-guardrails` | `ton-oracle-delivery-liveness` | `ton-storage-forward-fee-limits` |
| Solana/Anchor (`solana-anchor`) | `anchor` / `solana` | `solana-commitment-level-control` | `solana-pda-signer-auth` | `solana-cpi-ordering-consistency` | `solana-program-upgrade-authority` | `solana-oracle-slot-freshness` | `solana-compute-rent-budget` |
| Move (Sui/Aptos) (`move-sui-aptos`) | `move` / `sui` / `aptos` | `move-epoch-finality-policy` | `move-capability-auth` | `move-transaction-ordering` | `move-package-upgrade-policy` | `move-oracle-object-freshness` | `move-storage-gas-assumptions` |
| Cairo/Starknet (`cairo-starknet`) | `cairo` / `starknet` | `starknet-l2-l1-finality-bridge` | `starknet-account-contract-auth` | `starknet-l1-l2-message-order` | `starknet-class-replace-governance` | `starknet-oracle-latency-bounds` | `starknet-fee-market-assumptions` |
| NEAR (`near`) | `near` | `near-finality-tiering` | `near-access-key-auth` | `near-promise-ordering` | `near-contract-upgrade-control` | `near-oracle-receipt-liveness` | `near-gas-yocto-bounds` |
| ink!/Polkadot (`ink-polkadot`) | `ink` / `polkadot` | `polkadot-finality-grandpa` | `ink-origin-auth-preservation` | `ink-cross-contract-ordering` | `ink-code-hash-upgrade-control` | `ink-oracle-update-trust` | `ink-weight-fee-constraints` |
| CosmWasm (`cosmwasm`) | `cosmwasm` | `cosmos-finality-ibc-awareness` | `cosmwasm-admin-capability-auth` | `cosmwasm-submessage-ordering` | `cosmwasm-migrate-governance` | `cosmwasm-oracle-relayer-liveness` | `cosmwasm-gas-fee-market-bounds` |
| Hyperliquid (`hyperliquid`) | `hyperliquid` / `hyperevm` / `hypercore` | `hyperliquid-finality-batch-window` | `hyperliquid-account-auth-model` | `hyperliquid-engine-ordering` | `hyperliquid-upgrade-governance` | `hyperliquid-price-feed-assurance` | `hyperliquid-margin-liquidation-bounds` |
| Hedera (`hedera`) | `hedera` | `hedera-fast-finality-policy` | `hedera-keylist-threshold-auth` | `hedera-schedule-message-ordering` | `hedera-admin-key-upgrade-control` | `hedera-oracle-consensus-assumptions` | `hedera-fee-schedule-risk-bounds` |

## Example route evaluation

For `solidity->tact`:
- source pack: `evm-solidity`
- target pack: `ton-tact`
- selected gate dimensions combine both sides per dimension and are emitted to `route-security-evaluation.json`.

Fail-closed behavior:
- if source or target pack is missing for the route alias -> command fails with `E_CHAIN_SECURITY_PACK_INCOMPLETE`
- if any required dimension is incomplete in either pack -> command fails with `E_CHAIN_SECURITY_PACK_INCOMPLETE`
