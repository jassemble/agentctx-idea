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

## Contradictions & Debates

- **Lighthouse Accessibility 100 target**: The web-quality-skills repo targets 100 on Accessibility, but [[web-accessibility]] notes that automated tools miss significant issues. A perfect Lighthouse a11y score doesn't mean the site is truly accessible — manual screen reader testing is still essential. This creates a tension between what agents can measure (score) and what users actually experience.
- Budgets are averages — a page under 1.5 MB total can still have individual routes that are far too heavy. The per-page vs. aggregate budget distinction matters.

## Related Concepts

- [[core-web-vitals]] — CWV thresholds are a subset of performance budgets
- [[machine-verifiable-criteria]] — budgets are exactly this pattern applied to resources
- [[web-security-best-practices]] — security budgets (dependency audits) follow the same pattern

## Sources

- [[web-quality-skills-repo]] — performance skill with budgets, optimization strategies, and code examples