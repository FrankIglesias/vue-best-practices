# Prefer `computed` For Derived State

## Why

Storing derived values in mutable refs duplicates source-of-truth and invites drift.

## Prefer

- Use `computed` for values derived from props/store/other refs.
- Keep writable refs for true user input or server state only.

## Checklist

- Remove watcher-driven "sync" refs that mirror other state.
- Replace with computed getters (or getter/setter when needed).
- Keep derivation logic pure and side-effect free.
