# Stabilize `v-for` Keys

## Why

Unstable keys cause DOM reuse bugs, broken local state, and unnecessary rerenders.

## Prefer

- Use stable domain identifiers.
- Never use array index unless list order is fixed and append-only.

## Checklist

- Replace index keys with entity ids.
- Ensure keys survive sorting/filtering/pagination.
- Keep key type consistent across renders.
