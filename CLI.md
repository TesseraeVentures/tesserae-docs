---
layout: default
title: CLI Reference
nav_order: 2
---

# CLI Reference

## Commands
- `migrate analyze --source <file> [--sourceLang solidity|vyper|near|ink|cosmwasm] [--json]`
- `migrate generate --source <file> --target tact [--sourceLang ...] [--json]`
- `migrate run --source <file> --target tact --outdir artifacts/<timestamp> [--securityProfile <file|strict|balanced|permissive>] [--emitManifest] [--manifestFile <name>] [--emitAttestation] [--attestationFile <name>] [--signatureFile <name>] [--enforceThreatModel --trustAssumptionsFile <json>] [--json]`
- `migrate evidence --artifactDir <dir> [--json]`
- `migrate bridgeability --source <file> --target <tact|solidity|vyper|near|ink|cosmwasm> [--securityProfile <file|strict|balanced|permissive>] [--json]`
- `migrate profile-check [--securityProfile <file|strict|balanced|permissive>] [--json]`
- `migrate verify-manifest --artifactDir <dir> [--manifestFile <path>] [--verifyAttestation] [--attestationFile <path>] [--requireSignatureVerification] [--json]`
- `migrate capabilities [--writeMatrix docs/COMPATIBILITY_MATRIX.md] [--json]`
- `migrate help`

## Security profile presets
- `strict`: `failOnSeverity=medium` + hard blockers enabled (`upgradeAdmin`, `oracleDependency`, `messageOrdering`)
- `balanced` (default): `failOnSeverity=critical`, hard blockers disabled
- `permissive`: all default severities low, hard blockers disabled

## Fail-closed behavior
- Unknown commands/options rejected (`E_CLI_INVALID_COMMAND`, `E_CLI_UNKNOWN_OPTION`)
- Invalid or bypass-style profiles rejected (`E_SECURITY_PROFILE_INVALID`)
- Security gate block (severity threshold or hard blocker) rejected (`E_SECURITY_GATE_BLOCKED`)
- Manifest checksum mismatches rejected (`E_MANIFEST_VERIFICATION_FAILED`)
