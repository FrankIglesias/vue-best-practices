# Avoid `any` In Public Component APIs

## Why

`any` in props/events/slots removes editor guidance and hides integration bugs.

## Prefer

- Use specific interfaces, unions, and generics for component contracts.
- Narrow unknown external data at boundaries.

## Checklist

- Remove `any` from shared component props and emits.
- Introduce type guards for API payloads.
- Keep public interfaces stable and documented in code.
