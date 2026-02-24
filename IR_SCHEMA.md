---
layout: default
title: IR Schema
nav_order: 6
---

# IR Schema Notes

Primary schema lives in `src/ir/schema.ts`.

Core top-level fields:
- identity: `name`, `sourceLanguage`, `sourceFile`, `version`
- behavior: `handlers`, `interactions`, `properties`
- state: `state`, `events`, `errors`
- compatibility metadata: `standards`, `upgradeability`, `parents`, `traits`, `annotations`

Validation gates are implemented in `src/ir/validator.ts` and enforce duplicate checks, required fields, state reference consistency, and complexity bounds.
