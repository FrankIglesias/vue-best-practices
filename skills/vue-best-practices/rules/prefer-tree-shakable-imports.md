# Prefer Tree-Shakable Imports

## Why

Namespace or barrel imports can pull unused code into bundles.

## Prefer

- Import only needed functions/components.
- Prefer libraries with ESM builds and documented tree shaking.

## Checklist

- Replace `import * as` patterns where safe.
- Avoid grabbing utility libraries wholesale for one helper.
- Verify bundle impact when adding dependencies.
