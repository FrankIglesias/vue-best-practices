# Use `onErrorCaptured` Boundaries Strategically

## Why

Unhandled component-tree errors can break entire views and hide actionable diagnostics.

## Prefer

- Add local error boundaries around high-risk UI regions.
- Log contextual metadata while rendering safe fallback UI.

## Checklist

- Use `onErrorCaptured` in boundary components/composables.
- Show graceful fallback instead of blank screens.
- Avoid swallowing errors silently; report with context.
