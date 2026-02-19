# Prevent Request Waterfalls

## Why

Sequential API calls that could run in parallel increase time-to-content.

## Prefer

- Trigger independent requests with `Promise.all`.
- In composables, separate dependent and independent requests clearly.

## Checklist

- Audit lifecycle hooks and composables for chained `await`s.
- Parallelize non-dependent calls.
- Keep one loading state per request group.
