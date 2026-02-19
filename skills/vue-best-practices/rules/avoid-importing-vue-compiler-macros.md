# Avoid Importing Vue Compiler Macros

## Why

In this repo, ESLint blocks importing compiler macros from `vue` in `<script setup>` files.

## Prefer

- Use `defineProps`, `defineEmits`, `defineExpose`, and `withDefaults` directly without imports.

## Checklist

- Remove macro imports from `vue`.
- Keep macro usage in `<script setup lang="ts">`.
- Confirm lint passes after macro import removal.
