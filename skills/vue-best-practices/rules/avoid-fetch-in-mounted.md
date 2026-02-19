# Avoid Fetch In `mounted`/`onMounted` By Default

## Why

Fetching directly in components couples view and data orchestration, duplicates loading/error handling, and makes reuse difficult.

## Prefer

- Fetch in route guards, page-level loaders, or composables.
- Keep components focused on rendering and interactions.

## Checklist

- Move request logic to a composable (`useXxxQuery` pattern).
- Return `data`, `pending`, `error`, `refresh`.
- Keep retry logic outside presentational components.
