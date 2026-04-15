---
title: "Web Accessibility (WCAG 2.2)"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "accessibility"
  - "wcag"
  - "a11y"
  - "web-standards"
---

# Web Accessibility (WCAG 2.2)

**Category**: methodology
**Introduced in**: [[web-quality-skills-repo]]

## Definition

Web accessibility ensures that websites and web applications are usable by everyone, including people with disabilities. The primary standard is WCAG 2.2 (Web Content Accessibility Guidelines), organized around four principles: Perceivable, Operable, Understandable, and Robust (POUR). Conformance levels range from A (minimum) through AA (standard, often a legal requirement) to AAA (enhanced).

## POUR Principles

| Principle | Description |
|-----------|-------------|
| **P**erceivable | Content can be perceived through different senses (visual, auditory, tactile) |
| **O**perable | Interface can be operated by all users (keyboard, voice, assistive tech) |
| **U**nderstandable | Content and interface are understandable (consistent, predictable) |
| **R**obust | Content works with assistive technologies (valid HTML, correct ARIA) |

## What's New in WCAG 2.2

Key additions beyond WCAG 2.1:
- **2.4.11 Focus Not Obscured (Minimum) AA** — focused elements must not be entirely hidden by sticky headers or overlays
- **2.5.7 Dragging Movements AA** — drag actions must have single-pointer alternatives (up/down buttons for sortable lists, etc.)
- **2.5.8 Target Size (Minimum) AA** — interactive targets must be at least 24×24 CSS pixels
- **3.2.6 Consistent Help A** — help mechanisms must appear in the same relative order across pages
- **3.3.7 Redundant Entry A** — don't force re-entry of information already provided
- **3.3.8 Accessible Authentication (Minimum) AA** — login must support copy-paste or offer alternatives to cognitive function tests
- **4.1.1 Parsing removed** — no longer a criterion (browsers handle parsing)

## Critical Issues (Fix Immediately)

1. Missing form labels
2. Missing image alt text
3. Insufficient color contrast (4.5:1 for normal text, 3:1 for large text at AA)
4. Keyboard traps
5. No focus indicators

## Common Patterns

- **Skip links**: `<a href="#main-content" class="skip-link">Skip to main content</a>` with CSS that reveals on focus
- **Focus trapping**: Native `<dialog>` handles this automatically; custom modals need manual Tab/Shift+Tab cycling
- **Live regions**: `aria-live="polite"` for status updates, `role="alert"` for urgent messages
- **Error handling**: Set `aria-invalid="true"`, use `aria-describedby` for error messages, focus first error on submit
- **Dragging alternatives**: Always provide button-based alternatives (up/down arrows) alongside drag-and-drop

## Current Understanding

Accessibility is not just a compliance checkbox — it's a design philosophy that overlaps significantly with web quality in general. Many accessibility practices (semantic HTML, proper heading hierarchy, descriptive link text) also benefit SEO and usability for all users. The [[web-quality-skills-repo]] treats accessibility as 30% of typical web quality issues, making it the second-largest category after performance.

## Contradictions & Debates

- **WCAG 2.2 vs. WCAG 2.1**: Some organizations still target 2.1 AA. The new 2.2 criteria (especially target size and dragging movements) require design changes that may conflict with existing UI patterns.
- **"100 accessibility score" target**: The web-quality-skills repo targets Lighthouse Accessibility 100, but real accessibility goes far beyond what automated tools can check. Manual testing with screen readers remains essential.

## Related Concepts

- [[core-web-vitals]] — INP overlaps with keyboard accessibility (slow interaction response)
- [[seo-optimization]] — semantic HTML and proper headings benefit both a11y and SEO
- [[machine-verifiable-criteria]] — some a11y checks are machine-verifiable (contrast, alt text), others require human judgment

## Sources

- [[web-quality-skills-repo]] — WCAG 2.2 guidelines, code patterns, testing checklist