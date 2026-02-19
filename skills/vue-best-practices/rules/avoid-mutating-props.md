# Avoid Mutating Props

## Why

Mutating props breaks one-way data flow and causes subtle parent/child desync bugs.

## Prefer

- Emit updates to parent (`emit('update:x', value)`).
- Copy prop value into local state only when intentional and explicit.

## Checklist

- Replace direct prop assignment with emit/update model patterns.
- Document local editable clones clearly.
- Keep parent as source-of-truth.
