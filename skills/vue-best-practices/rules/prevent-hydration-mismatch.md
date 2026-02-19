# Prevent Hydration Mismatch

## Why

SSR HTML must match client initial render. Non-deterministic values cause warnings and broken interactivity.

## Prefer

- Keep server/client initial markup deterministic.
- Move client-only output to `onMounted` or client-only wrappers.

## Checklist

- Avoid `Math.random()`, `Date.now()`, and locale-specific formatting in initial template render.
- Ensure conditional branches are identical during SSR and first client render.
- Use placeholders for client-only values.
