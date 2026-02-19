# Split Large Reactive Objects

## Why

One giant `reactive()` object creates broad invalidation and unclear ownership.

## Prefer

- Use focused refs/reactive slices per concern.
- Keep write paths narrow and intentional.

## Checklist

- Break monolithic state into logical modules.
- Expose read-only state where mutation is not needed.
- Avoid passing full state bags through many component levels.
