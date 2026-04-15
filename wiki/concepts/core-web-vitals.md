---
title: "Core Web Vitals"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "performance"
  - "web-vitals"
  - "lighthouse"
  - "google"
---

# Core Web Vitals

**Category**: methodology
**Introduced in**: [[web-quality-skills-repo]]

## Definition

Core Web Vitals are a set of three user-centric performance metrics that Google uses as ranking signals: Largest Contentful Paint (LCP), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS). They measure loading performance, interactivity, and visual stability respectively. Google evaluates them at the 75th percentile — 75% of page visits must meet "Good" thresholds.

## Thresholds

| Metric | Measures | Good | Needs Improvement | Poor |
|--------|----------|------|-------------------|------|
| LCP | Loading speed | ≤ 2.5s | 2.5s – 4.0s | > 4.0s |
| INP | Interactivity | ≤ 200ms | 200ms – 500ms | > 500ms |
| CLS | Visual stability | ≤ 0.1 | 0.1 – 0.25 | > 0.25 |

## LCP: Largest Contentful Paint

LCP measures when the largest visible content element renders. Common culprits:
1. **Slow server response (TTFB > 800ms)** — fix with CDN, caching, edge rendering
2. **Render-blocking resources** — inline critical CSS, defer non-critical styles
3. **Slow resource load** — preload LCP images with `fetchpriority="high"`, use WebP/AVIF
4. **Client-side rendering delays** — use SSR/SSG instead of client-only rendering

Key optimization: `<link rel="preload" href="/hero.webp" as="image" fetchpriority="high">`

## INP: Interaction to Next Paint

INP measures responsiveness. Total INP = Input Delay + Processing Time + Presentation Delay. Targets: < 50ms, < 100ms, < 50ms respectively. Key optimizations:
- Break long tasks into chunks, yielding to main thread with `scheduler.yield()` or `setTimeout(r, 0)`
- Prioritize visual feedback immediately, defer computation with `requestAnimationFrame`
- Lazy-load third-party scripts on interaction
- Memoize expensive React/Vue components

## CLS: Cumulative Layout Shift

CLS measures unexpected layout shifts. Formula: impact fraction × distance fraction. Key fixes:
- Set explicit `width`/`height` or `aspect-ratio` on all images
- Reserve space for ads/embeds with `min-height` containers
- Use `font-display: optional` or match fallback font metrics with `size-adjust`/`ascent-override`
- Animate with `transform`/`opacity` only, never layout properties
- Insert dynamic content below viewport or use `transform` animations

## Current Understanding

Core Web Vitals are a prime example of [[machine-verifiable-criteria]] applied to web quality. Each metric has a precise numeric threshold that can be programmatically checked, making them ideal for automated CI/CD gates. The [[web-quality-skills-repo]] encodes these thresholds into agent-consumable skill documents, enabling AI agents to optimize against specific numeric targets rather than vague "make it faster" instructions.

## Measurement

Lab: Chrome DevTools Performance panel, Lighthouse CLI, WebPageTest
Field: Chrome User Experience Report (CrUX), Google Search Console, web-vitals JS library

## Contradictions & Debates

- CWV thresholds are evaluated at the 75th percentile, meaning 25% of real users may still have a poor experience even when a site "passes." The threshold is a statistical compromise.
- INP replaced FID (First Input Delay) in 2024. Sites still optimizing for FID may be missing the broader interaction picture — INP measures _all_ interactions, not just the first.

## Related Concepts

- [[performance-budget]] — extends CWV targets to full resource budgets
- [[web-accessibility]] — accessibility overlaps with CWV (focus timing, INP)
- [[machine-verifiable-criteria]] — CWV thresholds are machine-verifiable by definition

## Sources

- [[web-quality-skills-repo]] — comprehensive optimization strategies and code examples