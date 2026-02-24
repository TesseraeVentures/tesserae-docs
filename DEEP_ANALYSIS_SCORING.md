---
layout: default
title: Deep Analysis Scoring
nav_order: 7
---

# Deep Analysis Scoring & Fail-Closed Policy

`deep-analysis.json` is produced on every `migrate run` and combines three passes:

1. **Dataflow / taint-lite**
   - Tracks source-sensitive paths (`msg.sender`, caller-controlled payload/value) into high-impact sinks:
     - token transfer / mint / withdraw paths
     - admin/owner/role changes
     - oracle/price/feed updates
2. **Control-flow risk annotations**
   - Reentrancy-like loop + external call combinations
   - Callback dependency patterns
   - Ordering hazards (external call before state update)
3. **Economic stress patterns**
   - Fee siphon potential
   - Insolvency paths
   - Collateral mismatch / missing backing signals

## Probabilistic risk score

The score (`score.value`) is normalized to `[0,1]` and derived from weighted findings across static + semantic + dynamic-style heuristics.

### Bands
- `minimal`: `< 0.35`
- `elevated`: `0.35 - <0.65`
- `high`: `0.65 - <0.85`
- `critical`: `>= 0.85`

## Fail-closed threshold

Pipeline blocks with `E_DEEP_ANALYSIS_FAIL_CLOSED` when either condition is met:
- `score.value >= 0.85`
- clustered critical findings (`>= 2` critical findings)

This is intentionally conservative for migration safety.

## False positive handling guidance

Deep analysis is heuristic. To reduce false positives while remaining fail-closed:
- confirm whether flagged handler has real privilege gates (`owner-only`, role checks, guard clauses)
- verify state-update ordering in source (CEI) and target
- inspect whether fee/collateral bounds exist but are named differently
- cross-check with `risk-profile.json` and `dynamic-risk-report.json` before go/no-go

Recommended release workflow:
1. Run pipeline with full evidence artifacts.
2. Review `deep-analysis.json` contributors list.
3. For any high/critical finding, attach manual reviewer notes in the release packet.
4. Re-run after code or parser mapping fixes; do not bypass fail-closed thresholds silently.
