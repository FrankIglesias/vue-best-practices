# Type Composables And Emits Explicitly

## Why

Loose typing in composables and events pushes runtime bugs into UI flows.

## Prefer

- Define explicit return contracts for composables.
- Type `defineProps` and `defineEmits` with concrete payloads.

## Checklist

- Export composable return types when reused.
- Keep event names and payload types aligned with parent handlers.
- Avoid implicit `any` in refs and reactive objects.
