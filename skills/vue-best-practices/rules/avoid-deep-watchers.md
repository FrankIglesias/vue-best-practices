# Avoid Deep Watchers When Possible

## Why

Deep watchers are expensive, noisy, and hard to reason about.

## Prefer

- Watch specific refs or computed projections.
- Reshape state so updates are explicit and local.

## Checklist

- Replace `{ deep: true }` with targeted watchers.
- Watch ids/primitive signatures instead of whole objects where possible.
- Use immutable update patterns for nested state boundaries.
