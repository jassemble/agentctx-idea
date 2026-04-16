---
title: "Performance Budget"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "performance"
  - "budget"
  - "web-vitals"
  - "optimization"
---

# Performance Budget

**Category**: methodology
**Introduced in**: [[web-quality-skills-repo]]

## Definition

A performance budget is a set of quantitative constraints on resource sizes and timing thresholds that a web project must not exceed. It translates qualitative goals like "fast loading" into [[machine-verifiable-criteria]] that can be enforced in CI/CD pipelines and validated by AI agents.

## Recommended Budgets

| Resource Type | Budget | Rationale |
|---------------|--------|-----------|
| Total page weight | < 1.5 MB | 3G loads in ~4s |
| JavaScript (compressed) | < 300 KB | Parsing + execution time |
| CSS (compressed) | < 100 KB | Render blocking |
| Images (above-fold) | < 500 KB | LCP impact |
| Fonts | < 100 KB | FOIT/FOUT prevention |
| Third-party | < 200 KB | Uncontrolled latency |

## Lighthouse Score Targets

| Category | Target |
|----------|--------|
| Performance | ≥ 90 |
| Accessibility | 100 |
| Best Practices | ≥ 95 |
| SEO | ≥ 95 |

## Key Optimization Strategies

### Critical Rendering Path
- TTFB < 800ms (CDN, caching, edge rendering)
- Inline critical CSS (< 14KB), defer the rest
- Preload LCP images and critical fonts with `fetchpriority="high"`
- Defer non-essential JS with `defer` or `async`

### Image Optimization
- Use AVIF (best compression, 92%+ support) with WebP fallback (97%+)
- Responsive images via `<picture>` + `srcset` + `sizes`
- Lazy load below-fold images (`loading="lazy"`, `decoding="async"`)
- Eager-load above-fold LCP images (`fetchpriority="high"`, `loading="eager"`)

### Font Optimization
- Use `font-display: swap` or `font-display: optional`
- Subset to needed unicode ranges
- Preload critical fonts
- Prefer variable fonts (one file, multiple weights)

### Third-Party Scripts
- Load async or on interaction
- Use facade pattern (static placeholder until user engages)
- Intersection Observer for below-fold widgets

## Current Understanding

Performance budgets are a practical application of [[machine-verifiable-criteria]] to web quality. Every budget line item is a boolean check: "is total page weight < 1.5 MB?" can be answered by a script, a CI pipeline, or an AI agent. This makes budgets composable with the [[agent-skills-pattern]] — skills can check budgets as part of their audit workflow.

### Critical Rendering Path (CRP) Optimization

The CRP determines how quickly a browser can render meaningful content. The key constraint is the TCP initial congestion window (~14 KB): critical CSS should be inlined within this limit so the first round-trip delivers a styled page. Non-critical CSS is deferred using a preload+onload pattern (`<link rel="preload" href="/styles.css" as="style" onload="this.onload=null;this.rel='stylesheet'">` with a `<noscript>` fallback). Resource priority hints via `fetchpriority="high"` on LCP images and critical fonts help the browser schedule downloads correctly. Render-blocking detection matters because a bare `<script src="...">` tag blocks the HTML parser entirely — the preferred patterns are `defer` (executes after parsing, in order), `async` (executes as soon as downloaded, no guaranteed order), and `type="module"` (deferred by default). Preconnecting to required origins (`<link rel="preconnect">`) reduces DNS + TLS latency for third-party resources.

### Font Optimization

Font loading has two modes relevant to budgets: `font-display: swap` shows a fallback immediately and swaps when the custom font loads (good for body text, prevents FOIT), while `font-display: optional` lets the browser skip the custom font entirely if it doesn't arrive quickly (better for non-critical fonts, avoids CLS from late swap). To prevent CLS caused by metric differences between fallback and custom fonts, `size-adjust`, `ascent-override`, and `descent-override` descriptors in `@font-face` tune the fallback's metrics to match the custom font's dimensions. Variable fonts reduce total font payload by consolidating multiple weights into a single file (e.g., `font-weight: 100 900` in one woff2). Critical fonts should be preloaded with `<link rel="preload" as="font" type="font/woff2" crossorigin>` — the `crossorigin` attribute is required even for same-origin font files due to how browsers handle anonymous CORS requests for fonts. Unicode-range subsetting (`unicode-range: U+0000-00FF`) further reduces payload when only Latin characters are needed.

### Caching Strategy

Cache-Control headers should vary by asset type to balance freshness against network cost. HTML pages use `no-cache, must-revalidate` so the browser always revalidates, ensuring users get the latest deployment. Static assets that include a content hash in their filename (e.g., `app.3f2a1b.js`) can use `public, max-age=31536000, immutable` — they never change, so the browser can cache them indefinitely. Unhashed static assets use `public, max-age=86400, stale-while-revalidate=604800`, allowing a day of caching with a week-long grace period where stale responses can be served while revalidation happens in the background. API responses use `private, max-age=0, must-revalidate` since they contain user-specific data that must not be cached by shared proxies. Service workers extend this with a cache-first strategy for images, styles, and scripts: serve from the local cache if available, otherwise fetch from the network and populate the cache for next time.

### Image Format Selection

Format choice directly impacts the images portion of the performance budget. AVIF offers the best compression ratio and has reached 92%+ browser support, making it the primary format for photographs and complex imagery. WebP provides a strong fallback at 97%+ support for browsers that lack AVIF decoding. PNG remains necessary for graphics requiring alpha transparency where lossy compression would degrade quality. SVG is preferred for icons, logos, and illustrations because it scales without quality loss and is typically far smaller than raster equivalents. The `<picture>` element with `<source type="...">` enables serving AVIF-first with automatic WebP and JPEG fallback, ensuring every browser receives the most efficient format it supports.

### Third-Party Script Loading

Third-party scripts (analytics, chat widgets, video embeds) are the largest source of uncontrolled latency and often the hardest to budget. The facade pattern replaces heavyweight embeds with a static placeholder (e.g., a thumbnail image with a play button for YouTube) that only loads the real embed on user interaction. IntersectionObserver defers loading of below-fold widgets entirely — the script is injected only when its container scrolls into the viewport, then the observer disconnects. For analytics and non-visual third parties, `requestIdleCallback` (or falling back to a short `setTimeout`) schedules initialization during idle periods so it does not compete with critical rendering work. These patterns ensure the < 200 KB third-party budget is respected not just in bytes but in main-thread execution time.

## Contradictions & Debates

- **Lighthouse Accessibility 100 target**: The web-quality-skills repo targets 100 on Accessibility, but [[web-accessibility]] notes that automated tools miss significant issues. A perfect Lighthouse a11y score doesn't mean the site is truly accessible — manual screen reader testing is still essential. This creates a tension between what agents can measure (score) and what users actually experience.
- Budgets are averages — a page under 1.5 MB total can still have individual routes that are far too heavy. The per-page vs. aggregate budget distinction matters.

## Related Concepts

- [[core-web-vitals]] — CWV thresholds are a subset of performance budgets
- [[machine-verifiable-criteria]] — budgets are exactly this pattern applied to resources
- [[web-security-best-practices]] — security budgets (dependency audits) follow the same pattern

## Sources

- [[web-quality-skills-repo]] — performance skill with budgets, optimization strategies, and code examples