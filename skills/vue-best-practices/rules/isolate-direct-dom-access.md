# Isolate Direct DOM Access

## Why

Direct DOM manipulation bypasses Vue reactivity and complicates SSR/testing.

## Prefer

- Use refs + lifecycle hooks for unavoidable DOM work.
- Keep imperative DOM logic inside small utilities/composables.

## Checklist

- Avoid querying global selectors from arbitrary module scope.
- Encapsulate plugin initialization and teardown.
- Keep DOM writes out of computed properties.
