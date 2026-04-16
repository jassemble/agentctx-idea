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

### INP phase breakdown and measurement model

INP replaced First Input Delay (FID) as a Core Web Vital in March 2024. The critical distinction: FID only measured the delay of the **first** user interaction, while INP measures **all** interactions (clicks, taps, key presses) throughout the entire page visit and reports at the **98th percentile** (for high-traffic pages, the single worst interaction for low-traffic pages). This means a site can no longer pass by having a fast first click but slow subsequent interactions.

The total INP duration breaks down into three discrete phases:

| Phase | Target | What happens |
|-------|--------|--------------|
| **Input Delay** | < 50ms | Time between the user interaction and the browser starting to run event handlers. Caused by other tasks occupying the main thread. |
| **Processing Time** | < 100ms | Time spent executing the event handler(s) themselves. |
| **Presentation Delay** | < 50ms | Time from event handler completion to the browser painting the next frame. Includes style/layout recalculation and compositing. |

Combined, these phases must total ≤ 200ms to meet the "Good" threshold. Optimizing each phase requires different strategies.

### INP optimization techniques

**Task chunking and yielding** — Long synchronous tasks (> 50ms) block the main thread and inflate Input Delay. Break them into smaller chunks and yield control back to the browser between chunks:
- `scheduler.yield()` — the preferred yielding primitive (when available), yields and resumes with priority preserved
- `setTimeout(resolve, 0)` — universal fallback that moves remaining work to the next macrotask
- `requestIdleCallback()` — suitable for deferring non-critical work like analytics

**Framework-level patterns:**
- **React `useTransition()`** — marks state updates as non-urgent, allowing the browser to remain responsive during expensive re-renders: `startTransition(() => setExpensiveState(newValue))`
- **React `React.memo()`** — prevents unnecessary re-renders of expensive child components
- **Vue async components** — `<component :is="() => import('./Heavy.vue')" />` loads expensive components on demand, reducing main-thread work during interactions
- **Next.js `dynamic()`** — `dynamic(() => import('./Heavy'), { ssr: false })` defers heavy component loading

**Immediate visual feedback** — Provide visual acknowledgment (loading spinner, button state change) before doing heavy computation. Defer secondary work with `requestAnimationFrame()` for visual updates and `requestIdleCallback()` for analytics/logging.

### LCP optimization details

LCP timing decomposes into a pipeline: **Server Response (TTFB)** → **Resource Load (download)** → **Render (paint)**. Each stage has specific optimization levers:

**TTFB (target: < 800ms):**
- Use a CDN or edge rendering to reduce geographic latency
- Apply `Cache-Control: s-maxage=60, stale-while-revalidate=300` headers for dynamic content
- Address cold-start latency in serverless environments with edge functions
- Optimize backend queries and database access

**Resource discovery and prioritization:**
- Preload the LCP image with responsive hints: `<link rel="preload" as="image" href="/hero.webp" imagesrcset="..." imagesizes="100vw" fetchpriority="high">`
- Use `<link rel="preconnect" href="https://cdn.example.com">` to establish early connections to critical origins
- Set `fetchpriority="high"` on the LCP `<img>` element itself
- Serve modern formats (WebP/AVIF) with `<picture>` fallback chains

**Render-blocking elimination:**
- Inline critical above-fold CSS (< 14KB) directly in `<head>`
- Defer non-critical stylesheets: `<link rel="preload" href="/styles.css" as="style" onload="this.onload=null;this.rel='stylesheet'">`
- Use `defer` or `type="module"` on all non-critical `<script>` tags
- Apply `font-display: swap` (or `optional` for non-essential fonts) to prevent font-related render blocking

**Ensure LCP content is in initial HTML** — avoid patterns where the LCP element (hero image, heading text) is rendered only after JavaScript executes. Use SSR, SSG, or streaming SSR (`React.Suspense` with streaming) to include LCP content in the initial server response.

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