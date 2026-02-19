# Lazy Load Routes And Heavy Components

## Why

Shipping all page and widget code in the first chunk hurts initial load.

## Prefer

- Route-level code splitting with dynamic imports.
- `defineAsyncComponent` for non-critical heavy widgets.

## Checklist

- Convert eager imports in router to lazy imports.
- Load below-the-fold and modal-only components asynchronously.
- Add loading and error fallbacks for async components.
