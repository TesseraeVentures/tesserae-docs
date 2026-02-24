---
layout: default
title: Doctor & Preflight
nav_order: 9
---

# Doctor + Setup workflow preflight

Use `doctor` before migration runs to verify chain-specific toolchains, and `setup` to print reproducible installation steps.

## Supported targets

- solidity
- anchor
- move / sui
- aptos
- cairo
- cosmwasm
- near
- tact

## Commands

```bash
tesserae-migrate doctor --target <target>
tesserae-migrate doctor --target <target> --json
tesserae-migrate doctor --target <target> --runtime
tesserae-migrate doctor --target <target> --runtime --json

# safe mode (default): prints deterministic commands only
tesserae-migrate setup <target>

# explicit mutation mode
tesserae-migrate setup <target> --apply
```

`doctor` exits non-zero when critical requirements are missing.

`doctor --runtime` adds runtime preflight checks (currently `move/sui` and `anchor`):
- required runtime binaries on PATH
- runtime config exists + is parseable
- signer mode configured
- address/keypair presence (secret material is never printed)
- RPC endpoint reachability
- explorer URL derivation for the active address/network

Runtime failures are fail-closed with `E_DOCTOR_RUNTIME_PRECHECK_FAILED` and remediation hints per check.

## Per-chain prerequisites (critical)

- **solidity**: `solc`, `node`, `npm`
- **anchor**: `anchor`, `cargo`, `cargo-build-sbf`
- **move/sui**: `sui`, `cargo` (+ initialized client config at `~/.sui/sui_config/client.yaml`)
- **aptos**: `aptos`
- **cairo**: `scarb`, `cairo-compile`
- **cosmwasm**: `cargo`, `rustup`
- **near**: `cargo`, `near`
- **tact**: `node`, `npm`

### Move/Sui setup notes

`cargo install --locked sui` does **not** install a working Sui CLI binary.
Use the official release artifact instead, then initialize client config once:

```bash
# Linux x86_64 example
TMP=$(mktemp -d) && cd "$TMP"
curl -s https://api.github.com/repos/MystenLabs/sui/releases/latest \
  | jq -r '.assets[] | select(.name|test("ubuntu-x86_64.tgz$")) | .browser_download_url' \
  | xargs -I{} sh -lc 'curl -L {} -o sui.tgz && tar -xzf sui.tgz && sudo install -m 0755 sui /usr/local/bin/sui'

# one-time non-interactive client config bootstrap
sui client -y active-env
```

## CI snippets

### GitHub Actions preflight

```yaml
- name: Doctor preflight (anchor)
  run: npx @tesserae/migration-engine@beta doctor --target anchor --json

- name: Doctor preflight (cosmwasm)
  run: npx @tesserae/migration-engine@beta doctor --target cosmwasm --json
```

### Compile-gate troubleshooting

When compile gate fails due to missing toolchains, run:

```bash
tesserae-migrate doctor --target <target> --json
```

and attach the JSON report to CI artifacts.
