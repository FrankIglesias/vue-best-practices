# Cancel Stale Requests

## Why

Rapid route/query changes can return out-of-order responses and show stale data.

## Prefer

- Use `AbortController` (or client cancellation) per request.
- Cancel in `onBeforeUnmount` and before issuing a newer request.

## Checklist

- Track active controller in composable scope.
- Ignore or cancel old responses before setting state.
- Ensure loading state clears on abort and failure.
