---
title: "Web Quality Skills"
created: 2026-04-15
updated: 2026-04-15
tags:
  - "source"
  - "web-performance"
  - "accessibility"
  - "seo"
  - "agent-skills"
  - "lighthouse"
---

# Web Quality Skills

**Type**: repository
**Date**: 2026-04-15 (original publication ongoing)
**Ingested**: 2026-04-15
**Path**: `raw/repos/web-quality-skills`

## Summary

Web Quality Skills is an open-source collection of Agent Skills for optimizing web projects based on Google Lighthouse guidelines and Core Web Vitals best practices. Created by [[addy-osmani]], it provides a framework-agnostic set of skill documents that encode the collective wisdom from 150+ Lighthouse audits, WCAG 2.2 accessibility standards, and modern SEO and security requirements into structured, machine-readable markdown files following the [Agent Skills specification](https://agentskills.io/specification).

The repo is significant for our wiki because it represents a concrete implementation of the [[agents-md-pattern]] — persistent, structured knowledge files that AI coding agents can consume to produce higher-quality output. Where the [[compound-product-repo]] demonstrates a three-phase pipeline for autonomous coding, this repo demonstrates how domain expertise (web quality) can be encoded as consumable agent instructions.

## Key Claims

- [x] Agent Skills can encode domain expertise (150+ Lighthouse audits) into structured, trigger-activated instructions
- [x] Framework-agnostic skills work across React, Vue, Angular, Svelte, Next.js, Nuxt, Astro, and plain HTML
- [x] Progressive disclosure pattern (SKILL.md < 500 lines, details in references/) mirrors the [[machine-verifiable-criteria]] philosophy — make the main contract concise and machine-parseable
- [x] Core Web Vitals (LCP, INP, CLS) have specific numeric thresholds that are machine-verifiable
- [x] WCAG 2.2 adds new criteria (2.5.7 Dragging Movements, 2.5.8 Target Size, 3.3.7 Redundant Entry, 3.3.8 Accessible Authentication) not in WCAG 2.1
- [x] Performance budgets should constrain total page weight to < 1.5 MB, JS to < 300 KB compressed
- [x] Security best practices include CSP headers, HSTS, input sanitization, and avoiding prototype pollution

## Entities Mentioned

- [[addy-osmani]] → `wiki/entities/addy-osmani.md` (creator, to be updated)
- [[agent-skills-spec]] → `wiki/entities/agent-skills-spec.md` (new entity)

## Concepts

- [[core-web-vitals]] → `wiki/concepts/core-web-vitals.md`
- [[web-accessibility]] → `wiki/concepts/web-accessibility.md`
- [[seo-optimization]] → `wiki/concepts/seo-optimization.md`
- [[performance-budget]] → `wiki/concepts/performance-budget.md`
- [[web-security-best-practices]] → `wiki/concepts/web-security-best-practices.md`
- [[agent-skills-pattern]] → `wiki/concepts/agent-skills-pattern.md`

## Structure

The repo contains 6 skill directories, each with a SKILL.md and optional references/:

| Skill | Focus | Key Triggers |
|-------|-------|-------------|
| web-quality-audit | Comprehensive review across all categories | "audit my site", "quality review", "lighthouse" |
| performance | Loading speed, runtime efficiency, resource optimization | "speed up", "optimize performance", "fix slow" |
| core-web-vitals | LCP, INP, CLS specific optimizations | "Core Web Vitals", "fix LCP", "reduce CLS" |
| accessibility | WCAG 2.2 compliance, screen reader support | "a11y", "WCAG", "accessible" |
| seo | Search engine optimization, crawlability, structured data | "SEO", "meta tags", "search" |
| best-practices | Security, modern APIs, code quality patterns | "security audit", "best practices", "code quality" |

## Notes & Context

This source connects directly to the wiki's existing themes:
- **Agent Skills as structured knowledge** mirrors the [[agents-md-pattern]] — skills are persistent context files that agents consume, exactly the pattern described in our first ingest
- **Numeric thresholds (LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1)** are a perfect example of [[machine-verifiable-criteria]] applied to web quality
- **Progressive disclosure** (SKILL.md < 500 lines, references/ for detail) parallels the [[compound-pipeline]] pattern of separating overview from execution detail
- **Framework-agnostic approach** is notable — skills provide vanilla HTML/CSS/JS first, then framework-specific notes, aligning with broad applicability