# Vue Best Practices Skillset

This skill mirrors the structure of `react-best-practices`, adapted for Vue 3 + TypeScript.

## How to use this skill

1. Identify the main failure mode (data, rendering, reactivity, SSR, bundle size, typing).
2. Load only relevant rule files from `rules/`.
3. Apply rules in this order:
   1. correctness
   2. user-visible performance
   3. maintainability
4. Verify with lint, tests, and production build.

## Repository-Specific Rules

- Follow project-local `CLAUDE.md` and repository conventions first.
- Use `<script setup lang="ts">` and Composition API for Vue components.
- Follow whichever state management the project already uses (Vuex, Pinia, etc.).
- Do not create new global components.
- Do not import `defineProps`, `defineEmits`, `defineExpose`, `withDefaults` from `vue`.
- Respect lint style rules in `eslint.config.js` (single quotes, semicolons, 2-space indent, multiline trailing commas).
- Do not add code comments unless the user asks.

## Rule Categories

### 1) Async and Data Fetching
- `rules/avoid-fetch-in-mounted.md`
- `rules/prevent-request-waterfalls.md`
- `rules/cancel-stale-requests.md`
- `rules/move-data-logic-to-composables.md`

### 2) Bundle Size and Runtime Performance
- `rules/lazy-load-routes-and-heavy-components.md`
- `rules/prefer-tree-shakable-imports.md`
- `rules/defer-third-party-scripts.md`

### 3) SSR and Hydration
- `rules/prevent-hydration-mismatch.md`
- `rules/guard-browser-apis-on-server.md`

### 4) Reactivity and Rerender Control
- `rules/prefer-computed-for-derived-state.md`
- `rules/avoid-deep-watchers.md`
- `rules/avoid-mutating-props.md`
- `rules/stabilize-v-for-keys.md`

### 5) Rendering and Side Effects
- `rules/cleanup-side-effects.md`
- `rules/isolate-direct-dom-access.md`

### 6) JavaScript and TypeScript Hygiene
- `rules/type-composables-and-emits.md`
- `rules/avoid-any-in-public-component-apis.md`
- `rules/handle-optional-data-safely.md`
- `rules/avoid-importing-vue-compiler-macros.md`
- `rules/follow-eslint-format-contract.md`

### 7) Advanced Architecture
- `rules/split-large-reactive-objects.md`
- `rules/avoid-mutable-singletons.md`
- `rules/use-onerrorcaptured-boundaries.md`

### 8) Project Conventions
- `rules/avoid-global-component-registration.md`
