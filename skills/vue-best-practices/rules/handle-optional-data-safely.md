# Handle Optional Data Safely

## Why

Async data and partial payloads often create undefined access crashes in templates and setup code.

## Prefer

- Validate and normalize API responses at entry points.
- Use optional chaining and nullish coalescing with explicit defaults.

## Checklist

- Guard template reads for async refs.
- Normalize server payloads before storing in shared state.
- Avoid non-null assertions unless invariants are guaranteed.
