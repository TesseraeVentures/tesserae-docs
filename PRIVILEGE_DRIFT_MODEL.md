---
layout: default
title: Privilege Drift Model
nav_order: 19
---

# PRIVILEGE_DRIFT_MODEL

This model captures privilege drift assumptions for supported migration routes.

## Core Drift Risks

- Source admin key powers do not map 1:1 to destination governance controls.
- Async messaging and finality differences can accidentally elevate replay or ordering privileges.
- Bridge/operator services may gain effective authority if liveness/safety assumptions are weak.

## Route Assumptions

### solidity->tact
- `sourceAdminCustodyAuditable`
- `destinationMigrationKeysIsolated`
- `asyncMessageReorderingAssumed`
- `oracleLivenessUntrusted`

### vyper->tact
- `sourceCompilerPinned`
- `destinationMigrationKeysIsolated`
- `asyncMessageReorderingAssumed`

### solidity->near
- `sourceAdminCustodyAuditable`
- `destinationMigrationKeysIsolated`
- `asyncMessageReorderingAssumed`

### solidity->ink
- `sourceAdminCustodyAuditable`
- `destinationMigrationKeysIsolated`
- `domainReplayProtectionReviewed`

### solidity->cosmwasm
- `sourceAdminCustodyAuditable`
- `destinationMigrationKeysIsolated`
- `asyncMessageReorderingAssumed`

## Fail-Closed Policy

If a route is not registered, assumptions are missing, or validator evidence is missing, block migration.
