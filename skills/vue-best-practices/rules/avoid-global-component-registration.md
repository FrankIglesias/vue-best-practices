# Avoid Global Component Registration

## Why

Project guidance explicitly avoids creating new global components to keep dependencies explicit and reduce cross-app side effects.

## Prefer

- Import components locally where used.
- Keep shared components in feature-oriented directories with explicit imports.

## Checklist

- Do not add new registrations in `vue-components.js`.
- Prefer local registration or direct usage in `<script setup>`.
- Keep shared UI dependencies explicit in each consuming component.
