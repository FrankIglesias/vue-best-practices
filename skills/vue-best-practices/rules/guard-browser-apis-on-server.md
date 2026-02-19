# Guard Browser APIs On Server

## Why

`window`, `document`, and storage APIs are unavailable during SSR.

## Prefer

- Wrap browser API usage in client checks.
- Isolate browser-only logic in composables that no-op on server.

## Checklist

- Gate browser code with runtime guards.
- Avoid top-level browser API access in modules imported by SSR paths.
- Keep SSR-safe defaults for refs and state.
