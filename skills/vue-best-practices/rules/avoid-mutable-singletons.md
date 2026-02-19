# Avoid Mutable Singletons

## Why

Mutable module-level state can leak across tests, requests, and tabs, especially in SSR.

## Prefer

- Create state per app/request via factories/composables/stores.
- Keep module scope for constants and pure utilities only.

## Checklist

- Remove writable exported objects from module top-level.
- Initialize state inside setup/composable factory functions.
- Ensure SSR paths do not share user-specific state.
