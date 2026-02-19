# Defer Third-Party Scripts

## Why

Analytics/chat/maps scripts can block main-thread work and slow interaction readiness.

## Prefer

- Load non-essential scripts after first meaningful render.
- Gate script loading behind feature usage where possible.

## Checklist

- Mark low-priority scripts as deferred/lazy.
- Do not initialize heavy SDKs globally if only one page needs them.
- Measure long tasks after integration.
