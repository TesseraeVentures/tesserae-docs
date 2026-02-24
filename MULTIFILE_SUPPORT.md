---
layout: default
title: Multi-file Support
nav_order: 10
---

# Multi-file Source Support

The migration pipeline now supports protocol projects spread across multiple files with import resolution.

## CLI flags

- `--include <path>`: include search paths for non-relative imports (repeatable)
- `--entry <file>`: required when `--source` is a directory
- `--strictImports`: fail-closed when any import cannot be resolved

## Examples

### 1) File entrypoint with imports

```bash
migrate run \
  --source ./contracts/Token.sol \
  --target tact \
  --strictImports
```

### 2) Directory mode

```bash
migrate run \
  --source ./contracts \
  --entry Token.sol \
  --include ./contracts/vendor \
  --include ./lib \
  --target tact \
  --strictImports
```

## Artifacts

When multi-file mode is used, the pipeline emits:

- `source-bundle.json` — loaded files, dependency graph, and unresolved imports

## Notes

- Single-file behavior is preserved when no imports are detected.
- In strict mode, unresolved imports fail the command immediately.
