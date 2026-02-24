---
layout: default
title: Evidence Pipeline
nav_order: 5
---

# Evidence Pack Specification

Each `migrate run` must produce:
- `ir.json`
- `properties.json`
- `concept-map.json`
- `run-summary.json`
- `risk-profile.json`
- `deep-analysis.json` (dataflow/taint-lite + control-flow + economic stress findings with probabilistic score)
- `dynamic-risk-report.json` (stateful simulation + adversarial sequence + fuzz-like skeleton output)
- `security-regression-snapshots.json` (known exploit class regression detection snapshot)
- `privilege-drift.json` (source-vs-target privilege graph + widening analysis)
- `evidence-metadata.json` (includes selected route + threat model reference)
- `target/*`
- `tests/*`

Optional (recommended for release candidates):
- `manifest.checksums.json` via `--emitManifest`

## run-summary required content
- source, target, runAt
- threatModel reference (or `null` if no route model exists yet)
- gates status: `irValidation`, `nonEmptyProperties`, `testsGenerated`, `runtimeVerification`, `securityGate`, `deepAnalysisRisk`, `privilegeDrift`, `dynamicRiskSuite`
- counts: state/handlers/events/properties/concepts/tests/exploitRisks/adversarialSequences/deepFindings/privilegeDriftFindings/criticalPrivilegeWidenings

## risk-profile requirements
- exploit-class severities
- threshold decision
- hard blocker config and `hardBlockReasons`

## Manifest verification
- Generate: `migrate run ... --emitManifest`
- Verify: `migrate verify-manifest --artifactDir <dir>`
- Release gate verify: `migrate verify-manifest --artifactDir <dir> --requireDynamicRisk`
- Verification fails closed on missing/tampered files.

Validation entrypoint: `migrate evidence --artifactDir <dir>`.
