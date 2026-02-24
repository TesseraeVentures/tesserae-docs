---
layout: default
title: Runtime Signer Config
nav_order: 11
---

# Runtime Signer Config (`tesserae.runtime.*`)

Tesserae supports explicit runtime signer config via:

- `tesserae.runtime.json`
- `tesserae.runtime.yaml`
- `tesserae.runtime.yml`

Resolution order is exactly as listed above.

Schema version: `tesserae.runtime/v1`

## Schema

```yaml
schemaVersion: tesserae.runtime/v1
chains:
  - chain: sui | ton | anchor
    network: testnet | devnet | localnet | mainnet
    rpcEndpoint: https://...
    explorerUrl: https://...
    gasBudget: 100000000
    signer:
      mode: external-command | env-key | remote-signer
      address: "optional-visible-address"
      pubkey: "optional-public-key"
      commandMode:              # required for external-command
        command: /abs/path/to/signer-wrapper
        args: ["--chain", "sui"]
        timeoutMs: 60000
      envVar: SUI_PRIVATE_KEY   # required for env-key
      allowInsecureEnvKey: true # MUST be true for env-key mode
      remoteSignerUrl: https://signer.internal/v1 # required for remote-signer
```

## Auth modes

### 1) External command mode (primary)

Primary production path. Tesserae executes a local signer command and exchanges JSON payloads:

- `getAddress` -> `{ "address": "..." }`
- `signTx` -> `{ "signedTx": "..." }`
- `sendTx` -> `{ "txDigest": "..." }`

### 2) Env-injected key mode (dev/test only)

Allowed only when explicitly flagged:

- `signer.mode = env-key`
- `signer.allowInsecureEnvKey = true`
- `signer.envVar` points to an existing environment variable

This mode is blocked by default.

### 3) Remote signer mode (scaffold)

`remote-signer` is intentionally fail-closed in this sprint. It validates config shape, then throws TODO errors at runtime until full integration lands.

## Example configs

### Sui (external command)

```yaml
schemaVersion: tesserae.runtime/v1
chains:
  - chain: sui
    network: testnet
    rpcEndpoint: https://fullnode.testnet.sui.io:443
    explorerUrl: https://suiscan.xyz/testnet
    gasBudget: 100000000
    signer:
      mode: external-command
      address: "0xabc..."
      commandMode:
        command: ./scripts/sui-signer
        args: ["--profile", "testnet"]
```

### TON (external command)

```yaml
schemaVersion: tesserae.runtime/v1
chains:
  - chain: ton
    network: testnet
    rpcEndpoint: https://testnet.toncenter.com/api/v2/jsonRPC
    explorerUrl: https://testnet.tonviewer.com
    gasBudget: 20000000
    signer:
      mode: external-command
      pubkey: "ed25519:..."
      commandMode:
        command: ./scripts/ton-signer
```

### Anchor (env-key for local/dev only)

```yaml
schemaVersion: tesserae.runtime/v1
chains:
  - chain: anchor
    network: devnet
    rpcEndpoint: https://api.devnet.solana.com
    explorerUrl: https://explorer.solana.com/?cluster=devnet
    signer:
      mode: env-key
      envVar: ANCHOR_PRIVATE_KEY
      allowInsecureEnvKey: true
```

## Secrets handling

- Secret material is **never persisted** to artifacts.
- Runtime signer errors redact likely key/token-looking substrings.
- Keep private keys in external signer systems or environment variables (dev/test only).
