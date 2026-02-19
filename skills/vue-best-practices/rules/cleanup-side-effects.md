# Cleanup Side Effects

## Why

Timers, listeners, and subscriptions leaking across unmounts cause memory leaks and duplicate handlers.

## Prefer

- Register cleanup in `onBeforeUnmount`.
- Keep effect setup/cleanup co-located.

## Checklist

- Remove intervals/timeouts/listeners on teardown.
- Unsubscribe from event buses/sockets.
- Cancel in-flight async work on unmount.
