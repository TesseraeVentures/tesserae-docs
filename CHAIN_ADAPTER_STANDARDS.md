---
layout: default
title: Chain Adapter Standards
nav_order: 14
---

# Chain Adapter Standards

This document defines minimum standards for adding or upgrading any source/target chain adapter.

## 1) Adapter Contract (must-have)

Every adapter MUST:
- be **fail-closed** on unsupported semantics (no silent degrade)
- produce deterministic output ordering for stable diffs/tests
- provide explicit capability metadata (`supported`, `scaffoldOnly`, `featureFlag`)
- emit actionable error codes/messages for unsupported features

## 2) Parser Standards

Parsers MUST:
- build valid `ContractIR` through the shared IR builder paths
- report measurable coverage against fixture corpus
- classify gaps as either:
  - `scaffold-only` (structural support only), or
  - `semantic` (full behavior extraction)
- hard-fail when encountering critical unsupported syntax/semantics

Recommended minimum acceptance gates:
- Unit tests for happy-path fixtures
- Unit tests for fail-closed fixtures
- Snapshot stability for emitted IR and concept map

## 3) Generator Standards

Generators MUST:
- consume validated `ContractIR` only
- fail hard on unsupported mappings (types, modifiers, call semantics)
- preserve deterministic output for generated targets/tests

## 4) Bridgeability + Evidence Standards

Each adapter increment MUST include:
- compatibility matrix update (`docs/COMPATIBILITY_MATRIX.md`)
- bridgeability concept risk coverage
- evidence artifacts as defined in `docs/EVIDENCE_SPEC.md`

Required evidence for adapter changes:
- `ir.json`
- `properties.json`
- `concept-map.json`
- target/test outputs when generation is in scope
- `run-summary.json`

## 5) Feature Flag Policy

For incomplete ecosystems (e.g., scaffold phase):
- default behavior remains fail-closed
- any partial/scaffold implementation is gated by explicit flag
- docs must state enablement path + limitations

## 6) Documentation Standards

Every adapter PR MUST update:
- `docs/COMPATIBILITY_MATRIX.md`
- `docs/DOCS_SUITE_INDEX.md`
- `README.md` (high-level support note)
- `CONTRIBUTING.md` checklist references

## 7) Definition of Done (Adapter)

Adapter work is done when:
- CI passes (`npm run test:ci`, `npm run smoke`, and build)
- compatibility and docs are updated
- fail-closed scenarios are tested
- evidence artifacts are attached/linked in PR
- security review checklist is completed (`docs/SECURITY_REVIEW_CHECKLIST.md`)
