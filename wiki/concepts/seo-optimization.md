---
title: "SEO Optimization"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "seo"
  - "search"
  - "structured-data"
  - "web-standards"
---

# SEO Optimization

**Category**: methodology
**Introduced in**: [[web-quality-skills-repo]]

## Definition

Search Engine Optimization (SEO) for web projects encompasses technical SEO (crawlability, indexability, URL structure), on-page SEO (meta tags, heading hierarchy, image optimization), structured data (JSON-LD, schema.org), mobile-friendliness, and performance signals. The [[web-quality-skills-repo]] focuses on the technical and on-page dimensions that can be audited and fixed programmatically.

## SEO Ranking Factors (Approximate Influence)

| Factor | Influence | Covered by this skill? |
|--------|-----------|----------------------|
| Content quality & relevance | ~40% | Partial (structure) |
| Backlinks & authority | ~25% | No |
| Technical SEO | ~15% | Yes |
| Page experience (Core Web Vitals) | ~10% | See [[core-web-vitals]] |
| On-page SEO | ~10% | Yes |

## Technical SEO Essentials

- **robots.txt**: Allow crawling of public content, block admin/api/private areas, include sitemap URL
- **Canonical URLs**: `<link rel="canonical">` prevents duplicate content issues
- **XML Sitemap**: Max 50,000 URLs or 50MB per file, submit to Google Search Console
- **URL structure**: Hyphens not underscores, lowercase, short (< 75 chars), keyword-rich
- **HTTPS**: Required; no mixed content; HSTS header

## On-Page SEO

- **Title tags**: 50-60 chars, primary keyword near start, unique per page, brand at end
- **Meta descriptions**: 150-160 chars, compelling CTA, unique per page
- **Heading hierarchy**: Single `<h1>` per page, logical nesting, keyword-rich but natural
- **Image alt text**: Descriptive filenames, meaningful alt text, lazy load below-fold
- **Internal linking**: Descriptive anchor text (never "click here"), relevant cross-links

## Structured Data (JSON-LD)

Supported schemas in the skill: Organization, Article, Product, FAQ, BreadcrumbList. All validated via Google Rich Results Test or Schema.org Validator.

## Current Understanding

SEO optimization is an area where [[machine-verifiable-criteria]] applies well to the technical side (title tags present? canonical URLs set? robots.txt valid?) but less well to the content quality side (~40% of ranking). The skill focuses on what can be checked and fixed programmatically, which aligns with its agent-consumable format.

The [[web-quality-skills-repo]] provides detailed JSON-LD structured data patterns for five schema types: **Organization** (company info, social profiles, contact points), **Article** (headline, author, publisher, dates), **Product** (brand, offers with pricing/availability, aggregate ratings), **FAQ** (question/answer pairs as FAQPage), and **BreadcrumbList** (positional navigation hierarchy). All structured data should be validated via Google Rich Results Test or Schema.org Validator before deployment.

For international SEO, the repo specifies an **hreflang/i18n strategy**: each language variant gets a `<link rel="alternate" hreflang="...">` tag using standard language codes (e.g., `en`, `es`, `fr`, or region-specific codes like `es-MX`), with `hreflang="x-default"` designating the fallback URL for users whose language is not explicitly covered. This enables proper multi-language site architecture where search engines serve the correct regional version.

An important scope acknowledgment emerges from the repo's ranking factor breakdown: content quality and relevance (~40% of ranking influence) and backlinks/authority (~25%) are explicitly out of scope for the automated agent skill. This means the skill covers only approximately **35% of ranking factors** — the technical SEO (~15%) and on-page SEO (~10%) that can be audited and fixed programmatically, plus partial structural contribution to content quality. This is a significant limitation that users should understand: even perfect technical SEO execution leaves the majority of ranking influence (content and backlinks) unaddressed by the tool.

## Contradictions & Debates

- Google's stated ranking factor weights are approximate and disputed — Google does not publish exact weights for SEO signals. The influence percentages shown are from industry analysis (Ahrefs, Moz), not from Google.
- The skill's focus on technical/on-page SEO (~25% of ranking) leaves out content quality and backlinks, which may be more impactful but are harder for an agent to fix programmatically.

## Related Concepts

- [[core-web-vitals]] — page experience is a ranking signal (~10%)
- [[web-accessibility]] — semantic HTML and proper headings benefit both SEO and a11y
- [[performance-budget]] — fast loading is an SEO signal

## Sources

- [[web-quality-skills-repo]] — technical SEO, on-page SEO, structured data, mobile SEO