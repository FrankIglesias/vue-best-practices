# Move Data Logic To Composables

## Why

Duplicated fetch/transform logic across components leads to drift and hard-to-test code.

## Prefer

- Encapsulate request + mapping + cache decisions in composables.
- Keep composables framework-light and deterministic.

## Checklist

- Accept explicit params and return typed refs.
- Expose small APIs (`load`, `refresh`, `reset`) when needed.
- Unit test composables without rendering full components.
